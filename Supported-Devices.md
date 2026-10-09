# Supported devices and platforms

## USB catalog in v1.6

All USB profiles use Razer vendor ID `1532` and an exact USB product/interface/usage-page/usage match. Their normal transaction ID is `1F`; USB Basilisk V3 Wave is the documented `3F` exception. The catalog contains **14 product variants**:

| Model | Product IDs (hex) | Control interface | Usage page:usage | Profile controls |
| --- | --- | --- | --- | --- |
| Ornata V3 X | `0294`, `02A2` | 2 | `0001:0002` | Spectrum/Breath/Static/Off, brightness |
| Ornata V3 | `028F`, `02A1` | 2 | `0001:0002` | Above plus Wave |
| Ornata V3 TKL | `02A3` | 2 | `0001:0002` | Above plus Wave |
| Huntsman V2 TKL | `026B` | 3 | `000C:0001` | Above plus Wave |
| Huntsman V2 | `026C` | 3 | `000C:0001` | Above plus Wave |
| Basilisk V3 | `0099` | 3 | `000C:0001` | Lighting, 11 side-strip zones, DPI/stages, polling, wheel modes |
| Viper V2 Pro wired / USB receiver | `00A5` / `00A6` | 0 | `0001:0002` | DPI/stages, 125/500/1000 Hz polling; no lighting/wheel controls |
| DeathAdder V3 Pro wired / USB receiver | `00B6`, `00C2` / `00B7`, `00C3` | 0 | `0001:0002` | DPI/stages, 125/500/1000 Hz polling; no lighting/wheel controls |

**Prior physical verification in this project covers Ornata V3 X (`02A2`) and Basilisk V3 (`0099`).** Added variants use upstream protocol evidence and automated checks, but require physical-device verification. Receiver paths are USB control, not native Bluetooth. A model name alone is insufficient when the product/interface differs.

Multiple exact supported control paths can be addressed independently, including identical models. Unknown devices remain visible without configuration; detection does not imply universal Razer support. Hubs, real reconnect timing, and multiple physical units require their own checks. See [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

## Performance and lighting limits

| Capability | USB Basilisk V3 | USB Viper V2 Pro / DeathAdder V3 Pro |
| --- | --- | --- |
| DPI | 100–26000 | 100–30000 |
| Separate X/Y DPI | CLI | CLI |
| Stage programming | 2–5 symmetric stages, active index 1-based | Same |
| Polling | 125 / 500 / 1000 Hz | Same; higher modes not implemented |
| Wheel mode | Tactile/free-spin | Not exposed |
| Lighting | Spectrum/Wave/Static/Off plus static custom frame | None |

Both DPI axes and all stage values are validated against the model's bounds before writes. Controls also depend on valid read-back in the GUI. Unsupported/invalid settings are omitted instead of invented.

Keyboard profiles offer whole-device effects and brightness, not per-key editing. USB Basilisk V3 has 13 physical RGB zones; custom-frame `zones`/`rainbow` cover 11 side-strip zones, with logo/wheel LED targets separately. Its Wave command uses transaction ID `3F`. See [Lighting](Lighting).

## Initial Bluetooth profiles

The **menu-bar app**, through a separate CoreBluetooth backend, supports these initial paths:

| Model | Bluetooth company ID:product ID | DPI | Other controls |
| --- | --- | --- | --- |
| Basilisk V3 X HyperSpeed | `068E:00BA` | 100–18000 | Brightness and Static color |
| Basilisk V3 Pro | `068E:00AC` | 100–30000 | Brightness and Static color, subject to zone/profile-bank read requirements |

Both are physically unverified in RazerCtl. Pair/connect through macOS first and allow Bluetooth access. Exact known name aliases and the vendor service identify profiles. No nearby unpaired-device scanning, Bluetooth CLI control, polling/wheel controls, battery display, profile-bank switching, or Bluetooth keyboard lighting is implemented. See [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

USB Basilisk V3, Bluetooth Basilisk V3 Pro, and Bluetooth Basilisk V3 X HyperSpeed are distinct profiles. The latter two have no USB control profiles in v1.6. A different connection mode or a similar model name does not inherit another row's controls.

## Release history and scope

| Release | Added or documented behavior |
| --- | --- |
| v1.4 | Original USB lighting/performance app, Rust CLI, release checks/updater |
| v1.5 | Keyboard shortcut editor, mouse button editor, product photos |
| v1.6 | Discovery/Detect, exact per-device targeting, broader USB catalog, initial Bluetooth backend, temporary privacy, read-dependent controls, DPI/stage fixes, stricter updater validation/rollback, input-editor recovery fixes |

Assignment editors operate across Mac keyboards/mice independently of hardware profiles. They provide local actions, not onboard remapping or multi-step macros. Physical button-event behavior still needs checking on each mouse.

This wiki describes the v1.6 tag at `d11cd2a`. `main` matched that tag when checked; future unreleased changes should be evaluated separately.

## macOS and CPU requirements

The published **v1.6 download is Apple Silicon / macOS 27+**, as the README states. The artifact's executable metadata is stricter than its plist's unchanged `LSMinimumSystemVersion=12.0`:

| v1.6 executable | Architecture | Mach-O minimum OS |
| --- | --- | --- |
| `Contents/MacOS/RazerCtl` | arm64 | macOS 27.0 |
| `Contents/MacOS/razerctl-core` | arm64 | macOS 11.0 |

These fields were inspected directly in the public v1.6 ZIP. The GUI minimum governs the app; the core's load command alone does not establish tested macOS 11 compatibility. The earlier v1.4/v1.5 artifacts had the same architecture and deployment-target values.

For an installed copy:

```sh
file /Applications/RazerCtl.app/Contents/MacOS/RazerCtl
file /Applications/RazerCtl.app/Contents/MacOS/razerctl-core
otool -l /Applications/RazerCtl.app/Contents/MacOS/RazerCtl
```

Look for `LC_BUILD_VERSION` and `minos`. The build script sets no explicit Swift deployment target or universal-binary step. Source builds use the local Mac's toolchain and architecture; Intel and older macOS builds remain unverified. The GUI is macOS-specific, and Linux/Windows CLI use is not documented or verified by this project.

## Permissions and persistence

USB keyboard controls require Input Monitoring; USB mouse hardware controls do not have that documented keyboard gate. Native Bluetooth requires Bluetooth access. Sending shortcuts and intercepting mouse assignments require Accessibility. See [Installation](Installation).

USB `stages` programs onboard stage settings. Action rules are local UserDefaults and need the app running. Temporary privacy is not saved across launches. Do not assume all lighting/performance settings survive disconnects, resets, or transfer to another computer without testing.

[Home](Home) · [Installation](Installation) · [CLI reference](CLI-Reference) · [Development](Development)

Sources: [USB profiles](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/devices.rs), [detection and verification boundaries](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/docs/DEVICE-DETECTION.md), [hardware notes](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/docs/DEVNOTES.md), and [v1.6 release](https://github.com/adrianhurtado88/razerctl/releases/tag/v1.6).
