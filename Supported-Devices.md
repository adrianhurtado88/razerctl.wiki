# Supported devices and platforms

## Device profiles

The current source recognizes only these two USB product IDs under Razer vendor ID `1532`:

| Model | USB VID:PID | Control interface | HID usage page:usage | Features |
| --- | --- | --- | --- | --- |
| Razer Ornata V3 X | `1532:02A2` | 2 | `0001:0002` | Single-zone lighting and brightness |
| Razer Basilisk V3 | `1532:0099` | 3 | `000C:0001` | DPI, DPI stages, polling rate, scroll mode, lighting, and brightness |

Both profiles use transaction ID `1F`; mouse Wave uses the special `3F` transaction ID. A profile matches the exact interface/usage tuple, not simply any HID collection with the same product ID.

The project README and development notes record live verification of these models' core controls. Other Razer models, wireless variants, similarly named products, hubs, and multiple units of the same model are not established as supported by that evidence. Another device is not automatically supported because it speaks a related protocol. See [Development](Development) for adding profiles carefully.

## Capabilities and limits

| Capability | Ornata V3 X | Basilisk V3 |
| --- | --- | --- |
| Firmware query | Yes | Yes |
| Brightness | Backlight, raw 0–255 read-back | Writes all/logo/wheel; normal status reads wheel brightness |
| Spectrum / Static / Off | Yes | Yes |
| Breath / single-color Breath | Yes | No |
| Wave | No | Yes |
| Per-zone static colors | No: one backlight zone | 11 side-strip zones; logo and wheel have separate LED targets |
| DPI | Not applicable | Documented hardware range 100–26000; separate X/Y through CLI |
| Onboard DPI stage list | Not applicable | 2–5 stages through CLI |
| Polling rate | Not exposed | 125 / 500 / 1000 Hz |
| Scroll-wheel mode | Not applicable | Tactile or free-spin |

The Basilisk has 13 physical RGB zones, but `zones`/`rainbow` use its 11-zone side-strip custom frame. The Ornata does not support per-key colors. Supported effects are based on recorded device behavior; protocol constructors can encode effects that these devices refuse.

## Current release versus current source

| Feature | Older v1.4 tag | Published v1.5 / main at `0bcd6ee` |
| --- | --- | --- |
| Device lighting and mouse performance | Included | Included |
| Rust CLI | Included | Included |
| Release checking/updater | Included | Included |
| Keyboard shortcut editor | Absent | Included |
| Mouse button editor | Absent | Included |
| Device product photos | Absent | Included |
| Embedded app version | 1.4 | 1.5 |

The editors operate across Mac keyboards and mice through macOS APIs, so they can be used independently of the two Razer USB profiles in v1.5 or a current source build. Physical button-event behavior still requires checking on each mouse.

## macOS and CPU architecture

The current README correctly specifies Apple Silicon and macOS 27+ for v1.5. `Info.plist` still declares `LSMinimumSystemVersion=12.0`. **The downloadable v1.5 artifact has stricter executable metadata:**

| v1.5 executable | Architecture | Mach-O minimum OS |
| --- | --- | --- |
| `Contents/MacOS/RazerCtl` | arm64 | macOS 27.0 |
| `Contents/MacOS/razerctl-core` | arm64 | macOS 11.0 |

These values come from `file` and the `LC_BUILD_VERSION` load command in the public v1.5 release ZIP; the older v1.4 ZIP has the same architecture and minimum-OS values. The GUI's minimum governs running the app bundle, so do not rely on its plist's older declaration. The core's 11.0 load command alone is not proof that it was tested on macOS 11 or that every dependency works there.

For an installed copy you can inspect the same fields:

```sh
file /Applications/RazerCtl.app/Contents/MacOS/RazerCtl
file /Applications/RazerCtl.app/Contents/MacOS/razerctl-core
otool -l /Applications/RazerCtl.app/Contents/MacOS/RazerCtl
```

Look for `LC_BUILD_VERSION` and `minos` in the last output. The Swift build script supplies no explicit deployment target, and neither the script nor the release provides a universal binary. Source builds use the local Mac's architecture and toolchain; Intel and earlier macOS configurations require their own build and verification. The native GUI is macOS-specific. Linux and Windows are not documented or verified platforms for this project's CLI/transport.

## Permissions and persistence

The Ornata control collection requires Input Monitoring in the GUI context. Mouse core controls use the consumer-control collection without that documented gate. Sending shortcuts and intercepting mouse-button events require Accessibility. See [Installation](Installation).

The DPI-stage command programs onboard stages. Keyboard and mouse action rules live in this Mac's UserDefaults and need the app running. Do not assume all lighting or performance settings survive disconnects, resets, or movement to another computer without testing the device.

[Home](Home) · [Installation](Installation) · [Lighting](Lighting) · [Development](Development)

Sources: [device profiles and transport](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/src/devices.rs), [hardware notes](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/docs/DEVNOTES.md), [v1.5 source](https://github.com/adrianhurtado88/razerctl/tree/v1.5), and the [v1.5 release artifact](https://github.com/adrianhurtado88/razerctl/releases/tag/v1.5).
