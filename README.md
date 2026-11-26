# EchoLog

Native macOS menu bar app that records meetings and calls, transcribes them locally and writes a summary.

Start a recording from the menu bar or with a global hotkey. EchoLog captures system audio (optionally together with the microphone), transcribes it with [whisper.cpp](https://github.com/ggml-org/whisper.cpp) on your Mac and summarizes the transcript with a local LLM via [Ollama](https://ollama.com), falling back to the Claude API. Results can be exported automatically.

## Features

- System audio capture via ScreenCaptureKit, optionally mixed with the microphone (AVAudioEngine)
- Local transcription with whisper.cpp, language selectable
- Summaries with Ollama (local) or the Claude API, custom prompt template
- Export to local Markdown, iCloud Drive, Notion or a Hermes agent (OpenAI-compatible API)
- Session history, global hotkey, launch at login
- API keys stored in the macOS Keychain

## How it works

```mermaid
flowchart LR
    H[Menu bar / hotkey] --> RC[RecordingController]
    RC --> AC[AudioCaptureEngine<br/>ScreenCaptureKit + mic]
    AC --> W[WAV file]
    W --> WB[WhisperBridge<br/>whisper.cpp]
    WB --> S[LLMSummarizer<br/>Ollama · Claude API]
    S --> E[ExportOrchestrator]
    E --> L[Markdown]
    E --> I[iCloud Drive]
    E --> N[Notion]
    E --> A[Hermes agent]
```

| Folder | Content |
|---|---|
| `EchoLog/Core` | Audio capture, WAV writer, whisper.cpp bridge, summarizer, recording flow |
| `EchoLog/Export` | Exporters and the orchestrator that runs them |
| `EchoLog/UI` | Menu bar, settings, onboarding, session history (SwiftUI) |
| `EchoLog/Utilities` | Hotkeys, Keychain, permissions, Markdown formatting |

## Requirements

- macOS 14 or later, Xcode 16
- `brew install whisper-cpp` and a Whisper model (path set in the settings)
- For summaries: a running Ollama instance or a Claude API key
- Permissions: Screen Recording (system audio), Microphone, Accessibility (global hotkey)

## Build

Open `EchoLog.xcodeproj` in Xcode and run. The project is defined in `project.yml`; after changing it, regenerate with [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```sh
brew install xcodegen
xcodegen generate
```

Set your own signing team in `project.yml`. The post-build script `scripts/grant-screen-recording.sh` re-grants the permissions after each local development build; remove it from `project.yml` if you don't need it.

## License

MIT, see [LICENSE](LICENSE).
