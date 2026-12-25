# QUASAR downloads

[QUASAR 0.8.6 — Readable menu and visible hue picker](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.8.6)

- **Main Windows PC:** [Complete Runner package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.6/QUASAR-Runner-0.8.6-Windows-x64.zip). Extract everything and open `MainPC/QUASAR-Runner-0.8.6.exe`.
- **Secondary Windows PC:** [Complete Control package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.6/QUASAR-Control-0.8.6-Windows-x64.zip). Extract everything and open `AlternatePC/QUASAR-Control-0.8.6.exe`.
- **Existing complete installations:** [Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.6/QUASAR-Runner-0.8.6.exe) · [Control EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.6/QUASAR-Control-0.8.6.exe).

Update both apps. Keep DLLs beside their EXE. The Runner package includes ONNX Runtime, DirectML and app-local C++ runtime files. Imported models and user-profile settings are retained; keep or import models stored in an older installation's `bin/models` folder.

**Menu:** dark mode is pinned in both apps so Windows light mode cannot create pale fields behind light/cyan text. Only AI and Recoil tabs. The gear next to Save opens Color ignore, Model & GPU, and Connections; the main runner also has debug preview. V2 is enforced in the backend. Retired controller, tracking, prediction/filter and axis overrides are replaced by built-in V2 choices. Smoothing controls damping inside V2. Sliders support precise dragging, Shift-drag, one-step arrow keys and double-click numeric entry. Recoil X/Y is capped at 80%, including saved presets.

**Color ignore:** gear → Color ignore → enable Ignore marked people, choose the overhead marker color with the visible rainbow hue strip and saturation/brightness area, or type its exact #RRGGBB value, then Apply/Save. Hue also accepts an exact degree value; the color picker works while the filter is off. Matching color above a person removes only that detection before aim and trigger selection. Tolerance, sample-strip height and required pixel coverage are adjustable. The filter starts off. Main runner → Preview sample areas shows strips and percentages; ignored people are red. The color check uses original capture pixels, while AI detection still receives the circular FOV. No OCR engine or dynamic-FOV experiment is added.

**Detection:** choose 320×320 or 640×640 model resolution; fixed ONNX inputs must match the selection. Trigger confidence is separate from AI confidence. Detection Overlay toggles the transparent FOV circle. Debug adds detection boxes, selected point/error vector and recent target-error trail; this is not a measurement of physical mouse travel. It can inspect with AI stopped. Existing auto-weapon detection/embedded images remain in Runner → Recoil; stretched resolution and HUD alignment are in Hotbar calibration.

**Connections:** gear → Connections. Capture and GPU inference run on the main PC; MAKCU USB output runs on the secondary. LAN / Ethernet and Bluetooth remain available. Main-PC Start requests a fresh acknowledgement from matching Control. Stop/F8 and stale requests cancel pending starts.

[Full instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.6/START-HERE.txt) · [Matching source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.6/QUASAR-0.8.6-Source.zip) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.6/SHA256SUMS.txt) · [Third-party notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.6/THIRD-PARTY-NOTICES.txt)

This is a preview release. This UI update passed six shared-UI tests, including a regression for Windows light/dark theme changes and exact-color checks, plus 18 hidden menu/overlay renders at both window sizes. UI correctness checks passed with existing non-blocking warnings; bundled Microsoft DLL signatures were verified. All eight public release assets match the local SHA-256 hashes. Live two-PC/MAKCU operation, actual marker colors and tracking/braking still need validation. EXEs are unsigned; antivirus acceptance is not established. No automated test drives live game input.

Mac distribution remains retired. Archives exclude private models, settings, credentials, logs and screenshots. See included licenses and notices. Rust inventory artwork belongs to Facepunch Studios and its respective creators; QUASAR is not affiliated with or endorsed by Facepunch Studios.
