# EV-ASSISTANT

AI chat for Android that runs on the device. Automatic CPU and NPU selection, models larger than free memory, 58 built-in cards. Offline, no account, no telemetry. Proprietary.

Version 0.46.0 · Android (arm64) · Proprietary · active

![](docs/screenshot.png)

## Download

https://github.com/eVersor-HN/EV-ASSISTANT/releases/download/v0.46.0/EV-ASSISTANT-0.46.0-arm64.apk

1. Download the APK.
2. Verify the hash (see Verify).
3. Allow installation from the browser or file manager if Android asks.
4. Open the app, add a model file (GGUF), tap it in the list, start a chat.

Updating: installs over LLM 0.14.2 and newer (former name) and keeps all chats. Older versions must be uninstalled once; the signing key changed in 0.14.2.

## Verify

```
EV-ASSISTANT-0.46.0-arm64.apk
b5a0d424e507cbc9c08b55a8a0e034a3d330ea191c93980bcbd223c0a61faa4e
```

```
Windows: Get-FileHash .\EV-ASSISTANT-0.46.0-arm64.apk -Algorithm SHA256
Linux:   sha256sum EV-ASSISTANT-0.46.0-arm64.apk
macOS:   shasum -a 256 EV-ASSISTANT-0.46.0-arm64.apk
```

The hash must match. Reference: release notes and SHA256SUMS.txt.

## Features

### Chat
- Chat history stored on the device.
- Several chats deleted at once: hold one chat in the drawer and slide over the others.
- Side panel with sampler presets, own presets, sampler values, context and MoE switches.
- Long replies continue automatically instead of stopping at the output limit.
- Markdown rendering including tables.
- Four effort levels above the message box: Fast, Normal, Thorough, Maximum. Each shows its maximum duration on the loaded model.
- Thinking budget enforced by the app; reasoning ends when the budget is spent.

### Cards
- 58 built-in cards in six groups: Urban survival, Wilderness, Tech, Repair and build, Everyday, People.
- Built-in cards answer as practical experts in the language the user writes in; emergency cards answer without a long reasoning phase.
- Cards are written to disagree where needed, not to agree with the user.
- Safety limits per card: foraging never confirms a plant as edible and names deadly lookalikes first, first aid and symptoms name the point to call emergency services, electrical work names what requires an electrician. Crisis and poison-control numbers for Germany, Austria, Switzerland, the UK and the US are built in.
- Import of own cards, kept in a separate section. Deleted built-in cards stay deleted.
- Behaviour presets from strictly safe to unrestricted, plus own presets.

### Models
- Any GGUF model file supplied by the user. Engine: llama.cpp 1.2.0.
- The empty chat lists the models; one tap loads a model.
- Hardware chosen automatically per model by measurement: CPU, Hexagon NPU, multi-token prediction.
- Mixture-of-Experts models larger than free memory run by reading experts from storage on demand.
- Multi-part models (two or three files) import as one model.
- Required free memory shown per model before loading; free memory and CPU temperature shown live.
- Measured speed (tokens per second) shown per model after use.
- One button unloads the model and frees its memory.

### Input
- Photos for models with vision support.
- PDF, Word, Excel and plain text read into the chat; the extracted text is shown before sending.
- Dictation on the device on Android 12 and newer.
- Read-aloud of replies.

### Display
- Light and dark mode, adjustable text size and spacing, high contrast, reduced motion, accent colours.
- English and German.
- Built-in help.

### Local API server
- Optional endpoint for other devices on the same network.
- Loopback only by default; LAN mode on request; bearer token always required.

### Security
- Optional app lock with PIN or fingerprint.
- Private-screen mode.
- Encrypted, password-protected backups; export at any time.

## Requirements

- Android 6.0 (API 23) or newer, arm64.
- Free memory and storage for the chosen model; the app shows the requirement before loading.
- A model file in GGUF format, supplied by the user.

## Privacy

- Network: none by default. Three optional features use the network, all off by default:
  - Web search, open webpage, crawl: sends the query text or the URL to the configured provider (built-in browser or own SearXNG). Chat history and system prompt are not sent. Every request needs approval.
  - Local API server: loopback only, LAN on request, bearer token required.
  - NPU support: one download of the llama.cpp Snapdragon package from github.com on request; alternatively installed from a file.
- Permissions:
  - Internet, network state — optional web tools and local API server.
  - Foreground service, wake lock — keep generating while the app is in the background or the screen is off.
  - Ignore battery optimisation — asks for the exemption so the system does not stop a reply in progress.
  - Notifications — progress notification of the foreground service.
  - Microphone — dictation, requested on first use.
- Storage: chats, cards, imported files and settings in app storage, encrypted. Model files unencrypted in app storage.
- No account, no telemetry, no analytics, no crash reporting.

## Limitations

- No model is included.
- Output is produced by the model and can be wrong. See DISCLAIMER.md.
- Speed depends on device and model file. A model much larger than free memory reads heavily from storage.
- Dense models and MoE models outside the supported families must fit into free memory; otherwise generation takes several seconds per token.
- Multi-part models do not stream experts and must fit into free memory.
- The GPU (OpenCL) is not used automatically: on Adreno it produced wrong MoE routing and engine aborts.
- The NPU needs a one-time 71 MB download or the package file.
- LAN mode of the local API server uses plain HTTP.
- The address filter of the web tools does not stop DNS rebinding. See SECURITY.md.
- A rooted or compromised device defeats the app lock.

## Models

GGUF files from Hugging Face. Recommended start: Qwen3-30B-A3B, quantization Q4_K_M (about 18 GB).

MoE families that run larger than free memory:
- Qwen4 MoE, Qwen3 MoE, Qwen3-Next, Qwen2 MoE, Qwen3-VL and Qwen2-VL MoE, Qwen3.5 MoE
- DeepSeek V2 to V4.1, Kimi, GLM-5, ERNIE 4.5 MoE, Granite MoE, Phi MoE
- Gemma 4 MoE
- gpt-oss (20B, 120B)
- LFM2 and LFM2.5 MoE
- Ling and Ring
- GLM-4.5, 4.6, 4.7 including Air
- OLMoE
- Llama 4 (Scout, Maverick)
- Hunyuan MoE
- dots.llm1
- MiniMax M2

Multi-part files: select all parts in the file picker (long-press the first, tap the rest). They are copied into the app.

Quantization:
- `Q4_0` — runs on the GPU path.
- `Q4_K_M`, `Q5_K_M`, `Q6_K` — CPU only. On many devices the CPU path is as fast as the GPU path.
- Settings → Device and performance shows which path the selected model uses and why.

## License

Proprietary, closed source. Free to use under the terms in LICENSE. Source code is not published.
Third-party components: THIRD_PARTY_NOTICES.md.

Support: Ko-fi ko-fi.com/eversorhn · PayPal paypal.me/FAMarco · Bitcoin bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv
