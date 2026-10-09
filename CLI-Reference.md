# CLI reference

The Rust CLI is built as `target/release/razerctl` and bundled as `Contents/MacOS/razerctl-core`. The app does not install a shell command into `PATH`. Commands below use `razerctl` as the logical name; this optional session alias makes them runnable for an Applications installation:

```sh
alias razerctl='/Applications/RazerCtl.app/Contents/MacOS/razerctl-core'
razerctl
```

Adjust the path for your installation, or use `./target/release/razerctl` in a source checkout. **No arguments** prints usage before HID initialization. There is no implemented `--help`, `--version`, or general `--json` flag. `detect` and `inventory` specifically return JSON. Success returns 0; errors return a nonzero code and print to stderr.

The CLI controls USB, including supported USB receivers. Native Bluetooth controls belong to the menu-bar app; see [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

## Read and diagnose

| Command | Actual behavior |
| --- | --- |
| `razerctl list` | Lists all 14 catalogued USB variants with ID, interface, and connected/not-connected state; also lists unknown Razer HID products. Presence does not prove control access. |
| `razerctl inventory` | Returns the Razer HID inventory as JSON without opening devices or reading settings. Known capabilities reflect the profile, not successful reads. |
| `razerctl detect` | Returns JSON inventory, capabilities, current readable settings, and errors; queries only known exact USB control paths. |
| `razerctl info` | Opens supported devices and prints names/firmware plus available mouse performance settings. Does not print brightness; fails if no handles open. |
| `razerctl status` | Prints available `key=value` settings and device-open errors. Can succeed with empty or partial output. |
| `razerctl probe` | Firmware-query diagnostics on catalogued exact USB control collections; does not set settings. |
| `razerctl brightread` | Hidden diagnostic: tries extended/standard brightness queries across LED IDs. Unsupported replies are expected; does not set brightness. |

`RAZERCTL_DEBUG` enables response-byte tracing on stderr whenever the variable is present, even if its value is `0`:

```sh
RAZERCTL_DEBUG=1 razerctl status
```

## Options and exact targeting

Flags can appear before or after positional arguments.

| Option | Scope |
| --- | --- |
| `--id <id>` | Selects one exact USB control path for ordinary commands. Copy a supported entry's opaque `id` from `detect`; a missing path fails instead of choosing another device. |
| `--dev keyboard` or `--dev mouse` | Filters the device kind opened for ordinary commands, including `info`, `status`, and settings. May select several units. Aliases: `--device`, `kbd`. |
| `--led all`, `--led scroll`, `--led logo` | Mouse LED target for `effect` and `brightness`; defaults to all. `wheel` aliases scroll. `backlight` is parsed, but is not a documented mouse target. Keyboard writes always use backlight. |

`list`, `inventory`, `detect`, and `probe` take their early enumeration path and **ignore `--id` and `--dev` filters**. Other commands apply both selectors when supplied. `zones` and `rainbow` ignore `--led`.

```sh
razerctl detect
DEVICE_ID='paste-the-supported-USB-device-id-from-detect'
razerctl info --id "$DEVICE_ID"
razerctl status --id "$DEVICE_ID"
razerctl status --dev mouse
```

Replace the placeholder before running selected-device examples. IDs are opaque control-path identifiers, not persistent serial-number promises; rediscover after reconnects.

Without a selector, ordinary commands can open multiple devices. Mouse performance/custom-frame commands ignore keyboards, but an explicit keyboard target does not become a successful mouse command. Model capabilities and DPI bounds are validated across opened targets before setting writes. Hardware failures during later exchanges can still leave earlier devices changed; commands are not a multi-device transaction. Use `--id` when several mice or keyboards are connected.

## Mouse performance

| Command | Arguments and limits |
| --- | --- |
| `razerctl dpi <x> [<y>]` | Integer DPI, omitted Y equals X. Both axes must be 100–26000 for Basilisk V3 or 100–30000 for Viper V2 Pro/DeathAdder V3 Pro USB profiles. |
| `razerctl stages <v1,v2,...> [active]` | 2–5 comma-separated integer values, each sent as equal X/Y DPI. Every value must satisfy the target's DPI range. Active is **1-based**, defaults to 1, and must be within the list. |
| `razerctl poll <125\|500\|1000>` | USB mouse polling in Hz. Higher modes are not implemented. |
| `razerctl scroll <tactile\|free>` | USB Basilisk V3 wheel mode. Aliases: `freespin`/`free-spin` and `notched`/`ratchet`. |

Set `DEVICE_ID` to a supported USB mouse; `scroll` requires Basilisk V3:

```sh
razerctl dpi 1600 --id "$DEVICE_ID"
razerctl dpi 1600 1200 --id "$DEVICE_ID"
razerctl stages 400,800,1600,3200,6400 3 --id "$DEVICE_ID"
razerctl poll 1000 --id "$DEVICE_ID"
razerctl scroll tactile --id "$DEVICE_ID"
```

The active-stage write/read conventions were corrected in v1.6: the active value is one-based; each stage record's identifier is zero-based. Invalid axis/stage read-backs are omitted from settings rather than used as UI defaults.

## Lighting and brightness

| Command | Behavior |
| --- | --- |
| `razerctl effect <name> [args]` | Applies a profile-supported effect. Non-lighting mice reject it. |
| `razerctl brightness <0-100>` | Percentage converted to `round(percent / 100 × 255)`. Non-lighting mice reject it. |
| `razerctl zones <c1,c2,...>` | USB Basilisk V3: static side-strip colors starting at zone 0, then custom-frame activation. Usage advertises 2–11 colors; implementation accepts 1–11. |
| `razerctl rainbow [n]` | USB Basilisk V3: **static** rainbow over 2–11 side-strip zones, default 11. |

| Effect | USB profiles | Arguments |
| --- | --- | --- |
| `spectrum` | Lighting keyboards and Basilisk V3 | Animated color cycle |
| `static` | Lighting keyboards and Basilisk V3 | One six-digit hex color |
| `none` | Lighting keyboards and Basilisk V3 | Off |
| `wave` | Ornata V3/V3 TKL, Huntsman V2/V2 TKL, Basilisk V3 | Optional `left` (default) or `right`; model-specific protocol mapping |
| `breath` | Lighting keyboards | Random colors |
| `breath-single` | Lighting keyboards | One color |

Ornata V3 X does not offer Wave. Viper V2 Pro and DeathAdder V3 Pro profiles offer no lighting. Additional profiles remain physically unverified; see [Supported devices](Supported-Devices).

Aliases: `off` → `none`, `effect rainbow` → **animated Spectrum**, `breathe` → `breath`, `breath1` → `breath-single`. Standalone `rainbow` is a different command.

Colors accept `RRGGBB`, `0xRRGGBB`, or `#RRGGBB`, with either letter case. Quote a `#` color in the shell and do not add spaces around comma-separated zone colors. Set `DEVICE_ID` to a lighting keyboard for this example:

```sh
razerctl effect breath-single 00FF88 --id "$DEVICE_ID"
```

Then set it to a USB Basilisk V3 for:

```sh
razerctl effect wave right --id "$DEVICE_ID"
razerctl effect static FF00AA --id "$DEVICE_ID" --led logo
razerctl brightness 42 --id "$DEVICE_ID" --led scroll
razerctl zones FF0000,00FF00,0000FF --id "$DEVICE_ID"
razerctl rainbow 11 --id "$DEVICE_ID"
```

## JSON discovery for scripts

`detect` and `inventory` return an object with a `devices` array. Each entry contains:

| Fields | Meaning |
| --- | --- |
| `id`, `name`, `kind`, `usb_id`, `transport` | Exact selector/metadata; transport is `usb`, `bluetooth`, or `unknown` |
| `supported` | USB catalog recognition; not proof all settings were read |
| `capabilities` | `effects`, `brightness`, `dpi_min`, `dpi_max`, `dpi_stages`, `poll_rates`, `scroll`, `zones` |
| `settings` | String-to-string setting map from successful queries; empty in `inventory` |
| `error` | Error string or `null` |

For `detect`, successfully opened profiles have read-dependent capabilities trimmed: failed brightness/DPI/stage/poll/scroll reads remove those controls. Effects remain catalog-based. An open failure may leave nominal profile metadata with an error; always inspect `error` and `settings`. Unknown models have empty/default capabilities and are not queried. An unavailable known control collection has an error and no usable capabilities.

The CLI's Bluetooth HID rows are inventory metadata, not the GUI's native Bluetooth controller state. Treat unknown or unsupported entries as detection information only.

## Legacy status output

| Keys | Meaning |
| --- | --- |
| `keyboard`, `keyboard_fw`; `mouse`, `mouse_fw` | Name and firmware; each pair shares a line |
| `kbd_brightness`, `mouse_brightness` | Raw **0–255**, not percentages; Basilisk V3 mouse read is wheel brightness |
| `dpi`, `dpi_y` | Current X/Y mouse DPI |
| `stages`, `active_stage` | Comma-separated X values and 1-based active stage |
| `poll` | Recognized rate in Hz |
| `scroll` | `free` or `tactile` when a supported valid mode was read |
| `keyboard_error`, `mouse_error` | Detected profile could not open/communicate |

Metadata looks like `keyboard=<model name> keyboard_fw=<major.minor>`. Split ordinary lines at the first `=`, and split the name line at ` keyboard_fw=` or ` mouse_fw=`; names contain spaces. JSON discovery separates name and firmware into individual map keys.

Failed or invalid setting queries omit their keys. No profiles can produce empty output with exit 0. Open errors appear in status stdout and stderr. With several same-kind devices, legacy keys repeat without an ID field; use `status --id` or `detect` JSON for unambiguous scripting. `info` can display differing stage axes as `XxY`; status's stage list contains X only.

The GUI serializes its calls; separate CLI processes have no cross-process lock. Run commands sequentially and avoid competing controllers.

[Home](Home) · [Lighting](Lighting) · [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth) · [Troubleshooting](Troubleshooting)

Sources: [CLI implementation](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/main.rs), [discovery schema](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/discovery.rs), and [profiles](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/devices.rs).
