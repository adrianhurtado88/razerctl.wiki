# Lighting

## Device capabilities

| Mode | Ornata V3 X | Basilisk V3 |
| --- | --- | --- |
| Spectrum, animated | Whole keyboard color cycle | Animated color cycle |
| Static color | One color for the backlight | Whole mouse, or logo/wheel targeting through the CLI |
| Off | Yes | Yes |
| Breath | Random or single-color through CLI | Refused by hardware |
| Wave | Refused by hardware | Supported |
| Static custom frame | No per-key matrix | 11 side-strip zones through `zones`/`rainbow` |

The Ornata V3 X has one backlight zone. Per-key colors are not supported. The Basilisk has 13 physical RGB zones (11 side-strip zones, logo, and wheel); the custom-frame commands documented here address the **11 side-strip zones**, rather than all 13 through one color list.

## In the app

Select a Lighting effect in the desired device section. Choosing **Static** reveals a native color picker. Mouse **Rainbow** uses the fixed 11-zone static preset, while **Spectrum** animates. Keyboard **Breath** uses the random-color effect; use the CLI for single-color breathing. Use the mouse CLI for an explicit Wave direction or separate logo/wheel effects.

The effect selection and chosen color are local app state and are not read from firmware. A fresh launch can show Spectrum even if the device is displaying another effect. The app does not read back a full custom frame.

## CLI examples

Use the binary path described in [CLI reference](CLI-Reference):

```sh
razerctl effect spectrum --dev keyboard
razerctl effect static 00FF88 --dev keyboard
razerctl effect breath-single FF8800 --dev keyboard
razerctl effect none --dev keyboard

razerctl effect wave right --dev mouse
razerctl effect static 0088FF --dev mouse --led logo
razerctl effect static FF8800 --dev mouse --led scroll
razerctl zones FF0000,FF8800,FFFF00,00FF00,00FFFF,0000FF,8800FF,FF00FF,FFFFFF,FF4444,4444FF
razerctl rainbow 11
```

`wave left` sends protocol direction 1 (left-to-right), and `wave right` sends 2 (right-to-left). Direction names are protocol choices; verify the visual result on your mouse.

Colors use six hex digits. `0xRRGGBB` and quoted `'#RRGGBB'` are also accepted. A bare `#RRGGBB` becomes a shell comment. The standalone `rainbow` command is static; `effect rainbow` is an alias for animated Spectrum.

## Brightness

```sh
razerctl brightness 40 --dev keyboard
razerctl brightness 60 --dev mouse
razerctl brightness 25 --dev mouse --led logo
```

Brightness takes 0–100%, converted to a raw byte from 0–255. Keyboard writes always target the backlight. Mouse writes default to all zones; `--led logo` or `--led scroll` targets one LED.

`status` reports raw brightness bytes. For the Basilisk, it reads the scroll-wheel LED because the device refuses the all-LED read. If different LEDs have different brightness, `mouse_brightness` and the app's initial mouse slider value represent the wheel, not an average or confirmation of every zone. The GUI's slider writes all mouse zones.

When an effect is refused, target the right device rather than expecting the CLI to remove unsupported effects automatically. See [Troubleshooting](Troubleshooting).

[Home](Home) · [Menu-bar app](Menu-Bar-App) · [CLI reference](CLI-Reference)

Sources: [lighting protocol](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/src/protocol.rs) and [recorded hardware verification](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/docs/DEVNOTES.md).
