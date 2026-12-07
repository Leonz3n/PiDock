# PiDock

> [!WARNING]
> **本项目已归档，不再继续开发。**
>
> 现已有更轻量、直接的实践可以达成 PiDock 的核心目标——参考 [The Home Repo Pattern](https://www.aihero.dev/the-home-repo-pattern)（通过单一 Home Repo 集中管理跨仓库索引、Agent 指令、技能与按需 worktree，无需单独维护一套桌面 Agent 工作台）。
>
> 本仓库代码、设计稿与文档保留作为历史参考。

PiDock 是面向软件开发任务的桌面 Agent 工作台。可复用工作空间登记 Git 仓库、普通目录和共享配置，任务选择所需来源并准备独立 worktree，Agent 会话围绕任务开展工作。

## UI 设计

**[docs/design/PiDock.pen](docs/design/PiDock.pen) 是唯一的 UI 设计基准。** 使用 Pencil 打开；画板索引、关键交互和实现约定见 [设计说明](docs/design/README.md)。

配套资料包括 [日间 / 夜间主题说明](docs/design/APPEARANCE.md) 和 [主题颜色数据](docs/design/appearance.tokens.json)。旧候选设计、HTML 交互原型及压缩交付包已清理，历史版本通过 Git 追溯。

## 项目入口

- [首版父规格与工单索引 #1](https://github.com/Leonz3n/PiDock/issues/1)：规格、依赖和执行记录。
- [当前首版范围 #135](https://github.com/Leonz3n/PiDock/issues/135)：功能范围与验收入口。
- [GLOSSARY.md](GLOSSARY.md)：工作空间、任务和会话的统一领域术语。
- [技术栈设计](docs/architecture/implementation-stack-design.md)：Electron、TypeScript、React 与 Pi AgentSession 的职责边界。
- [首版验证计划](docs/mvp-validation-plan.md)：真实桌面验证场景。
- [packages/](packages)：现有应用与共享代码。
- [文档导航](docs/README.md)：当前资料、实现记录与历史研究的适用范围。

## 开发状态

项目已归档停止开发。仓库保留已有的桌面实现、Pencil 设计稿、架构文档与运行验收记录，仅作历史参考；所有未完成工单已关闭，不再接受新的功能开发或维护。

## 协作约定

Agent 工作入口见 [AGENTS.md](AGENTS.md)。规格与工单使用 GitHub Issues，约定见 [docs/agents/](docs/agents/)。
