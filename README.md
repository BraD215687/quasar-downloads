# QUASAR downloads

[QUASAR 0.10.0 — PowerAim + BLE MAKCU helper](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.10.0)

Windows preview based on the user-provided C# PowerAim 3.0.0.1 source. Keeps PowerAim's interface, capture, inference and movement calculations, and adds a **2-PC MAKCU** movement method. The PULSAR menu replacement is deferred.

- **Main PC:** [complete Runner Windows ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.0/QUASAR-Runner-0.10.0-Windows-x64.zip). Extract it and keep the inference DLLs beside the EXE. Load your own ONNX model, then select **2-PC MAKCU**. The [separate Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.0/QUASAR-Runner-0.10.0.exe) is a replacement binary for that matching extracted package.
- **Second PC:** [Control EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.0/QUASAR-Control-0.10.0.exe) or [complete Control ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.0/QUASAR-Control-0.10.0-Windows-x64.zip). Small Connections window with BLE PC selection, MAKCU COM/baud selection and one Connect/Disconnect button.
- [Matching source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.0/QUASAR-0.10.0-Source.zip) · [Instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.0/START-HERE.txt) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.0/SHA256SUMS.txt) · [Notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.0/THIRD-PARTY-NOTICES.txt)

The helper is self-contained and requests **asInvoker / uiAccess=false**. It never installs drivers, services or scheduled tasks, and does not change Windows security settings. Its USB serial driver must already be installed and device access permitted; missing drivers or administrator policy cannot be fixed by this standard-user app.

The main PC needs connectable BLE peripheral support; the helper needs BLE central support. This uses BLE GATT rather than Bluetooth Classic. Normal Windows pairing approval may be needed on both PCs. The helper forwards movement only; existing PowerAim button/wheel behavior is retained.

Validation: **362 upstream app tests, 24 core tests and 9 protocol tests passed**. All 93 files under the upstream AI directory are unchanged. The movement-output function only adds the new routing case. The packaged helper launched non-elevated from an isolated folder without companion DLLs, and its embedded manifest and disconnected UI validation were checked.

**Hardware validation pending:** actual two-PC pairing, standard-user COM access on the secondary PC, end-to-end MAKCU movement/unplug recovery and latency/jitter. Local GATT advertising reached Started in an unrestricted, elevated test context; that does not prove standard-user BLE access on the secondary PC. No latency improvement is claimed.

Numeric movements are sent once in order without additional smoothing or scaling. Session/sequence checks and bounded queues stop delayed output instead of replaying it. The original license is retained; the YamlDotNet dependency is pinned to patched 18.1.2. See matching source and included notices.

Windows x64 only. macOS remains retired. Models, private configuration, pairing credentials, logs, screenshots and local recovery backups are excluded from public artifacts.
