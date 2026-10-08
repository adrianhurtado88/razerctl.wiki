# CLI reference

The Rust CLI is built as `target/release/razerctl` and bundled in the app as `Contents/MacOS/razerctl-core`. The app does not install a shell command into `PATH`. Follow [Installation](Installation) to locate it. Commands below use `razerctl` as its logical name; substitute your binary path or `"$CLI"`.

Run the binary **with no arguments** to print usage. There is no implemented `--help`, `--version`, or JSON-output option. Success returns exit code 0; errors return a nonzero code and print to stderr.

## Read and diagnose

| Command | Actual behavior |
| --- | --- |
| `razerctl list` | Lists both known profiles with USB ID, control-interface number, and connected/not-connected state. Detection alone does not prove control access. |
| `razerctl info` | Opens supported devices and prints names and firmware; for the mouse, prints available DPI, stages, polling rate, and scroll mode. It does not print brightness. Fails if no handles open. |
| `razerctl status` | Prints available machine-readable settings and device-open errors. Can exit successfully with empty or partial output. |
| `razerctl probe` | Firmware-query transport diagnostics restricted to the two whitelisted control collections; does not set device settings. |
| `razerctl brightread` | Diagnostic omitted from usage: tries extended and standard brightness reads across all/scroll/logo/backlight LED IDs. Unsupported responses are expected; does not set brightness. |

`RAZERCTL_DEBUG` enables response-byte tracing on stderr when the environment variable is present, regardless of its value:

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
RAZERCTL_DEBUG=1 "$CLI" status
```

## Mouse performance

| Command | Arguments and limits |
| --- | --- |
| `razerctl dpi <x> [<y>]` | Unsigned integer DPI; omitted Y equals X. The Basilisk profile rejects values above 26000. The parser does not enforce a positive minimum; use the documented hardware range of 100–26000. |
| `razerctl stages <v1,v2,...> [active]` | 2–5 comma-separated unsigned integers, each sent as equal X/Y DPI. Active stage is **1-based**, defaults to 1, and must be within the list. The CLI does not enforce the profile's DPI maximum for this command. |
| `razerctl poll <125\|500\|1000>` | Polling rate in Hz; all other rates are rejected. |
| `razerctl scroll <tactile\|free>` | Scroll-wheel mode; `free` means free-spin. |

```sh
razerctl dpi 1600
razerctl dpi 1600 1200
razerctl stages 400,800,1600,3200,6400 3
razerctl poll 1000
razerctl scroll tactile
```

These commands require an opened mouse handle. They do not provide a way to address a specific serial number or USB path. `scroll` also accepts `freespin`/`free-spin` and `notched`/`ratchet` aliases.

## Lighting and brightness

| Command | Behavior |
| --- | --- |
| `razerctl effect <name> [args]` | Applies a lighting effect to matching devices; use `--dev` for device-specific effects. |
| `razerctl brightness <0-100>` | Percentage converted to `round(percent / 100 × 255)` before writing. |
| `razerctl zones <c1,c2,...>` | Writes static side-strip colors on the mouse, starting at zone 0, then activates custom-frame mode. Up to 11 six-digit hex colors. Usage advertises 2–11, although the implementation also accepts one color. |
| `razerctl rainbow [n]` | Generates a **static** rainbow across 2–11 mouse zones; default is 11. |

Colors accept `RRGGBB`, `0xRRGGBB`, or `#RRGGBB`, with either hex letter case. Quote a `#` color in a shell so it is not treated as a comment. Do not insert spaces around colors inside a comma-separated `zones` argument.

| Effect | Ornata V3 X | Basilisk V3 | Arguments |
| --- | --- | --- | --- |
| `spectrum` | Yes | Yes | None; animated color cycle |
| `static` | Yes | Yes | One color |
| `none` | Yes | Yes | None; lighting off |
| `wave` | No | Yes | Optional `left` (default) or `right`; sent as protocol direction 1 or 2 respectively |
| `breath` | Yes | No | None; random breathing colors |
| `breath-single` | Yes | No | One color |

Effect aliases: `off` → `none`, `effect rainbow` → **animated Spectrum**, `breathe` → `breath`, and `breath1` → `breath-single`. The standalone `rainbow` command has different behavior from `effect rainbow`.

```sh
razerctl effect wave right --dev mouse
razerctl effect breath-single 00FF88 --dev keyboard
razerctl effect static FF00AA --dev mouse --led logo
razerctl brightness 42 --dev mouse --led scroll
razerctl zones FF0000,00FF00,0000FF
razerctl rainbow 11
```

## Options and targeting

Flags can appear before or after positional arguments.

| Option | Scope |
| --- | --- |
| `--dev keyboard` or `--dev mouse` | Filters **effect and brightness only**. Accepted aliases: `--device`, and `kbd` for keyboard. |
| `--led all`, `--led scroll`, or `--led logo` | Mouse LED target for **effect and brightness only**; defaults to all. `wheel` aliases scroll; `backlight` is also parsed, but is not a documented mouse target. The keyboard always uses its backlight LED. |

The parser accepts these flags for other commands but those command implementations do not use them. In particular, `status --dev mouse` still reports all opened devices, and `probe --dev mouse` still probes both known profiles. `zones` and `rainbow` inherently target the mouse and ignore `--led`.

Without `--dev`, effect and brightness apply sequentially to all opened supported profiles. An unsupported effect can stop the command after an earlier device was already changed. Always target Wave to the mouse and Breath to the keyboard.

## Status output for scripts

Available keys are:

| Keys | Meaning |
| --- | --- |
| `keyboard`, `keyboard_fw`; `mouse`, `mouse_fw` | Name and firmware; each name and its firmware share a single line |
| `kbd_brightness`, `mouse_brightness` | Raw **0–255** values, not percentages. Mouse read-back is the scroll-wheel LED's brightness. |
| `dpi`, `dpi_y` | Current mouse X and Y DPI |
| `stages`, `active_stage` | Comma-separated X DPI values and 1-based active stage |
| `poll` | Hz |
| `scroll` | `free` or `tactile` |
| `keyboard_error`, `mouse_error` | A known device was detected but could not open/communicate |

The metadata line format is `keyboard=<model name> keyboard_fw=<major.minor>` (and similarly for mouse). Do not split every line on spaces: model names contain spaces. Parse ordinary setting lines at their first `=`, and split the name line at ` keyboard_fw=` or ` mouse_fw=`. The GUI's `Store.parseStatus` implements this distinction.

Failed individual setting queries omit their keys. No connected profiles can yield empty output with exit code 0. Device-open failures appear in `status` stdout and are also printed to stderr. Treat missing keys or error keys as meaningful; a successful process exit does not establish complete device health.

The GUI serializes its own core calls, but standalone CLI processes have no cross-process lock. Run device commands sequentially and avoid concurrent controllers.

[Home](Home) · [Lighting](Lighting) · [Troubleshooting](Troubleshooting)

Sources: [command implementation](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/src/main.rs), [protocol encoding](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/src/protocol.rs), and [GUI status parser](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/menu-bar/main.swift).
