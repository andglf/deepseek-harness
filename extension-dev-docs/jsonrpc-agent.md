# SDK 内置组合（sdk / sdk-minimal profile）

> 历史说明：本文原先描述 `examples/jsonrpc-agent/` 组合（0.1.0-rc.8 时代）。顶层 `examples/` 目录已整体退役，该组合由 **profile 机制**取代：Python SDK 自带的 runtime 通过 `--profile` 选择内置组合，组合源文件移至 `packages/bundle/`。下文为现行机制的整理。

Python SDK 的无值守 coding-agent 运行时（bundled `dsh` CLI，`--profile sdk` / `--profile sdk-minimal`）。它刻意不加载终端 UI、控制台 logger、审批 UI 或 user-questions 工具——stdout 完全属于 JSON-RPC 协议，回合由 SDK 驱动。

## 两个内置 profile

| | `sdk-minimal` | `sdk` |
| --- | --- | --- |
| 组合来源 | `packages/bundle/sdk-minimal/cordis.patch.yml`（独立完整组合，不叠 dsh-base） | `packages/bundle/sdk-app/cordis.patch.yml` 叠在 `packages/bundle/base/cordis.patch.yml`（dsh-base）之上 |
| 面向模型的工具 | 仅平台持久 shell（Linux/macOS 为 `bash`，Windows 为 `pwsh`） | 持久 shell + `read`/`write`/`edit`（dsh-tool-fs）+ 文件搜索 + `subagent` 系列 + `todo_write` |
| 上下文压缩 | 无 | `dsh-compaction-basic`（约 80% 阈值触发） |
| 会话持久化 | 未压缩 JSONL，位于 `$DSH_HOME/sessions` | zstd 压缩 JSONL，位于 `$DSH_HOME/sessions` |
| `maxTokensAsSuccess` | 固定 `false` | 由 `DSH_MAX_TOKENS_AS_SUCCESS` 控制，缺省 `true` |
| 系统提示词 | `DSH_SYSTEM_PROMPT`（回退 `You are a helpful software engineer assistant.`），不注入 harness 身份与运行时上下文 | 固定 persona（`You are a coding agent powered by the {{model}} model.` + 工作目录后缀） |

`str_replace_editor` 不在任何默认组合中；两个 profile 都可以按需通过 patch 加入（官方教程有 [Opt in to str_replace_editor](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/python-sdk.md) 一节）。

## 运行时环境变量

| 变量 | 用途 |
|---|---|
| `DSH_HOME` | harness 主目录（必填：SDK 的 `dsh_home` 参数或该环境变量二选一）；会话位于 `$DSH_HOME/sessions` |
| `DEEPSEEK_API_KEY` | 传给 OpenAI 兼容端点的凭据 |
| `DEEPSEEK_BASE_URL` | `dsh-llm-deepseek` 使用的端点地址 |
| `DSH_MODEL` | 示例脚本的默认模型；`--model` / `model=` 参数优先 |
| `DSH_SYSTEM_PROMPT` | `sdk-minimal` 的 persona 前缀 |
| `DSH_CONTEXT_WINDOW` | `sdk-minimal` 中 LLM 的 `defaultContextWindow`（缺省 1000000） |
| `DSH_MAX_TOKENS_AS_SUCCESS` | 仅 `sdk` profile：`true`（缺省）把 token 截断的回合当成功结果，`false` 视为错误 |

历史变量 `DSH_CORDIS_CONFIG`（注入组合文件）、`DSH_CWD`（workspace）、`DSH_SESSION_ROOT`（会话目录）已随机制更替移除：workspace 现经 `initialize` 的 `cwd` 参数传递，会话位置由 `DSH_HOME` 决定。

## 组合定制

组合配置不再传文件路径（旧 `cordis=` 参数已删除），而是三层叠加：内置 profile → `$DSH_HOME/profiles/<name>/cordis.patch.yml`（home patch）→ 调用时的 `patches=` 参数。安装第三方插件包用 `dsh plugin --profile <name> add <spec>`，从应用模板新建 profile 用 `dsh --profile <name> --from-default-profile <template>`。

## 参考链接

- 教程：[python-sdk.zh.md](python-sdk.zh.md)（源 `docs/user/guide/python-sdk.zh.md`）
- SDK 权威参考：[python-sdk-reference.zh.md](python-sdk-reference.zh.md)（源 `python/sdk/README.zh.md`）
- 官方仓库内：`python/sdk/examples/`（含现行 `minimal.py`）、`packages/bundle/README.zh.md`（六个 profile 总览）
