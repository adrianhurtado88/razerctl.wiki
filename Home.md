# razerctl wiki

razerctl controls Razer peripherals through a native macOS menu-bar app and a bundled Rust command-line tool. It provides lighting, mouse performance settings, and local keyboard shortcut and mouse button assignments without Synapse or an account.

**Current release: [v1.6](https://github.com/adrianhurtado88/razerctl/releases/tag/v1.6).** The downloadable app requires **Apple Silicon and macOS 27 or later**. See [Supported devices and platforms](Supported-Devices) for the artifact evidence and hardware limits.

Version 1.6 adds automatic discovery and a **Detect** button, separate controls for multiple devices, 14 USB product variants, initial native Bluetooth controls for two Basilisk models, temporary Keyboard Privacy Mode, and stricter updater validation with rollback. The assignment editors and product photos introduced in v1.5 remain available.

## Get started

1. [Installation](Installation) — download v1.6 or build the tagged source and grant the permissions you need.
2. [Quick start](Quick-Start) — connect a device, discover its available controls, and make your first changes.
3. [Menu-bar app](Menu-Bar-App) — lighting, mouse performance, assignments, privacy, and the More menu.

The downloadable app requires **Apple Silicon/macOS 27+**. Hardware controls additionally need a catalogued model and connection. Local keyboard/mouse assignments can be used without a supported Razer hardware profile. Choose the route that matches your goal:

| Goal | Start here |
| --- | --- |
| Make one lighting or DPI change | [Quick start](Quick-Start) |
| Use a paired Bluetooth mouse or understand a missing control | [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth) |
| Create a local shortcut or mouse-button assignment | [Assignment editors](Quick-Start#add-an-assignment-or-use-temporary-privacy) |
| Script one exact USB device | [CLI setup and selectors](CLI-Reference#options-and-exact-targeting) |
| Resolve an error | [Symptom map](Troubleshooting#start-with-the-symptom) |
| Reproduce a release or contribute a change | [Builds and checks](Development#build-and-test-the-release-source) |

## Use razerctl

| Guide | What it covers |
| --- | --- |
| [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth) | Automatic scans, exact device identities, unknown models, pairing, and Bluetooth limits |
| [CLI reference](CLI-Reference) | All commands, JSON discovery, selectors, output, and scripting limits |
| [Lighting](Lighting) | Model-specific effects, brightness, colors, and the Basilisk V3's side-strip zones |
| [Keyboard shortcuts](Keyboard-Shortcuts) | Function keys and key combinations that send a shortcut, open an app, or open a website |
| [Mouse buttons](Mouse-Buttons) | Recording and assigning middle, side, and extra button clicks |
| [Keyboard privacy](Keyboard-Privacy) | Temporary Secure Keyboard Entry, countdown, cleanup, and limitations |
| [Updates and privacy](Updates-and-Privacy) | Release checks, signature validation, rollback, local data, and permissions |
| [Supported devices and platforms](Supported-Devices) | USB/Bluetooth profiles, capabilities, verification status, CPU, and OS requirements |
| [Troubleshooting](Troubleshooting) | Permissions, discovery, disabled controls, assignments, diagnostics, builds, and updates |
| [Development](Development) | Source layout, tests, HID/Bluetooth transport, and contribution guidance |

## Scope and evidence

USB control uses the Rust core; selected Bluetooth mice use a separate native macOS backend. Unknown devices can be listed without being configurable. The additional USB profiles and both Bluetooth paths still need physical-device verification in RazerCtl. The project's previously verified devices are Ornata V3 X (`02A2`) and Basilisk V3 (`0099`).

Assignment rules apply across Mac input devices while RazerCtl runs and are stored on this Mac. They do not rewrite onboard button mappings. The app contacts GitHub for release checks and downloads; website assignments use your normal browser.

This wiki documents **the published v1.6 tag at [`d11cd2a`](https://github.com/adrianhurtado88/razerctl/tree/d11cd2a1e317f175a563253f2482127ca979fe15)**. At verification, `main` matched this tag; later `main` changes are outside this release guide. Source links are pinned to that commit. Automated regressions verify software behavior, not physical devices, permission grants, or compatibility on other Macs.

[Repository](https://github.com/adrianhurtado88/razerctl) · [Releases](https://github.com/adrianhurtado88/razerctl/releases) · [Report an issue](https://github.com/adrianhurtado88/razerctl/issues) · [MIT license](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/LICENSE)
