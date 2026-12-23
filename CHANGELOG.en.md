# Changelog

All notable changes to Voltdeck. Nederlands: [CHANGELOG.md](CHANGELOG.md).

## 1.0.1

- **Works alongside A50 Wireless Manager:** both KA Development apps can now run at the same time. They take turns asking the ASTRO A50 (Gen 4), so neither can pick up the other's answer. When A50 Wireless Manager is busy (for example repairing firmware), Voltdeck skips that round, keeps the last value and says so calmly on the device page instead of showing an error.
- Device notes (under Diagnostics) are now written in plain language.

## 1.0.0

First release.

- **Battery levels of wireless devices** in the notification area, a quick panel and a full app: Bluetooth (including LE), Logitech receivers (HID++), ASTRO A50, SteelSeries Arctis, Xbox and PlayStation controllers and the laptop battery. Razer, HyperX Cloud Flight and Nintendo controllers are experimental. Tested on real hardware: ASTRO A50 (Gen 4), BlueBuilt mouse, X98 keyboard and soundcore P30i; the rest is built on documented protocols. See the compatibility overview.
- **Honest display:** you always see whether a level is exact, coarse (steps), estimated or last known. Voltdeck never makes up a percentage.
- **Tray:** one icon or one per device, five styles (device with a small battery, symbol, ring, cell, number), a style of its own per device with a symbol that matches the device (keyboard, mouse, headset, headphones, earbuds, controller, trackpad, stylus …), colored by status or plain; recovers after Explorer restarts.
- **Quick panel** by the taskbar in five layouts, a **mini dashboard** with a shortcut (nothing is injected into games) and **desktop widgets**.
- **Notifications** for low and critical, with a margin against flapping, cooldown, reminders, quiet hours, Windows focus and game mode. No notifications about stale values of devices that are switched off.
- **History** with gaps where Voltdeck wasn't running, timeline, comparison, export (CSV/JSON), backup and restore.
- **Insights:** when a device runs out, run time per charge and the charge queue.
- **Setups** ("Ready to game/work") that show whether all your devices are charged.
- **Compatibility overview** stating for each model how support was established.
- Themes Midnight, Obsidian, Frost, Ember and System; Dutch and English.
- Start with Windows (respects Startup apps), one instance per user.
- **Updates:** only when signed by KA Development, a daily check (even with no window open) with a notification, and optional automatic installs. Uninstalling also removes autostart and Windows' notification-area and notification settings.
- Everything stays on your PC: no account, no tracking. The only network connection is the optional update check.
