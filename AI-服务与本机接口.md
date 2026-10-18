这一页介绍两种连接方式：让**大模型帮 yovoice 写东西**（AI 服务），以及让**其他软件调用 yovoice**（本机接口、CLI、MCP）。

## AI 服务：让大模型写谱、写歌词

AI 服务是可选的，不配置也不影响其他功能。配置后：

- 编曲作品顶部的输入栏可以「写谱」：用一句话描述需求，AI 写出整份编曲；
- 音乐生成作品顶部的输入栏可以「写歌」：AI 写好风格、歌词和标题。

AI 写完后，点「应用」替换当前内容，或「放弃」。

### 添加服务

打开「设置 › AI 服务」：

| 服务 | 说明 |
| --- | --- |
| DeepSeek、通义千问 · 百炼、智谱 GLM、Kimi · Moonshot、豆包 · 火山方舟、MiniMax、OpenAI、Anthropic、OpenRouter | 按量计费 API，需要密钥；点「从 … 获取 API 密钥」会打开对应的控制台 |
| Kimi Code、智谱 GLM Coding Plan、百炼 Token Plan、MiniMax Token Plan、火山方舟 Coding Plan | 编程套餐，需要套餐专用密钥，地址和按量 API 不同 |
| OrcaRouter | 不用复制密钥：点「免费连接 OrcaRouter」，在浏览器登录并同意授权即可，默认使用免费模型 |
| Ollama、LM Studio | 运行在本机的模型，通常不需要密钥 |
| ChatGPT (Codex)（下一版本起） | 用 ChatGPT 订阅额度：先安装官方 [Codex CLI](https://github.com/openai/codex)，在设置里点「用 ChatGPT 登录」，浏览器中完成后点「检测」。yovoice 不读取也不保存登录凭证，请求比 API 调用慢几秒，并计入订阅用量 |
| 自定义 | 任何兼容 OpenAI Chat Completions、OpenAI Responses 或 Anthropic Messages 协议的服务 |

填写模型名，或「同步模型列表」后点选。点「添加服务」保存，再点「测试」，检查地址、密钥和模型是否可用。已保存的密钥可以「更换密钥」或「清除密钥」。

**多个服务怎么切换**：第一个添加的服务会自动使用，列表里标有「使用中」。有多个服务时，在写谱、写歌输入栏旁边的模型下拉里，选择要用的服务和模型。

### 数据去向

- 请求从本机直接发往你选择的服务，不经过 yovoice 的服务器。请求会使用「设置 › 常规 › 网络代理」，本机地址（Ollama 等）不走代理。
- 密钥只保存在本机数据目录里，界面上只显示掩码。
- 发送的内容只有你写的需求，加一段固定的格式说明。

### 常见报错

- **限流或额度不足**：免费模型高峰期容易限流，等一两分钟再试，或换一个模型。
- **超时**：写一整首编曲可能要几分钟。在「设置 › AI 服务」右上角把「请求超时」调长（默认 10 分钟，最长 30 分钟），或换更快的模型。
- **结果无法使用**：较小的本地模型可能写不出合格的乐谱，换更强的模型，或换个说法。

完整说明见 [AI 服务参考文档](https://github.com/leemysw/yovoice/blob/main/docs/ai_zh.md)。

## 让其他软件调用 yovoice

| 场景 | 用什么 |
| --- | --- |
| 桌面应用开着，本机的其他软件或脚本调用 | **本机接口**：「设置 › 常规 › 本机接口」 |
| Claude Code、Cursor 等本机 MCP 客户端 | 支持 HTTP 的客户端连本机接口的 MCP 地址；只支持 stdio 的客户端用 `yovoice mcp` |
| 不打开桌面应用，用命令行生成 | **CLI**：`yovoice generate` |
| 让其他电脑通过网络调用 | **服务模式**：`yovoice serve` |

### 本机接口

在「设置 › 常规 › 本机接口」打开后，yovoice 会在 `http://127.0.0.1:8080`（端口可改，1024–65535）提供 HTTP 和 MCP 接口。开启状态会被记住，以后应用启动时自动开启。

- HTTP 接口在 `/v1`，MCP 在 `/mcp`。
- 交互式 API 文档（下一版本起）：在浏览器打开 `http://127.0.0.1:8080/docs/` 查看所有接口，填入访问令牌后可以直接试调用。
- 请求头带上 `Authorization: Bearer <访问令牌>`。令牌在设置页复制，重置后旧令牌立即失效。
- 只监听 `127.0.0.1`，局域网里的其他设备访问不到。
- 和桌面应用共用推理引擎：应用正在生成或下载时，生成和上传请求会返回 409（繁忙），稍后重试即可；查询状态、模型和音色不受影响。

支持 HTTP 和自定义请求头的 MCP 客户端，可以这样配置：

```json
{
  "mcpServers": {
    "yovoice": {
      "type": "http",
      "url": "http://127.0.0.1:8080/mcp",
      "headers": { "Authorization": "Bearer <访问令牌>" }
    }
  }
}
```

### CLI 与 Agent Skill

CLI 支持 macOS（Apple Silicon）、Windows x64 和 Linux x64，从 Releases 下载 CLI 压缩包即可。也可以把 [yovoice Skill](https://github.com/leemysw/yovoice/tree/main/skills/yovoice) 发给 Agent，让它自己装好 CLI、引擎和模型，然后直接说「用 voice.wav 的音色朗读 narration.txt」。

> CLI（包括 `yovoice mcp`、`yovoice serve`）和桌面应用默认使用同一个数据目录，同一时间只能有一个在用。桌面应用开着时，可以改用本机接口；或者给 CLI 加 `--data-dir` 指定独立目录，但新目录需要重新运行 `yovoice setup` 并下载模型。

详细用法：[CLI](https://github.com/leemysw/yovoice/blob/main/docs/cli_zh.md) · [API / MCP 部署](https://github.com/leemysw/yovoice/blob/main/docs/api_zh.md)
