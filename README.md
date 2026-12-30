# QUASAR downloads

## Standalone ForgeRecoil 1.0.1 — two-PC MAKCU repair

[Portable EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/ForgeRecoil-1.0.1.exe) · [Complete ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/ForgeRecoil-1.0.1-Windows-x64.zip) · [Source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/ForgeRecoil-1.0.1-Source.zip) · [Setup and limits](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/ForgeRecoil-1.0.1-README.txt) · [Checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/ForgeRecoil-1.0.1-SHA256SUMS.txt) · [Notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/ForgeRecoil-1.0.1-NOTICES.txt)

Run ForgeRecoil on the secondary PC with MAKCU USB2/COM attached there; USB1 goes to the gaming PC and USB3 to the mouse. Open Connect, select the MAKCU port and click Connect. No main-PC Runner or Bluetooth is needed for this separate pattern app. It fixes firmware identity/baud probing and two-PC button input and embeds a standard-user manifest. An installed serial driver and permitted port access are prerequisites. Build/parser/memory-transport regressions pass; actual two-PC output and standard-user hardware access remain unverified because the physical port test encountered Windows error 21. Existing QUASAR packages below are unchanged.


[Current Windows release: QUASAR 0.11.1 — switch fix](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.11.1)

**Already using 0.11.0?** Download the [small replacement Runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/QUASAR-Runner-0.11.1.exe), place it beside your existing `backend` folder, and launch it instead of the old Runner. It works with the existing 0.11.0 backend. No secondary-PC update is required for this fix.

The switches were sending decimal strings that the backend rejected with “Expected an on/off value.” The frontend now sends the required `1` / `0`. The compiled menu passed switch-on/switch-off checks against both backend versions, including acknowledgements and actual backend state. UI layout and C# implementation/movement calculations are unchanged.

| PC | Fresh installation |
| --- | --- |
| Main PC / Runner | [Complete Windows x64 ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/QUASAR-Runner-0.11.1-Windows-x64.zip) |
| Secondary PC / Control | [Portable EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/QUASAR-Control-0.11.1.exe) or [complete ZIP](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/QUASAR-Control-0.11.1-Windows-x64.zip) |

Extract the full Runner ZIP and open `MainPC/QUASAR-Runner-0.11.1.exe`. Keep the `backend` folder intact. The small Runner EXE requires an existing extracted package; it is not a standalone engine. No models are bundled.

The C++ main menu controls the existing local C#/.NET PowerAim engine: model loading, capture selection, supported settings, profile/key, overlays, color filters, Start/Stop, table recoil, BLE and Save. Inference remains on the main PC using DirectML or CPU. Secondary Control relays movement through BLE to MAKCU.

Models → select ONNX and wait for Ready. Connections → choose **2-PC MAKCU** and **Connect BLE**; connect Control to the approved main PC and MAKCU COM port. Enable the desired feature and press **Start AI**. Startup/model changes never automatically resume output. Recoil alone does not require a model.

Recoil includes 14 weapons / 26 embedded Forge and October 27 entries, explicit fallback, attachment/sensitivity scaling, full-cycle/release reset, an 80% X/Y cap and 60–90 game FOV. Legacy recorded/image/neural recoil is excluded in native mode to prevent duplicate compensation.

There are 367 live settings/status fields; unsupported fields are disabled. This is not complete legacy editor parity. OBS Virtual Camera is a local video-input option. OBS network streaming, Wi-Fi transport, automatic weapon detection, stretched-resolution overrides and separate horizontal/vertical aim gains are not implemented.

All executable manifests request **asInvoker / uiAccess=false**. Existing Bluetooth/serial drivers and permitted access are prerequisites. No elevation flow, driver installer, service or security-setting change is included. Settings are stored in the current user's `LocalAppData/QUASAR/Native-0.11` folder.

Patch validation: compiled frontend/backend switch round trips against 0.11.0 and 0.11.1, numeric-write/rejection/Save, offline UI checks, backend bindings/bounds/persistence/pipe-loss shutdown, ZIP integrity and matching SHA-256 checksums. These checks disable physical output. The unchanged 0.11.0 baseline passed 376 app + 24 core + 11 BLE/protocol tests; two private-model-weight tests were excluded. Actual two-PC movement, standard-user hardware access, model quality, recoil accuracy and BLE delay/jitter still require hardware testing. No performance improvement is claimed.

[Instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/START-HERE-0.11.1.txt) · [Matching source](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/QUASAR-0.11.1-Source.zip) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/SHA256SUMS-0.11.1.txt) · [Notices](https://github.com/BraD215687/quasar-downloads/releases/download/v0.11.1/THIRD-PARTY-NOTICES-0.11.1.txt)

Runner and Control remain on one current release page. Use the 0.11.1 links above; older attached assets are superseded. Windows x64 only; macOS remains retired. Public packages exclude private models/configuration, pairing credentials, logs and screenshots.
