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
| 内核层（托管自有） | 状态机 / PDCA 引擎 / 审查 Agent | 任务编排、质量审查、经验沉淀 |
| 调度层（独立后台程序） | 定时检测程序 | 扫描 cron / due_at，产出触发事件，不写状态、不执行任务 |
| 存储层 | 任务库 / 知识库 / 事件通道 | 持久化、上下文组装、触发信号传递 |

**关键设计**：所有重逻辑（状态、审查、调度决策）在内核；对外 Skills 只教 Agent "如何跟 MCP 交互、如何组织 PDCA 产物"。执行 Agent 换谁都能接。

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

## 4. 对外 MCP 工具集

| 分组 | 工具 | 说明 |
|---|---|---|
| 生命周期 | `steward.create` / `get` | 建托管实例，绑定会话、目标、初始上下文 |
| 待办管理 | `add_todo` / `list_todos` / `get_todo` | 添加普通/定时待办；含任务描述、上下文、验收标准 |
| 执行驱动 | `claim_next` / `report_phase` / `mark_done` / `mark_blocked` | **一次只认领一个**（租约锁），按 P/D/C 阶段上报，完成触发审查 |
| 上下文 | `get_context` | 取背景 + 历史沉淀经验（来自知识库） |

`mark_done` 是**审查介入的唯一触发器**——不允许 Agent 自报"完成即达标"，必须由内核接管后续。

## 5. 待办模型与状态机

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
  acceptanceCriteria: string   // 验收标准（审查依据）
  cron?: string                // scheduled 用
  dueAt?: Date
  status: TodoStatus
  assigneeAgent?: string       // 当前认领者
  leaseUntil?: Date            // 租约到期时间
  phases: { plan?: string; do?: string; selfCheck?: string }
  review?: { verdict: 'pass' | 'fail'; score: number; issues: string[] }
  retryCount: number
}
```

状态流转：

```
pending → in_progress(P→D→C自审) → done → reviewing(审查Agent) → accepted
                                          └─ 不通过 → rework → in_progress
         └─ 阻塞 → blocked → pending
```

`acceptanceCriteria` 是审查 Agent 的判分依据，**必须在建待办时写清**。

## 6. 两套 Skills

| 内部（托管自用，PDCA 自循环） | 对外（给执行 Agent，配合托管运行） |
|---|---|
| `plan-decompose` 拆任务 | `steward-workflow` 协作全流程 |
| `check-quality` 对照验收标准审查 | `pdca-plan` 产出计划并上报 |
| `act-decide` 通过/打回 + 沉淀经验 | `pdca-do` 执行并留证据 |
| `context-assemble` 组装上下文 | `pdca-selfcheck` 提交前自检 |
| `schedule-manage` 解析 cron | `steward-report` 规范化上报产物 |

审查 Agent 是托管**专有**的，不暴露给外部——这是"托管介入审查"能成立的前提。

## 7. PDCA + 审查闭环

- **P / D**：Agent 认领后用对外 skill 产出计划与执行产物，`report_phase` 上报。
- **C**：两层——Agent 先 `pdca-selfcheck` 自审；`mark_done` 后内核把"任务描述 + 上下文 + 验收标准 + PDCA 产物"交给审查 Agent，用 `check-quality` 独立打分出结论。
- **A**：通过 → `accepted` 并把经验写入知识库；打回 → `rework` 附审查意见，Agent 重新认领。

## 8. 技术选型

| 关注点 | 选型 | 理由 |
|---|---|---|
| 运行时 | Node 22 + TypeScript（ESM） | 内置 fetch / test runner |
| MCP Server | `@modelcontextprotocol/sdk` | 官方 SDK，支持 stdio / SSE / Streamable HTTP |
| 任务状态机 | XState v5 | 显式转移，非法跃迁直接拒绝，状态单一真理源 |
| 调度 + 队列 | BullMQ + `cron-parser` | repeatable job 管 cron、delayed job 管 due_at，重启可从 Redis 恢复 |
| 持久化 | Prisma + PostgreSQL | 事务 + JSON 字段存 PDCA 阶段产物 |
| 知识库 | pgvector（同库） | 经验向量检索，少维护一套组件 |
| 会话注入 | SSE + Redis PubSub | 长连接推送、跨进程广播 |
| 认领锁 | Redis Lease（`SET NX EX` + 续期） | 崩溃自动回收，避免任务永久 `in_progress` |
| 审查隔离 | BullMQ 独立 Worker | LLM 长耗时不阻塞 MCP 主进程 |

**进程视图**：`mcp-server`（工具 + 状态机）、`scheduler`（定时检测，独立后台程序）、`review-worker`（审查 Agent）三进程，共享 Redis + PG。

## 9. 并发与一致性设计

| 问题 | 方案 |
|---|---|
| 一次一任务 | `claim_next` 用 Redis 租约，心跳续期；到期未续 → 回 `pending` 重新入队 |
| 重复上报 | 以 `(todoId, phase)` 为幂等键覆盖写 |
| `mark_done` 竞态 | PG 事务内 CAS：`in_progress → done`；产物随即冻结，禁止再改 |
| 重启恢复 | BullMQ job 在 Redis；启动时重放 repeatable + delayed；PG 中租约过期的 `in_progress` 回收 |
| 审查超时 | review job 设 attempts + backoff，超限转人工队列 |
| 注入幂等 | 注入消息带 `(todoId, fireAt)` 去重键 |

## 10. 工程模块划分

```
steward/
├─ src/mcp/            # MCP Server 入口 + 工具注册（对外唯一入口）
├─ src/kernel/
│  ├─ machine/         # XState 状态机：pending→…→accepted
│  ├─ pdca/            # 阶段产物编排与校验
│  ├─ reviewer/        # 审查 Agent（内部，仅 Worker 可见）
│  └─ context/         # 上下文组装 + 经验检索
├─ src/scheduler/      # 独立进程：定时检测 + 事件投递
├─ skills/internal/    # 托管自有：plan-decompose / check-quality / act-decide …
├─ skills/external/    # 给执行 Agent：steward-workflow / pdca-* / steward-report
├─ src/store/          # Prisma repos + session bus
├─ src/domain/         # 实体、类型、错误码
└─ prisma/             # schema + migration
```

## 11. 落地分期

- **P0 骨架**：MCP 工具 + XState 状态机 + Prisma schema + claim 租约，能建托管、认领、标记完成。
- **P1 闭环**：PDCA 上报 → `mark_done` 投递 review job → 审查 Agent → `accepted` / `rework` 回环；定时检测独立进程 + 事件通道。
- **P2 自治**：知识库沉淀 + `context-assemble` + 人工兜底与打回上限 + 独立扩缩容。

## 12. 待定决策

1. **会话注入通道**：SSE 长连接是否够用，还是需要 Redis PubSub 做跨进程广播？
2. **状态机**：XState（表达力强、有学习成本）还是轻量自研转移表？
3. **审查判定**：纯自动打分阈值通过，还是 `fail` 必须进人工确认？
4. **知识库**：P1 先只做产物落库，还是一上来就接 pgvector？
5. **事件通道**：Redis Stream 还是 BullMQ 队列？
