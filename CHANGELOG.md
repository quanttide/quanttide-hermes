# Changelog

## [Unreleased]

- 注册日志（`data/journal` → `quanttide-journal-of-hermes-agent`）与图书馆（`data/library` → `quanttide-library-of-hermes-agent`），两仓只有骨架，内容随后随事件与资料落进来。
- 初始化适配仓库：注册语境（`data/context` → `quanttide-context-of-hermes-agent`）。
- 注册应用、实验室与工具包三件套（`apps/qtcloud-hermes`、`examples/quanttide-hermes-lab`、`packages/quanttide-hermes-toolkit`）。
- 注册档案（`data/profile` → `quanttide-profile-of-hermes-agent`），存放 Hermes Worker 类配置文件。
- 语境新增四篇驱动规则（`runtime.md`、`conventions.md`、`memory.md`、`authoring.md`）；`data/profile/default` 去掉脱敏记忆快照，恢复为纯分发件。
- `qtcloud-hermes` 迁入 Hermes 会话归档与技能治理 CLI；创始人私有扩展收窄为插件正本与私有落点配置，旧技能存档迁入私有归档池。
- Hermes 插件（`qtprofile-context`、`qtfounder-report`）正本开源至 `apps/qtcloud-hermes/plugins/`；私有扩展只留 `data/config.toml` 私有落点。
