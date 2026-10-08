# Development and contributing

## Source layout

| Path | Responsibility |
| --- | --- |
| `src/main.rs` | CLI parsing, commands, human and machine-readable output |
| `src/devices.rs` | Exact device profiles, HID opening, request/response handling, diagnostics |
| `src/protocol.rs` | 90-byte report construction, checksum, colors, effects, performance commands |
| `menu-bar/main.swift` | Menu-bar lifecycle, state store, CLI process dispatch, lighting/performance UI, updates |
| `menu-bar/KeyboardShortcuts.swift` | Codable rules, Carbon hotkeys, native recorder/editor, shared action runner |
| `menu-bar/MouseButtons.swift` | Mouse rules, pure click router, event tap, capture/editor |
| `menu-bar/Resources` | App icon and known-device artwork |
| `build-widget.sh` | Core/Swift compilation, bundle assembly, integrity checks, signing |
| `publish.sh` | Version bump, build, ZIP, commit/tag/push, GitHub release |
| `tests/check-widget.sh` and `tests/*.swift` | Isolated widget, shortcut, and mouse regressions |
| `docs/DEVNOTES.md` | Hardware findings and historical implementation notes |
| `design-qa.md`, `docs/design/lighting-first` | UI review notes and reference images |

The package uses Rust edition 2021 and `hidapi` 2; Cargo.lock pins the dependency graph. The Cargo package version is 0.1.0, distinct from the GUI's embedded release version 1.5. No repository `AGENTS.md`, `.agents/skills`, or dedicated contribution guide is present at the reviewed commit.

## Build and check

Use a Rust toolchain and Xcode command-line tools on macOS:

```sh
cargo build --release
./target/release/razerctl
bash tests/check-widget.sh
./build-widget.sh
```

The no-argument CLI invocation prints usage before HID initialization. `cargo build --offline --release` also works when all locked dependencies are already cached. The build script assembles in the temporary directory by default and performs a `list` detection smoke check; it does not set device settings.

The regression script generates a combined Swift test program in a temporary directory, replaces the widget log destination, and uses fake CLI, registration, action-runner, and mouse-monitor implementations. Its three output groups cover:

- Widget status metadata, device dispatch, static color arguments/debounce, slider drag versus commit, keyboard/accessibility commit, and effect selection.
- Shortcut capture/validation, conflicts and rollback, loop prevention, pause/recording/disable, execution, persistence, and unreadable-data protection.
- Mouse click pairing, capture and routing, held-click edits/deletion, queued-action cancellation, pause/disable, permissions/retry, validation, and persistence.

It performs no real device writes, registers no global shortcuts, posts no keystrokes, and intercepts no actual mouse events. Passing it does not verify physical devices, permission grants, native windows, or app launching. There are no Rust unit tests defined in the reviewed source, so report Rust compilation separately from these Swift regressions.

For this wiki review, the Rust release build and no-argument usage completed successfully, and all three regression groups passed at `2bfc008`. The later `0bcd6ee` revision changes README and version metadata only; its core, customisers, and regression files are unchanged. Swift macro compilation required an execution environment that permitted Xcode's compiler plugin.

## HID transport invariants

Each command is a 90-byte feature report preceded by a report-ID byte of 0 for hidapi. Report fields include transaction ID, command class/ID, data size, 80 argument bytes, and an XOR checksum over byte offsets 2 through 87 stored at offset 88.

Only open a device's exact **control** collection. Input collections are not interchangeable: the development notes record peripheral resets when reports are sent to the wrong interface. Normal exchanges use an exact 91-byte receive buffer. Oversized reads expose a different IOKit report-space view and can miss the response.

`Handle.execute` sends and retries up to five times, checks transaction/class/command echoes, and handles response statuses. Current code accepts both successful and busy statuses as returned reports. Do not describe it as full response-checksum validation; it validates the echoed fields and status. `RAZERCTL_DEBUG` dumps response headers to stderr.

Device-specific details to preserve:

- Basilisk Wave uses transaction ID `3F`, unlike its normal `1F` commands.
- Extended brightness commands are class `0F`, write `04`, read `84`. Basilisk all-LED reads are refused; status reads the wheel LED.
- Custom mouse colors write row 0 with command `0F/03`, then activate custom-frame mode using `0F/02`, effect `08`.
- Device effects and the GUI's allowed menus must reflect verified hardware capability, even when a protocol constructor can encode other modes.

## Adding a device or behavior

Start with evidence for VID/PID, control interface, HID usage tuple, transaction ID, and actual accepted commands. Add a profile to `PROFILES` only after verifying its control collection. The diagnostic probe has a separate hardcoded whitelist, so a new profile does not automatically become probe-enabled; update it carefully if needed.

Review command assumptions: current mouse commands, stage limits, custom-frame size, DPI maximum, and effect menus are tailored to these models. There is no generic capability negotiation or serial-number selector. A profile alone does not establish complete support. Use firmware queries first, avoid input collections, and document physical verification separately from parser/router regressions.

Keep GUI core calls on the serial command queue and avoid parallel HID processes. Preserve status metadata parsing, raw brightness semantics, and the core filename. When changing rule models, retain unreadable stored data and provide deliberate migration rather than silently resetting assignments.

For a contribution, explain the concrete behavior change, affected device/build, automated validation, and manual results in a pull request. Test changes with the existing isolated suite and perform relevant physical checks without presenting fake input tests as hardware verification. Update the wiki and README when behavior or compatibility changes.

## Release maintenance

`./publish.sh <version>` is a maintainer publishing action, not a development test. It edits `Store.appVersion` and `CFBundleShortVersionString`, builds and signs, ZIPs the default temporary bundle, stages **all** working-tree changes with `git add -A`, commits, creates `v<version>`, pushes `main` and the tag, and creates a GitHub release through `gh`.

Before using it, inspect the working tree and branch, run checks, choose an unused version/tag, and ensure the intended signing identity and GitHub permissions are available. It assumes the default bundle output location; `WIDGET_APP` overrides are not reconciled by its ZIP step. Inspect CPU architecture and actual Mach-O deployment targets in the artifact before claiming compatibility; the current script has no explicit Swift deployment target or universal build.

Version 1.5 distinguishes the added assignment editors and photos from the older v1.4 release. Keep future version comparisons and release asset naming aligned. The automatic updater compares signing-team metadata; see [Updates and privacy](Updates-and-Privacy) for its exact checks and limitations.

## Updating the wiki

The wiki is a separate Git repository:

```sh
git clone https://github.com/adrianhurtado88/razerctl.wiki.git
cd razerctl.wiki
```

Edit Markdown pages and keep Home, `_Sidebar.md`, and `_Footer.md` navigation consistent. Preserve useful existing material, validate page links and runnable examples against the intended source revision, commit, and push. Application-code changes belong in the main repository through its normal contribution workflow.

## License and protocol references

razerctl is [MIT licensed](https://github.com/adrianhurtado88/razerctl/blob/main/LICENSE). Its documentation credits [OpenRazer](https://github.com/openrazer/openrazer) and [OpenRGB](https://github.com/CalcProgrammer1/OpenRGB) for protocol reverse engineering and [hidapi](https://github.com/libusb/hidapi) for HID access. Retain the project's credits when extending its documentation.

[Home](Home) · [CLI reference](CLI-Reference) · [Supported devices](Supported-Devices) · [Troubleshooting](Troubleshooting)
