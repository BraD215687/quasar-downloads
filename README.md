# QUASAR downloads

[QUASAR 0.8.2 — Windows Runner and Control](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.8.2)

- **Main Windows PC:** [Complete Runner package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.2/QUASAR-Runner-0.8.2-Windows-x64.zip). Extract everything, then open `MainPC/QUASAR-Runner-0.8.2.exe`.
- **Secondary Windows PC:** [Complete Control package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.2/QUASAR-Control-0.8.2-Windows-x64.zip). Extract everything, then open `AlternatePC/QUASAR-Control-0.8.2.exe`.
- **Existing complete installations:** [Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.2/QUASAR-Runner-0.8.2.exe) · [Control EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.2/QUASAR-Control-0.8.2.exe).

Update both apps. Keep each EXE beside its bundled DLLs. The Runner ZIP includes ONNX Runtime, DirectML and app-local C++ runtime files. Imported models and settings remain in your user profile; retain or import any models stored in an older installation's `bin/models` folder.

0.8.2 improves model-load errors and recovery, rejects stale output across Stop/Start, pauses explicitly on control queue overflow, discards expired weapon recognition and fixes long duplicate model filenames. The UI is unchanged.

[Setup](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.2/START-HERE.txt) · [Matching application source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.2/QUASAR-0.8.2-Source.zip) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.2/SHA256SUMS.txt) · [Third-party notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.2/THIRD-PARTY-NOTICES.txt)

Validation: 131 workspace tests, one additional native DirectML reload/recovery check with a known working model, and 22 menu previews passed. Five hardware/external-fixture tests were skipped in the default suite. Correctness checks passed with existing non-blocking warnings; all seven Microsoft runtime DLL signatures were verified. One separately tested user model still failed ONNX Protobuf parsing. Physical two-PC/MAKCU testing and latency validation remain pending. This preview does not resolve every audit finding. The executables are unsigned; antivirus acceptance is unverified.

Mac distribution is retired. This repository's downloads are Windows-only. Source archives exclude user models, settings, pairing credentials, logs and private screenshots. See the included licenses and notices. Rust inventory artwork belongs to Facepunch Studios and its respective creators; QUASAR is not affiliated with or endorsed by Facepunch Studios.
