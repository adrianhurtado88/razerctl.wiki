# Lighting

## Device capabilities

| Profile | Effects in v1.6 | Color/zone limits |
| --- | --- | --- |
| USB Ornata V3 X | Spectrum, Breath, Static, Off | Whole backlight; no per-key editor |
| USB Ornata V3/V3 TKL and Huntsman V2/V2 TKL | Spectrum, Wave, Breath, Static, Off | Whole-device effects; no per-key editor |
| USB Basilisk V3 | Spectrum, Wave, Static, Off; static Rainbow/custom frame | 11 side-strip custom-frame zones; logo/wheel LED targets through CLI |
| USB Viper V2 Pro/DeathAdder V3 Pro | No lighting controls | Performance profiles only |
| Bluetooth Basilisk V3 X HyperSpeed/V3 Pro | Static color and brightness after successful reads | Native app backend; no animated effects in this release |

Only Ornata V3 X (`02A2`) and USB Basilisk V3 have prior physical verification in this project. Added USB/Bluetooth paths still need hardware checks. See [Supported devices](Supported-Devices).

The USB Basilisk V3 has 13 physical RGB zones, but `zones`/`rainbow` address its **11 side-strip zones**. Logo and wheel have separate LED targets. The keyboard profiles do not expose a per-key color editor.

## In the app

Choose a Lighting effect in the desired device section. Selecting **Static** reveals its editor immediately and schedules the current local picker color after a 0.25-second debounce. Later color choices replace the pending color write; choosing another effect or removing the device cancels a still-pending write. USB mouse **Rainbow** is a fixed 11-zone static preset; **Spectrum** animates. Keyboard **Breath** uses random colors; use the USB CLI for single-color breathing and an explicit Wave direction.

Effects initially show **Choose**. Effect/color choices survive rescans while the same exact device ID remains present. If its entry disappears and later returns, those local choices reset; they are also not saved across app launches or populated from the device's active effect. Detection never applies an initial effect. The app does not read back a full custom frame. Native Bluetooth reads color to validate control availability/write results; it still does not seed the picker with that color.

Brightness is shown only after a successful read and updated by later reads. Click **Detect** after changing settings through another controller. Bluetooth V3 Pro needs equal brightness across its three lighting zones for the shared slider; see [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

## USB CLI examples

Set the bundled binary path for this terminal, then obtain an exact supported USB ID:

```sh
CLI='/Applications/RazerCtl.app/Contents/MacOS/razerctl-core'
"$CLI" detect
```

The following lines are **alternative settings to try**, not a required setup sequence. Run only the effect or brightness command you want; each effect replaces the previous effect. Replace the placeholder with a lighting keyboard's full ID:

```sh
DEVICE_ID='paste-your-supported-USB-keyboard-id-here'
"$CLI" effect spectrum --id "$DEVICE_ID"
"$CLI" effect static 00FF88 --id "$DEVICE_ID"
"$CLI" effect breath-single FF8800 --id "$DEVICE_ID"
"$CLI" effect none --id "$DEVICE_ID"
"$CLI" brightness 40 --id "$DEVICE_ID"
```

For a USB Basilisk V3, set its own ID explicitly. Again, choose individual commands: the `rainbow` example replaces the custom side-strip frame from `zones`.

```sh
DEVICE_ID='paste-your-USB-Basilisk-V3-id-here'
"$CLI" effect wave right --id "$DEVICE_ID"
"$CLI" effect static 0088FF --id "$DEVICE_ID" --led logo
"$CLI" effect static FF8800 --id "$DEVICE_ID" --led scroll
"$CLI" zones \
  FF0000,FF8800,FFFF00,00FF00,00FFFF,0000FF,8800FF,FF00FF,FFFFFF,FF4444,4444FF \
  --id "$DEVICE_ID"
"$CLI" rainbow 11 --id "$DEVICE_ID"
"$CLI" brightness 60 --id "$DEVICE_ID"
"$CLI" brightness 25 --id "$DEVICE_ID" --led logo
```

Wave direction defaults to `left`; `right` selects the other direction. Ornata V3 (`028F`/`02A1`) reverses the protocol direction mapping relative to the other profiles. Verify the visual result on newly added hardware rather than assuming orientation from the string alone.

Colors use six hex digits; `0xRRGGBB` and quoted `'#RRGGBB'` also work. A bare `#RRGGBB` becomes a shell comment. Standalone `rainbow` is static, while `effect rainbow` aliases animated Spectrum.

`zones` writes a prefix starting at side-strip zone 0; a shorter list does not define all eleven positions. Use eleven colors for a complete frame. `--led logo`/`scroll` does not redirect `zones` or `rainbow`. These commands cover the side strip, while effect/brightness LED targets control logo or wheel separately.

## Brightness read and write semantics

CLI and GUI writes use 0–100%, converted to a raw 0–255 byte. Keyboard writes use backlight. USB mouse writes default to all LEDs; `--led logo` and `--led scroll` choose one. The GUI's USB mouse slider writes all LEDs.

USB `status` returns raw brightness. Basilisk V3 reads the wheel LED because it refuses the all-LED read. After separate LED changes, that value represents the wheel, not an average or proof of equal brightness across the mouse. The native Bluetooth backend has its own read/write protocol and validates writes through read-back.

After changing brightness, run `"$CLI" status --id "$DEVICE_ID"` and compare the relevant raw value, keeping the wheel-only mouse read above in mind. Confirm effects and colors visually; a successful USB setter does not perform its own post-write read-back. See [CLI result interpretation](CLI-Reference#exit-status-and-partial-results) if a command fails or appears to succeed without changing the expected device.

Unsupported effects and non-lighting profiles are rejected before setting writes across opened targets. A later hardware exchange can still fail; exact targeting helps isolate errors.

[Home](Home) · [Menu-bar app](Menu-Bar-App) · [CLI reference](CLI-Reference) · [Troubleshooting](Troubleshooting)

Sources: [profiles](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/devices.rs), [lighting dispatch](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/main.rs), and [recorded hardware verification](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/docs/DEVNOTES.md).
