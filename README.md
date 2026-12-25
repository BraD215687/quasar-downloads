# QUASAR downloads

[QUASAR 0.8.3 — debug overlay, circular FOV and wired LAN](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.8.3)

- **Main Windows PC:** [Complete Runner package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.3/QUASAR-Runner-0.8.3-Windows-x64.zip). Extract everything and open `MainPC/QUASAR-Runner-0.8.3.exe`.
- **Secondary Windows PC:** [Complete Control package](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.3/QUASAR-Control-0.8.3-Windows-x64.zip). Extract everything and open `AlternatePC/QUASAR-Control-0.8.3.exe`.
- **Existing complete installations:** [Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.3/QUASAR-Runner-0.8.3.exe) · [Control EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.3/QUASAR-Control-0.8.3.exe).

Update both apps. Keep DLLs beside their EXE. The Runner package includes ONNX Runtime, DirectML and app-local C++ runtime files. Imported models and user-profile settings are retained. Keep or import models stored in an older installation's `bin/models` folder.

**Debug:** Runner → Settings → Interface → Debug overlay. Cyan boxes show detections, gold shows the selected target/aim point and error vector, and purple traces recent target-error positions. It can observe while stopped without mouse output. The trail is not a measurement of physical mouse travel. The FOV overlay uses transparent rendering, excludes its annotations from Windows capture, and aim inference masks pixels outside the circle.

**Controls:** independent Horizontal speed and Vertical speed default to 1.00×. Target level, Aim point X/Y, Aim strength and Stop radius have clearer names. Main-PC Start works with matching Control after a fresh acknowledgement; Stop and stale requests cancel it. The existing menu styling and tabs are retained.

**Wired:** connect the PCs by Ethernet and choose LAN / Ethernet in Control. Enter the main PC's Ethernet IPv4 address and the code under Runner → Connections → LAN server. Direct Ethernet does not require Wi-Fi, Internet or a router; normal local firewall permissions still apply. Capture and GPU inference remain on the main PC; MAKCU USB output remains on the secondary. Bluetooth is also available. This build does not change network or security settings.

[Full instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.3/START-HERE.txt) · [Matching source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.3/QUASAR-0.8.3-Source.zip) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.3/SHA256SUMS.txt) · [Third-party notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.3/THIRD-PARTY-NOTICES.txt)

Validation: 140 workspace tests passed, five hardware/external-fixture tests skipped, and 36 hidden renders passed. Synthetic overlay frames contain transparent background pixels and visible annotations. Correctness checks passed with non-blocking warnings; bundled Microsoft DLL signatures were verified. Physical two-PC/MAKCU use, compositor behavior on the user's display and live braking still need validation. This diagnostic preview does not claim overshoot is eliminated. EXEs are unsigned; antivirus acceptance is unverified.

Mac downloads and build distribution are retired. Archives exclude personal models, settings, credentials, logs and screenshots. See included licenses and notices. Rust inventory artwork belongs to Facepunch Studios and its respective creators; QUASAR is not affiliated with or endorsed by Facepunch Studios.
