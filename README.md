# GruAI

**Latest version: v1.6.35** · [Release notes](https://github.com/efebaba123456/grubot/releases/latest) · [Landing page](https://grubot-4pd9x92r94h.qoder.website/)

**GruAI** for Windows is the agent that does the work. Run `GruAI-Setup-<version>.exe` once and GruAI is installed as a normal app: Start menu entry, desktop shortcut, and a line under Settings > Apps so you can change or remove it later. Everything runs on your own PC with [Ollama](https://ollama.com) and the `qwen3.5:9b` model. There is no sign-in and no account: open it and start working. No server, no forced API key, and your chats and files never leave the PC.

## Download

| File | Size | What it is |
|---|---|---|
| [GruAI-Setup-1.6.35.exe](https://github.com/efebaba123456/grubot/releases/latest/download/GruAI-Setup-1.6.35.exe) | 116 MB | **For Windows** - the installer: chat, voice messages, live voice conversation, real file editing, terminal commands you approve, web search, image reading, live HTML preview. |

## First run

1. Install [Ollama](https://ollama.com/download) - GruAI starts it if it is installed and offers to download it if it is not.
2. Run the setup file, then open **GruAI** from the Start menu. It asks one question: **who is using this PC?** Type a name and you are in - no account, no email, no password, nothing to fill in online.
3. Then pick a **working folder**. Until a folder is chosen GruAI does not read, write or run anything, and every person on the machine picks their own.
4. Chats can be renamed, pinned, moved up or deleted from the `...` menu on each row.
5. The bar under the input picks the answer style: Auto, Thinking or Fast. The microphone records a voice message, and the call button opens a hands-free conversation. The strip above it lists every file the agent touched with +/− counts.

## Interface

- The chat sits in the middle at full width, Antigravity style. Open a file and a tabbed code editor (**Ctrl S** to save) appears beside it with the live HTML preview in a dock underneath; the file explorer always opens on the far right.
- Every pane opens and closes from the view bar (Chat, Explorer, Preview), the chat, explorer and dock dividers drag to a new size, and the choices are remembered across restarts. The chat list on the left keeps one fixed width. A fresh install starts with the chat alone.
- Each person on the PC is a local profile with their own chats and their own working folder. Switch, add or remove people from the name box at the bottom of the sidebar. Everything is stored in `%APPDATA%\GruAI`, which the uninstaller leaves alone - delete the app, reinstall it, and each person still finds their own history.
- Two themes, both Antigravity-flat: Dark is a neutral near-black canvas (#0e0e11) with near-white text and white controls, Light is a clean white (#fbfbfc) with black controls. Switch them in Settings > Appearance or with the half-moon button.
- GruAI also finds the AI apps **already installed on your PC** - LM Studio, GPT4All, Jan, llama.cpp server, KoboldCpp, text-generation-webui, LocalAI and vLLM - reads the models each one serves and puts them in the same model list, so you can answer with a model you downloaded somewhere else. Nothing is uploaded: those are localhost servers on ports like `127.0.0.1:1234`. If an app has model files but is not running, the list says so instead of guessing.
- Two more models can be downloaded from inside the app: `muse-glimmer-1.5:30b` (Meta, 19 GB, coding and agents, a 1M-token window) and `gemma4:12b-it-qat` (Google, 7.2 GB, fast on a normal laptop, 256K window).
- One round gauge in the status bar shows how full the model window is: it reads 0% to 100%, turns red and warns once when it fills, then drops back after older turns are folded into a summary.
- Settings is a wide two-column page: Access, Appearance, Models, Voice and Data on the left, the controls on the right. **Models is one flat list** of what this PC downloaded, with **Use** on the rows that are ready and **Add** on the ones still to download. There is no account page, no sign-in and no API key anywhere in the app.
- The agent has full access to the PC: every path, absolute paths and ".." included, with Full access as the default so commands run without a per-step click.
- A status bar along the bottom: working folder, files changed, steps and time for the current run, how full the model window is, response mode, model, voice status and how many models are ready.
- Code blocks carry a language label, line numbers and light syntax colouring for comments, strings, numbers, keywords and calls.
- Commands read like a console: the command is echoed with `$`, a non-zero exit turns the block red, and the header shows the exit code and how long it took.
- Every edit shows a real diff with old and new line numbers, a file name header and collapsed unchanged runs.
- The sidebar collapses to an icon rail, and the command palette (`Ctrl K`) also finds your chats by name.
- Voice messages: hold the microphone and talk, the bubble keeps the recording with a waveform, length and playback, and the agent reads the transcript. The recording and the transcript stay on your PC.
- Live voice mode: a full-screen call with an orb that shows Listening, Thinking and Speaking, captions while it talks, tap-to-interrupt and a mute button. It uses the same local model, so nothing is sent anywhere.
- Two voices, one switch: Settings > Voice has **His voice** and **Her voice**. The man asks the local model for its male voice and the woman for its female one - measured about an octave apart (116 Hz vs 202 Hz) - and with Windows voices the same button looks for a male or female system voice by name. The app starts on his; picking a specific name above keeps that name and the switch moves it to its twin.
- Answers out loud arrive in about two seconds. A question asked by voice skips the long internal reasoning (measured 28-49 s with it on, 0.7 s off), the call stops listening 480 ms after your last word instead of 750 ms, the first sentence is spoken as soon as it is written rather than after the whole answer, and the speech model is warmed the moment you press the microphone (3.2 s cold, 0.3 s warm).
- Voice messages are answered out loud too: with "Speak answers" on, the reply to a voice note streams to the speaker sentence by sentence while it is still being written. Typed questions stay on screen and are not spoken.

## Keyboard

| Shortcut | Action |
|---|---|
| `Ctrl K` | Command palette |
| `Ctrl L` | New chat |
| `Ctrl M` | Switch model |
| `Ctrl B` | Collapse or expand the sidebar |
| `Ctrl ,` | Settings |
| `Ctrl Shift V` | Record a voice message |
| `Ctrl Shift C` | Start a live voice conversation |
| `Esc` | Close menus, panels and dialogs; stop talking or recording |

## Notes

- Unsigned builds, so Windows SmartScreen warns once on first launch.
- Windows only: there is no Mac, Linux, Android or iPhone build, no App Store listing and no website version of the agent.
- No token or credit limits anywhere: unlimited by design.
