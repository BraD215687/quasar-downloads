# QUASAR downloads

[Current Windows release: QUASAR 0.11.0](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.11.0)

| PC | Recommended download |
| --- | --- |
| Main PC / Runner | [Complete Windows x64 ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.0/QUASAR-Runner-0.11.0-Windows-x64.zip) |
| Secondary PC / Control | [Portable EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.0/QUASAR-Control-0.11.0.exe) or [complete ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.0/QUASAR-Control-0.11.0-Windows-x64.zip) |

**On the main PC, extract the complete Runner ZIP and open `MainPC/QUASAR-Runner-0.11.0.exe`. Keep its `backend` folder intact.** The [separate Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.0/QUASAR-Runner-0.11.0.exe) is a replacement frontend binary for that extracted package, not a standalone engine.

The C++ main menu now controls a local C#/.NET PowerAim backend: model loading, capture selection, supported live settings, aim profile/key, overlays, color filters, Start/Stop, table recoil, BLE control and Save. Main-PC inference keeps the existing PowerAim engine, with DirectML GPU or CPU execution. Secondary Control retains the standard-user BLE-to-MAKCU helper.

Models → choose your ONNX and wait for Ready. Connections → select **2-PC MAKCU** and **Connect BLE**; connect the secondary Control app to the approved PC and its MAKCU port. Enable the desired feature and press **Start AI**. Recoil alone does not require a model; aim/trigger/detection overlays do. Startup and model changes never resume output automatically.

Recoil has 14 weapons / 26 embedded Forge and October 27 entries, explicit fallback, matching attachment/sensitivity scaling, full-cycle/release resets, an 80% X/Y cap and 60–90 game FOV. No adjacent pattern directory is needed. Legacy recorded/image/neural recoil is excluded in native mode to prevent duplicate compensation.

The packaged smoke test verified 367 live settings/status fields. Unavailable controls are disabled. The 477-entry source inventory is not a claim of complete legacy editor parity. OBS network streaming, Wi-Fi transport, automatic weapon template detection, stretched-resolution overrides and separate horizontal/vertical aim gains remain unavailable. This update retains the existing BLE transport and main-PC vision.

All three executable manifests request **asInvoker / uiAccess=false**. The packages do not install drivers/services or change security settings. Existing Bluetooth/serial drivers and permitted device access are prerequisites. No models are included. Native settings stay in the current user's LocalAppData/QUASAR/Native-0.11 directory, separate from previous-release settings.

Validation: **376 app + 24 core + 11 BLE/protocol tests passed**. Final packaged client/backend checks covered process identity/framing, real setting writes, rejected-value restoration, binding, persistence, numeric/null bounds, model errors, CPU inference on a generated zero model/black frame, headless engine construction and pipe-loss shutdown. UI renders/checks and embedded privilege manifests were verified. Two private-model-weight integration tests were excluded. Actual two-PC movement, standard-user hardware access, game model quality, recoil accuracy and BLE delay/jitter still require hardware validation; no performance improvement is claimed.

[Instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.0/START-HERE-0.11.0.txt) · [Matching source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.0/QUASAR-0.11.0-Source.zip) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.0/SHA256SUMS-0.11.0.txt) · [Notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.0/THIRD-PARTY-NOTICES-0.11.0.txt)

Runner and Control stay together on one current release page. Use the 0.11.0 links above; older attached previews are superseded. Windows x64 only; macOS remains retired. Private models/configuration, pairing credentials, logs and screenshots are excluded from the public packages.
