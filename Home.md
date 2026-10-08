# razerctl wiki

razerctl controls Razer peripherals through a native macOS menu-bar app and a bundled Rust command-line tool. It provides lighting, mouse performance settings, and local keyboard shortcut and mouse button assignments without a Synapse account.

The current device profiles are **Razer Ornata V3 X** and **Razer Basilisk V3**. See [Supported devices and platforms](Supported-Devices) before installing: the published **v1.5 app is Apple Silicon only and its executable targets macOS 27.0**. Its app metadata still declares 12.0; the README now documents the actual release requirement.

**Current release:** v1.5 includes the keyboard shortcut editor, mouse button editor, and product photos. Upgrade from v1.4 to use these features, or build current `main`.

## Get started

1. [Installation](Installation) — download v1.5 or build from source, then grant the permissions you need.
2. [Quick start](Quick-Start) — connect your devices and make your first changes.
3. [Menu-bar app](Menu-Bar-App) — lighting controls, mouse performance, and the More menu.

## Use razerctl

| Guide | What it covers |
| --- | --- |
| [CLI reference](CLI-Reference) | Every implemented command, options, output, and scripting limits |
| [Lighting](Lighting) | Effects, brightness, colors, and the Basilisk's side-strip zones |
| [Keyboard shortcuts](Keyboard-Shortcuts) | Function keys and key combinations that send a shortcut, open an app, or open a website |
| [Mouse buttons](Mouse-Buttons) | Recording and assigning middle, side, and extra button clicks |
| [Updates and privacy](Updates-and-Privacy) | Release checks, updater behavior, local storage, and permissions |
| [Supported devices and platforms](Supported-Devices) | USB IDs, capabilities, architecture, and operating-system constraints |
| [Troubleshooting](Troubleshooting) | Permissions, detection, command errors, logs, build issues, and updates |
| [Development](Development) | Source layout, builds, regressions, HID transport, and contribution guidance |

## Scope and evidence

Device control is local USB HID communication. The app contacts GitHub to check for and download releases; opening a website assignment uses your normal browser. Shortcut and mouse assignments are stored on this Mac and work across its keyboards or mice while RazerCtl runs. They do not rewrite device firmware mappings.

This wiki was checked against [main at `0bcd6ee`](https://github.com/adrianhurtado88/razerctl/tree/0bcd6ee0fad3ada19701263cf244b19ac4647802) and the [v1.5 release](https://github.com/adrianhurtado88/razerctl/releases/tag/v1.5). The project's hardware verification is recorded in its [development notes](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/docs/DEVNOTES.md); automated regressions do not substitute for checking physical buttons, permission grants, or other Mac configurations.

[Repository](https://github.com/adrianhurtado88/razerctl) · [Releases](https://github.com/adrianhurtado88/razerctl/releases) · [Report an issue](https://github.com/adrianhurtado88/razerctl/issues) · [MIT license](https://github.com/adrianhurtado88/razerctl/blob/main/LICENSE)
