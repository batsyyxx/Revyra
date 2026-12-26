# Revyra V1.4

Turn a spare Android phone into a live hardware monitor for your Windows PC. Connect over USB, choose a dashboard on Windows and leave the phone in fullscreen. Revyra sends sensor readings directly to the phone. No Wi-Fi, cloud account or screen capture is required.

[Setup](#setup) · [Sensor modes](#sensor-modes) · [Dashboards](#dashboards) · [Troubleshooting](#troubleshooting) · [Verify download](docs/release.md#verify-a-release-download)

![Windows controls with a preview of the OLED dashboard](docs/studio.png)

## Setup

You’ll need Windows x64, a local administrator account, Android 8.1 or newer with an up-to-date Android System WebView, and a USB data cable. Setup checks for missing runtimes and needs internet access only for missing downloads.

1. **Install on Windows.** Download `Revyra-Setup-x64.exe` and `SHA256SUMS.txt` from the [latest release (V1.4)](https://github.com/batsyyxx/Revyra/releases/tag/v1.4.0). [Verify the download](docs/release.md#verify-a-release-download), then run Setup.
2. **Approve required & optional components.** Starting with V1.2, Revyra is **framework-dependent** (tiny installer, automatic Microsoft security updates for .NET). Setup explicitly lists every component on the Ready page:
   - `Revyra V1.4` desktop host & bundled Android receiver (`v1.1`, `versionCode 11`)
   - `Revyra Sensors V1.2` read-only scheduled-task reader (SHA-256 verified against the embedded build)
   - `Microsoft .NET 8 Desktop Runtime (x64)` & `WebView2 Runtime` (checked automatically; installed from Microsoft only if missing)
   - `PawnIO` signed kernel driver (optional; needed only for full Ryzen/CPU temps & package power)
   - `Android Platform Tools (ADB)` (optional download if missing)
3. **Pair your phone.** Enable USB debugging in Android Developer options, connect the unlocked phone and approve the debugging key only for a PC you trust. Debugging gives the PC broad access to the device.
4. **Start the dashboard.** Click **Choose phone**, select the matching device, then choose **Set up display**. Approve installation of the bundled Android receiver (`v1.1` includes WebView crash recovery and 5-minute crash freeze-frame hold). It opens directly in fullscreen and has no launcher shortcut.

Enable **Start at sign-in** to launch automatically. Closing the control window keeps monitoring active in the tray. Double-click the tray icon to reopen controls, or right-click to switch **Sensor mode**, **Reset peaks**, change themes/interval, or quit.

## Sensor modes

Switch modes anytime from **Hardware → Sensor mode** or the **system tray menu**:

| Mode | What it uses | Best for |
| --- | --- | --- |
| **Full (PawnIO + SMU)** | `PawnIO` + `Revyra Sensors V1.2` + Windows counters | Full Ryzen/Intel CPU temperatures, package power, clocks, fans, GPU telemetry and real DXGI game FPS |
| **Mobo + GPU (AMD-safe)** | Motherboard SuperIO + GPU + Windows counters (skips Ryzen SMU) | Keeping CPU temperature/fan and GPU metrics while avoiding AMD Software: Adrenalin Edition CPU SMU conflicts |
| **Windows only (no driver)** | Unprivileged Windows APIs + DXGI/PDH GPU fallback | Zero driver / zero PawnIO polling — CPU load/clock, RAM, GPU load/VRAM, monitor Hz and network speed stay live |

## Dashboards

![Eight dashboards with simulated readings and fictional hardware](docs/layouts.png)

| Layout | What stands out |
| --- | --- |
| OLED | Pure-black ring reference with subtle hairline rail |
| Paper | Framed dot-matrix E-Ink broadsheet with 3 ruled columns |
| Sakura | Expanded twilight mountain panorama above rim-lit glass panels |
| Apex | Carbon-weave GT3 / F1 horizontal strips with green→amber→red shift bars |
| Terminal | `2fr / 1fr` retro monospace split pane with phosphor glow |
| Orbit | Glowing planetary ring dials flanked by floating numbers |
| Analog | Warm wood/brass backlit VU needle console |
| Prism | Vertical liquid load columns around a center utility stack |

Each layout remembers its colors, with **5 built-in custom color presets** (`Mint & Violet`, `Ember & Gold`, `Ice & Coral`, `Matrix & Amber`, `Crimson & Steel`) plus Windows accent sync. Desktop light and dark mode, orientation, brightness, fan speeds, refresh rate and text scale (`85%–125%`) are controlled on Windows. On the **Preview** tab, use `← / →` or `1–8` to switch layouts from the keyboard. All eight layouts apply consistent heat warnings (`≥ 75 °C` amber, `≥ 90 °C` red). Dashboard taps cannot change settings. Android system gestures remain available.

**Pixel shift** moves the dashboard by up to three CSS pixels every two minutes to reduce static exposure. It cannot prevent all burn-in. Turn off **Smooth motion** for immediate gauge and layout changes.

## Header & smart automation

- **FPS, 1% low & frame time (`ms`)** sits centered in the dedicated **bottom telemetry rail**, showing real live game **FPS, 1% low & frame time** via zero-allocation read-only Windows DXGI ETW tracing (zero DLL injection, works in borderless & fullscreen games), or the foreground monitor’s refresh rate (`Hz`) when idle. **USB latency** sits neatly on the left edge of the rail (dot turns amber if sensors stall under heavy load while Windows counters stay live).
- **Network speed** sits right-aligned on the bottom telemetry rail using the same calm `LABEL VALUE` typography as the cards. Choose **Auto (B/s)**, **KB/s**, **MB/s**, **Auto (bps)**, **Kbps**, or **Mbps**, and pin an interface or leave **Adapter** on **Auto (physical)** to skip virtual/VPN/WSL adapters.
- **Session peaks** shows `MAX` CPU/GPU temperatures inside the dials, with a toggle and **Reset peaks** button in Studio and the tray.
- **Crash freeze-frame** (toggle in **System**, on by default) holds the last reading and peak temps dimmed on your phone for 5 minutes with a `FROZEN · HH:MM:SS` banner if USB drops unexpectedly (crash, BSOD, reboot, unplug). Intentional locks (`Win + L`), pauses, and clean shutdowns sleep immediately.
- **Post-game report card** (toggle in **Telemetry**, on by default) displays a calm frosted summary overlay for 45 s after exiting a game (`Avg FPS`, `1% Low`, `Max CPU/GPU °C`, `Peak Power`, and a `GPU-bound` / `CPU-bound` / `Thermal limited` / `Balanced` verdict).
- **Idle ambient clock** (toggle in **Display**, `5–30 min` delay) dims the phone to a pure-black minimalist OLED desk clock with subtle status dot and `5 px` pixel shift while your PC is idle.
- **Auto game profile & theme** boosts polling to `0.5 s` while a game is actively rendering (relaxing to `2 s` on desktop) and can optionally switch the phone layout to a dedicated **Game layout** (debounced, without overwriting your saved desktop theme).
- **Uptime, memory pressure & top process** (optional toggle in **Telemetry**) adds a compact hairline sub-row below the rail showing PC uptime, RAM pressure (`Normal`, `Elevated`, `High`), and busiest CPU process (zero polling overhead when off).
- **Lock blank** automatically dims and sleeps the phone dashboard when Windows is locked (`Win + L`) and wakes it on unlock.
- **Studio polish** includes a dedicated **About & Updates** tab (developer links, runtime/reader info, automatic update checks), **remembered window size/position**, **Reset defaults**, synced refresh timer, and status dots on **System** (sensor repair) and **About** (update available).
- **Smart idle throttling** pauses system metric sampling and JSON serialization whenever neither a phone nor Studio is active.
- **Diagnostics** adds **Open log**, **Copy diagnostics**, and SHA-256 verified reader updates inside Studio’s System tab.

## Reading the display

- **Core group** shows the warmest reported CPU core group. A missing temperature falls back to load where available. A dash means the hardware did not report a value.
- **Power** shows the CPU and GPU readings combined, excluding the rest of the PC. Integrated graphics use CPU package power to avoid double counting.
- **Memory** shows usable RAM and dedicated VRAM. On supported integrated graphics, shared memory headroom is the shared limit minus current use.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Phone missing | Check USB authorization and the data cable. Select **Change phone**. If supplying your own ADB, set `REVYRA_ADB` to the full path of `adb.exe`. |
| Screen blank | After about 12 seconds without samples (or when Windows is locked with **Lock blank** on), the receiver dims and lets Android sleep. Unlock/reconnect and select **Relaunch display**. |
| Missing readings | Open **Inspect readings** or **Copy diagnostics**. Click **Repair full sensors** whenever a newer `Revyra Sensors` build is available (SHA-256 verified; automatically stops the active worker before replacing it). |
| AMD Software missing CPU metrics | Switch **Sensor mode** to **Mobo + GPU (AMD-safe)** (skips Ryzen SMU) or **Windows only (no driver)** (pauses PawnIO completely). |
| Phone update rejected | Android requires the same signing key for an in-place upgrade. Use the original publisher’s build. |

## Privacy and updates

Monitoring runs locally. ADB connects the selected device to a loopback WebSocket on port `8765` (with automatic fallback ports if busy). The receiver authenticates with a session token. Privileged local processes may see launch arguments. Revoke USB debugging access on devices you no longer trust.

New installations store settings and rotating logs in `%LOCALAPPDATA%\Revyra`. Upgrades reuse the original data folder. Remove device IDs, PC names and personal paths from logs or screenshots before sharing them.

Open the **About** tab (or click the version pill beside **Revyra**) to check for updates, inspect runtime details, or visit project and license links. The default repository is `batsyyxx/Revyra`. **Check automatically** runs on startup and once daily while running (opt-in, no auto-download) and sends only the repository name and app version to GitHub without sensor readings or device IDs. Only public stable releases with an installer and checksum file are offered. Quit from the tray before upgrading.

## Uninstall

Remove Revyra in Windows Installed apps and approve sensor cleanup. Revyra removes the matching PawnIO version it installed. If the driver was already present, keep it when other monitoring tools use it. Windows may request extra approval for driver cleanup or a restart before reinstalling. Saved settings, separately installed tools (`.NET 8`, `WebView2`, `ADB`) and the Android receiver can remain. Remove the receiver through Android Settings.

## License & third-party notices

**All Rights Reserved** — Copyright © 2026 [batsyyxx](https://github.com/batsyyxx). Revyra’s original source code, dashboard layouts, artwork, and branding are proprietary and may not be copied, modified, redistributed, or sold without written permission. See [LICENSE](LICENSE) for full terms.

Unmodified third-party open-source and redistributable components (`LibreHardwareMonitorLib` under MPL-2.0, `HidSharp`/`Kotlin`/`OkHttp`/`Okio` under Apache-2.0, `.NET` under MIT, and `Microsoft.Web.WebView2` SDK) remain under their own upstream licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the [licenses/](licenses/) folder for complete notices and source links.
