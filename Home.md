# razerctl wiki

razerctl controls Razer peripherals through a native macOS menu-bar app and a bundled Rust command-line tool. It provides lighting, mouse performance settings, and local keyboard shortcut and mouse button assignments without a Synapse account.

The current device profiles are **Razer Ornata V3 X** and **Razer Basilisk V3**. The published **v1.4 app is Apple Silicon only and its executable targets macOS 27.0**, despite the macOS 12+ declaration in the README and app metadata.

## Guides

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Menu-bar app](Menu-Bar-App)
- [CLI reference](CLI-Reference)
- [Lighting](Lighting)
- [Keyboard shortcuts](Keyboard-Shortcuts)
- [Mouse buttons](Mouse-Buttons)
- [Updates and privacy](Updates-and-Privacy)
- [Supported devices and platforms](Supported-Devices)
- [Troubleshooting](Troubleshooting)
- [Development](Development)

Device control is local USB HID communication. The app contacts GitHub to check for and download releases. Shortcut and mouse assignments are stored on this Mac and work across its keyboards or mice while RazerCtl runs.

Verified against [main at 2bfc008](https://github.com/adrianhurtado88/razerctl/tree/2bfc0084e7098a2cda1fa7be22eb6f0ee06a104e) and [v1.4](https://github.com/adrianhurtado88/razerctl/releases/tag/v1.4).

[Repository](https://github.com/adrianhurtado88/razerctl) · [Releases](https://github.com/adrianhurtado88/razerctl/releases) · [Issues](https://github.com/adrianhurtado88/razerctl/issues)
