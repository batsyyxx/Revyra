# Revyra release checklist

## Before building

- Keep the Android signing key and password outside the checkout. Use the same key for upgrades.
- Check the version in the Windows project and installer. Verify the default repository in host/Updates.cs before publishing a fork. Leave automatic checks opt-in.
- Review third-party sources and redistribution terms. Check the exported tree and history for private settings, serial numbers, credentials and personal author metadata.
- In PowerShell 7 run the build from the README. For publication provide a trusted publisher certificate through -SigningThumbprint. Omit -LocalTestSignature. Signing the sensor reader, Windows host and installer requires a timestamp.
- With Python, Pillow, Playwright and its Chromium browser installed, run `python tests/preview.py` from the project root after building. Inspect builds/studio.png, themes.png, ports.png and palettes.png. The screenshots use synthetic data.

## Test matrix

- In a disposable Windows x64 environment without existing dependencies, install interactively and approve the signed prerequisites. Check the tray, startup entry, WebView2, USB authorization, sensor reader and phone receiver. Confirm the reader remains available after sign-in.
- Repeat on a laptop with Intel integrated graphics and another Android phone. Compare load and shared memory with Task Manager. Confirm missing values are labelled and package power is counted once.
- Disconnect and reconnect the cable three times, including a period longer than 12 seconds. Verify the same phone wakes and displays fresh readings. Test shutdown both with and without standby USB power.
- Run tests/measure.ps1 -seconds 3600 in tray mode. Compare private memory before and after, inspect logs and check live sensors. Record device battery use separately under controlled power and brightness conditions. USB charging masks battery drain.
- Exit from the tray and uninstall interactively. Check shortcuts, startup entry, reader task and installed files. Verify cleanup of a Revyra-installed driver on a disposable machine and retention of a pre-existing driver when declined. Check the separately installed Android receiver and saved settings independently.

## Verify a release download

Download Revyra-Setup-x64.exe and SHA256SUMS.txt into the same directory. From a trusted checkout run the following in PowerShell.

~~~powershell
./tests/verify-release.ps1 -Directory "$HOME/Downloads"
~~~

Compare the displayed publisher with the expected publisher before running Setup. A hash from the same download source alone cannot establish publisher identity. The LocalTest switch is for private testing only.

Publish the exact verified files together under a matching stable version tag. Test the in-app check from an older version and the current version. The app opens the release page and never installs an update automatically.
