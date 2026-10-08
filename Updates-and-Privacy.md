# Updates and privacy

## Release checks

RazerCtl checks `https://api.github.com/repos/adrianhurtado88/razerctl/releases/latest` at launch and when the panel is opened. Automatic checks are throttled to one per ten minutes using a timestamp in UserDefaults; they are not a timer that runs every ten minutes in the background. **Check for Updates…** forces a check immediately.

The app compares numeric version components, selects the first ZIP asset from a newer release, and offers **Update** in the footer. A failed manual check shows a network message; an automatic failure can remain silent. Device control itself works through local USB and does not require a GitHub account or an internet connection.

Version 1.5 includes assignment editors and product photos that the older v1.4 tag lacks. A v1.4 installation can now detect v1.5 through **Check for Updates…**. Check the release’s platform requirements before installing it.

## What the updater does

After you choose **Update**, it downloads the ZIP, extracts into a temporary directory, checks for `RazerCtl.app/Contents/MacOS/RazerCtl`, and compares the downloaded app's signing-team metadata with the running app's. It renames the current bundle to `RazerCtl.old.app`, moves the new bundle into place, removes quarantine, launches the replacement, and exits. The next app instance removes the old bundle and update temporary directories and shows an update confirmation.

The comparison uses `codesign -dv --verbose=4` and its `TeamIdentifier` field. **The update path does not run `codesign --verify` or a notarization check on the downloaded bundle.** The build script separately verifies the bundle it builds. This distinction matters when describing what “signature-verified” means in the README.

Updates need network access and write access to the app's containing directory. A stable signing identity is intended to preserve macOS privacy grants; grants may still need attention after an ad-hoc rebuild, identity change, or installation move. The updater does not establish that a newer release's CPU/OS requirements match your Mac. Check [Supported devices and platforms](Supported-Devices) and the release notes before updating.

## Permissions

| Permission | Used for |
| --- | --- |
| Input Monitoring | Opening the keyboard control collection from RazerCtl |
| Accessibility | Posting an output shortcut and intercepting assigned mouse-button clicks |

Keyboard hotkeys are registered through Carbon for selected combinations; the shortcut editor does not install a general keyboard event tap. The mouse monitor subscribes only to extra-button down, up, and drag events, and is active when enabled assignments, capture, or draining consumed clicks need it. It does not subscribe to left/right clicks, keyboard events, pointer motion, or scrolling.

## Local data and network behavior

The app stores assignment rules and pause flags in UserDefaults under bundle identifier `local.razerctl.widget`:

- `keyboardShortcutRules.v1`, `keyboardShortcutsPaused`
- `mouseButtonRules.v1`, `mouseButtonsPaused`
- Update timestamps and a post-update confirmation marker

Rules contain their names, chosen key/button combinations, action types, and app paths or website destinations. They are local and not synchronized by razerctl. No rules or permission requests are installed by default. Unreadable saved rule data is kept instead of overwritten.

Every core invocation's arguments, output, and exit code are appended to `/tmp/razerctl-widget.log`. This is device-command logging rather than a record of ordinary typing or assigned button actions. The log has no rotation implemented in current source. Review logs and exported preferences before sharing them, particularly if they include local app paths or assignment destinations.

The app contacts GitHub for release metadata and downloads when updating. Website assignments open HTTP(S) addresses in the normal browser, and app assignments launch the selected installed app. The code does not implement a cloud account, assignment-sync service, or telemetry subsystem.

[Home](Home) · [Installation](Installation) · [Troubleshooting](Troubleshooting)

Sources: [update implementation](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/menu-bar/main.swift), [keyboard storage](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/menu-bar/KeyboardShortcuts.swift), and [mouse storage](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/menu-bar/MouseButtons.swift).
