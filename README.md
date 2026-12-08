<div align="center">
  <img src="assets/branding/logo-mark.png" alt="Vaani Studio" width="76" />
  <h1>Vaani Studio</h1>
  <p>
    Local-first desktop subtitle studio for English, Hindi, and Hinglish speech.<br />
    Word-level transcription, timeline editing, kinetic styling, and burned-in video export &mdash; 100% offline.
  </p>
  <p>
    <a href="https://github.com/aksh120/VaaniStudio/releases/tag/v0.1.3"><img src="https://img.shields.io/badge/release-v0.1.3-2563EB?style=flat-square" alt="Release v0.1.3" /></a>
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-1C1E22?style=flat-square" alt="Platforms: Windows and Linux" />
    <img src="https://img.shields.io/badge/tests-329%20passing-16171A?style=flat-square" alt="329 Tests Passing" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16171A?style=flat-square" alt="MIT License" /></a>
  </p>
  <p>
    <a href="#downloads">Downloads</a> &middot;
    <a href="#capabilities">Capabilities</a> &middot;
    <a href="#architecture">Architecture</a> &middot;
    <a href="#speech-models">Models</a> &middot;
    <a href="#cli">CLI</a> &middot;
    <a href="#building-from-source">Build from Source</a> &middot;
    <a href="#documentation">Docs</a>
  </p>
</div>

---

Vaani Studio runs speech recognition, waveform generation, speaker diarization, and video burn-in entirely on your workstation using `faster-whisper` (CTranslate2 INT8) and FFmpeg. No media, audio, or transcript ever leaves your machine.

---

## Downloads

Current release: **[`v0.1.3`](https://github.com/aksh120/VaaniStudio/releases/tag/v0.1.3)** &mdash; built and signed in CI with `SHA256SUMS.txt` checksums for every binary.

| Platform | Format | Asset | Notes |
| :--- | :--- | :--- | :--- |
| **Windows** | Setup Wizard | [`VaaniStudio-Setup-0.1.3.exe`](https://github.com/aksh120/VaaniStudio/releases/download/v0.1.3/VaaniStudio-Setup-0.1.3.exe) | Installer with desktop/Start Menu shortcuts and `.vsp` file association |
| **Windows** | Portable | [`VaaniStudio-Portable-0.1.3.exe`](https://github.com/aksh120/VaaniStudio/releases/download/v0.1.3/VaaniStudio-Portable-0.1.3.exe) | Single self-contained executable requiring no installation |
| **Linux** | AppImage | [`VaaniStudio-0.1.3.AppImage`](https://github.com/aksh120/VaaniStudio/releases/download/v0.1.3/VaaniStudio-0.1.3.AppImage) | Portable bundle for Ubuntu, Debian, Fedora, and Arch |
| **Linux** | Debian Package | [`VaaniStudio-0.1.3.deb`](https://github.com/aksh120/VaaniStudio/releases/download/v0.1.3/VaaniStudio-0.1.3.deb) | Native `.deb` package for Debian, Ubuntu, and Linux Mint |

> [!WARNING]
> **Do not use Windows binaries from `v0.1.0` or `v0.1.1`.** Those builds used a certificate that was accidentally exposed in the repository and must be treated as revoked. Upgrade to [`v0.1.3`](https://github.com/aksh120/VaaniStudio/releases/tag/v0.1.3).

<details>
<summary>Publisher verification &amp; code-signing details</summary>

Windows builds are Authenticode-signed by `CN=Vaani Studio, O=Akshat Apoorv, C=IN` (RSA-3072 / SHA-256). Inspect **Properties &gt; Digital Signatures** on the downloaded `.exe` before running.

The signing certificate is currently **self-signed** and published at [`certs/vaani-studio.cer`](certs/vaani-studio.cer), so Windows shows *Unknown publisher* until imported once into **Trusted Root Certification Authorities**. See [docs/code-signing.md](docs/code-signing.md) for verification steps and CI secret handling.

</details>

---

## Capabilities

| Area | Highlights |
| :--- | :--- |
| **Speech & Language** | Local `faster-whisper` (CTranslate2 INT8) inference with Silero VAD, English/Hindi/Hinglish code-switching, bi-directional Devanagari &harr; Roman transliteration, and acoustic speaker diarization. |
| **Editing & Timeline** | 60 FPS virtualized caption list, draggable HTML5 Canvas audio waveform timeline, word-level timing inspection, 100-level transactional Undo/Redo, and split/merge/search-and-replace tools. |
| **Styling & Export** | 24 built-in presets, custom font/outline/shadow/box controls, word-level active highlight &amp; entrance animations (`Fade`, `Pop`, `Slide Up`, `Bounce`), and synchronized `.srt`, `.vtt`, `.ass` (`\k`), or burned-in `.mp4` export. |
| **Hardware & Reliability** | CPU topology &amp; AVX2 profiling, dynamic INT8 thread budgeting with CUDA fallback, atomic `.vsp` saves (`fsyncSync`), 60-second background autosave, crash recovery, and actionable error diagnostics. |
| **Automation & CLI** | Shared transcription request resolver across GUI, sequential batch queue, and the headless `vaani` CLI for scripted transcription, model management, and FFmpeg rendering. |

---

## Architecture

```mermaid
flowchart TB
    UI["Renderer UI (React 18 · TypeScript · Vite)\nEditor · Waveform Timeline · Style Studio · Model Manager"]
    IPC["Electron 35 Main Process (contextBridge IPC)\nHardware Profiler · .vsp Persistence · Autosave · Export Queue"]
    MEDIA["Media Engine (FFmpeg / FFprobe)\n16 kHz Extraction · Waveform Peaks · MP4 Burn-in"]
    ASR["ASR Engine (faster-whisper / CTranslate2)\nINT8 Quantization · Silero VAD · Hallucination Guard"]
    CORE["Shared Subtitle Core\nRequest Resolver · Timing Resolver · SRT / VTT / ASS Exporters"]

    UI <--> IPC
    IPC --> MEDIA
    IPC --> ASR
    IPC --> CORE
    MEDIA --> CORE
    ASR --> CORE
```

---

## Speech Models

Models are downloaded on demand and verified locally under **Settings &gt; Models**.

| Model | Parameters | Disk Size | Quantization | Recommended Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Whisper Tiny** | 39M | 42 MB | INT8 | Quick drafts and constrained CPUs |
| **Whisper Base** | 74M | 75 MB | INT8 | Fast recognition for clean English or Hindi |
| **Whisper Small** | 244M | 245 MB | INT8 | **Recommended default** &mdash; balanced speed and accuracy for Hinglish |
| **Whisper Medium** | 769M | 780 MB | INT8 | Higher fidelity for multi-speaker audio |
| **Whisper Large v3** | 1.55B | ~3 GB | INT8 | Opt-in maximum accuracy for dense or technical speech |

<details>
<summary>Benchmark &amp; verification status</summary>

No verified end-to-end recognition accuracy figures are published yet:
- `tests/fixtures/benchmark/manifest.json` defines 26 evaluation prompts without audio files.
- `scripts/generateAccuracyReport.ts` currently feeds reference text as hypothesis rather than running inference over audio.
- Real audio evaluation (`ACC-001`) is tracked in [plan_update.md](plan_update.md).

What **is** verified on every commit is `npm run typecheck`, the automated Vitest suite (`44` files, `329` tests), and CI packaging across Windows and Linux.

</details>

---

## CLI

Vaani Studio ships a headless CLI (`vaani`) sharing the same request resolver and exporters as the desktop UI:

```bash
# Transcribe media to subtitles (srt, vtt, ass, json) with speaker diarization
vaani transcribe interview.mp4 -m whisper-small-ct2-int8 -l hinglish -f srt --diarize

# Burn subtitles directly into video with FFmpeg
vaani render video.mp4 -s subtitles.srt -o output.mp4 -p fast

# List, download, and verify local speech models
vaani models list
vaani models download whisper-small-ct2-int8
vaani models verify whisper-small-ct2-int8
```

---

## Keyboard Shortcuts

<details>
<summary>View editor &amp; timeline shortcuts</summary>

| Action | Shortcut | Scope |
| :--- | :--- | :--- |
| Play / Pause | <kbd>Space</kbd> | Editor |
| Split subtitle at playhead | <kbd>S</kbd> or <kbd>Ctrl</kbd>+<kbd>K</kbd> | Editor |
| Merge with next subtitle | <kbd>M</kbd> | Editor |
| Insert subtitle at playhead | <kbd>I</kbd> | Editor |
| Duplicate selected subtitle | <kbd>D</kbd> | Editor |
| Delete selected subtitle | <kbd>Delete</kbd> | Editor |
| Undo / Redo | <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Global |
| Step 1 frame | <kbd>Left</kbd> / <kbd>Right</kbd> | Timeline |
| Step 1 second | <kbd>Shift</kbd>+<kbd>Left</kbd> / <kbd>Shift</kbd>+<kbd>Right</kbd> | Timeline |

</details>

---

## Building from Source

### System Requirements
- **OS**: Windows 10/11 (64-bit) or Linux (x64)
- **CPU**: x86-64 processor with AVX2 support (Intel Core 3rd Gen+ / AMD Ryzen)
- **RAM**: 8 GB minimum (16 GB recommended; 32 GB for Whisper Large v3)
- **Tooling**: Node.js 22+, Python 3.12, and FFmpeg on `PATH`

```bash
git clone https://github.com/aksh120/VaaniStudio.git
cd VaaniStudio

npm install
npm run dev         # Start Vite + Electron dev app
npm run typecheck   # Run TypeScript compiler checks
npm test            # Run all 44 unit test files (329 tests)
npm run build       # Build production renderer, main, and preload bundles
npm run dist:win    # Package Windows NSIS setup & portable executables
npm run dist:linux  # Package Linux AppImage & .deb
```

---

## Documentation

| Guide | Topic |
| :--- | :--- |
| [Getting Started](docs/user-guide/getting-started.md) | First-run setup, model downloads, and project import |
| [Transcription &amp; Editing](docs/user-guide/transcription-and-editing.md) | Timeline editing, speakers, and script modes |
| [Styling &amp; Export](docs/user-guide/styling-and-export.md) | Presets, word highlighting, and MP4 burn-in |
| [Troubleshooting &amp; FAQ](docs/user-guide/troubleshooting.md) | Common FFmpeg, model, and runtime fixes |
| [Code Signing](docs/code-signing.md) | Certificate verification and build signing secrets |
| [Design System](DESIGN_SYSTEM.md) &middot; [UI Redesign](UI_REDESIGN.md) | Token architecture and workspace layout specs |
| [Roadmap](plan_update.md) &middot; [Changelog](CHANGELOG.md) | Planned improvements and release history |
| [Security](SECURITY.md) &middot; [Contributing](CONTRIBUTING.md) | Vulnerability reporting and contribution rules |

---

## License

Released under the [MIT License](LICENSE). Pretrained model weights (Whisper, CTranslate2, Silero VAD) remain under their respective open-source licenses.
