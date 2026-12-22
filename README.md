# Revyra V1.0

Turn a spare Android phone into a live hardware monitor for your Windows PC. Connect over USB, choose a dashboard on Windows and leave the phone in fullscreen. Revyra sends sensor readings directly to the phone. No Wi-Fi, cloud account or screen capture is required.

[Setup](#setup) · [Sensor modes](#sensor-modes) · [Dashboards](#dashboards) · [Troubleshooting](#troubleshooting) · [Verify download](docs/release.md#verify-a-release-download)

![Windows controls with a preview of the OLED dashboard](docs/studio.png)

## Setup

You’ll need Windows x64, a local administrator account, Android 8.1 or newer with an up-to-date Android System WebView, and a USB data cable. Setup needs internet access for missing components.

1. **Install on Windows.** Download `Revyra-Setup-x64.exe` and `SHA256SUMS.txt` from the [latest release (V1.0)](https://github.com/batsyyxx/Revyra/releases/tag/v1.0.0). [Verify the download](docs/release.md#verify-a-release-download), then run Setup.
2. **Approve the sensor components.** Setup explicitly lists every bundled and optional component on the Ready page: the `Revyra V1.0` host app, bundled Android receiver (`v1.0`, `versionCode 10`), `Revyra Sensors V1.0` read-only scheduled-task reader, the optional signed `PawnIO` driver, `WebView2 Runtime`, and `Android Platform Tools (ADB)`. You can skip driver installation during Setup and switch sensor modes anytime in Studio.
3. **Pair your phone.** Enable USB debugging in Android Developer options, connect the unlocked phone and approve the debugging key only for a PC you trust. Debugging gives the PC broad access to the device.
4. **Start the dashboard.** Click **Choose phone**, select the matching device, then choose **Set up display**. Approve installation of the bundled Android receiver (`v1.0` includes WebView crash recovery). It opens directly in fullscreen and has no launcher shortcut.

Enable **Start at sign-in** to launch automatically. Closing the control window keeps monitoring active in the tray. Double-click the tray icon to reopen controls or use its menu to quit.

## Sensor modes

Switch modes anytime under **Hardware → Sensor mode**:

| Mode | What it uses | Best for |
| --- | --- | --- |
| **Full (PawnIO + SMU)** | `PawnIO` + `Revyra Sensors V1.0` + Windows counters | Full Ryzen/Intel CPU temperatures, package power, clocks, fans and GPU telemetry |
| **Mobo + GPU (AMD-safe)** | Motherboard SuperIO + GPU + Windows counters (skips Ryzen SMU) | Keeping CPU temperature/fan and GPU metrics while avoiding AMD Software: Adrenalin Edition CPU SMU conflicts |
| **Windows only (no driver)** | Unprivileged Windows APIs + DXGI/PDH GPU fallback | Zero driver / zero PawnIO polling — CPU load/clock, RAM, GPU load/VRAM, monitor Hz, network speed and media/volume stay live |

## Dashboards

![Eight dashboards with simulated readings and fictional hardware](docs/layouts.png)

| Layout | What stands out |
| --- | --- |
| OLED | White temperature rings on pure black |
| Paper | Warm background and large serif numerals |
| Sakura | A twilight landscape and paired gauges |
| Apex | Segmented load bars and heat warnings |
| Terminal | Stacked rows with compact readings |
| Orbit | Central dials surrounded by sensor values |
| Analog | Moving needles for processor and graphics load |
| Prism | Vertical load columns around memory and power |

Each layout remembers its colors. Pick separate CPU and GPU accents or follow Windows. Desktop light and dark mode, orientation, brightness, fan speeds, refresh rate and text scale (`85%–125%`) are controlled on Windows. All eight layouts apply consistent heat warnings (`≥ 75 °C` amber, `≥ 90 °C` red). Dashboard taps cannot change settings. Android system gestures remain available.

**Pixel shift** moves the dashboard by up to three CSS pixels every two minutes to reduce static exposure. It cannot prevent all burn-in. Turn off **Smooth motion** for immediate gauge and layout changes.

## Header & extra telemetry

- **FPS & refresh rate** sits beside the PC name, showing the foreground monitor’s refresh rate (`Hz`) plus GPU `Fullscreen FPS` when reported. **USB latency** sits neatly underneath the PC name.
- **Network speed** is centered in the header with large phone-readable `↓ / ↑` values. Choose **Auto (Bytes/s)**, **KB/s**, **MB/s**, **Auto (bits/s)**, **Kbps**, or **Mbps**, and pin a specific interface or leave **Adapter** on **Auto (physical)** to skip virtual/VPN/WSL adapters.
- **Session peaks** displays `MAX` CPU/GPU temperatures inside the dials, with a toggle and **Reset peaks** button in Studio.
- **Media & volume** shows system volume/mute state and active media window title (Spotify, VLC, YouTube, etc.) below the clock using zero-dependency Windows Core Audio.
- **Diagnostics** adds **Open log**, **Copy diagnostics**, and the installed sensor worker version directly inside Studio’s Hardware card.

## Reading the display

- **Core group** shows the warmest reported CPU core group. A missing temperature falls back to load where available. A dash means the hardware did not report a value.
- **Power** shows the CPU and GPU readings combined, excluding the rest of the PC. Integrated graphics use CPU package power to avoid double counting.
- **Memory** shows usable RAM and dedicated VRAM. On supported integrated graphics, shared memory headroom is the shared limit minus current use.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Phone missing | Check USB authorization and the data cable. Select **Change phone**. If supplying your own ADB, set `REVYRA_ADB` to the full path of `adb.exe`. |
| Screen blank | After about 12 seconds without samples, the receiver dims and lets Android sleep. Reconnect, unlock if needed and select **Relaunch display**. |
| Missing readings | Open **Inspect readings** or **Copy diagnostics**. Click **Repair full sensors** to upgrade `Revyra Sensors` to `1.0.0` (automatically stops the active worker before replacing it). |
| AMD Software missing CPU metrics | Switch **Hardware → Sensor mode** to **Mobo + GPU (AMD-safe)** (skips Ryzen SMU) or **Windows only (no driver)** (pauses PawnIO completely). |
| Phone update rejected | Android requires the same signing key for an in-place upgrade. Use the original publisher’s build. |

## Privacy and updates

Monitoring runs locally. ADB connects the selected device to a loopback WebSocket on port `8765` (with automatic fallback ports if busy). The receiver authenticates with a session token. Privileged local processes may see launch arguments. Revoke USB debugging access on devices you no longer trust.

New installations store settings and rotating logs in `%LOCALAPPDATA%\Revyra`. Upgrades reuse the original data folder. Remove device IDs, PC names and personal paths from logs or screenshots before sharing them.

Click the version beside Revyra and select **Check for updates**. The default repository is `batsyyxx/Revyra`. Daily checks are optional. They send the repository name and app version to GitHub without sensor readings or device IDs. Only public stable releases with an installer and checksum file are offered. Quit from the tray before upgrading.

## Uninstall

Remove Revyra in Windows Installed apps and approve sensor cleanup. Revyra removes the matching PawnIO version it installed. If the driver was already present, keep it when other monitoring tools use it. Windows may request extra approval for driver cleanup or a restart before reinstalling. Saved settings, separately installed tools and the Android receiver can remain. Remove the receiver through Android Settings.

## License

**All Rights Reserved** — Copyright © 2026 [batsyyxx](https://github.com/batsyyxx). Revyra’s original code, dashboard layouts, artwork, and branding are proprietary and may not be copied, modified, redistributed, or sold without written permission. See [LICENSE](LICENSE) for details and [third-party notices](THIRD_PARTY_NOTICES.md) for upstream open-source components.
