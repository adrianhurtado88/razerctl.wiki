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

Choose a Lighting effect in the desired device section. **Static** reveals a native color picker. USB mouse **Rainbow** is a fixed 11-zone static preset; **Spectrum** animates. Keyboard **Breath** uses random colors; use the USB CLI for single-color breathing and an explicit Wave direction.

Effects initially show **Choose**. The selected effect and color are local app state, retained independently per exact device across scans, rather than active-effect firmware read-back. Detection never applies an initial effect. The app does not read back a full custom frame.

Brightness is shown only after a successful read and updated by later reads. Click **Detect** after changing settings through another controller. Bluetooth V3 Pro needs equal brightness across its three lighting zones for the shared slider; see [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

## USB CLI examples

Use the alias or binary path in [CLI reference](CLI-Reference). Obtain an exact supported USB `id` with `razerctl detect`, then replace this placeholder:

```sh
DEVICE_ID='paste-the-supported-USB-device-id-from-detect'
```

With `DEVICE_ID` set to a lighting keyboard:

```sh
razerctl effect spectrum --id "$DEVICE_ID"
razerctl effect static 00FF88 --id "$DEVICE_ID"
razerctl effect breath-single FF8800 --id "$DEVICE_ID"
razerctl effect none --id "$DEVICE_ID"
razerctl brightness 40 --id "$DEVICE_ID"
```

With it set to a USB Basilisk V3:

```sh
razerctl effect wave right --id "$DEVICE_ID"
razerctl effect static 0088FF --id "$DEVICE_ID" --led logo
razerctl effect static FF8800 --id "$DEVICE_ID" --led scroll
razerctl zones FF0000,FF8800,FFFF00,00FF00,00FFFF,0000FF,8800FF,FF00FF,FFFFFF,FF4444,4444FF --id "$DEVICE_ID"
razerctl rainbow 11 --id "$DEVICE_ID"
razerctl brightness 60 --id "$DEVICE_ID"
razerctl brightness 25 --id "$DEVICE_ID" --led logo
```

Wave direction defaults to `left`; `right` selects the other direction. Ornata V3 (`028F`/`02A1`) reverses the protocol direction mapping relative to the other profiles. Verify the visual result on newly added hardware rather than assuming orientation from the string alone.

Colors use six hex digits; `0xRRGGBB` and quoted `'#RRGGBB'` also work. A bare `#RRGGBB` becomes a shell comment. Standalone `rainbow` is static, while `effect rainbow` aliases animated Spectrum.

## Brightness read and write semantics

CLI and GUI writes use 0–100%, converted to a raw 0–255 byte. Keyboard writes use backlight. USB mouse writes default to all LEDs; `--led logo` and `--led scroll` choose one. The GUI's USB mouse slider writes all LEDs.

USB `status` returns raw brightness. Basilisk V3 reads the wheel LED because it refuses the all-LED read. After separate LED changes, that value represents the wheel, not an average or proof of equal brightness across the mouse. The native Bluetooth backend has its own read/write protocol and validates writes through read-back.

Unsupported effects and non-lighting profiles are rejected before setting writes across opened targets. A later hardware exchange can still fail; exact targeting helps isolate errors.

[Home](Home) · [Menu-bar app](Menu-Bar-App) · [CLI reference](CLI-Reference) · [Troubleshooting](Troubleshooting)

Sources: [profiles](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/devices.rs), [lighting dispatch](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/main.rs), and [recorded hardware verification](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/docs/DEVNOTES.md).
