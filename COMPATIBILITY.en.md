# Compatibility

[Nederlands](COMPATIBILITY.md)

Which devices Voltdeck recognises and how certain that is. This list is generated from the same database that ships in the app.

Updated: 2026-12-18 · 44 devices

## What the statuses mean

- **Verified on hardware**: Tested by KA Development with the actual device.
- **Implemented**: Code is in place and tested against protocol data, not yet on this exact model.
- **Protocol supported**: Uses a standard Windows or Bluetooth battery report that this model is known to send.
- **Experimental**: Works in some setups. Turn on experimental sources in Settings to try it.
- **Planned**: On the list, not yet supported.
- **Not supported**: This device does not share its battery level with Windows.

## Verified on hardware (4)

| Brand | Device | Type | Connection | Battery | Limitations |
|---|---|---|---|---|---|
| Anker soundcore | Anker soundcore P30i | Earbuds | Bluetooth | exact percentage | Windows reports one value for both earbuds (hands-free profile). Separate left/right/case levels need Anker's own app protocol, which Voltdeck does not use. |
| ASTRO Gaming | ASTRO A50 Wireless (Gen 4) | Headset | Wireless receiver | exact percentage | The base station must be in PC mode. In console mode it appears as 9886:002B without a data interface. |
| BlueBuilt | BlueBuilt Mouse (Bluetooth) | Mouse | Bluetooth LE, Wireless receiver | exact percentage | Battery is available over Bluetooth only. Through the 2.4 GHz receiver (145F:034D) the level is not available; that receiver uses an undocumented protocol. |
| Generic | X98 BT5.0 tri-mode keyboard | Keyboard | Bluetooth LE, Wireless receiver | exact percentage | Battery is available over Bluetooth only, not through its 2.4 GHz receiver. |

## Implemented (11)

| Brand | Device | Type | Connection | Battery | Limitations |
|---|---|---|---|---|---|
| ASTRO Gaming | Logitech G ASTRO A50 (Gen 5) | Headset | Wireless receiver | exact percentage | – |
| Logitech | Logitech Bolt devices | Other | Wireless receiver | exact percentage | Up to six paired devices per receiver. |
| Logitech | Logitech G LIGHTSPEED devices | Other | Wireless receiver | exact percentage | Mice, keyboards and headsets with HID++ 2.0 battery features (0x1004, 0x1000 or 0x1001). Voltage-only devices are shown as estimates. The device name comes from the device itself. |
| Logitech | Logitech Unifying devices | Other | Wireless receiver | exact percentage | HID++ 2.0 devices. Very old HID++ 1.0 devices are not read yet. |
| Microsoft | Xbox Elite Wireless Controller Series 2 | Controller | USB, Wireless receiver, Bluetooth LE | exact percentage | – |
| Microsoft | Xbox Wireless Controller | Controller | USB, Wireless receiver, Bluetooth LE | exact percentage | Uses Windows.Gaming.Input; when Windows does not provide capacity, Voltdeck falls back to XInput levels. |
| Sony | Sony DualSense Edge Wireless Controller | Controller | USB, Bluetooth | coarse steps | 10% steps, shown as estimates. |
| Sony | Sony DualSense Wireless Controller | Controller | USB, Bluetooth | coarse steps | The controller reports in 10% steps; Voltdeck shows them as estimates (≈). Over Bluetooth the full report appears after Windows or another app requested it. |
| Sony | Sony DualShock 4 | Controller | USB, Bluetooth, Wireless receiver | coarse steps | 10% steps, shown as estimates. |
| SteelSeries | SteelSeries Arctis 7 | Headset | Wireless receiver | exact percentage | Includes Arctis 7 (2019) and Arctis Pro Wireless (2019) variants with the same protocol. Charging state is not reported. |
| SteelSeries | SteelSeries Arctis Nova Pro Wireless | Headset | Wireless receiver | coarse steps | The base station reports eight steps; Voltdeck shows the level, not a percentage. |

## Protocol supported (4)

| Brand | Device | Type | Connection | Battery | Limitations |
|---|---|---|---|---|---|
| Generic | Bluetooth headset or earbuds (hands-free battery) | Headset | Bluetooth | exact percentage | Windows receives one value for the whole device through the hands-free profile, usually in 10% steps. Separate left/right/case levels are not available this way. |
| Generic | Bluetooth LE device with Battery Service | Other | Bluetooth LE | exact percentage | Works for paired devices that expose the standard Battery Service (0x180F); Windows reads the value, so Voltdeck never wakes the device. Charging state is not part of this service. |
| Generic | Laptop battery | Laptop | Built in | exact percentage | Shown only when enabled in Settings. 'Plugged in, not charging' is shown when a charge limit is active. |
| Generic | XInput controller | Controller | USB, Wireless receiver, Bluetooth LE | coarse steps | XInput only reports empty, low, medium or full. Voltdeck shows the level, never a made-up percentage. |

## Experimental (13)

| Brand | Device | Type | Connection | Battery | Limitations |
|---|---|---|---|---|---|
| HyperX | HyperX Cloud Flight | Headset | Wireless receiver | estimated from voltage | The headset reports a voltage; Voltdeck shows an estimate (≈). |
| Nintendo | Nintendo Joy-Con | Controller | Bluetooth | coarse steps | Same as the Pro Controller: listen-only. |
| Nintendo | Nintendo Switch Pro Controller | Controller | USB, Bluetooth | coarse steps | Voltdeck only listens. The level appears when another app (for example Steam) has switched the controller to its full report mode; Voltdeck does not send commands to it. |
| Razer | Razer Basilisk Ultimate | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |
| Razer | Razer Basilisk V3 Pro | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |
| Razer | Razer DeathAdder V2 Pro | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |
| Razer | Razer DeathAdder V3 Pro | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |
| Razer | Razer DeathAdder V4 Pro | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |
| Razer | Razer Naga Pro | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |
| Razer | Razer Viper Ultimate | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |
| Razer | Razer Viper V2 Pro | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |
| Razer | Razer Viper V3 Pro | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |
| Razer | Razer Viper V4 Pro | Mouse | USB, Wireless receiver | exact percentage | Experimental: the transaction ID differs per generation and is tried in order. Razer Synapse may answer first; then Voltdeck simply tries again later. |

## Planned (9)

| Brand | Device | Type | Connection | Battery | Limitations |
|---|---|---|---|---|---|
| Apple | Apple AirPods | Earbuds | Bluetooth | coarse steps | Separate left/right/case levels come from nearby Bluetooth advertisements, which can also come from other people's AirPods. Planned as an opt-in feature. |
| Apple | Apple Magic Keyboard | Keyboard | Bluetooth | exact percentage | – |
| Apple | Apple Magic Mouse | Mouse | Bluetooth | exact percentage | Usually needs a third-party driver on Windows. |
| Apple | Apple Magic Trackpad | Trackpad | Bluetooth | exact percentage | – |
| Corsair | Corsair VOID WIRELESS v2 | Headset | Wireless receiver | exact percentage | Needs an extra wake-up command before it answers; under review. |
| HyperX | HyperX Cloud Alpha Wireless | Headset | Wireless receiver | exact percentage | – |
| HyperX | HyperX Cloud II Wireless | Headset | Wireless receiver | exact percentage | – |
| Logitech | Logitech G PRO X 2 LIGHTSPEED | Headset | Wireless receiver, Bluetooth | exact percentage | Uses a newer protocol than other Logitech devices. |
| SteelSeries | SteelSeries Arctis 9 | Headset | Wireless receiver, Bluetooth | coarse steps | – |

## Not supported (3)

| Brand | Device | Type | Connection | Battery | Limitations |
|---|---|---|---|---|---|
| 8BitDo | 8BitDo controllers in D-input mode | Controller | Wireless receiver, Bluetooth | no battery report | No documented battery protocol in D-input mode. Switch the controller to X-input mode to see its level through XInput. |
| Trust | 2.4 GHz receiver 145F:034D (BlueBuilt/Trust) | Other | Wireless receiver | no battery report | No public protocol for battery level. Pair the mouse over Bluetooth to see its battery. |
| Xenta | 2.4 GHz receiver 1D57:FA60 | Other | Wireless receiver | no battery report | No public protocol for battery level. Use the device over Bluetooth to see its battery. |

Is your device missing? Ask for it with a [device request](https://github.com/KA-Development-NL/voltdeck-public/issues/new?template=device_request.yml).
