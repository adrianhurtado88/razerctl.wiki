# Quick start

Follow [Installation](Installation) first. This guide describes v1.6; its downloadable app requires Apple Silicon and macOS 27 or later.

## Discover and control a device

1. Connect a [catalogued USB device](Supported-Devices) by cable or its supported USB receiver. For a supported Bluetooth mouse, pair and connect it in macOS Bluetooth settings first.
2. Open RazerCtl and click its keyboard-shaped menu-bar icon. It runs without a Dock icon.
3. Allow **Input Monitoring** for keyboard hardware controls or **Bluetooth** for the native Bluetooth backend when needed. USB mouse hardware controls do not require the keyboard's Input Monitoring grant.
4. Click **Detect** if the device or its settings have not appeared. Each device section shows its connection type and available controls; an unsupported-model message means discovery succeeded but configuration is unavailable.
5. For a lighting-capable device, select **Static**, choose a color, and adjust **Brightness** if its read-back succeeded. Pointer dragging commits the slider value on release.
6. Expand **Mouse performance** for available DPI and other controls. USB Basilisk V3 offers 125/500/1000 Hz polling and free-spin/tactile scrolling. The initial Bluetooth paths offer DPI, brightness, and Static color.

Inventory checks run every three seconds; setting reads run when inventory changes, at launch, on panel open, on Detect, and after app commands. Detection does not change settings. For an external setting change, click Detect to read it again. Effects initially show **Choose**, because the current effect cannot be queried; selecting an effect applies it. Brightness updates from successful real reads.

[Device discovery and Bluetooth](Device-Discovery-and-Bluetooth) explains unknown models, multiple identical devices, and Bluetooth limitations. New profiles still need physical verification.

## Try the CLI

The Rust CLI controls **USB**, including supported USB receivers. It does not provide the app's native Bluetooth controls. Set its path for your installation:

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
"$CLI" list
"$CLI" inventory
"$CLI" detect
"$CLI" info
"$CLI" status
```

Choose a supported USB entry's `id` from the `detect` JSON. Copy it exactly; the placeholder below must be replaced with your own value:

```sh
DEVICE_ID='paste-the-supported-USB-device-id-from-detect'
"$CLI" info --id "$DEVICE_ID"
"$CLI" status --id "$DEVICE_ID"
```

For a connected Ornata V3 X, set `DEVICE_ID` to that keyboard's ID before running:

```sh
"$CLI" effect static 00FF88 --id "$DEVICE_ID"
"$CLI" brightness 40 --id "$DEVICE_ID"
```

For a USB Basilisk V3, change `DEVICE_ID` to that mouse's ID first:

```sh
"$CLI" dpi 1600 --id "$DEVICE_ID"
"$CLI" poll 1000 --id "$DEVICE_ID"
"$CLI" scroll free --id "$DEVICE_ID"
"$CLI" rainbow 11 --id "$DEVICE_ID"
```

Without `--id`, ordinary commands can affect several devices. `--dev mouse` or `--dev keyboard` restricts the opened device kind, but does not select one unit. Mouse-only hardware features vary by model. See [CLI reference](CLI-Reference) before applying a command across devices.

## Add an assignment or use temporary privacy

Open **More → Keyboard Shortcuts…**, add an assignment, record F6 or another valid trigger, choose **Open an app**, select an installed application, and save. See [Keyboard shortcuts](Keyboard-Shortcuts).

Open **More → Mouse Buttons…**, allow Accessibility, add an assignment, record a side button, choose an action, and save. See [Mouse buttons](Mouse-Buttons). These rules apply across Mac input devices while RazerCtl runs.

Under a supported keyboard, **Secure Keyboard Entry** requests temporary keyboard privacy for up to ten minutes. Read [Keyboard privacy](Keyboard-Privacy) before using it: the receiving app can still read and save input, and secure input can interfere with shortcuts and other input tools.

[Home](Home) · [Menu-bar app](Menu-Bar-App) · [Troubleshooting](Troubleshooting)
