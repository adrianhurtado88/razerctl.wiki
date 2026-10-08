# Troubleshooting

## The app cannot run on this Mac

The v1.5 download contains arm64 binaries and its GUI targets macOS 27.0. Its plist's 12.0 declaration does not make that executable compatible with earlier macOS or Intel Macs. See [Supported devices and platforms](Supported-Devices) and consider a source build with an appropriate local toolchain. Such configurations still need verification.

The app is not notarized. The project's release installation procedure removes quarantine from the downloaded project bundle only; see [Installation](Installation). Do not disable Gatekeeper globally.

## Keyboard controls do nothing or say “not permitted”

Enable **RazerCtl** in **System Settings → Privacy & Security → Input Monitoring**, quit, and relaunch it. The GUI needs this grant to open the Ornata's control collection. If an ad-hoc rebuild has invalidated the grant, use the project's targeted reset procedure:

```sh
tccutil reset ListenEvent local.razerctl.widget
```

This resets RazerCtl's Input Monitoring grant. Relaunch and re-enable it afterward. Prefer a stable signing identity for future builds. When invoking the core directly from a terminal, permissions belong to that execution context; the GUI grant may not cover it. Running with `sudo` is not the documented permission fix.

## No device appears, or it is detected but unreachable

Set the core path for your installation, then compare detection with communication:

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
"$CLI" list
"$CLI" status
"$CLI" info
```

`list` checks USB presence for only the two known product IDs. `status` and `info` must open the exact control collection and obtain firmware. A device can be detected while control access fails. Inspect `keyboard_error`/`mouse_error`, check permissions, confirm the exact model, reconnect it, and reopen the panel. Try a direct USB connection if a hub obscures the expected interface; support across hubs is not established.

The panel refreshes on launch, open, and after its commands, not continuously. Closing and reopening it is the normal refresh after hot-plugging. No matching device or a partial status can produce successful but empty/incomplete CLI output.

## An effect is refused

Wave works on the Basilisk, and Breath works on the Ornata. Target them explicitly:

```sh
razerctl effect wave --dev mouse
razerctl effect breath --dev keyboard
```

`--dev` filters only `effect` and `brightness`. A command without it can apply sequentially to both devices and stop on a refusal. Per-key Ornata colors and breathing on the Basilisk are outside known hardware support. Mouse Rainbow is static; Spectrum is animated. See [Lighting](Lighting).

## Brightness or displayed lighting does not match

`status` brightness is a raw byte (0–255), while CLI writes and GUI sliders use percentages. The mouse read is the wheel LED; it does not prove that all LEDs have equal brightness after per-LED CLI changes. GUI sliders are seeded once from status, and effect/color selections are local state without firmware read-back. Relaunch to reseed brightness and use [CLI reference](CLI-Reference) for exact output semantics.

## Shortcut or mouse editors are missing

They are included starting with v1.5. The older v1.4 release predates them; choose **Check for Updates…** to upgrade, or build current source as described in [Installation](Installation).

## An assignment does not run

In the relevant editor, check **Enabled**, the pause toggle, active count, and displayed errors. Use an F key or a keyboard trigger containing Command, Control, or Option. Choose a different trigger if macOS or another app reserves it; output shortcuts cannot match enabled keyboard assignment triggers.

Sending shortcuts needs Accessibility. Release physical modifier keys within three seconds and keep the target app active. Opening an app requires the saved `.app` still to exist; websites require a full HTTP(S) URL.

Mouse assignments and recording always need Accessibility. Use **Allow Accessibility…**, then **Retry**. Record the physical button instead of assuming its side-button identity. If the ten-second capture reports no event, that control may be handled in firmware or emit a different event type. Left/right clicks, scroll events, and firmware-only DPI/scroll controls cannot be assigned here.

Unreadable saved assignments are retained and editing is blocked to avoid losing data. Preserve them for diagnosis rather than clearing all defaults. For detailed behavior see [Keyboard shortcuts](Keyboard-Shortcuts) and [Mouse buttons](Mouse-Buttons).

## Gather device diagnostics

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
tail -n 100 /tmp/razerctl-widget.log
"$CLI" probe
"$CLI" brightread
RAZERCTL_DEBUG=1 "$CLI" status
```

`probe` sends firmware requests only to the two whitelisted control collections. `brightread` tries brightness query variants; expected unsupported-command results can identify the wrong class/LED combination. Do not broaden probing to input collections: the project records device resets when reports are sent to them.

Run diagnostics and device commands sequentially. The GUI serializes its own work, but separate CLI processes or another peripheral controller can compete for access. Quit other copies of RazerCtl while investigating. The GUI log records device calls, output, and exit codes; inspect it for `CORE MISSING`, spawn failures, and device errors.

## Build or bundle problems

Use the script's default temporary output path outside synced folders. iCloud File Provider can evict bundle contents or add attributes that disrupt signing. A custom `WIDGET_APP` destination is removed by the build, so choose it deliberately.

Keep the Rust core named **`razerctl-core`** inside the bundle. On case-insensitive macOS filesystems, `razerctl` and `RazerCtl` collide; a GUI overwriting the core can cause repeated app launches. The build script checks distinct executables and CLI behavior.

For Swift compile errors, verify `xcode-select -p` and `swiftc --version`. Macro/plugin errors mentioning a sandbox can originate from restricted compiler execution; run the isolated regression suite in an environment that allows Xcode's compiler plugin. Do not infer hardware failure from compiler errors.

## Update problems

Force **Check for Updates…** and check network access if it reports failure. Automatic checks are throttled and triggered by launch/panel open. An offered update needs a downloadable ZIP, the expected app structure, matching signing-team metadata, and a writable installation directory. See [Updates and privacy](Updates-and-Privacy).

If a replacement fails after the old bundle is renamed, inspect the installation directory for `RazerCtl.old.app` and the new bundle before attempting recovery; current code does not implement a general rollback. Restore a known-good backup or reinstall the intended release if required. Check its platform requirements first.

## Report an issue

Include the release tag or source commit, Mac architecture and macOS version, exact device model/USB ID, whether you used GUI or CLI, reproduction steps, command exit/output, and a relevant reviewed log excerpt. Distinguish observed physical behavior from automated tests. Remove private paths and assignment destinations before posting to [GitHub Issues](https://github.com/adrianhurtado88/razerctl/issues).

[Home](Home) · [Installation](Installation) · [Development](Development)
