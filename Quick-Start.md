# Quick start

Follow [Installation](Installation) first. This guide describes v1.6; its downloadable app requires Apple Silicon and macOS 27 or later.

If you only want local keyboard shortcuts or mouse-button assignments, you can go straight to [Add an assignment](#add-an-assignment-or-use-temporary-privacy). Those editors work without a supported Razer hardware profile; installing this GUI still requires a compatible Mac/build.

## Discover and control a device

1. Connect a [catalogued USB device](Supported-Devices) by cable or its supported USB receiver. For a supported Bluetooth mouse, pair and connect it in macOS Bluetooth settings first.
2. Open RazerCtl and click its keyboard-shaped menu-bar icon. It runs without a Dock icon.
3. Allow **Input Monitoring** for keyboard hardware controls or **Bluetooth** for the native Bluetooth backend when needed. USB mouse hardware controls do not require the keyboard's Input Monitoring grant.
4. Click **Detect** if the device or its settings have not appeared. Each device section shows its connection type and available controls; an unsupported-model message means discovery succeeded but configuration is unavailable.
5. For a lighting-capable device, select **Static** to apply the current picker color, then choose your preferred color. Adjust **Brightness** if its read-back succeeded; pointer dragging commits on release. Check the physical device to confirm the effect.
6. Expand **Mouse performance** for available DPI and other controls. USB Basilisk V3 offers 125/500/1000 Hz polling and free-spin/tactile scrolling. The initial Bluetooth paths offer DPI, brightness, and Static color.

Inventory checks run every three seconds; setting reads run when inventory changes, at launch, on panel open, on Detect, and after app commands. Detection does not change settings. For an external setting change, click Detect to read it again. Effects initially show **Choose**, because the current effect cannot be queried; selecting an effect applies it. Brightness updates from successful real reads.

[Device discovery and Bluetooth](Device-Discovery-and-Bluetooth) explains unknown models, multiple identical devices, and Bluetooth limitations. New profiles still need physical verification.

## Optional: use the USB CLI

The Rust CLI controls **USB**, including supported USB receivers. It does not provide the app's native Bluetooth controls. Before these examples, choose **More → Quit RazerCtl** and avoid other device controllers so separate processes do not compete for USB communication. Run CLI commands one at a time; relaunch the GUI afterward when you want its panel and local assignments.

Direct CLI execution uses the launching terminal's permission context; the GUI's grant does not establish Terminal permission. See [permission setup](Installation#grant-permissions-for-the-features-you-use), especially for keyboard controls.

Set the CLI path for your installation:

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
"$CLI"
"$CLI" detect
```

The first command prints usage; `detect` returns a `devices` array. Choose an entry with `transport: "usb"`, `supported: true`, readable settings, and no open error. Compare its name/product ID with your device, then copy the full `id`. Detection success alone does not establish healthy controls.

```sh
KEYBOARD_ID='paste-your-supported-USB-keyboard-id-here'
"$CLI" info --id "$KEYBOARD_ID"
"$CLI" effect static 00FF88 --id "$KEYBOARD_ID"
"$CLI" brightness 40 --id "$KEYBOARD_ID"
"$CLI" status --id "$KEYBOARD_ID"
```

That block is for a lighting keyboard such as Ornata V3 X. Replace the placeholder first. The last command reads brightness as a raw 0–255 byte; 40% becomes 102. The effect itself cannot be queried, so confirm its color visually.

Alternatively, start with one DPI change on USB Basilisk V3:

```sh
BASILISK_ID='paste-your-USB-Basilisk-V3-id-here'
"$CLI" info --id "$BASILISK_ID"
"$CLI" dpi 1600 --id "$BASILISK_ID"
"$CLI" status --id "$BASILISK_ID"
```

The second block is for a **USB Basilisk V3 (`1532:0099`)**. Successful read-back should include `dpi=1600` and `dpi_y=1600`. If those keys are missing, rerun the CLI's `detect` command and inspect the result rather than treating an exit code of 0 as proof. Polling, wheel, and zone examples are in [CLI reference](CLI-Reference) and [Lighting](Lighting).

Without `--id`, ordinary commands can affect several devices. `--dev mouse` or `--dev keyboard` selects a kind, not one unit. See [CLI reference](CLI-Reference) before expanding these examples into a script.

## Add an assignment or use temporary privacy

Open **More → Keyboard Shortcuts…**, add an assignment, record F6 or another valid trigger, choose **Open an app**, select an installed application, and save. See [Keyboard shortcuts](Keyboard-Shortcuts).

Open **More → Mouse Buttons…**, allow Accessibility, add an assignment, record a side button, choose an action, and save. See [Mouse buttons](Mouse-Buttons). These rules apply across Mac input devices while RazerCtl runs.

Under a supported keyboard, **Secure Keyboard Entry** requests temporary keyboard privacy with a ten-minute shutoff deadline. A failed macOS release can extend ownership and shows an error; retry or quit as the app advises. Read [Keyboard privacy](Keyboard-Privacy) before using it: the receiving app can still read and save input, and secure input can interfere with shortcuts and other input tools.

## Stop or undo a change

- **Lighting or DPI:** note the readable starting value before changing it, then explicitly set the value you want to return to. For effects/colors, note the physical appearance because USB cannot report the current effect. Do not assume quitting or disconnecting restores previous hardware settings.
- **Assignments:** disable one rule, use its editor's pause toggle, or choose **More → Quit RazerCtl**. Quitting stops both local assignment systems; saved rules and pause settings remain for the next launch. Relaunching does not clear an editor's pause toggle. See [Keyboard shortcuts](Keyboard-Shortcuts#edit-disable-pause-or-delete) and [Mouse buttons](Mouse-Buttons#pause-and-recovery).
- **Temporary keyboard privacy:** turn off its switch or choose **More → Turn Off Temporary Privacy**. RazerCtl releases only its own request, so another app can keep the system-wide status active. See [Keyboard privacy](Keyboard-Privacy#understand-the-status).

[Home](Home) · [Menu-bar app](Menu-Bar-App) · [Troubleshooting](Troubleshooting)
