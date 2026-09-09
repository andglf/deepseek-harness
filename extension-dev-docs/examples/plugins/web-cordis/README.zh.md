# web-cordis

> 快照说明：源文件原为 `examples/web-cordis/README.zh.md`，示例组合已迁移至 `apps/cli/config/examples/cordis/`，`pnpm run demo:cordis` 脚本已随顶层 `examples/` 退役。

[`@deepseek-ai/dsh-tool-cordis`](../../../../packages/extensions/tool-cordis/README.md) 的自指示例。agent（智能体）可以检查当前 Cordis 进程，并在内存中挂载或卸载模型编写的插件。临时插件会在卸载或进程退出时消失，并可能影响同一进程中的其他会话。

## 运行

启动浏览器界面（组合把端口固定在 3081，避开默认 3080）：

```sh
dsh web --patch apps/cli/config/examples/cordis/cordis.yml
```

需要 `DEEPSEEK_API_KEY`。该组合是叠在 web profile 之上的 patch overlay；若要在 ACP 等其他 profile 下使用 cordis 工具，自行写一个只含 `cordis-host-runner` 与 `tool-cordis` 两行 insert 的 patch 叠加即可。[Cordis 工具参考](../../../../packages/extensions/tool-cordis/README.md)定义了四类约定：工具参数、存续时间、清理行为和安全性。
