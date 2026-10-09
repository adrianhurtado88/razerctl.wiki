# Updates and privacy

## Release checks

RazerCtl checks `https://api.github.com/repos/adrianhurtado88/razerctl/releases/latest` at launch and on panel open. Automatic checks are throttled to one per ten minutes using UserDefaults; this is not a periodic ten-minute background timer. **Check for Updates…** forces a check immediately.

The app compares numeric version components, chooses the first ZIP asset from a newer release, and offers **Update**. Failed manual checks show a network message; automatic failures can remain silent. Device control works locally without a GitHub account or internet connection.

The current published release is v1.6. Check CPU/OS requirements before upgrading: its downloadable GUI is arm64 and targets macOS 27. The updater does not perform a general compatibility check for the destination Mac.

## The v1.6 updater

After **Update**, the app downloads and extracts into a fresh temporary directory, then validates the staged `RazerCtl.app` before touching the installed copy:

1. Read the candidate's `CFBundleShortVersionString` and require both `RazerCtl` and `razerctl-core` to be executable. This version string is used for successor confirmation; it is not a separate equality check against the offered release tag.
2. Use macOS Security APIs to validate the current app and obtain its designated code-signing requirement.
3. Validate the candidate against that same requirement using strict validation of resources, nested code, and all architectures.
4. Remove quarantine from the staged candidate before starting replacement.

This verifies signed contents and identity; it replaces the older updater's signing-team metadata comparison. It does **not** perform a notarization check. Invalid seals, altered nested controllers/resources, or a mismatched signing identity are rejected by the isolated regression suite.

The transaction then moves the old bundle to a unique neighboring `RazerCtl.previous-<UUID>.app`, installs the candidate, records a pending update marker, and starts the new app process. A synchronous replacement/start error triggers restoration of the old bundle. If recovery itself fails, the error reports the preserved backup path for manual recovery.

The successor checks that the pending marker matches its own installed path and version, and that the backup is a valid neighboring UUID-named path, before attempting to delete the backup and clearing the marker. Backup deletion is best-effort: its error is ignored, the marker is still cleared, and the successor can show an update confirmation while the backup remains. The installing process also attempts temporary extraction-directory cleanup on exit from its update routine.

The updater does **not** supervise later process crashes or perform a hardware-health check. If process creation succeeds but the successor fails before confirmation, a backup can remain without automatic restoration. Keep that backup for manual recovery; see [Troubleshooting](Troubleshooting#update-failures-and-backups).

These protections run **when the updater itself is v1.6**. A v1.5 app upgrading to v1.6 still uses its older implementation during that upgrade: team-metadata comparison, `RazerCtl.old.app` backup, and no general transactional rollback. A manual installation with a saved backup is available through [Installation](Installation).

Updates need network and write access to the installation directory. A source build signed ad hoc or with a different identity may reject the project's release because it does not satisfy the running app's designated requirement. Use the manual installation/backup procedure instead of bypassing verification. Stable signing is intended to preserve privacy grants; an identity change, ad-hoc rebuild, or installation move can still require grants again.

## Permissions and input scope

| Permission | Used for |
| --- | --- |
| Input Monitoring | Supported USB keyboard hardware controls |
| Bluetooth | Native discovery and supported Bluetooth mouse controls |
| Accessibility | Posting output shortcuts and intercepting assigned mouse-button clicks |

Keyboard rules register selected Carbon hotkeys, not a general keyboard event tap. The mouse monitor receives extra-button down/up/drag events while needed for enabled assignments, capture, or draining consumed clicks. It does not subscribe to left/right clicks, keyboard events, pointer motion, or scrolling.

Version 1.6's temporary Secure Keyboard Entry request is app-wide, has a ten-minute shutoff deadline, and is not persisted. RazerCtl attempts release at the deadline and on sleep, user switching, or quit. If macOS rejects release, ownership remains with an error; the expired timer continues retrying, so the deadline is not a guaranteed hard maximum. System-wide secure input can remain active because another app owns a request. It can disrupt global input tools and does not prevent the receiving app from storing typing. See [Keyboard privacy](Keyboard-Privacy).

## Local data and logging

Rules and pause flags are stored in UserDefaults under `local.razerctl.widget`:

- `keyboardShortcutRules.v1`, `keyboardShortcutsPaused`
- `mouseButtonRules.v1`, `mouseButtonsPaused`
- Update timestamps and `pendingSelfUpdate.v1` transaction/confirmation data

Rules contain names, selected keys/buttons, action types, installed-app paths, and website destinations. They remain local; razerctl does not synchronize them. No assignment rules are created by default, and unreadable saved rule data is retained instead of overwritten.

Quitting stops local assignments; their saved rules and pause flags remain for the next launch. Temporary keyboard privacy and effect/color selections are not saved across launches. Hardware lighting/performance persistence belongs to the device and should be tested rather than assumed.

USB core calls other than the frequent `inventory` check are logged with arguments, output, and exit code in `/tmp/razerctl-widget.log`. Logging is for device commands, not ordinary typing or assigned button actions. The file has no implemented rotation. Discovery JSON can contain opaque control-path IDs or device serial metadata, so review diagnostic logs and preferences before sharing them. Do not assume this file is a complete native Bluetooth packet trace.

The app contacts GitHub for release metadata/downloads. Website rules open HTTP(S) addresses in the normal browser; app rules launch the selected installed app. The source does not implement a cloud account, assignment synchronization, or telemetry service.

[Home](Home) · [Installation](Installation) · [Keyboard privacy](Keyboard-Privacy) · [Troubleshooting](Troubleshooting)

Sources: [update UI and staging](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/main.swift), [signature validation and transaction](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/AppUpdate.swift), [keyboard storage](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/KeyboardShortcuts.swift), and [mouse storage](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/MouseButtons.swift).
