# Development and contributing

Jump to: [Build and test](#build-and-test-the-release-source) · [Choose checks](#choose-checks-for-a-change) · [Add a device](#adding-a-device-or-contributing) · [Release precautions](#release-maintenance) · [Edit this wiki](#maintaining-this-wiki)

## Source layout

| Path | Responsibility |
| --- | --- |
| `src/main.rs` | CLI parsing/validation, commands, human and legacy status output |
| `src/devices.rs` | Exact USB profiles, opaque IDs, opening, exchanges, diagnostics |
| `src/discovery.rs` | HID inventory, JSON schema, capability/read-back gating |
| `src/protocol.rs` | USB report construction, checksum, effects/performance encoding |
| `menu-bar/main.swift` | App lifecycle, discovery stores/queue, UI, secure-input owner/timer, update staging |
| `menu-bar/Bluetooth.swift` | Native CoreBluetooth backend, packet framing, model profiles, read/write validation |
| `menu-bar/AppUpdate.swift` | Security signature checks, executable preflight, install/rollback, successor cleanup |
| `menu-bar/KeyboardShortcuts.swift` | Rules, Carbon hotkeys, recorder/editor, action runner |
| `menu-bar/MouseButtons.swift` | Rules, click router, event tap/capture, permission recovery/editor |
| `menu-bar/Resources` | Icon and model artwork |
| `build-widget.sh` | Core/Swift compilation, bundle assembly/checks/signing |
| `publish.sh` | Maintainer version/build/ZIP/commit/tag/push/release action |
| `tests/check-widget.sh`, `tests/check-updater.sh`, `tests/*.swift` | Isolated Swift regressions |
| `docs/DEVICE-DETECTION.md`, `docs/DEVNOTES.md` | Current support boundary and historical hardware findings |
| `design-qa.md`, `docs/design/lighting-first` | UI review notes/reference images |

Rust uses edition 2021, `hidapi` 2, `serde`, and `serde_json`, with Cargo.lock pinning dependencies. Cargo package version 0.1.0 is separate from app version 1.6. No repository `AGENTS.md`, `.agents/skills`, or dedicated contribution guide was present at the reviewed v1.6 tag.

## Build and test the release source

Use Rust/Cargo and Xcode command-line tools on macOS. The widget regression script also invokes **Python 3** to assemble its isolated source. The updater suite needs macOS `codesign` for its temporary ad-hoc fixtures, but does not need a Developer ID certificate. Check `cargo --version`, `swiftc --version`, and `python3 --version` before running both suites:

```sh
git clone --branch v1.6 --depth 1 https://github.com/adrianhurtado88/razerctl.git
cd razerctl
cargo test
cargo build --release
./target/release/razerctl
bash tests/check-widget.sh
bash tests/check-updater.sh
```

No-argument CLI usage runs before HID initialization. `--offline` can be added to Cargo commands when locked dependencies are cached. To assemble an app, use `./build-widget.sh` as documented in [Installation](Installation); it performs a `list` detection smoke check, not a settings write. Choose an unused temporary output path outside synced folders.

The v1.6 wiki review ran **15 Rust unit tests**, the Rust release build/no-argument usage, and both Swift regression scripts successfully against `d11cd2a`. Swift compiler plugins needed an execution environment allowing their sandbox helper. This validates the tagged software in the review environment, not deployment on all Macs.

## What automated checks cover

- Rust: exact USB collection matching, model feature exclusions, DPI bounds on both axes/all stages, poll-code handling/metadata, stage count/active conventions, colors/LED targets, Wave direction/transaction mapping, and discovery output.
- Widget: startup/manual/automatic discovery, empty/unknown/error states, failed-scan recovery, exact multi-device targeting, read-dependent controls, colors/debounce, command failures, native slider commits, secure-input ownership/timing/failure/lifecycle cleanup, and shared privacy across device rescans.
- Keyboard and mouse: validation/persistence/unreadable-data retention, conflicts/rollback/loop prevention, click pairing, held-click edits, queued-action cancellation, shared recorder lifetimes, permission refresh, asynchronous capture recovery, Retry, focus changes, and editor close.
- Bluetooth: packet framing/fragmented replies, response correlation, DPI tokens/axes/reserved data, invalid inputs, exact UUID dispatch, duplicate handling, permission recovery, and USB isolation.
- Updater: intact and tampered signed fixtures, nested executable/resource changes, wrong identity/missing seal, executable preflight, move/launch rollback, preserved recovery paths, and successor-only cleanup.

The widget tests replace the CLI/log destination and inject fake hotkey, mouse, Bluetooth, and secure-input dependencies. They do not control attached devices, register global hotkeys, intercept mouse events, post keys, or enable real secure input. Updater tests use temporary signed fixtures and do not replace or launch the installed app.

Real device behavior, native windows, permission grants, reconnect timing, new USB/Bluetooth profiles, Intel, and older macOS still require manual verification. Preserve that distinction in changes and release notes.

### Choose checks for a change

| Change | Automated checks | Manual evidence to add |
| --- | --- | --- |
| USB profile, protocol, DPI/effects, or discovery | `cargo test`; widget suite when metadata/controls change | Exact product/interface/usage, connection type, firmware, accepted reads/writes, reconnects, and separate identical devices where available |
| Menu-bar controls or temporary privacy | Widget suite | Native panel/keyboard/Accessibility interaction; privacy countdown with panel closed and sleep/session/quit cleanup |
| Keyboard/mouse assignment behavior | Widget suite | Real permission change/Retry, physical button capture, modifier release/focus changes, recording without firing existing rules |
| Bluetooth profile/transport | Widget suite's packet/backend regressions | Actual named device/service, stage/axis preservation, acknowledgements/read-back, sleep/disconnect recovery, model limits |
| Update validation/transaction | Updater suite; widget suite for integration changes | A deliberate update between compatible signed builds, confirmation/backup behavior; keep a known-good copy |
| Documentation only | Compare examples/claims to the intended tag and validate rendered links | Copyability, navigation, symptom coverage; reuse unchanged-code test evidence with its source revision |

These are evidence categories, not permission to claim an unavailable device was tested. Report unperformed physical checks explicitly.

## USB transport invariants

Commands use a 90-byte feature report preceded by report ID 0 for hidapi. Fields include transaction ID, class/command IDs, data size, 80 argument bytes, and an XOR checksum over report offsets 2–87 stored at 88.

Only open the exact catalogued **control** tuple on USB. Historical notes record resets on other collections; an arbitrary pointer/keyboard usage is not permission to send commands. New performance-mouse paths use interface 0 / `0001:0002` specifically from their profile evidence. Normal exchanges use the exact 91-byte receive buffer; oversized reads expose a different IOKit view and can miss replies.

`Handle.execute` retries up to five times, checks transaction/class/command echoes and response status, and uses the profile's response wait (1 ms normally, 31 ms for the added performance-mouse profiles). It currently accepts successful and busy statuses as returned reports. It is not full response-checksum validation. `RAZERCTL_DEBUG` traces response headers.

Details to preserve:

- USB Basilisk V3 Wave uses transaction `3F`; other commands normally use `1F`.
- Ornata V3 (`028F`/`02A1`) reverses Wave direction mapping.
- Extended brightness uses class `0F`, write `04`, read `84`; Basilisk status reads wheel because all-LED reads are refused.
- Custom side-strip colors use `0F/03`, row 0, followed by `0F/02`, effect `08` activation.
- DPI stages write a one-based active byte and zero-based record IDs. Validate every axis/stage against model bounds before displaying or sending values.

## Discovery, Bluetooth, and privacy invariants

`inventory` does metadata enumeration without opening/querying settings. `detect` queries exact supported USB paths; unknown products are not opened. GUI inventory changes trigger reads, commands share a serial queue, each device has an exact ID, and scan failures preserve prior inventory with controls disabled. Do not turn absent settings into defaults or claim an effect was read back.

Bluetooth is a separate transport with exact UUID selection, known aliases/vendor-service checks, notifications enabled before requests, correlated complete responses/acknowledgements, and post-write read-back. Preserve DPI table tokens/axes/reserved bytes and fill missing inactive slots from the last visible stage. V3 Pro supports only default live/projection bank 1. Its brightness read requires equal zones and occurs before Static capability enabling, so an unequal-zone failure removes both UI controls. A USB profile must never authorize Bluetooth reports. See [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

Secure input belongs to one root store shared by all keyboard sections. Discovery/device removal must not acquire/release it. Preserve monotonic timeout, background timer/App Nap activity, failure ownership, and sleep/session/quit cleanup. Turning off RazerCtl releases only its request, not another app's system-wide secure input.

## Adding a device or contributing

The tagged shallow clone above is for reproducing release behavior and leaves Git at a detached tag. For an actual contribution, use a branch in a full clone (or your fork). This example starts a release-focused change from v1.6 in a separate directory:

```sh
git clone https://github.com/adrianhurtado88/razerctl.git razerctl-dev
cd razerctl-dev
git switch -c my-change v1.6
```

Choose your own branch name. For a change intended for ongoing development, agree the base/target branch with the maintainer and review differences from v1.6. Commit application changes in the source repository and documentation changes in the separate wiki repository; neither requires running the release publisher.

Start with transport-specific evidence for VID/company ID, PID, exact control tuple or Bluetooth service/name, transaction IDs, supported commands, and realistic DPI/effect limits. Document physical verification separately from profile/parser tests. The USB `probe` now uses each profile's exact `matches` predicate, so a new profile also broadens diagnostic firmware probing; review that carefully.

Keep capabilities, CLI validation, JSON settings, and GUI controls consistent. New profiles do not establish universal support, per-key editing, high-rate polling, remapping, or battery features. Preserve exact-target failure when a device disappears and independence of identical devices. Avoid parallel HID processes.

For input editors, preserve unreadable saved rules, deliberate migrations, recording coordination, consumed release draining, and monitor/capture recovery. For updates, preserve signed-resource/nested-code checks, preflight-before-replacement, recoverable backups, and successor version/path validation.

A pull request should describe the concrete behavior, affected device/build, automated checks, and manual observations. Run relevant existing suites and perform physical checks for hardware changes; update README/wiki compatibility claims from evidence.

## Release maintenance

`./publish.sh <version>` is a maintainer action. It changes version metadata, builds/signs/ZIPs, stages **all** working-tree changes with `git add -A`, commits, creates `v<version>`, pushes `main`/tag, and creates a GitHub release through `gh`.

Inspect branch/worktree, tests, intended changes, signing identity, permissions, and unused version/tag first. The ZIP step assumes the default temporary output location; it does not reconcile a `WIDGET_APP` override. Inspect real Mach-O CPU/deployment targets before declaring compatibility, since the Swift build has no explicit deployment target or universal build. Current v1.6 artifact requirements are recorded in [Supported devices](Supported-Devices).

The v1.6 updater verifies the candidate against the running app's designated requirement and supports transactional recovery. Older updaters retain their older behavior during upgrades; see [Updates and privacy](Updates-and-Privacy).

## Maintaining this wiki

The wiki is a separate Git repository:

```sh
git clone https://github.com/adrianhurtado88/razerctl.wiki.git
cd razerctl.wiki
```

Edit Markdown and keep Home, `_Sidebar.md`, and `_Footer.md` navigation aligned. Preserve useful content, pin release-specific source links, validate commands/page links, commit, and push. Verify the remote files and rendered pages. Application-code changes belong in the main repository's normal contribution workflow.

## License and references

razerctl is [MIT licensed](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/LICENSE). The project credits [OpenRazer](https://github.com/openrazer/openrazer), [OpenRGB](https://github.com/CalcProgrammer1/OpenRGB), and [hidapi](https://github.com/libusb/hidapi). The independently implemented Bluetooth format comes from [OpenSnek's captured protocol documentation](https://github.com/gh123man/opensnek/blob/main/docs/protocol/BLE_PROTOCOL.md). Retain the project's credits and evidence boundaries when extending documentation.

[Home](Home) · [CLI reference](CLI-Reference) · [Supported devices](Supported-Devices) · [Troubleshooting](Troubleshooting)
