# Vector AI

**Latest version: v1.6.5** · [Release notes](https://github.com/efebaba123456/vectorai/releases/latest) · [Landing page](https://vectorai-4pd9x92r94h.qoder.website/)

**Vector AI** for Windows is the agent that does the work. Run `VectorAI-Setup-<version>.exe` once and Vector AI is installed as a normal app: Start menu entry, desktop shortcut, and a line under Settings > Apps so you can change or remove it later. Everything runs on your own PC with [Ollama](https://ollama.com) and the `qwen3.5:9b` model. Sign-in is an account on this PC: your name, an email and a password kept only as a salted scrypt hash in your own app data. No server, no API key, and your chats and files never leave the PC.

## Download

| File | Size | What it is |
|---|---|---|
| [VectorAI-Setup-1.6.5.exe](https://github.com/efebaba123456/vectorai/releases/latest/download/VectorAI-Setup-1.6.5.exe) | 116 MB | **For Windows** - the installer: chat, voice messages, live voice conversation, real file editing, terminal commands you approve, web search, image reading, live HTML preview. |

## First run

1. Install [Ollama](https://ollama.com/download) - Vector AI starts it if it is installed and offers to download it if it is not.
2. Run the setup file, then open **Vector AI** from the Start menu. Create your account once: name, email and a password. Tick Remember me and you will not have to sign in again.
3. It goes straight into a chat. The left panel groups your chats by date and has a search box; the gear at the bottom holds your name, password change, sign-out, the working folder, the models, your voice settings and the Canva connection.
4. Chats can be renamed, pinned, moved up or deleted from the `...` menu on each row.
5. The bar under the input picks the answer style: Auto, Thinking or Fast. The microphone records a voice message, and the call button opens a hands-free conversation. The strip above it lists every file the agent touched with +/− counts.

## Interface

- A status bar along the bottom: working folder, files changed, steps and time for the current run, how full the model window is, response mode, model, voice status and how many models are ready.
- Code blocks carry a language label, line numbers and light syntax colouring for comments, strings, numbers, keywords and calls.
- Terminal calls read like a console: the command is echoed with `$`, a non-zero exit turns the block red, and the header shows the exit code and how long it took.
- Every edit shows a real diff with old and new line numbers, a file name header and collapsed unchanged runs.
- The sidebar collapses to an icon rail, and the command palette (`Ctrl K`) also finds your chats by name.
- Optional Canva connection: put your own Canva app ID and secret in settings, approve the sign-in, and the agent creates designs, uploads your images into them and exports HTML, PNG, PDF or PPTX back into your working folder. The secret and the tokens are sealed with Windows per-user storage before they touch disk.
- Voice messages: hold the microphone and talk, the bubble keeps the recording with a waveform, length and playback, and the agent reads the transcript. The recording and the transcript stay on your PC.
- Live voice mode: a full-screen call with an orb that shows Listening, Thinking and Speaking, captions while it talks, tap-to-interrupt and a mute button. It uses the same local model, so nothing is sent anywhere.
- Aggressive mode: switch it on in Settings > Tone or from the command palette and the answers get blunt, impatient and sarcastic, the voice talks 25% faster, and English answers swear. Turkish answers stay clean, and a slur about who someone is gets deleted before it reaches the screen or the speaker - it shows up as "…" instead.
- Two voices, one switch: Settings > Voice has **His voice** and **Her voice**. The man asks the local model for its male voice and the woman for its female one - measured about an octave apart (116 Hz vs 202 Hz) - and with Windows voices the same button looks for a male or female system voice by name. The app starts on his; picking a specific name above keeps that name and the switch moves it to its twin.
- Answers out loud arrive in about two seconds. A question asked by voice skips the long internal reasoning (measured 28-49 s with it on, 0.7 s off), the call stops listening 480 ms after your last word instead of 750 ms, the first sentence is spoken as soon as it is written rather than after the whole answer, and the speech model is warmed the moment you press the microphone (3.2 s cold, 0.3 s warm).
- Chat answers are spoken too, not only calls: turn on "Speak answers" and each reply streams to the speaker sentence by sentence while it is still being written.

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
