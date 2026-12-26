# QUASAR downloads

[QUASAR 0.8.9 — Motion delivery and timing fixes](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.8.9)

- **Main Windows PC:** [Complete Runner package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.9/QUASAR-Runner-0.8.9-Windows-x64.zip). Extract everything and open `MainPC/QUASAR-Runner-0.8.9.exe`.
- **Secondary Windows PC:** [Complete Control package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.9/QUASAR-Control-0.8.9-Windows-x64.zip). Extract everything and open `AlternatePC/QUASAR-Control-0.8.9.exe`.
- **Existing complete installations:** [Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.9/QUASAR-Runner-0.8.9.exe) · [Control EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.9/QUASAR-Control-0.8.9.exe).

**Update both apps to 0.8.9.** Wire protocol 3 requires matching builds. Keep supplied DLLs beside each EXE. Runner includes ONNX Runtime, DirectML and app-local C++ runtime files. Imported models and user-profile settings are retained; keep or import models stored in an older installation's `bin/models` folder.

**Motion delivery:** capture and GPU inference/selection stay on the main PC. Control runs V2 immediately beside MAKCU. The link carries newest target observations instead of accumulating V2 mouse commands. Only successful local USB writes enter movement history, including concurrent recoil. Duplicate and expired observations never replay corrections. The old second software interpolation queue is bypassed for V2 output.

**0.8.9 fixes:** normalize default-zero pixels-per-count to one; derive auto timing from observation age instead of a forced 50 ms; calibrate each frame against its own capture delay; retain the original transit budget of cached observations; preserve delivered history across an isolated late sample while retaining the freshness lease. Same-class box overlap reduces selection swaps, and clear target changes reset the controller generation.

**Debug:** main Runner gear → Debug overlay. Feedback survives sparse patches, expires after 250 ms, and is matched to its exact source frame/generation in a bounded history. The overlay reports frame age/ID, capture backend and timestamp type, preprocessing/inference/decode/model total, link RTT, USB-call duration, estimated delay, damping and calibration-limit state. DXGI uses valid presentation timestamps; GDI fallback is explicit and its timestamp is labeled estimated. The Windows serial write timeout is 20 ms rather than 100 ms.

**Menu retained:** only AI and Recoil tabs, with the existing gear for Color ignore, Model & GPU, and Connections. V2 is enforced. Smoothing remains damping inside V2; original gain limits remain and saturation is reported. Sliders retain precise drag, Shift-drag, arrow keys and numeric entry. Recoil X/Y is capped at 80%, including presets.

**Detection and color:** choose 320×320 or 640×640 input matching fixed ONNX dimensions. Trigger confidence is separate. Detection Overlay is the transparent FOV circle. Color ignore samples above each person and removes only matching detections before aim/trigger. Use Runner's exact-pixel eyedropper for the main game display; Control samples the secondary PC. Picking stops output until Start is pressed again. No OCR or dynamic-FOV experiment is added.

**Auto weapon:** the existing 14 embedded base icons each have 100 generated scale/position variants, 1,400 total. Background-gradient removal, the 70% match-score threshold, different-weapon margin and three-frame confirmation remain. Prior synthetic icon tests do not establish accuracy for every live HUD/skin. Hotbar calibration retains stretched-resolution controls.

**Connections:** LAN/Ethernet and Bluetooth remain available. Stop/F8, stale output leases and cancelled start requests retain their safeguards. No firmware, firewall, security or administrator settings are changed.

[Full instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.9/START-HERE.txt) · [Matching source and audit-resolution table](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.9/QUASAR-0.8.9-Source.zip) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.9/SHA256SUMS.txt) · [Third-party notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.9/THIRD-PARTY-NOTICES.txt)

**Validation and limits:** 168 workspace tests passed; eight optional hardware/external tests are skipped by default. The packaged source passed 106 core/Runner/link tests, and all 18 hidden menu/overlay renders passed. Correctness checks and package/source/hash verification passed. Menu implementation matches the preserved build. All eight uploaded assets match local SHA-256 hashes.

This remains a preview. RTT/2 is an estimate; USB write completion is not proof of device execution or camera response. The trail is selected aim-point history, not measured physical mouse travel. Two-PC gameplay latency/smoothness, firmware behavior and actual game sensitivity still need hardware validation. EXEs remain unsigned; antivirus acceptance is not established. No automated test drives live game input.

Mac distribution remains retired. Archives exclude private models, settings, credentials, logs and screenshots. The unpublished 0.8.8 build/source are retained locally. See included licenses/notices. Rust artwork belongs to Facepunch Studios and its respective creators; QUASAR is not affiliated with or endorsed by Facepunch Studios.
