# Voltdeck

**The battery of all your wireless devices, at a glance.** Voltdeck shows the level of your mouse,
keyboard, headset, earbuds and controllers in the Windows notification area, warns you in time
and keeps an honest history. Made by **KA Development**.

Nederlands: [README.md](README.md)

![Voltdeck overview with sample devices](screenshots/overview-en.png)

<p>
  <img src="screenshots/panel-en.png" alt="Quick panel next to the taskbar" width="384">
  <img src="screenshots/device-en.png" alt="Device details with history" width="440">
</p>

<sub>Screenshots from the app's demo mode.</sub>

## Download

Download the latest `Voltdeck_x.y.z_x64-setup.exe` from
[Releases](https://github.com/KA-Development-NL/voltdeck-public/releases/latest).

- Windows 10 or 11, 64-bit (x64). Tested on Windows 11; Windows 10 and ARM64 have not been tested yet. WebView2 is part of Windows 11; on Windows 10 the installer
  fetches it if needed.
- Installs for your user account only; no administrator rights needed.
- Windows SmartScreen may warn the first time because Voltdeck is new. Only download Voltdeck
  here and check the checksum:

```powershell
Get-FileHash .\Voltdeck_1.0.0_x64-setup.exe -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` in the same release.

## What it does

- Battery levels in the notification area: one icon or one per device, in five styles, with an icon of its own per device (for example a small keyboard with a battery).
- A quick panel by the taskbar, a mini dashboard with a shortcut and desktop widgets.
- Notifications for low and critical, without repeats, with quiet hours and a game mode.
- History with charts, insights (when will it run out?) and "Ready to game/work".
- **Honest:** you always see whether a value is exact, coarse, estimated or last known.

Which devices work, and how that was established, is listed in the app under **Compatibility** and in
[COMPATIBILITY.en.md](COMPATIBILITY.en.md).
Missing your device? [Request it](https://github.com/KA-Development-NL/voltdeck-public/issues/new?template=device_request.yml).

## Updates

Voltdeck can check for updates itself (configurable). An update is only installed when it is
signed by KA Development. By default you install an update yourself with one click; if you want
Voltdeck to do it for you, turn on **Install updates automatically**.

## Privacy

No account, no tracking, no ads. Everything stays on your PC. The only network connection is the
optional update check against this repository.

## Help and reports

- [Report a problem](https://github.com/KA-Development-NL/voltdeck-public/issues/new?template=bug_report.yml)
  (attach the diagnostics export from Help › Diagnostics if you can; it contains no serial numbers
  or user name).
- [Suggest an idea](https://github.com/KA-Development-NL/voltdeck-public/issues/new?template=feature_request.yml)
- Security issue: see [SECURITY.md](SECURITY.md).

What changed per version: [CHANGELOG.en.md](CHANGELOG.en.md).

---

Voltdeck's source code is not public. This repository only contains information and releases.
Brand and product names are trademarks of their owners; Voltdeck is not affiliated with them.

© 2026 KA Development. All rights reserved.
