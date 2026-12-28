# QUASAR downloads

## C++ secondary-menu preview

[Download the native C++ menu EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Control-CPP-Menu-Preview.exe) · [Complete preview ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Control-CPP-Menu-Preview.zip) · [C++ source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Control-CPP-Menu-Source.zip) · [Preview checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/CPP-Menu-Preview-SHA256SUMS.txt)

**Menu only.** Separate secondary-PC prototype with Connection, Models and Diagnostics pages, a native ONNX file picker, resolution/device controls, and a draggable/resizable dark/cyan window. Requests no elevation and needs no .NET runtime. OBS receiving, inference, port discovery and MAKCU output are not connected. This preview does not replace the functional apps below; all eight existing 0.10.1 assets remain unchanged. Matching source, instructions, notices and checksums are included.

## Current functional apps

[QUASAR 0.10.1 — BLE forwarding and connection test](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.10.1)

Windows preview based on the user-provided C# PowerAim 3.0.0.1 source. Keeps PowerAim's interface, capture, inference and movement calculations, and adds a **2-PC MAKCU** movement method. The PULSAR menu replacement is deferred.

- **Main PC:** [complete Runner Windows ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Runner-0.10.1-Windows-x64.zip). Extract it and keep the inference DLLs beside the EXE. Load your own ONNX model, then select **2-PC MAKCU**. The [separate Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Runner-0.10.1.exe) is a replacement binary for that matching extracted package.
- **Second PC:** [Control EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Control-0.10.1.exe) or [complete Control ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Control-0.10.1-Windows-x64.zip). Small Connections window with BLE PC selection, MAKCU COM/baud selection and one Connect/Disconnect button.
- [Matching source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-0.10.1-Source.zip) · [Instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/START-HERE.txt) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/SHA256SUMS.txt) · [Notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/THIRD-PARTY-NOTICES.txt)

The helper is self-contained and requests **asInvoker / uiAccess=false**. It never installs drivers, services or scheduled tasks, and does not change Windows security settings. Its USB serial driver must already be installed and device access permitted; missing drivers or administrator policy cannot be fixed by this standard-user app.

The main PC needs connectable BLE peripheral support; the helper needs BLE central support. This uses BLE GATT rather than Bluetooth Classic. Normal Windows pairing approval may be needed on both PCs. The helper forwards movement only; existing PowerAim button/wheel behavior is retained.

Validation: **360 app tests, 24 core tests and 11 protocol/transport tests passed for 0.10.1**. The two excluded model-weight integration tests passed in 0.10.0 and were not rerun for this transport-only change. All 93 files under the upstream AI directory are unchanged. The movement-output function only adds the new routing case. The packaged helper launched non-elevated from an isolated folder without companion DLLs, and its embedded manifest and disconnected UI validation were checked.

**Hardware status:** both PCs connected for the user in 0.10.0, but movement was missing/intermittent. This update fixes blocking per-movement ACK writes and immediate pauses on a full ACK window. End-to-end movement with this fix, real standard-user device access, unplug recovery and latency/jitter remain hardware checks. No latency improvement is claimed.

Numeric movements are sent once in order without additional smoothing or scaling. Session/sequence checks and bounded queues stop delayed output instead of replaying it. The original license is retained; the YamlDotNet dependency is pinned to patched 18.1.2. See matching source and included notices.

Windows x64 only. macOS remains retired. Models, private configuration, pairing credentials, logs, screenshots and local recovery backups are excluded from public artifacts.

For missing movement, Input settings -> **2-PC MAKCU connection** now shows generated/sent/forwarded-ACK/rejected counts, detection/aim/profile state and the last pause. On the desktop, click **Test output: move 24 counts right** once to test BLE-to-MAKCU independently of the model and aim key. Install both matching 0.10.1 apps.
