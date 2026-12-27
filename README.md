# QUASAR downloads

[QUASAR 0.9.0 — Menu-only reset](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.9.0)

This release intentionally contains only the preserved menu and recoil pattern data. AI and recoil playback are not connected. Start AI and Setup are disabled.

- [Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.9.0/QUASAR-Runner-0.9.0.exe) · [complete Runner ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.9.0/QUASAR-Runner-0.9.0-Windows-x64.zip)
- [Control EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.9.0/QUASAR-Control-0.9.0.exe) · [complete Control ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.9.0/QUASAR-Control-0.9.0-Windows-x64.zip)
- [Matching source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.9.0/QUASAR-0.9.0-Source.zip)
- [Instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.9.0/START-HERE.txt) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.9.0/SHA256SUMS.txt) · [Notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.9.0/THIRD-PARTY-NOTICES.txt)

Both Windows x64 apps use the same standalone menu crate and preserve the dark/cyan design, fonts, animations, precise sliders and native dragging. The two original numeric recoil table files are unchanged and embedded in each EXE. Loadout/Tuning controls only edit local form values.

All previous capture, inference, model loading, targeting/tracking, weapon recognition, overlay, color filtering, networking, pairing, MAKCU/serial, recoil playback and mouse-output code has been removed from this source workspace. No third-party replacement backend has been integrated.

Apply accepts menu edits. Save stores menu-only values under `%LOCALAPPDATA%/QUASAR/MenuShell-0.9.0/`. No old runtime settings, models or credentials are loaded. The Windows C runtime is linked statically, so no companion runtime DLLs or model folders are needed.

Validation: five regression tests passed, strict code checks passed without warnings, both packaged EXEs exited successfully after rendering all three pages at both window sizes (12 renders). All 421 packaged source/license files match the active source, both table hashes match the pre-reset source, and all eight public release assets match local sizes and SHA-256 digests.

macOS distribution is retired. Private models, configuration, pairing credentials, logs, screenshots and local recovery backups are excluded. See included licensing and attribution files.
