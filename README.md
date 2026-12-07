# QUASAR downloads

[Main runner 0.8.0 release](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.8.0) · [Windows Control 0.8.1 fix](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.8.1)

- **Main Windows PC, complete app:** [QUASAR-Runner-0.8.0-Windows-x64.zip](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.0/QUASAR-Runner-0.8.0-Windows-x64.zip) — extract the entire ZIP and open `MainPC/QUASAR-Runner-0.8.0.exe`.
- **MacBook secondary (Apple silicon):** [Ben 0.8.0 app](https://github.com/BraD215687/ben/releases/download/v0.8.0-mac-preview/Ben-0.8.0-macOS-AppleSilicon.zip)
- **Windows secondary, Bluetooth:** [QUASAR-Control-0.8.1.exe](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.1/QUASAR-Control-0.8.1.exe)

The complete main-PC ZIP includes the required Microsoft ONNX Runtime, DirectML and C++ DLLs. Keep its EXE and DLLs together; running the standalone EXE from Downloads without these files causes model-loading errors. Imported models and settings stay in your Windows user profile and are not included in the ZIP. [Replacement runner EXE](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.0/QUASAR-Runner-0.8.0.exe) is available for existing complete installations. Keep the main PC's existing `bin/models` folder. The 0.8.0 runner adds Wi-Fi for Ben 0.8.0 while retaining the existing Bluetooth controller protocol. Control 0.8.1 fixes the Windows Bluetooth device picker listing and selecting headphones such as Beats. It lists paired computers only, rejects saved accessory addresses, and requires an explicit choice when several PCs are paired. Replace Control on the Windows secondary, then use **Connections → Refresh**. The main runner does not need another update.

## Wi-Fi with a Mac secondary

Update the main runner and Ben to 0.8.0. Put both computers on the same local network, open the runner's **Connections** tab, then choose **Wi-Fi** in Ben. Select the discovered PC or enter its local IPv4 address and pair using the runner's eight-digit code. Apply settings, then use **Start AI**.

The main PC still captures the screen and runs GPU inference. The Mac still requires a USB data connection to MAKCU's **USB2 control port**. Wi-Fi does not replace that cable. Normal local-network permission prompts may need approval; no Bluetooth pairing or router port forwarding is required.

[Wi-Fi setup instructions](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.0/WIFI-SETUP.txt) · [SHA-256 checksums](https://github.com/BraD215687/quasar-downloads/releases/download/v0.8.0/SHA256SUMS.txt)

For stretched resolution: **Settings → Capture → Resolution → Save**. For automatic weapon selection: **Recoil → Auto weapon → Save**. Weapon reference images are embedded in the runner.

Validation: 47 Windows tests passed, with four hardware-dependent tests ignored; 12 menu previews rendered. Full-workspace correctness checks passed, with non-blocking style and unused-code warnings remaining. Mac validation and source are in the [Ben repository](https://github.com/BraD215687/ben). Physical two-computer and MAKCU validation is pending. The Windows EXE remains unsigned; antivirus acceptance is unverified.

This repository hosts compiled downloads and an allowlisted Control source archive. Personal settings, pairing keys, models and logs are not included. Rust inventory artwork belongs to Facepunch Studios and its respective creators. QUASAR is not affiliated with or endorsed by Facepunch Studios.
