# Quick start

First follow [Installation](Installation), including its release/platform constraints. The shortcut and mouse editors require v1.5 or a current `main` build; upgrade if you are using the older v1.4 download.

## Control your devices

1. Connect an Ornata V3 X, a Basilisk V3, or both by USB.
2. Open RazerCtl and click its keyboard-shaped menu-bar icon. It runs as a menu-bar app without a Dock icon.
3. If the keyboard shows a permission problem, enable RazerCtl in **Privacy & Security → Input Monitoring**, then relaunch and reopen the panel.
4. Choose **Static** in a device's Lighting menu, then select a color. Move its Brightness slider; a pointer drag sends the final value when released.
5. Under the mouse, expand **Mouse performance** to change DPI, polling rate, or **Free-spin scroll**.

The keyboard supports Spectrum, Breath, Static, and Off. The mouse supports Spectrum, Wave, Rainbow, Static, and Off. Mouse **Rainbow** is a static rainbow across 11 side-strip zones; **Spectrum** is animated. See [Lighting](Lighting).

The panel reads status at launch, when opened, and after its device commands. If you reconnect a device or change it elsewhere, close and reopen the panel. Effect names and colors are local UI state rather than firmware read-back, and the brightness sliders are initially seeded from the device.

## Try the CLI

These examples use the installed app's core. Set `CLI` to your actual installation path:

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
"$CLI" list
"$CLI" info
"$CLI" status
```

To change settings:

```sh
"$CLI" effect static 00FF88 --dev keyboard
"$CLI" brightness 40 --dev keyboard
"$CLI" dpi 1600
"$CLI" poll 1000
"$CLI" scroll free
"$CLI" rainbow 11
```

Only run the examples for connected devices. Use `--dev keyboard` or `--dev mouse` with **effect** and **brightness**, especially for effects supported by only one model. It does not filter the other commands. See [CLI reference](CLI-Reference) for exact behavior and errors.

## Add an assignment

For a keyboard assignment, open **More → Keyboard Shortcuts…**, choose **Add assignment**, record a trigger such as F6, select **Open an app**, choose an installed application, and save. See [Keyboard shortcuts](Keyboard-Shortcuts).

For a mouse assignment, open **More → Mouse Buttons…**, allow Accessibility, add an assignment, record a side button, choose an action, and save. See [Mouse buttons](Mouse-Buttons). These assignments operate across Mac input devices while RazerCtl is running; they are not onboard mappings.

[Home](Home) · [Menu-bar app](Menu-Bar-App) · [Troubleshooting](Troubleshooting)
