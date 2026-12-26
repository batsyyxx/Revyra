# Revyra third-party notices

Revyra’s original source code, dashboard layouts, artwork, and branding are **All Rights Reserved** by batsyyxx (see [LICENSE](LICENSE)).

Revyra combines its proprietary original code with the unmodified open-source and redistributable components listed below as a “Larger Work” (per MPL-2.0 Section 3.3). None of the MPL-2.0 source files have been modified; all upstream licenses remain in full force and effect.

## Unmodified libraries under MPL-2.0 (see [licenses/MPL.txt](licenses/MPL.txt))

Source code for each unmodified library is available directly from its maintainers:

- [LibreHardwareMonitorLib 0.9.6](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/tree/v0.9.6)
- [BlackSharp.Core 1.0.7](https://github.com/Blacktempel/BlackSharp)
- [DiskInfoToolkit 1.1.2](https://github.com/Blacktempel/DiskInfoToolkit)
- [RAMSPDToolkit-NDD 1.4.2](https://github.com/Blacktempel/RAMSPDToolkit)

## Libraries under Apache-2.0, MIT & other notices

- **HidSharp 2.6.4** © 2010–2025 James F. Bellinger — Apache-2.0 (see [licenses/HidSharp.txt](licenses/HidSharp.txt))
- **Mono.Posix.NETStandard 1.0.0** (transitive dependency) — MIT / LGPL terms (see [licenses/Mono.txt](licenses/Mono.txt))
- **JetBrains Kotlin stdlib 2.0.21**, **Square OkHttp 4.12.0**, **Okio JVM 3.6.0** (inside the bundled Android receiver APK) — Apache-2.0 (see [licenses/Apache.txt](licenses/Apache.txt))
- **Microsoft.Web.WebView2 SDK 1.0.2903.40** — Microsoft redistributable terms (see [licenses/WebView2-LICENSE.txt](licenses/WebView2-LICENSE.txt) and [licenses/WebView2-NOTICE.txt](licenses/WebView2-NOTICE.txt))

## Externally installed / NOT bundled in Revyra

- **Microsoft .NET 8 Desktop Runtime (x64)** — MIT (see [dotnet/runtime](https://github.com/dotnet/runtime) and [licenses/MIT.txt](licenses/MIT.txt)). Revyra V1.2+ builds are framework-dependent and do not bundle the .NET runtime; Setup downloads/installs it from Microsoft only if missing.
- **Microsoft Edge WebView2 Runtime** — Installed separately from Microsoft only if missing.
- **PawnIO signed kernel driver** — Installed separately on demand only when full hardware sensors are opted in; excluded from the Revyra package.
- **Android Platform Tools (ADB)** — Offered as an optional download from Google only if missing; excluded from the Revyra package.

## Compliance & trademarks

All third-party names, product names, and trademarks belong to their respective owners. Review upstream notices before any further redistribution.
