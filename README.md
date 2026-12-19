# GruAI

**Latest version: v1.6.22** · [Release notes](https://github.com/efebaba123456/vectorai/releases/latest) · [Landing page](https://vectorai-4pd9x92r94h.qoder.website/)

**GruAI** for Windows is the agent that does the work. Run `VectorAI-Setup-<version>.exe` once and GruAI is installed as a normal app: Start menu entry, desktop shortcut, and a line under Settings > Apps so you can change or remove it later. Everything runs on your own PC with [Ollama](https://ollama.com) and the `qwen3.5:9b` model. Sign-in is an account on this PC: your name, an email and a password kept only as a salted scrypt hash in your own app data. No server, no API key, and your chats and files never leave the PC.

## Download

| File | Size | What it is |
|---|---|---|
| [VectorAI-Setup-1.6.22.exe](https://github.com/efebaba123456/vectorai/releases/latest/download/VectorAI-Setup-1.6.22.exe) | 116 MB | **For Windows** - the installer: chat, voice messages, live voice conversation, real file editing, terminal commands you approve, web search, image reading, live HTML preview. |

## First run

1. Install [Ollama](https://ollama.com/download) - GruAI starts it if it is installed and offers to download it if it is not.
2. Run the setup file, then open **GruAI** from the Start menu. The first launch shows the website link, then you create an account with an email and a password, or use **Continue with Google** after pasting your own Google OAuth client ID in Settings > Account. Tick Remember me and you will not have to sign in again.
3. It opens as an IDE: chats on the left, the code editor and the terminal/preview dock in the middle, the file explorer on the right. Every pane closes and reopens from the view bar, and the choice is remembered.
4. Chats can be renamed, pinned, moved up or deleted from the `...` menu on each row.
5. The bar under the input picks the answer style: Auto, Thinking or Fast. The microphone records a voice message, and the call button opens a hands-free conversation. The strip above it lists every file the agent touched with +/− counts.

## Interface

- A full IDE window: the chat on the left, a tabbed code editor with **Ctrl S** to save in the middle, the file explorer on the right, and a dock under the editor holding the terminal and the live HTML preview.
- Every pane opens and closes from the view bar (Chat, Explorer, Terminal, Preview) and the choice is remembered across restarts.
- Near-black canvas, big bold type, a red accent and a monospace editor font.
- Two themes: Dark is a warm charcoal with a terracotta accent, Light is a clean white with black controls. Switch them in Settings > Appearance or with the half-moon button.
- Settings is a wide two-column page: Account, Access, Appearance, Models, Voice and Data on the left, the controls on the right.
- The agent has full access to the PC: every path, absolute paths and ".." included, with Full access as the default so commands run without a per-step click.
- A status bar along the bottom: working folder, files changed, steps and time for the current run, how full the model window is, response mode, model, voice status and how many models are ready.
- Code blocks carry a language label, line numbers and light syntax colouring for comments, strings, numbers, keywords and calls.
- Terminal calls read like a console: the command is echoed with `$`, a non-zero exit turns the block red, and the header shows the exit code and how long it took.
- Every edit shows a real diff with old and new line numbers, a file name header and collapsed unchanged runs.
- The sidebar collapses to an icon rail, and the command palette (`Ctrl K`) also finds your chats by name.
- Voice messages: hold the microphone and talk, the bubble keeps the recording with a waveform, length and playback, and the agent reads the transcript. The recording and the transcript stay on your PC.
- Live voice mode: a full-screen call with an orb that shows Listening, Thinking and Speaking, captions while it talks, tap-to-interrupt and a mute button. It uses the same local model, so nothing is sent anywhere.
- Any OpenAI-compatible API works: paste the base URL and your key in Settings > API, press **Connect and list models**, and pick one. The app shows which of the returned models can actually chat, and the model menu switches to that list. The key stays on this PC and is only ever sent to the address you typed.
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
