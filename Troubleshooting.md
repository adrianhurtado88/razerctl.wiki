# Troubleshooting

## Start with the symptom

| What you see | Likely cause to check | First action |
| --- | --- | --- |
| App will not launch | CPU/OS requirement or macOS download blocking | [Check the release/build](#the-app-cannot-run-on-this-mac) |
| `command not found: razerctl`, missing controller, or wrong copy launches | App install does not create a PATH command; bundle path/core is wrong | [Check the executable path](#command-not-found-or-controller-missing) |
| Keyboard permission error | Input Monitoring missing or invalidated | [Grant/retry the correct copy](#keyboard-permission-errors) |
| Unknown model, empty inventory, unavailable control collection | Different model/transport/interface or failed scan | [Separate detection from control](#missing-unknown-or-unreachable-devices) |
| Bluetooth device absent or profile/zone error | Pairing/access/name mismatch, unsupported bank, unequal brightness | [Check Bluetooth state](#bluetooth-device-does-not-appear-or-a-command-fails) |
| A lighting/performance control is absent | Model excludes it or a read failed | [Check capability and read-back](#some-controls-are-absent-or-an-effect-is-refused) |
| Brightness, color, or effect differs from the display | Raw values, per-zone state, or session-only selections | [Compare lighting state](#brightness-or-displayed-lighting-differs-from-the-device) |
| Assignment/capture does nothing | Disabled/paused rules, recording, Accessibility, secure input, or an unexposed button | [Check the editor](#assignments-do-not-run-or-recording-is-interrupted) |
| A script succeeds but a device did not change | Partial results, skipped devices, or missing read-back | [Interpret command results](#a-script-succeeds-but-a-device-did-not-change) |
| Update rejected or backup remains | Identity/integrity/directory problem or successor did not confirm | [Inspect update recovery](#update-failures-and-backups) |

Start with read-only detection and the displayed error. Use the targeted fixes below before resetting preferences or replacing an installation.

Also: [Gather diagnostics](#gather-diagnostics) · [Build or bundle problems](#build-or-bundle-problems) · [Report an issue](#report-an-issue)

## The app cannot run on this Mac

The v1.6 download is arm64, and its GUI targets macOS 27.0. The plist's older 12.0 declaration does not make the executable compatible with Intel or earlier macOS. See [Supported devices and platforms](Supported-Devices); source builds on those configurations remain unverified.

The app is not notarized. [Installation](Installation) documents the project's targeted quarantine-removal procedure for its downloaded bundle. Do not disable Gatekeeper globally.

## Command not found or controller missing

Installing RazerCtl does not create a `razerctl` shell command. Use the actual bundled executable rather than the GUI binary:

```sh
CLI='/Applications/RazerCtl.app/Contents/MacOS/razerctl-core'
if [ -x "$CLI" ]; then
  "$CLI"
else
  printf 'Controller is missing or not executable: %s\n' "$CLI" >&2
fi
```

Change the path for `~/Applications` or a source build. No-argument usage should print immediately; it does not open HID devices. The GUI executable is `RazerCtl`, not `razerctl-core`. If the core is absent/damaged, quit and reinstall a complete release bundle with a backup of the old app; do not rename the GUI to masquerade as the controller. Keep only the intended app copy running and grant permissions to its final path.

## Keyboard permission errors

Enable **RazerCtl** in **System Settings → Privacy & Security → Input Monitoring**, quit, and relaunch. If an ad-hoc rebuild invalidated the grant, use the project's targeted reset:

```sh
tccutil reset ListenEvent local.razerctl.widget
```

Then relaunch and re-enable that permission. Prefer stable signing for future builds. Direct CLI execution uses the terminal's permission context; the GUI grant may not cover it. `sudo` is not the documented fix.

## Missing, unknown, or unreachable devices

Click **Detect**. The app scans automatically, but an explicit retry rereads settings and surfaces errors. Compare inventory with actual communication:

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
"$CLI" list
"$CLI" inventory
"$CLI" detect
```

`inventory` lists HID metadata without device reads. `detect` queries known exact USB control paths and reports capabilities, settings, and errors. Inspect the exact product ID and connection type, not only the model name. Unknown products are visible but have no configuration controls. A catalogued PID can still have an unavailable control collection or permission failure.

For a supported USB entry, copy its ID to isolate communication:

```sh
DEVICE_ID='paste-the-supported-USB-device-id-from-detect'
"$CLI" status --id "$DEVICE_ID"
"$CLI" info --id "$DEVICE_ID"
```

Replace the placeholder. Reconnect, retry permissions, or try a direct USB connection if a hub changes interface visibility. Multiple devices are targeted independently; a missing ID is not redirected to another unit. A failed or undecodable USB device-list result keeps the previous combined inventory visible with controls disabled. A Bluetooth-wide failure can instead remove native Bluetooth rows while USB remains usable. See [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

## Bluetooth device does not appear or a command fails

Pair/connect the mouse in macOS Bluetooth settings, enable the adapter, wake the mouse, allow **Privacy & Security → Bluetooth → RazerCtl**, then click Detect. The native backend retrieves system-connected devices exposing the vendor service; it does not pair or scan nearby unpaired devices.

Only Basilisk V3 X HyperSpeed and Basilisk V3 Pro have initial native profiles. Known exact name aliases are part of identification, so renaming can leave a device unsupported. The Rust CLI cannot configure Bluetooth devices. Unknown Bluetooth HID entries do not establish native support.

Basilisk V3 Pro requires the default live/projection bank (`1`). RazerCtl cannot switch banks; restore the default using a device-supported method and click Detect. Unequal brightness across its three zones disables both the shared slider and Static color in v1.6. The disabled controls cannot normalize those values; restore equal zone brightness through a supported method and retry.

Switching to USB is a separate compatibility check: v1.6 has no USB control profile for Basilisk V3 Pro or V3 X HyperSpeed. Check the [USB catalog](Supported-Devices) before expecting a cable/receiver to expose controls. Recognized Bluetooth name aliases are listed in [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

After a Bluetooth mismatch or timeout, wake/reconnect and choose Detect to inspect the current setting. A reported failure does not prove no earlier zone/stage write took effect. Both profiles still need physical verification.

## Some controls are absent or an effect is refused

Controls depend on model capabilities and valid reads. Viper V2 Pro/DeathAdder V3 Pro USB profiles expose DPI/stages/polling, without lighting or motorized-wheel controls. Ornata V3 X lacks Wave; newer catalogued keyboard families include it. Bluetooth profiles offer DPI/brightness/Static, without polling or wheel modes.

A failed setting read removes its control rather than fabricating a default. Click Detect to retry; inspect JSON `settings` and `error`. For USB commands across devices, use an exact ID so an unrelated non-lighting model does not cause validation failure. See [CLI reference](CLI-Reference).

USB Basilisk V3's Rainbow is static; Spectrum animates. Per-key keyboard colors and multi-step macros are not implemented. See [Lighting](Lighting).

## Brightness or displayed lighting differs from the device

USB status brightness is raw 0–255; writes and sliders use percentages. Basilisk V3 reads wheel brightness, which does not prove all LEDs are equal after separate LED writes. Click Detect after external changes to update valid brightness reads.

Effects initially show **Choose**, and later selections/colors remain per-device session state rather than firmware effect read-back. Selecting Static applies the current local picker color; detection alone applies nothing. Those choices reset across app launches even if hardware lighting persists. Bluetooth color reads validate availability/results without seeding the picker. V3 Pro's unequal zone brightness removes both slider and Static controls.

## Assignments do not run or recording is interrupted

Check **Enabled**, the pause toggle, active count, and editor errors. Both editors preserve their pause setting across relaunches, so reopening the app will not unpause assignments; turn the relevant toggle off explicitly. Use an F key or a trigger with Command, Control, or Option. Choose a trigger not reserved by macOS/another app. Outputs cannot match enabled keyboard triggers.

Sending shortcuts needs Accessibility. Release physical modifiers within three seconds and keep the target app active. Saved apps must still exist; websites need a full HTTP(S) URL. If temporary Secure Keyboard Entry disrupts input tools, turn it off and retry; see [Keyboard privacy](Keyboard-Privacy).

Mouse recording/assignments always require Accessibility. Use **Allow Accessibility…**, return, then **Retry**. In v1.6 permission status refreshes while the editor is open; Retry recreates the monitor and can restart an interrupted capture. If the editor still cannot recover, quit and reopen as advised. A ten-second capture without an event may mean that control is handled in firmware or emits another event type; left/right clicks, scrolling, and firmware-only controls cannot be assigned here.

Recording keyboard trigger/output keys or mouse output keys suspends both assignment systems. Existing consumed mouse releases are drained and queued actions cancelled so recording does not fire an assignment. Unreadable saved rules are preserved with editing blocked. See [Keyboard shortcuts](Keyboard-Shortcuts) and [Mouse buttons](Mouse-Buttons).

The editors/photos require v1.5 or later; discovery/Bluetooth/temporary privacy require v1.6. Check the embedded version if a feature is missing.

## A script succeeds but a device did not change

Exit 0 does not mean every device was reached. Without an exact `--id`, a settings command can print an open error on stderr, skip that device, and succeed on another one. Use the exact selector from `detect`, keep stderr visible, and request the relevant read-back after the write. `detect` itself can exit 0 with per-device errors in JSON; `status` can exit 0 with missing settings.

Conversely, a failed multi-device write can leave earlier targets changed without printing their buffered success lines. Do not infer that nothing happened from empty stdout, and do not immediately repeat a broad command. Inspect the intended devices individually first. See [CLI exit status and partial results](CLI-Reference#exit-status-and-partial-results).

## Gather diagnostics

Begin with software/connection metadata and JSON; this is usually more useful than probing every setting variant:

```sh
CLI='/Applications/RazerCtl.app/Contents/MacOS/razerctl-core'
sw_vers -productVersion
uname -m
"$CLI" inventory
"$CLI" detect
```

The app footer/About identifies its release version; the CLI has no `--version` flag. `inventory` does not open/query hardware, while `detect` queries known USB controls. Bluetooth UI state comes from its separate backend and is not in the CLI's native control results.

When transport details are needed, proceed to these reads, one at a time:

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
tail -n 100 /tmp/razerctl-widget.log
"$CLI" probe
DEVICE_ID='paste-your-supported-USB-device-id-here'
"$CLI" brightread --id "$DEVICE_ID"
RAZERCTL_DEBUG=1 "$CLI" status --id "$DEVICE_ID"
```

Before `brightread`, set `DEVICE_ID` to the exact supported USB device from Detect. This scopes its eight brightness-query variants; unsupported responses are expected, especially on non-lighting models. `probe` ignores selectors and sends firmware requests to every present exact catalogued USB control collection. Do not broaden probing indiscriminately: historical notes record resets when reports target inappropriate collections. Added interface-0 receiver paths must follow their exact documented tuples.

Run diagnostics sequentially. GUI commands share a queue, but separate CLI processes or another controller can compete. Quit other RazerCtl copies while investigating. Logs show core calls, errors, and exits, except recurring inventory checks; native Bluetooth is a separate backend. Review IDs, serials, local paths, and assignment destinations before sharing.

## Build or bundle problems

Use an output path outside synced folders; iCloud File Provider can evict bundle contents or add attributes that disrupt signing. A custom `WIDGET_APP` path is removed by the build, so choose an unused destination.

Keep the bundled core named **`razerctl-core`**. On case-insensitive filesystems, `razerctl` and GUI `RazerCtl` collide; overwriting the core can cause repeated launches. The build script checks distinct executables and CLI behavior.

For Swift errors, check `xcode-select -p` and `swiftc --version`. Macro/plugin failures mentioning sandbox execution can originate from compiler restrictions. Run isolated tests in an environment permitting Xcode's compiler plugin rather than treating compiler errors as device failures.

## Update failures and backups

Use **Check for Updates…** to force a request and check network access. The installation directory must be writable. A v1.6 updater requires executable GUI/core and a valid candidate signature satisfying the running app's designated requirement; altered resources/nested code or another identity fail before replacement. A source build signed ad hoc or with another identity may reject the public release; use the manual backup/install procedure instead of bypassing verification. Platform compatibility still needs checking.

On a synchronous replacement/process-start error, v1.6 attempts rollback. If restoration fails, preserve the `RazerCtl.previous-<UUID>.app` path reported by the error. The updater does not monitor crashes after process creation; a successor that fails before confirmation can leave a backup without automatic restoration.

For manual recovery, quit RazerCtl copies, preserve both the failed candidate and backup, then use Finder to restore the known-good backup to the intended installed `RazerCtl.app` path or reinstall the intended release. Confirm launch and basic controls before deleting backups. Successful successor confirmation normally removes the transaction backup; a leftover backup alone is not proof the installed app is healthy or damaged.

The message **“the release zip has no RazerCtl.app”** is broader than its wording: v1.6 also uses it when extraction or quarantine-removal commands exit nonzero, or candidate version metadata is missing. It does not by itself prove the app bundle was absent. Keep the existing app/backup and use the [manual installation procedure](Installation#install-the-v16-release) if a fresh download still fails; do not bypass signature checks.

Successor backup cleanup is best-effort. A deletion failure can leave the backup even after an update confirmation, and the marker is cleared without a cleanup retry. Check the installed app's launch/version/basic controls before deciding whether an old backup is still needed.

An older v1.5 updater upgrading to v1.6 uses its older `RazerCtl.old.app` path and lacks the new general rollback. Inspect both bundles and restore the saved copy if needed. See [Updates and privacy](Updates-and-Privacy) for the version distinction.

## Report an issue

Include tag/source commit, Mac architecture and macOS version, exact model/product ID, USB receiver versus Bluetooth, GUI or CLI, reproduction steps, relevant exit/output, and a reviewed log excerpt. Distinguish physical observations from automated checks. Remove private paths, serial/control IDs if unnecessary, and assignment destinations before posting to [GitHub Issues](https://github.com/adrianhurtado88/razerctl/issues).

[Home](Home) · [Installation](Installation) · [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth) · [Development](Development)

Sources: [CLI output and validation](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/main.rs), [Bluetooth errors/capability gates](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/Bluetooth.swift), and [updater recovery](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/AppUpdate.swift).
