# 扩展开发文档合集（Skill / Tool / 插件 / Python SDK）

本文件夹汇集了仓库中扩展开发相关的中文文档，方便集中阅读。
除 [jsonrpc-agent.md](jsonrpc-agent.md) 为本合集原创整理（原英文源 `examples/jsonrpc-agent/README.md` 已随顶层 `examples/` 退役）外，其余均取自中文版（`.zh.md`）。

## Skill 开发

| 文件 | 来源 | 深度 | 内容 |
| --- | --- | --- | --- |
| [skills.zh.md](skills.zh.md) | `docs/subsystems/skills.zh.md` | 深入 | Skill 子系统权威参考：分层注册表、全套类型、调用策略、Cordis API |

> 注意：仓库中目前**没有**「教写 SKILL.md 文件」的作者教程，此主题只有 API 参考。

## Tool 开发

| 文件 | 来源 | 深度 | 内容 |
| --- | --- | --- | --- |
| [tool.zh.md](tool.zh.md) | `docs/user/develop/basic/tool.zh.md` | 入门 | 写第一个工具的教程（前置：先看 first-plugin.zh.md） |
| [adding-a-tool.zh.md](adding-a-tool.zh.md) | `docs/cookbook/adding-a-tool.zh.md` | 深入 | 工具作者必读：execute() 约定、钩子选型、UI 卡片规则 |
| [tools.zh.md](tools.zh.md) | `docs/subsystems/tools.zh.md` | 深入 | ToolDefinition 字段级参考、schema DSL、执行 waterfall |
| [tool-catalog.zh.md](tool-catalog.zh.md) | `docs/tool-catalog.zh.md` | 深入 | 约 60 个现有工具的完整 schema 范例库（生成） |
| [tool-execution-pipeline.zh.md](tool-execution-pipeline.zh.md) | `docs/tool-execution-pipeline.zh.md` | 概览 | 一次工具调用的全流程图，tools.zh.md 的可视化伴侣 |

## 插件开发基础与框架

| 文件 | 来源 | 深度 | 内容 |
| --- | --- | --- | --- |
| [first-plugin.zh.md](first-plugin.zh.md) | `docs/user/develop/basic/index.zh.md` | 入门 | 第一个插件教程（合集入门起点） |
| [config.zh.md](config.zh.md) | `docs/user/develop/basic/config.zh.md` | 入门 | 插件配置：schema、默认值、HMR 联动 |
| [plugin-lifecycle.zh.md](plugin-lifecycle.zh.md) | `docs/user/develop/framework/index.zh.md` | 入门 | 插件生命周期：Fiber 状态机、dispose、HMR |
| [events.zh.md](events.zh.md) | `docs/user/develop/framework/events.zh.md` | 入门-中级 | 事件系统四模式；工具的 5 个策略钩子本质是事件 |
| [service.zh.md](service.zh.md) | `docs/user/develop/framework/service.zh.md` | 入门-中级 | 服务与依赖模型；实现 skill Provider 需要 |
| [capability-roles.zh.md](capability-roles.zh.md) | `docs/user/develop/practice/index.zh.md` | 中级 | 能力的三种角色设计：Definition/Provider/Consumer 三包拆分 |
| [publish.zh.md](publish.zh.md) | `docs/user/develop/basic/publish.zh.md` | 中级 | 插件打包交付：manifest、`dsh plugin add` |
| [extension-cookbook.zh.md](extension-cookbook.zh.md) | `docs/cookbook/extension-cookbook.zh.md` | 深入 | 扩展形态手册 + 「产品功能→扩展点机制」映射表 |

## Python SDK

| 文件 | 来源 | 深度 | 内容 |
| --- | --- | --- | --- |
| [python-sdk.zh.md](python-sdk.zh.md) | `docs/user/guide/python-sdk.zh.md` | 入门 | 安装、跑示例、程序中调用 |
| [python-sdk-usage.zh.md](python-sdk-usage.zh.md) | 无（本合集原创整理） | 中级 | 使用方式全景：唯一 stdio 调用形态、profile/patch 组合机制、与 Web UI 的隔离与共享、组合扩展（挂 skill/工具）、LLM 三层配置、场景选型、裸 API 迁移对比（效果提升机制/代价/边界） |
| [python-sdk-reference.zh.md](python-sdk-reference.zh.md) | `python/sdk/README.zh.md` | 深入 | SDK 权威参考：RunResult、通知、runtime 选择 |
| [jsonrpc-agent.md](jsonrpc-agent.md) | 无（原创整理；原源 `examples/jsonrpc-agent/` 已退役） | 中级 | SDK 内置组合（`sdk` / `sdk-minimal` profile）的工具面、环境变量与组合定制 |

## 附录：导航

| 文件 | 来源 | 深度 | 内容 |
| --- | --- | --- | --- |
| [cordis-primer.zh.md](cordis-primer.zh.md) | `docs/cordis-primer.zh.md` | 概览 | Cordis 五核心概念，多篇文档的前置知识 |
| [capability-seams.zh.md](capability-seams.zh.md) | `docs/capability-seams.zh.md` | 概览 | 全部能力 seam 的图谱与总表，找扩展点的导航图 |

## 示例（examples\ 子目录）

**Skill 示例**（examples\skills\）——产品内置的真实 skill，正好补上「没有教写 SKILL.md 的教程」的缺口：

| 目录 | 来源 | 说明 |
| --- | --- | --- |
| [examples\skills\cordis-plugin-development](examples/skills/cordis-plugin-development/SKILL.md) | `packages/preset/agent-presets/presets/cordis/skills/` | 教模型开发 cordis 插件的内置 skill，SKILL.md 标准写法范例 |
| [examples\skills\editing-cordis-compositions](examples/skills/editing-cordis-compositions/SKILL.md) | 同上 | 教模型编辑组合文件的内置 skill |

> 更多真实 skill 见仓库 `.agents/skills/` 下 12 个维护型 skill（code-review、translate-docs 等）。

**插件组合示例**（examples\plugins\）——每个都是小而完整的可运行扩展：

| 目录 | 来源 | 说明 |
| --- | --- | --- |
| [examples\plugins\web-schedule](examples/plugins/web-schedule/README.zh.md) | `apps/cli/config/examples/schedule/`（原 `examples/web-schedule/`，已迁移） | 会话内持久提醒 overlay + 侧边栏闹钟 UI，12 行组合 + 中文说明 |
| [examples\plugins\web-cordis](examples/plugins/web-cordis/README.zh.md) | `apps/cli/config/examples/cordis/`（原 `examples/web-cordis/`，已迁移） | 自指 agent：用 cordis 工具检查并改插件树 |
| [examples\plugins\mcp-memory](examples/plugins/mcp-memory/README.zh.md) | `apps/cli/config/examples/mcp-memory/`（原 `examples/mcp-memory/`，已迁移） | 通过 MCP 客户端接入三种记忆服务器（协议驱动型插件） |

> 这三个都是「组合 patch」写法（引用现成包，不含内联代码）。**从零写插件代码**的完整示例在 first-plugin.zh.md 和 tool.zh.md 教程正文里（scratch-plugin 是教程产物，仓库不单独保存）。

**Python SDK 示例**（examples\python-sdk\）：

| 文件 | 来源 | 说明 |
| --- | --- | --- |
| [minimal.py](examples/python-sdk/minimal.py) | `python/sdk/examples/minimal.py` | python-sdk.zh.md 教程让跑的最小 agent（48 行） |
| [minimal.cordis.yml](examples/python-sdk/minimal.cordis.yml) | 无（原 `examples/jsonrpc-agent/minimal.cordis.yml`，机制已退役） | 旧版教程的组合文件；现行 SDK 用 `profile`/`patches` 机制，此文件仅作历史参考 |

## 建议阅读路径

- **零基础写工具**：cordis-primer → first-plugin → tool → adding-a-tool →（需要时查 tools / tool-catalog）
- **写 skill Provider**：cordis-primer → first-plugin → plugin-lifecycle → service → skills →（参考 capability-roles 三包拆分）
- **写 SKILL.md 内容**：直接看 examples\skills\ 两个内置 skill 的写法
- **用 Python 接入**：python-sdk → python-sdk-usage（先弄清调用形态与 Web UI 的边界）→ python-sdk-reference →（组合细节看 jsonrpc-agent；跑 examples\python-sdk\minimal.py）
- **不知道往哪挂扩展**：extension-cookbook 的映射表 → capability-seams 的 seam 图谱 →（成品参考 examples\plugins\）

> 注意：这是复制出来的快照，不会随源文档更新。若内容有出入，请以 `docs/` 等目录下的原文为准。
