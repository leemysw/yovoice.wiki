This page covers two kinds of connections: letting **a large language model work in yovoice** (AI services and the Ocho assistant), and letting **other software call yovoice** (Local API, CLI, MCP).

## AI services

AI services are optional; everything else works without them. Once you add one, you can use the built-in assistant [Ocho](#ocho-assistant): create and edit projects, write lyrics and scores, pick voices, tune parameters and start generations by chatting. Since v0.3.0, AI composing and lyric writing go through Ocho, and the editor no longer has separate “Compose” and “Write” input bars.

### Add a service

Open Settings › AI services:

| Service | Notes |
| --- | --- |
| DeepSeek, Qwen · Bailian, Zhipu GLM, Kimi · Moonshot, Doubao · Volcengine Ark, MiniMax, OpenAI, Anthropic, OpenRouter | Pay-as-you-go APIs that need a key; “Get an API key from …” opens the provider's console |
| Kimi Code, Zhipu GLM Coding Plan, Bailian Token Plan, MiniMax Token Plan, Volcengine Ark Coding Plan | Coding plans; they need a plan-specific key and use a different endpoint from the pay-as-you-go API |
| OrcaRouter | No key to copy: click “Connect OrcaRouter for free”, sign in and approve in your browser. Free models are used by default |
| Ollama, LM Studio | Models running on your computer; usually no key needed |
| ChatGPT (Codex) (since v0.3.0) | Use your ChatGPT subscription: install the official [Codex CLI](https://github.com/openai/codex), click “Sign in with ChatGPT” in Settings, finish in the browser, then click “Check”. yovoice never reads or stores your sign-in; requests take a few seconds longer than API calls and count toward your subscription usage |
| Custom | Any service compatible with the OpenAI Chat Completions, OpenAI Responses or Anthropic Messages protocol |

Enter a model name, or click “Sync model list” and pick one. Click “Add service” to save, then “Test” to check that the endpoint, key and model work. A saved key can be changed with “Replace key” or removed with “Clear key”.

**Switching between services**: the first service you add is used automatically and is marked “In use” in the list. With several services, choose the service and model from the model dropdown at the bottom left of the Ocho input box.

## Ocho assistant

Ocho is the built-in AI assistant in yovoice (since v0.3.0). It uses the service and model you chose in Settings › AI services.

### Open Ocho

- Click the Ocho launcher in the bottom-right corner, the Ocho button in the title bar, or press **⌘J** (**Ctrl+J** on Windows).
- Choose “Hide launcher” to move the corner launcher out of the way; you can still open Ocho from the title bar or with the shortcut. Drag and resize the window, or double-click its title to extend it; its position is remembered.
- Switch the service and model at the bottom left of the input box. Past chats are in the drawer on the left of the panel, where you can start, switch and delete them.

### What it can do

Just say what you want, for example “Create a score work and write a four-bar piano melody”, “List my reference voices and assign one to each character in this story” or “Start voice generation for this story”. Ocho works on the project you have open: new projects open right away, the editor updates as it writes, generations run through the app's usual flow, and finished audio can be played right in the chat.

- It sees the current page, the open project, what you have selected in the editor and the latest generation result; selected text is sent to Ocho with your next message.
- For deleting projects or voices, downloading models, cleaning up storage or changing settings, Ocho only shows a confirmation card; nothing happens until you click “Confirm”.
- When a generation or download fails, ask it to find out why and how to fix it.
- Ocho can only use yovoice's own features. It cannot run commands, read or write other files, or go online; importing and exporting stay in the app's interface.

### Write scores, lyrics and melody scores with Ocho

- **Score generation**: describe the music you need. Ocho writes the whole arrangement straight into the project and fixes it itself if it fails validation. See [[Score Generation|Score-Generation]].
- **Music generation**: Ocho writes the style, lyrics and title, picking a song form that suits the style. It can also rework a YuE2 melody score, for example “make the chorus soar”. See [[Music Generation|Music-Generation]].
- If you want changes, keep talking in the panel. Stronger models give better results; smaller local models may not produce a valid score.

### Preferences and tips

Tell Ocho your habits in chat, such as a favourite voice or style. It remembers them and follows them in later conversations; review or clear them in Settings › Ocho. When a generation finishes or fails, or a model download ends, Ocho offers a suggestion in the corner; one click hands it over. Turn off “Proactive tips” in Settings › Ocho if you don't want them.

### Where your data goes

- Requests go straight from your computer to the service you chose, never through yovoice servers. They use Settings › General › Network proxy; local addresses (Ollama, etc.) bypass the proxy.
- Keys are stored only in your local data directory, and the UI shows them masked.
- What is sent is your message to Ocho plus the context it needs: the current page, the open project, your selection, the latest generation result and remembered preferences.

### Common errors

- **Rate limited or out of quota**: free models are often rate limited at peak times. Wait a minute or two and retry, or switch models.
- **Timeout or no response for a long time**: writing a full arrangement can take several minutes. Stop the turn at any time and retry, or switch to a faster model.
- **Unusable result**: smaller local models may not produce a valid score. Use a stronger model, or rephrase your request.

Full details: [AI services reference](https://github.com/leemysw/yovoice/blob/main/docs/ai.md).

## Let other software call yovoice

| Scenario | What to use |
| --- | --- |
| The desktop app is open and other software or scripts on the same computer call it | **Local API**: Settings › General › Local API |
| Local MCP clients such as Claude Code or Cursor | Clients that support HTTP connect to the Local API's MCP endpoint; stdio-only clients use `yovoice mcp` |
| Generate from the command line without opening the desktop app | **CLI**: `yovoice generate` |
| Let other computers call it over the network | **Server mode**: `yovoice serve` |

### Local API

Once you turn it on in Settings › General › Local API, yovoice serves HTTP and MCP endpoints at `http://127.0.0.1:8080` (the port can be changed, 1024–65535). The setting is remembered, so it turns on automatically next time the app starts.

- The HTTP API is at `/v1` and MCP at `/mcp`.
- Interactive API docs (since v0.3.0): open `http://127.0.0.1:8080/docs/` in a browser to browse every endpoint; enter your access token to try calls right there.
- Send the header `Authorization: Bearer <access token>`. Copy the token from the settings page; after a reset, the old token stops working immediately.
- It listens only on `127.0.0.1`, so other devices on your network can't reach it.
- It shares the inference engine with the desktop app: while the app is generating or downloading, generation and upload requests return 409 (busy) — just retry later. Queries for status, models and voices are not affected.

MCP clients that support HTTP and custom headers can be configured like this:

```json
{
  "mcpServers": {
    "yovoice": {
      "type": "http",
      "url": "http://127.0.0.1:8080/mcp",
      "headers": { "Authorization": "Bearer <access token>" }
    }
  }
}
```

### CLI and Agent Skill

The CLI supports macOS (Apple Silicon), Windows x64 and Linux x64; download the CLI archive from Releases. You can also give the [yovoice Skill](https://github.com/leemysw/yovoice/tree/main/skills/yovoice) to an agent, let it install the CLI, engine and models itself, and then simply say “read narration.txt in the voice from voice.wav”.

> The CLI (including `yovoice mcp` and `yovoice serve`) and the desktop app use the same data directory by default, and only one of them can use it at a time. While the desktop app is open, use the Local API instead; or pass `--data-dir` to the CLI to use a separate directory — but a new directory needs `yovoice setup` again and its own model downloads.

Detailed usage: [CLI](https://github.com/leemysw/yovoice/blob/main/docs/cli.md) · [API / MCP deployment](https://github.com/leemysw/yovoice/blob/main/docs/api.md)
