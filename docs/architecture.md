# 智能托管架构方案（Node.js）

> 状态：架构方案（不含实现）
> 技术栈：Node.js 22 + TypeScript（ESM）

## 1. 定位

**智能托管 = 一个有状态的 MCP Server + 多智能体编排内核。**

外部 Agent 只是"执行臂"；托管的价值在于它自己掌握三件事：

- 任务状态机（活谁干、干到哪）
- 调度器（何时触发）
- 审查 Agent（干得怎么样）

这样把"任务编排、触发、质量把关"从执行 Agent 手里收归托管。

## 2. 职责分层

| 层 | 组成 | 职责 |
|---|---|---|
| 接口层（对外） | MCP 工具集 | Agent 唯一入口：建托管、加待办、认领、上报、标记完成 |
| 内核层（托管自有） | 状态机 / PDCA 引擎 / 审查 Agent / 会话表达层 | 任务编排、质量审查、经验沉淀、对外表达 |
| 调度层（独立后台程序） | 定时检测程序 | 扫描 cron / due_at，产出触发事件，不写状态、不执行任务 |
| 存储层 | 任务库 / 知识库 / 事件通道 | 持久化、上下文组装、触发信号传递 |

**关键设计**：所有重逻辑（状态、审查、调度决策、对外表达）在内核；对外 Skills 只教 Agent "如何跟 MCP 交互、如何组织 PDCA 产物"。执行 Agent 换谁都能接。

## 3. 进程模型：检测与主流程分离

定时任务检测是**独立后台程序**，与主流程彻底解耦：

```
定时检测后台程序              事件通道                智能托管主流程
   (独立进程)        →   trigger事件   →      (MCP + 状态机 + 审查)
   只读任务库                                     唯一状态写入方
```

两者不直接调用，只通过**事件通道**传递触发信号、通过**共享存储**读取任务定义。

### 职责边界

| | 定时检测后台程序 | 主流程 |
|---|---|---|
| 读任务库 | ✅ 只读 `scheduled` 待办的 cron / due_at | ✅ 读写 |
| 写任务状态 | ❌ 禁止 | ✅ 唯一写入方（单一真理源） |
| 产出 | `{todoId, fireAt, trigger}` 事件 | 注入消息 / 状态流转 / 审查结果 |
| 生命周期 | 独立部署、重启、扩缩容；崩溃不影响主流程 | 常驻 |

### 事件契约

```ts
interface TriggerEvent {
  todoId: string
  stewardId: string
  fireAt: Date                 // 计划触发时刻
  trigger: 'cron' | 'due_at'
  idempotencyKey: string       // `${todoId}:${fireAt}`，主流程据此去重
}
```

主流程消费时先查状态：已 `accepted` 或该 `fireAt` 已注入过的直接丢弃，避免重启后重复触发。

### 一致性兜底

- 检测程序崩溃 → 主流程无感，恢复后按 `fireAt` 补扫窗口期。
- 主流程崩溃 → 事件留在 Redis Stream，重启后消费未 ack 的事件。
- 状态写入只在一处 → 无需跨进程分布式事务，只需事件幂等键。

## 4. 会话与托管的绑定关系

托管必须**强关联一个会话 ID**，一个会话可以挂多个托管，但必须**串行**——上一个进入完成状态后，才允许创建下一个。

```ts
type StewardStatus = 'active' | 'completed' | 'archived'

interface Steward {
  id: string
  sessionId: string            // 必填，强关联会话
  goal: string
  status: StewardStatus
  createdAt: Date
  completedAt?: Date
}
```

### 规则

| 规则 | 说明 |
|---|---|
| `sessionId` 必填 | 不存在游离托管；建托管必须携带会话 ID |
| 同会话互斥 | 同一 `sessionId` 下，任意时刻只允许一个 `active` 托管 |
| 串行准入 | 新建托管前校验该会话是否已有 `active` 托管，有则拒绝，必须先让其进入 `completed` / `archived` |
| 完成判定 | 所有待办均达终态（`accepted`，或 `blocked` 已被人工处理）→ 托管置 `completed` |
| 跨会话并行 | 不同 `sessionId` 互不影响 |

### 并发安全（关键）

不能靠"先查再建"（存在竞态），要用数据库**部分唯一索引**兜底：

```sql
-- 同一 session 下只允许一个 active
CREATE UNIQUE INDEX uniq_active_steward_per_session
ON steward (session_id)
WHERE status = 'active';
```

即使并发建单，第二个也会被数据库直接拒绝，无需应用层加锁。

> 待定：最后一个待办 `accepted` 时，是内核实务内**自动**将 steward 置 `completed`（闭环，推荐），还是需要显式 `steward.close`。

## 5. 对外 MCP 工具集

| 分组 | 工具 | 说明 |
|---|---|---|
| 生命周期 | `steward.create` / `get` / `close` | 建托管（携带 sessionId）、查询、关闭 |
| 待办管理 | `add_todo` / `list_todos` / `get_todo` | 添加普通/定时待办；**必须携带 Task Contract** |
| 执行驱动 | `claim_next` / `report_phase` / `mark_done` / `mark_blocked` | **一次只认领一个**（租约锁），按 P/D/C 阶段上报，完成触发审查 |
| 上下文 | `get_context` | 取背景 + 历史沉淀经验（来自知识库） |

`mark_done` 是**审查介入的唯一触发器**——不允许 Agent 自报"完成即达标"，必须由内核接管后续。

## 6. 任务契约：交付物与验收物（强制）

建任何可认领的待办，**必须**同时给出"交付物"与"验收物"，否则拒绝创建。这是一条硬约束，不是提示词。

```ts
interface Deliverable {
  id: string
  name: string
  kind: 'code' | 'doc' | 'file' | 'pr' | 'data' | 'other'
  required: boolean            // 是否必需
  location?: string            // 期望路径 / 仓库 / 字段
  format?: string              // 格式要求
}

interface AcceptanceItem {
  id: string
  deliverableId: string        // 关联哪个交付物
  criterion: string            // 可判定的验收标准
  method: 'auto' | 'manual'    // 验收方式
  evidence: string             // 期望证据：测试报告 / 截图 / diff / 日志
}

interface TaskContract {
  deliverables: Deliverable[]       // ≥ 1，且至少一个 required
  acceptanceItems: AcceptanceItem[] // ≥ 1
  definitionOfDone?: string
  source: 'user' | 'local' | 'fallback'   // 模板来源，见 §7
  status: 'draft' | 'confirmed'            // fallback 生成时为 draft
}
```

### 三道强制闸门（缺一即拒绝）

| 闸门 | 校验规则 | 不通过 |
|---|---|---|
| `add_todo` | `deliverables ≥ 1` 且含 `required`；`acceptanceItems ≥ 1`；关键字段非空 | 拒绝创建，返回 `CONTRACT_INCOMPLETE` |
| `claim_next` | 每个 `required` 交付物都被至少一条验收物引用（引用完整性）；`contract.status = confirmed` | 不可认领，任务滞留并告警 |
| `mark_done` | `artifacts` 覆盖全部 required 交付物；每条验收物有 evidence | 拒绝提交，任务不能进 `reviewing` |

**关键**：这是代码层的硬校验。契约不全，托管根本不会把任务发出去——Agent 绕不过去。

## 7. 模板回退链（主 Agent 的 skill 负责）

任务模板 / 交付物模板 / 验收物模板优先由用户提供；未提供时，从本地分析是否有现成的复用。

| 层级 | 触发条件 | 行为 | 结果标记 |
|---|---|---|---|
| ① 用户提供 | 用户给出模板 | 原样落入 contract，不覆盖不改写 | `source: user` |
| ② 本地现成 | 用户未提供，扫描本地候选源命中 | 语义匹配 + 回显"复用哪个模板"，用户可改可确认 | `source: local` |
| ③ 兜底骨架 | 仍未命中 | skill 内置最小骨架生成占位 contract，标注"待确认"，提示补全 | `source: fallback` |

**本地分析候选源（按优先级）**：`templates/` 目录 → 历史任务库同类 contract → 仓库 README / docs → 已有 skill 内置模板 → 相似任务向量检索。

### 与强制契约的分工

```
主 Agent skill：解析模板 → 组装三件套（任务/交付物/验收物）→ 提交 add_todo
                                                        ↓
托管侧：只做结构校验，三道闸门照常（不因来源放水）
```

- 回退链只解决**"怎么填"**，不放松**"填得对不对"**。
- 三件套各自独立回退，不要求同源。
- `fallback` 生成时置 `contract.status = 'draft'`，`claim_next` **拒绝认领 draft**——必须确认后才能进入待认领，避免兜底骨架架空强制契约。

## 8. 待办模型与状态机

```ts
type TodoType = 'normal' | 'scheduled'
type TodoStatus =
  | 'pending' | 'in_progress' | 'done'
  | 'reviewing' | 'accepted' | 'rework' | 'blocked'

interface Todo {
  id: string
  stewardId: string
  type: TodoType
  title: string
  description: string          // 任务描述
  context: string              // 背景上下文
  contract: TaskContract       // 强制：交付物 + 验收物（§6）
  cron?: string                // scheduled 用
  dueAt?: Date
  status: TodoStatus
  assigneeAgent?: string       // 当前认领者
  leaseUntil?: Date            // 租约到期时间
  phases: { plan?: string; do?: string; selfCheck?: string }
  review?: ReviewResult
  retryCount: number
}

interface ReviewResult {
  verdict: 'pass' | 'fail'
  score: number                // 仅用于排序，不替代逐条判定
  items: Array<{               // 逐条验收物结论
    acceptanceItemId: string
    deliverableId: string
    result: 'pass' | 'fail'
    reason: string
    evidenceChecked: string
  }>
}
```

状态流转：

```
pending → in_progress(P→D→C自审) → done → reviewing(审查Agent) → accepted
                                          └─ 不通过 → rework → in_progress
         └─ 阻塞 → blocked → pending
```

## 9. 两套 Skills

| 内部（托管自用，PDCA 自循环） | 对外（给执行 Agent，配合托管运行） |
|---|---|
| `steward-init` 托管初始化 | `steward-workflow` 协作全流程 |
| `contract-build` 契约组装 | `pdca-plan` 产出计划并上报 |
| `template-resolve` 模板回退 | `pdca-do` 执行并留证据 |
| `lease-claim` 认领与租约 | `pdca-selfcheck` 提交前自检 |
| `pdca-verify` 阶段产物校验 | `steward-report` 规范化上报产物 |
| `artifact-check` 产物完整性核对 | |
| `check-quality` 质量审查 | |
| `act-decide` 决策与沉淀 | |
| `narrate` 会话表达（人话渲染） | |

审查 Agent 是托管**专有**的，不暴露给外部——这是"托管介入审查"能成立的前提。

## 10. 行为 → 方法论绑定（fail-closed）

托管的**每一个行为都必须对应内部 skills 的某一个方法论**，不允许存在"无方法论支撑的裸行为"。

每个内部 skill 在 frontmatter 声明：

```yaml
methodology_id: check-quality
applies_to_behaviors: [review]
```

内核维护**注册表（behavior → methodology）**，行为执行前先查表：

| 行为 | 绑定方法论 |
|---|---|
| `create_steward` | steward-init |
| `add_todo` | contract-build（链式调用 template-resolve） |
| `claim_next` | lease-claim |
| `report_phase` | pdca-verify |
| `mark_done` | artifact-check |
| `review` | check-quality |
| `approve / reject` | act-decide |
| `resolve_template` | template-resolve |
| `inject_session` | narrate |

**守卫**：查不到方法论 → **直接拒绝执行并告警**。允许一个行为链式调用多个方法论，但主方法论必须存在；注册表是白名单，不是黑名单。

## 11. PDCA + 审查闭环

- **P / D**：Agent 认领后用对外 skill 产出计划与执行产物，`report_phase` 上报。
- **C**：两层——Agent 先 `pdca-selfcheck` 自审；`mark_done` 后内核把"任务描述 + 上下文 + Task Contract + PDCA 产物"交给审查 Agent，用 `check-quality` **逐条验收物**判定。
- **A**：通过 → `accepted` 并把经验写入知识库；打回 → `rework` 附审查意见（明确指出哪条交付物 / 哪个验收物不合格），Agent 重新认领。

**审查判定以逐条验收物为准**：遍历 `acceptanceItems` 逐条 `pass / fail`；任一条 fail → 整体 rework；汇总 `score` 只用于排序展示，不替代逐条结论。

## 12. 会话表达层（Session Narrator）

所有注入用户会话的内容（审查结论、任务进展、定时触发通知）**必须经此层渲染**，不得直接写入。

```
结构化结果 → ① 字段剥离(白名单) → ② 人设改写(LLM) → ③ 泄漏校验 → 注入用户会话
```

| 阶段 | 做什么 |
|---|---|
| ① 字段剥离 | 只提取「结论 / 依据 / 建议 / 下一步」，丢弃所有 ID、状态枚举、字段名 |
| ② 人设改写 | 同事口吻、专业、结论明确 + 有依据 + 给下一步 |
| ③ 泄漏校验 | 扫描禁用词 / 字段名，命中即打回重写，绝不带字段硬发 |

**禁用词示例**：`任务 / 托管 / steward / todo / status / verdict / score / 验收物 / 交付物 / contract / PDCA / pending / reviewing`。

**原则**：

- **唯一出口**：其他模块禁止直接写用户会话，只留 `Session Narrator` 一个通道。
- **人话 ≠ 丢信息**：用户读完必须清楚"做成了什么、依据是什么、接下来做什么"。
- **多次重写仍不过** → 降级到人工润色队列，绝不带字段发出去。

示例：

> ❌ `任务 todo-12 审查通过，verdict=pass`
> ✅ `这版我看了，接口和边界处理都到位，异常路径也覆盖了。可以往下走，下一步建议补一版并发压测。`

## 13. 技术选型

| 关注点 | 选型 | 理由 |
|---|---|---|
| 运行时 | Node 22 + TypeScript（ESM） | 内置 fetch / test runner |
| MCP Server | `@modelcontextprotocol/sdk` | 官方 SDK，支持 stdio / SSE / Streamable HTTP |
| 任务状态机 | XState v5 | 显式转移，非法跃迁直接拒绝，状态单一真理源 |
| 调度 + 队列 | BullMQ + `cron-parser` | repeatable job 管 cron、delayed job 管 due_at，重启可从 Redis 恢复 |
| 持久化 | Prisma + PostgreSQL | 事务 + JSON 字段存 PDCA 阶段产物；部分唯一索引做托管互斥 |
| 知识库 | pgvector（同库） | 经验向量检索，少维护一套组件 |
| 会话注入 | SSE + Redis PubSub | 长连接推送、跨进程广播 |
| 认领锁 | Redis Lease（`SET NX EX` + 续期） | 崩溃自动回收，避免任务永久 `in_progress` |
| 审查隔离 | BullMQ 独立 Worker | LLM 长耗时不阻塞 MCP 主进程 |

**进程视图**：`mcp-server`（工具 + 状态机）、`scheduler`（定时检测，独立后台程序）、`review-worker`（审查 Agent）三进程，共享 Redis + PG。

## 14. 并发与一致性设计

| 问题 | 方案 |
|---|---|
| 一次一任务 | `claim_next` 用 Redis 租约，心跳续期；到期未续 → 回 `pending` 重新入队 |
| 重复上报 | 以 `(todoId, phase)` 为幂等键覆盖写 |
| `mark_done` 竞态 | PG 事务内 CAS：`in_progress → done`；产物随即冻结，禁止再改 |
| 同会话多托管 | 部分唯一索引 `uniq_active_steward_per_session`；冲突即拒绝 |
| 重启恢复 | BullMQ job 在 Redis；启动时重放 repeatable + delayed；PG 中租约过期的 `in_progress` 回收 |
| 审查超时 | review job 设 attempts + backoff，超限转人工队列 |
| 注入幂等 | 注入消息带 `(todoId, fireAt)` 去重键 |

## 15. 工程模块划分

```
steward/
├─ src/mcp/            # MCP Server 入口 + 工具注册（对外唯一入口）
├─ src/kernel/
│  ├─ machine/         # XState 状态机：pending→…→accepted
│  ├─ pdca/            # 阶段产物编排与校验
│  ├─ reviewer/        # 审查 Agent（内部，仅 Worker 可见）
│  ├─ narrator/        # 会话表达层：字段剥离 + 人设改写 + 泄漏校验
│  ├─ registry/        # 行为 → 方法论 注册表（fail-closed 守卫）
│  └─ context/         # 上下文组装 + 经验检索
├─ src/scheduler/      # 独立进程：定时检测 + 事件投递
├─ skills/internal/    # 托管自有：contract-build / check-quality / narrate …
├─ skills/external/    # 给执行 Agent：steward-workflow / pdca-* / steward-report
├─ src/store/          # Prisma repos + session bus
├─ src/domain/         # 实体、类型、错误码
└─ prisma/             # schema + migration
```

## 16. 落地分期

- **P0 骨架**：MCP 工具 + XState 状态机 + Prisma schema + claim 租约 + 会话互斥索引 + Task Contract 三道闸门，能建托管、认领、标记完成。
- **P1 闭环**：PDCA 上报 → `mark_done` 投递 review job → 审查 Agent 逐条验收物判定 → `accepted` / `rework` 回环；定时检测独立进程 + 事件通道。
- **P2 自治**：模板回退链 + 会话表达层 + 行为-方法论注册表 + 知识库沉淀 + 人工兜底与打回上限。

## 17. 待定决策

1. **会话注入通道**：SSE 长连接是否够用，还是需要 Redis PubSub 做跨进程广播？
2. **状态机**：XState（表达力强、有学习成本）还是轻量自研转移表？
3. **审查判定**：纯自动打分阈值通过，还是 `fail` 必须进人工确认？
4. **知识库**：P1 先只做产物落库，还是一上来就接 pgvector？
5. **事件通道**：Redis Stream 还是 BullMQ 队列？
6. **托管完成触达**：最后一条待办 accepted 时自动置 completed，还是需显式 `steward.close`？
7. **模板回退兜底**：`fallback` 骨架是否允许建单（标 draft 禁止认领），还是直接拒绝要求用户补齐？
8. **表达层语气**：统一默认人设，还是每个托管可配置风格（严谨 / 简洁）？
