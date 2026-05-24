# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

RTranslator is an open-source, offline real-time translation app for Android. It uses Meta's NLLB for translation and OpenAI's Whisper for speech recognition, both running on-device via ONNX Runtime.

## Build & Run

```bash
# Build the app (from the pipixia/ directory)
./gradlew assembleDebug

# Run tests
./gradlew test
./gradlew connectedAndroidTest

# Run a single test class
./gradlew test --tests "nie.translator.rtranslator.ExampleTest"

# Clean build
./gradlew clean
```

The project requires Android SDK with `compileSdk 36`, `minSdk 28`, NDK `28.0.12674087`, and CMake `3.22.1`. Native code only targets `arm64-v8a`.

## Architecture

The app runs as a foreground Service to stay alive in the background. Activities bind to Services via Messenger-based IPC. The `Application` class (`Global`) holds shared state: translator, speech recognizer, Bluetooth communicator, and language preferences.

### Key packages (under `app/src/main/java/nie/translator/rtranslator/`)

| Path | Role |
|------|------|
| `Global.java` | `Application` subclass — singleton holder for Translator, Recognizer, Bluetooth, language prefs |
| `GeneralService.java` | Base Service with Messenger IPC for Activity↔Service communication |
| `voice_translation/VoiceTranslationService.java` | Abstract Service base for voice modes — mic recording, TTS output, WakeLock management |
| `voice_translation/VoiceTranslationActivity.java` | Host Activity with ViewPager for the text/walkie-talkie/conversation tabs |
| `voice_translation/_conversation_mode/` | Conversation mode: multi-peer translation via Bluetooth LE |
| `voice_translation/_walkie_talkie_mode/` | WalkieTalkie mode: single-device bilingual conversation |
| `voice_translation/_text_translation/` | Text translation mode |
| `voice_translation/neural_networks/` | AI inference layer — Translator (NLLB), Recognizer (Whisper), Recorder |
| `bluetooth/` | Bluetooth LE communication layer (P2P with reconnection) |
| `access/` | First-launch flow: download AI models, user profile setup |
| `settings/` | Settings Activity with language/model preferences |
| `databases/` | Room DB for recent peers, Tatoeba example sentences |
| `downloader2/` | Custom download manager with background service for model downloads |
| `tools/` | Utilities: TTS wrapper, file management, encryption, custom GUI components |

### Service hierarchy

```
GeneralService
  └── VoiceTranslationService       (abstract: mic, TTS, WakeLock)
        ├── ConversationService     (multi-peer Bluetooth translation)
        └── WalkieTalkieService     (single-device bilingual)
```

Each Activity communicates with its Service via `ServiceCommunicator` (Messenger-based), sending commands and receiving callbacks as `Bundle` messages.

### AI inference

- **Translator**: Loads NLLB-Distilled-600M ONNX model with KV-cache, tokenized via SentencePiece (native C++ or DJL HuggingFace tokenizers). Supports Bergamot (Mozilla) and dictionary-based translation modes.
- **Recognizer**: Loads Whisper-Small-244M ONNX model for speech-to-text.
- Both inherit from `NeuralNetworkApi` which provides ONNX Runtime session management and model integrity verification.
- Native code under `app/src/main/cpp/src/` — CMake builds SentencePiece, Bergamot translator, and protobuf-lite libraries.

### Bluetooth

Custom Bluetooth LE P2P communication in `bluetooth/`. `ConversationBluetoothCommunicator` extends it with name exchange and language negotiation. Known issue: connections can drop and require Bluetooth restart.

## Code style (from CONTRIBUTING.md)

- Tabs for indentation, not spaces
- Match existing variable naming and bracket placement
- Avoid refactoring — large refactors will likely be rejected
- For any PR over ~400 lines or complex changes, contact the maintainer first
