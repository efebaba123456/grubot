# Vector AI

**Latest version: v1.5.30** · [Release notes](https://github.com/efebaba123456/vectorai/releases/latest) · [Landing page](https://vectorai-4pd9x92r94h.qoder.website/)

Two versions, one engine. **VectorAI.exe** for Windows is the agent that does the work, and an **iPhone / iPad** surface installs from that PC as its own app. Everything runs on your own PC with [Ollama](https://ollama.com) and the `qwen3.5:9b` model. Sign-in is an account on this PC: your name, an email and a password kept only as a salted scrypt hash in your own app data. No server, no API key, and your chats and files never leave the PC.

## Download

| File | Size | What it is |
|---|---|---|
| [VectorAI.exe](https://github.com/efebaba123456/vectorai/releases/latest/download/VectorAI.exe) | 106 MB | **For Windows** - the agent: chat, real file editing, terminal commands you approve, web search, image reading, live HTML preview. |
| iPhone / iPad | no file | **For iOS** - turn on Settings -> iPhone / iPad in VectorAI.exe, open the QR link in Safari, then Share -> Add to Home Screen. Chat and photos with the same model over your own Wi-Fi. |

## First run

1. Install [Ollama](https://ollama.com/download) - VectorAI.exe starts it if it is installed and offers to download it if it is not.
2. Open VectorAI.exe and create your account: name, email and a password. Tick Remember me and you will not have to sign in again.
3. It goes straight into a chat. The left panel groups your chats by date and has a search box; the gear at the bottom holds your name, password change, sign-out, the working folder and the models.
4. Chats can be renamed, pinned, moved up or deleted from the `...` menu on each row.
5. The bar under the input picks the answer style: Auto, Thinking or Fast. The strip above it lists every file the agent touched with +/− counts.
6. For the phone: Settings -> iPhone / iPad -> Turn on, open the link the QR points to in Safari, then Share -> Add to Home Screen.

## Interface

- A status bar along the bottom: working folder, files changed, steps and time for the current run, how full the model window is, response mode, model and how many models are ready.
- Code blocks carry a language label, line numbers and light syntax colouring for comments, strings, numbers, keywords and calls.
- Terminal calls read like a console: the command is echoed with `$`, a non-zero exit turns the block red, and the header shows the exit code and how long it took.
- Every edit shows a real diff with old and new line numbers, a file name header and collapsed unchanged runs.
- The sidebar collapses to an icon rail, and the command palette (`Ctrl K`) also finds your chats by name.

## Keyboard

| Shortcut | Action |
|---|---|
| `Ctrl K` | Command palette |
| `Ctrl L` | New chat |
| `Ctrl M` | Switch model |
| `Ctrl B` | Collapse or expand the sidebar |
| `Ctrl ,` | Settings |
| `Esc` | Close menus, panels and dialogs |

## Notes

- Unsigned builds, so Windows SmartScreen warns once on first launch.
- iPhone / iPad runs as an installed web app paired to the PC over Wi-Fi: there is no App Store build, no Android app, no Mac or Linux build and no website version of the agent.
- No token or credit limits anywhere: unlimited by design.
