# 量潮 Hermes 智能体（quanttide-hermes）

量潮第二大脑适配轴（adapters/）的 Hermes 智能体适配仓库。

## 定位

把 `domains/` 的领域知识接通到 Hermes 智能体：负责提示词装配、上下文装载与工具对接，不生产领域事实，只做接通。

- 上游：`domains/` 领域知识
- 下游：Hermes 智能体

## 结构

| 路径 | 仓库 | 说明 |
|:--|:--|:--|
| `apps/qtcloud-hermes` | [qtcloud-hermes](https://github.com/quanttide/qtcloud-hermes) | Hermes 适配的可部署应用 |
| `data/context` | [quanttide-context-of-hermes-agent](https://github.com/quanttide/quanttide-context-of-hermes-agent) | 语境：驱动层——干活时装载的背景与驱动规则 |
| `data/profile` | [quanttide-profile-of-hermes-agent](https://github.com/quanttide/quanttide-profile-of-hermes-agent) | 档案：装配层——可安装的 profile 分发件（一目录一个 profile） |
| `data/journal` | [quanttide-journal-of-hermes-agent](https://github.com/quanttide/quanttide-journal-of-hermes-agent) | 日志：Hermes 智能体适配相关的日志、周报、会议纪要与业务记录 |
| `data/library` | [quanttide-library-of-hermes-agent](https://github.com/quanttide/quanttide-library-of-hermes-agent) | 图书馆：Hermes 智能体相关工具、平台、资源的介绍与收录 |
| `examples/quanttide-hermes-lab` | [quanttide-hermes-lab](https://github.com/quanttide/quanttide-hermes-lab) | 实验室：接口与信息架构原型 |
| `packages/quanttide-hermes-toolkit` | [quanttide-hermes-toolkit](https://github.com/quanttide/quanttide-hermes-toolkit) | 共享工具包 |

## 语境与档案的分工

| 资产 | 层 | 回答 | 形态 |
|:--|:--|:--|:--|
| `data/context` | 驱动层 | 干活时带着什么背景与判断 | 无时态，只留当前生效的驱动规则，按主题分篇，可单独加载 |
| `data/profile` | 装配层 | 我是谁、用什么模型、怎么装 | 一目录一个 profile：`distribution.yaml` 清单 + `config.yaml` 运行时配置 + `SOUL.md` 身份 + `README.md`，`hermes profile install ./<目录>` 安装到本机 |

`data/` 放装载进运行时的记忆资产，`docs/` 放供人阅读的文档产物。

其余随实现演进补充。

## 许可

[CC BY 4.0](LICENSE)
