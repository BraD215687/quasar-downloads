# QUASAR downloads

[Current Windows release: QUASAR 0.12.1 — aim-button listener fix](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.12.1)

0.12.1 fixes the native Runner's unstarted mouse/keyboard listener, which could leave detections visible but the held aim button unrecognized (`Aim —`). Right-mouse/left-Alt activation and release now pass the regression test. The menu layout and movement calculations are unchanged.

## One PC

[Download the complete Runner ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/QUASAR-Runner-0.12.1-Windows-x64.zip), extract everything, and open `MainPC/QUASAR-Runner-0.12.1.exe`. Keep the `backend` folder beside it. The [small Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/QUASAR-Runner-0.12.1.exe) is an entry point for the complete package and requires its matching backend.

Connect MAKCU USB1/output and USB2/data to the same gaming PC, with the mouse/receiver in USB3. In Runner: **Connections → 1-PC MAKCU (USB) → Refresh ports → select the command COM port and current baud → Connect**. Wait for Connected, load your ONNX for AI, and press Start AI after enabling the feature and activation key. No Bluetooth or secondary Control app is used in this mode. Save remembers the selected port and baud; every launch starts stopped and disconnected.

The dedicated local writer forwards existing final integer X/Y movements without adding smoothing, prediction or sensitivity changes. Stop, disconnect and method changes clear pending movement. Congestion, stale work and serial failures pause output. Reconnecting does not replay movement or automatically start AI. Existing automated button/wheel handling is unchanged; this update adds a local relative-movement route.

## Two PCs

The existing **2-PC MAKCU** option remains available. Run the matching [Control EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/QUASAR-Control-0.12.1.exe) or [Control ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/QUASAR-Control-0.12.1-Windows-x64.zip) on the secondary Windows PC. Keep MAKCU USB2/data there, USB1/output on the gaming PC, and connect Runner/Control over the existing approved BLE session.

Runner and Control remain on one current release page. Windows x64 only; macOS remains retired. The main-PC native menu and local C#/.NET PowerAim engine are retained. Main-PC inference uses DirectML or CPU. No models are bundled. This is not a new inference engine or OBS network-stream implementation.

## Verification and access

380 app, 24 core and 17 transport tests passed. Compiled UI checks and the packaged-backend check passed, including both output-method selectors, settings persistence, synthetic CPU ONNX loading and shutdown on pipe loss. Two private model-weight tests are excluded. Packages, matching source and checksums were audited. Physical one-PC output, actual standard-user COM access, game accuracy and latency/jitter remain unverified; no performance improvement is claimed.

All executable manifests request **asInvoker / uiAccess=false**. Installed device drivers and permitted COM access are prerequisites. No driver installer, elevation flow, service or security-setting changes are included. Builds are unsigned; this release does not claim to resolve Smart App Control or an antivirus classification. Models, private settings, pairing credentials, logs and screenshots are excluded from public packages.

[Instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/START-HERE-0.12.1.txt) · [Matching source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/QUASAR-0.12.1-Source.zip) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/SHA256SUMS-0.12.1.txt) · [Notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/THIRD-PARTY-NOTICES-0.12.1.txt)

## Separate ForgeRecoil 1.0.1

Unchanged standalone pattern app, carried forward separately from QUASAR: [EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/ForgeRecoil-1.0.1.exe) · [ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/ForgeRecoil-1.0.1-Windows-x64.zip) · [Source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/ForgeRecoil-1.0.1-Source.zip) · [Setup](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/ForgeRecoil-1.0.1-README.txt) · [Checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/ForgeRecoil-1.0.1-SHA256SUMS.txt) · [Notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.12.1/ForgeRecoil-1.0.1-NOTICES.txt).

