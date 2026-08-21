# Python SDK 使用方式全景（经验整理）

> 本文不是官方文档的复制，而是基于 2026-08 master 分支源码逐项核实后的使用经验整理。
> 安装与 API 细节见 [python-sdk.zh.md](python-sdk.zh.md) 与 [python-sdk-reference.zh.md](python-sdk-reference.zh.md)；
> 本文回答的是更上层的问题：**有哪几种调用方式、和 Web UI 是什么关系、怎么加东西、模型在哪配**。
> 若与源码有出入，以源码为准。

## 1. 只有一种调用形态：本地子进程 + stdio JSON-RPC

Python SDK（`deepseek-harness-sdk`，导入名 `deepseek_harness`）**没有**「连接远程服务」的模式。
唯一的传输形态是：`DeepSeekHarness` 在本机懒启动一个运行时子进程，通过 stdin/stdout 走 JSON-RPC
（实现见 `python/sdk/src/deepseek_harness/client.py` 的 `subprocess.Popen`）。

「不部署 harness」就是它的默认且唯一的模式：pip 安装时自动带上平台 wheel
`deepseek-harness-runtime-bin`（内置单文件可执行程序 `dsh-jsonrpc-agent`），
**不需要系统装 Node.js，不需要预先起任何服务**。子进程跨多次 `run()` 复用，
用作上下文管理器或显式 `close()`。

启动哪个运行时有 4 档选择（解析顺序见 `client.py` 的 `_default_launch_args`）：

| 方式 | 说明 |
| --- | --- |
| 内置运行时（默认） | 什么都不传，用 pip 装的 exe + 内置默认 Cordis 配置 |
| `cordis=` 传配置文件 | 仍用内置 exe，但跑自己的插件组合（必须保留 `sdk-jsonrpc-server` 行） |
| `runtime_bin=` | 指定自建的运行时二进制（仍是本机子进程） |
| `bridge_bin=` / `launch_args_override=` | 开发用 node 闭包 / 完全自定义启动命令 |

## 2. 没有「部署 harness 后通过 HTTP 调用」这条路

- Web UI（`dsh web`）背后确实有 HTTP 服务（`packages/api`：`remotes → gateway → connection → webserver` 的 Typert RPC 栈），但那是给它自家浏览器客户端用的，**不对 Python SDK 开放**，SDK 里没有对应的 HTTP 客户端。
- SDK 子进程**不监听任何 HTTP/WebSocket 端口**，只有 stdin/stdout 两个管道，所以浏览器也无法查看/操作 Python 里跑起来的会话。
- 想要「服务端集中部署、客户端远程调用」的形态，现成替代：
  - **ACP**（`examples/acp-agent`）：Agent Client Protocol 自动化服务器，面向程序化客户端；
  - **headless CLI**（`dsh --profile headless "任务"`）：一次性任务、机器可读输出，外部程序 shell 包一层即可。
- 用 `launch_args_override` 塞一个 stdio 转发 wrapper（如 ssh 到远端进程）理论上可行，但非官方支持用法，握手/超时/关闭语义要自己兜。

## 3. 与 Web UI 的关系：三处隔离 + 一处共享

| 隔离点 | Web UI（`dsh web`） | Python SDK |
| --- | --- | --- |
| 进程 | 自己的 host 进程（内嵌 agent），浏览器只是客户端 | Python 拉起的独立子进程 |
| 会话存储 | `~/.dsh/sessions`（`DSH_HOME` 可覆盖，见 `packages/bundle/base/cordis.patch.yml`） | `DSH_SESSION_ROOT`，默认 `./.sessions`（进程 cwd 下） |
| 组合（skill/工具/插件） | base bundle 的完整 profile | 传给 SDK 的 `cordis.yml`（默认极简组合） |

结论：**Python 里创建的会话 Web UI 看不到，两边的组合配置互不相干**。

两点精确补充（容易踩坑）：

1. **底层格式同源但编码不混**。两边共用 `dsh-session-persistence-jsonl` 后端，磁盘布局
   `<root>/<normalized-cwd>/<session-id>/session.jsonl.zstd`。但一个 root 只认一种编码：
   默认 zstd，教程的 `minimal.cordis.yml` 是 `compression: none`，互斥（后端会直接拒绝）。
   即使把 SDK 的 `session_root` 指到 `~/.dsh/sessions`，也只是文件层面可被 host 的启动发现
   机制读到，不是受支持的产品通路，别指望 Web UI 开箱即用地列出外部进程写入的会话。
2. **skill 是磁盘共享的**（这是唯一的共享点）。skill 本质是 Markdown 目录，不是某个进程私有的
   注册表。`dsh-skill-filesystem` 默认扫描（rank 从高到低）：

   | 来源 | 路径 |
   | --- | --- |
   | 项目 | `<项目根>/.dsh/skills` |
   | 项目 | `<项目根>/.agents/skills` |
   | 自定义 | `customSkillDirs` 配置项 |
   | 用户 | `~/.dsh/skills` |
   | 用户 | `~/.agents/skills` |

   Web UI 装的 skill 就放在这些目录里。SDK 侧组合挂上 skill 插件后（见下节），**直接复用，
   零迁移**。

## 4. 默认组合够干什么、怎么加东西

先纠正一个常见误解：默认组合**不是没有任何工具**，它有 `bash`（持久 shell）+
`str_replace_editor`（读/写/改文件）。bash 能跑任何命令、编辑器能改任何文件，
「看代码 → 改代码 → 跑验证」的核心循环是完整的。缺的 skill / todo / 子代理 / web 搜索等
是增强件。

关键事实：**exe 里把全家桶插件都打包了**。`python/sdk-runtime/package.json` 的闭包清单
包含 `dsh-skill`、`dsh-skill-filesystem`、`dsh-tool-skill`、`dsh-tool-fs`、`dsh-tool-todo` 等
全套 `dsh-tool-*`、`dsh-llm-pi-ai`、`dsh-mcp-client`、沙箱系列——和 Web UI 用的是同一批包。
所以「加东西」不需要换运行时，只需要**换组合文件**：

- 底子二选一：`examples/jsonrpc-agent/minimal.cordis.yml`（极简）或
  `examples/jsonrpc-agent/cordis.yml`（完整：subagent、todo、文件工具、上下文压缩）；
- 唯一硬性要求：清单里保留 `sdk-jsonrpc-server` 那一行（否则没有客户端入口）；
- 挂 skill 三件套（照 `packages/bundle/base/cordis.patch.yml` 的挂法），并把 agent-spine
  的开关打开：

```yaml
- id: skill
  name: '@deepseek-ai/dsh-skill'

- id: skill-filesystem
  name: '@deepseek-ai/dsh-skill-filesystem'   # 默认扫 ~/.dsh/skills 等目录

- id: tool-skill
  name: '@deepseek-ai/dsh-tool-skill'         # 面向模型的 skill 工具
```

然后在 `agent-spine` 的 config 里 `skills: enabled: true`（完整示例里默认是关的）。

使用：

```python
DeepSeekHarness(provider="deepseek-official", model="deepseek-v4-flash",
                cordis="my-agent.cordis.yml", ...)
```

## 5. LLM 在哪配（对应 Web UI 的模型设置页）

三层，前两层覆盖日常：

1. **构造参数**（最直接）：`provider=`（提供方路由）、`model=`（模型 ID）、`max_tokens=`
   （单次输出上限）、`base_url=` / `api_key=`（可选，等价于注入 `DEEPSEEK_BASE_URL` /
   `DEEPSEEK_API_KEY` 环境变量）。
2. **环境变量**（子进程继承你的环境）：`DEEPSEEK_API_KEY`、`DEEPSEEK_BASE_URL`
   （指到任何 OpenAI 兼容代理/中转即可）。
3. **组合里挂 `dsh-llm-pi-ai`**（exe 里有）：换到 pi-ai catalog 里的任意 provider/模型
   （其他厂商 API），各家凭据和端点写在组合里。`provider=` 参数选哪条路由由组合注册了
   什么决定——内置默认组合只注册 `deepseek-official`。

## 6. 什么时候选 SDK（心智模型）

Agent 是同一个（同样的 LLM、同样会跑命令改文件），区别只是**说话的入口**：
Web UI 是人在聊天框打字，SDK 是程序把话写成字符串递进去。

```python
result = harness.run("帮我看看这个项目，把失败的测试修了")
print(result.final_response)
```

同一个 `session_id` 跨多次 `run()` 是同一个对话（连终端里 `cd` 过的目录、export 过的变量
都还在）；独立任务用新的 `session_id`。`RunResult` 带 `final_response` / `finish_reason`
（`completed` / `max-tokens` / `error`）/ `events` / `notifications`，全量 JSONL 落盘。

| 需求 | 该用 |
| --- | --- |
| 人工交互、看 UI | `dsh web` |
| 一条命令跑完就退 | `dsh --profile headless "任务"` |
| 编辑器（Zed 等）内集成 | ACP（`acp-agent`） |
| Python 程序里编排、要事件流/结构化结果/自定义组合 | Python SDK |

典型场景：CI/定时批量任务、把 agent 嵌进自己的 Python 服务（`on_notification` 实时消费
根会话与 subagent 事件流）、评测基准（可复现的结构化结果）、组合实验（换模型/换沙箱）。

## 附：本次核实用到的关键文件

| 事实 | 文件 |
| --- | --- |
| stdio 子进程传输、启动 4 档 | `python/sdk/src/deepseek_harness/client.py` |
| SDK 入口与构造参数 | `python/sdk/src/deepseek_harness/api.py` |
| SDK 内置默认组合（默认 `./.sessions`） | `python/sdk-runtime/src/deepseek_harness_runtime/runtime/cordis.yml` |
| exe 打包的插件闭包（全家桶） | `python/sdk-runtime/package.json` |
| Web UI 会话 root（`~/.dsh/sessions`）与 skill 挂法 | `packages/bundle/base/cordis.patch.yml` |
| skill 扫描目录与格式 | `packages/skill/skill-filesystem/README.md` |
| JSONL 磁盘布局、一 root 一编码 | `packages/session/session-persistence-jsonl/README.md` |
| Web UI 的 HTTP 栈不对 SDK 开放 | `packages/api/README.md` |
| 完整组合示例（subagent/todo/压缩） | `examples/jsonrpc-agent/cordis.yml` |
