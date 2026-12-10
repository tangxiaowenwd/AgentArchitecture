# AgentArchitecture

智能托管（Steward）架构方案 —— 一个基于 Node.js 的、有状态的 MCP Server + 多智能体编排内核。

## 文档

- [智能托管架构方案](docs/architecture.md)

## 要点

- **定位**：托管掌握任务状态机、调度器、审查 Agent，外部 Agent 只做执行。
- **进程分离**：定时检测是独立后台程序，只产出触发事件，不写任务状态；主流程是唯一状态写入方。
- **PDCA 闭环**：认领 → Plan/Do/Check → mark_done → 托管审查 Agent 独立打分 → accepted / rework。
- **两套 Skills**：内部（托管自用）、对外（教执行 Agent 协作）。
- **技术栈**：Node 22 + TypeScript、`@modelcontextprotocol/sdk`、XState v5、BullMQ、Prisma + PostgreSQL、pgvector。
