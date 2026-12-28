# QUASAR downloads

## C++ menu previews — Main 0.2 / Secondary 0.1

| PC | EXE | Complete ZIP | Source |
| --- | --- | --- | --- |
| Main / Runner — full settings 0.2 | [Download](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Runner-CPP-Settings-Preview-0.2.exe) | [Package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Runner-CPP-Settings-Preview-0.2.zip) | [C++](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Runner-CPP-Settings-Source-0.2.zip) |
| Secondary / Control — connections 0.1 | [Download](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Control-CPP-Menu-Preview.exe) | [Package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Control-CPP-Menu-Preview.zip) | [C++](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/QUASAR-Control-CPP-Menu-Source.zip) |

Main 0.2 replaces the streaming-only layout with AI, Trigger, Recoil, Models, Capture, Overlay, Filters, Keybinds, Profiles, Connections, Settings, Diagnostics and Advanced. Search/Advanced expose all 477 source settings declarations. Complex collections open an item schema where available; full collection editing and engine binding remain pending. Includes exact numeric slider entry, arrow-key steps, native ONNX/color choosers and separate local preview preferences.

Recoil follows the supplied library: **14 weapons and 26 embedded patterns**, Forge/October 27 selection, matching scope/barrel choices, read-only sample/timing/fire-mode details and explicit Forge fallback when October 27 lacks an entry. Loadout and Tuning fit without scrolling. X/Y control caps at **80%**, FOV at **90**. No graph or pattern-table tab.

**Menu-only prototypes.** Capture, OBS, video transport, inference, automatic weapon detection and MAKCU output are not wired. Source-inventory ranges are display values, not a validated engine configuration contract. Existing functional 0.10.1 apps and secondary 0.1 menu assets remain unchanged. Use Main 0.2 above instead of the obsolete streaming-only main preview.

[Main 0.2 instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/CPP-Runner-Settings-Preview-0.2-README.md) · [Main 0.2 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/CPP-Runner-Settings-Preview-0.2-SHA256SUMS.txt) · [Secondary checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.10.1/CPP-Menu-Preview-SHA256SUMS.txt). Matching source, build instructions and licenses/notices are included. Native Windows x64, static CRT, embedded asInvoker/uiAccess=false manifest; no installer or .NET runtime requirement. Build, page renders and UI checks passed; no hardware or latency improvement is claimed.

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
