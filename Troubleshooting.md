# Troubleshooting

## The app cannot run on this Mac

The v1.6 download is arm64, and its GUI targets macOS 27.0. The plist's older 12.0 declaration does not make the executable compatible with Intel or earlier macOS. See [Supported devices and platforms](Supported-Devices); source builds on those configurations remain unverified.

The app is not notarized. [Installation](Installation) documents the project's targeted quarantine-removal procedure for its downloaded bundle. Do not disable Gatekeeper globally.

## Keyboard controls say “not permitted”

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

Replace the placeholder. Reconnect, retry permissions, or try a direct USB connection if a hub changes interface visibility. Multiple devices are targeted independently; a missing ID is not redirected to another unit. A failed overall scan keeps the previous inventory visible with controls disabled. See [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

## Bluetooth device does not appear or a command fails

Pair/connect the mouse in macOS Bluetooth settings, enable the adapter, wake the mouse, allow **Privacy & Security → Bluetooth → RazerCtl**, then click Detect. The native backend retrieves system-connected devices exposing the vendor service; it does not pair or scan nearby unpaired devices.

Only Basilisk V3 X HyperSpeed and Basilisk V3 Pro have initial native profiles. Known exact name aliases are part of identification, so renaming can leave a device unsupported. The Rust CLI cannot configure Bluetooth devices. Unknown Bluetooth HID entries do not establish native support.

Basilisk V3 Pro requires the default live/projection bank (`1`) and equal brightness across its three zones for the shared slider. Other banks or unequal values can disable relevant controls with an error. Bluetooth exchanges need notifications, complete matching responses, acknowledgements, and confirmed read-back. After a mismatch or timeout, reconnect/wake and choose Detect to see the current setting. Both profiles still need physical verification.

## Some controls are absent or an effect is refused

Controls depend on model capabilities and valid reads. Viper V2 Pro/DeathAdder V3 Pro USB profiles expose DPI/stages/polling, without lighting or motorized-wheel controls. Ornata V3 X lacks Wave; newer catalogued keyboard families include it. Bluetooth profiles offer DPI/brightness/Static, without polling or wheel modes.

A failed setting read removes its control rather than fabricating a default. Click Detect to retry; inspect JSON `settings` and `error`. For USB commands across devices, use an exact ID so an unrelated non-lighting model does not cause validation failure. See [CLI reference](CLI-Reference).

USB Basilisk V3's Rainbow is static; Spectrum animates. Per-key keyboard colors and multi-step macros are not implemented. See [Lighting](Lighting).

## Brightness or displayed lighting differs from the device

USB status brightness is raw 0–255; writes and sliders use percentages. Basilisk V3 reads wheel brightness, which does not prove all LEDs are equal after separate LED writes. Click Detect after external changes to update valid brightness reads.

Effects initially show **Choose**, and later selections/colors remain local per-device state rather than firmware effect read-back. Detection does not apply defaults. Bluetooth V3 Pro's shared slider is unavailable for unequal zone brightness.

## Assignments do not run or recording is interrupted

Check **Enabled**, the pause toggle, active count, and editor errors. Use an F key or a trigger with Command, Control, or Option. Choose a trigger not reserved by macOS/another app. Outputs cannot match enabled keyboard triggers.

Sending shortcuts needs Accessibility. Release physical modifiers within three seconds and keep the target app active. Saved apps must still exist; websites need a full HTTP(S) URL. If temporary Secure Keyboard Entry disrupts input tools, turn it off and retry; see [Keyboard privacy](Keyboard-Privacy).

Mouse recording/assignments always require Accessibility. Use **Allow Accessibility…**, return, then **Retry**. In v1.6 permission status refreshes while the editor is open; Retry recreates the monitor and can restart an interrupted capture. If the editor still cannot recover, quit and reopen as advised. A ten-second capture without an event may mean that control is handled in firmware or emits another event type; left/right clicks, scrolling, and firmware-only controls cannot be assigned here.

Recording keyboard trigger/output keys or mouse output keys suspends both assignment systems. Existing consumed mouse releases are drained and queued actions cancelled so recording does not fire an assignment. Unreadable saved rules are preserved with editing blocked. See [Keyboard shortcuts](Keyboard-Shortcuts) and [Mouse buttons](Mouse-Buttons).

The editors/photos require v1.5 or later; discovery/Bluetooth/temporary privacy require v1.6. Check the embedded version if a feature is missing.

## Gather diagnostics

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
tail -n 100 /tmp/razerctl-widget.log
"$CLI" probe
"$CLI" brightread
RAZERCTL_DEBUG=1 "$CLI" status
```

`probe` sends firmware requests only to exact catalogued USB control collections and ignores selectors. `brightread` tries brightness-query variants and may report unsupported responses. Do not broaden probing indiscriminately: historical development notes record resets when reports target inappropriate collections. The newly catalogued interface-0 receiver paths must follow their documented exact tuples.

Run diagnostics sequentially. GUI commands share a queue, but separate CLI processes or another controller can compete. Quit other RazerCtl copies while investigating. Logs show core calls, errors, and exits, except recurring inventory checks; native Bluetooth is a separate backend. Review IDs, serials, local paths, and assignment destinations before sharing.

## Build or bundle problems

Use an output path outside synced folders; iCloud File Provider can evict bundle contents or add attributes that disrupt signing. A custom `WIDGET_APP` path is removed by the build, so choose an unused destination.

Keep the bundled core named **`razerctl-core`**. On case-insensitive filesystems, `razerctl` and GUI `RazerCtl` collide; overwriting the core can cause repeated launches. The build script checks distinct executables and CLI behavior.

For Swift errors, check `xcode-select -p` and `swiftc --version`. Macro/plugin failures mentioning sandbox execution can originate from compiler restrictions. Run isolated tests in an environment permitting Xcode's compiler plugin rather than treating compiler errors as device failures.

## Update failures and backups

Use **Check for Updates…** to force a request and check network access. The installation directory must be writable. A v1.6 updater requires executable GUI/core and a valid candidate signature satisfying the running app's designated requirement; altered resources/nested code or another identity fail before replacement. Platform compatibility still needs checking.

On replacement/launch failure, v1.6 attempts rollback. If restoration fails, preserve and inspect the `RazerCtl.previous-<UUID>.app` path reported by the error, quit running copies, and restore a known-good app or reinstall the intended release. Do not delete a backup before confirming recovery. Successful successor confirmation normally removes that backup.

An older v1.5 updater upgrading to v1.6 uses its older `RazerCtl.old.app` path and lacks the new general rollback. Inspect both bundles and restore the saved copy if needed. See [Updates and privacy](Updates-and-Privacy) for the version distinction.

## Report an issue

Include tag/source commit, Mac architecture and macOS version, exact model/product ID, USB receiver versus Bluetooth, GUI or CLI, reproduction steps, relevant exit/output, and a reviewed log excerpt. Distinguish physical observations from automated checks. Remove private paths, serial/control IDs if unnecessary, and assignment destinations before posting to [GitHub Issues](https://github.com/adrianhurtado88/razerctl/issues).

[Home](Home) · [Installation](Installation) · [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth) · [Development](Development)
