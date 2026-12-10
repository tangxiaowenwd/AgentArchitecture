# AgentArchitecture

智能托管（Steward）架构方案 —— 一个基于 Node.js 的、有状态的 MCP Server + 多智能体编排内核。

## 文档

- [智能托管架构方案](docs/architecture.md)

## 要点

- **定位**：托管掌握任务状态机、调度器、审查 Agent，外部 Agent 只做执行。
- **进程分离**：定时检测是独立后台程序，只产出触发事件，不写任务状态；主流程是唯一状态写入方。
- **强制契约**：建待办必须同时给出「交付物 + 验收物」，三道闸门硬校验，缺一即拒绝建单/认领/提交。
- **模板回退**：模板优先用户提供 → 本地现成复用 → 兜底骨架（标 draft 禁止认领）。
- **行为-方法论绑定**：每个托管行为必须对应内部 skill 的一个方法论，查不到即拒绝执行（fail-closed）。
- **会话串行托管**：托管强关联会话 ID，同会话只允许一个 active 托管，上一个完成才可创建下一个。
- **会话表达层**：注入用户会话的内容必须经字段剥离 + 人设改写 + 泄漏校验，模拟人话、专业、无系统字段。
- **PDCA 闭环**：认领 → Plan/Do/Check → mark_done → 托管审查 Agent 逐条验收物判定 → accepted / rework。
- **两套 Skills**：内部（托管自用）、对外（教执行 Agent 协作）。
- **技术栈**：Node 22 + TypeScript、`@modelcontextprotocol/sdk`、XState v5、BullMQ、Prisma + PostgreSQL、pgvector。
