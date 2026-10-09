# Keyboard privacy

Version 1.6 includes an app-owned, temporary request for macOS **Secure Keyboard Entry**. It does not keep a typing log or guarantee completely untraceable typing. The receiving app can still read or save input, including command history.

## Enable and turn off temporary mode

Under a supported keyboard section, turn on **Secure Keyboard Entry**. The status shows the temporary mode and remaining time. It has a ten-minute shutoff deadline, and its timer continues when the panel closes. At that deadline RazerCtl asks macOS to release its request; if macOS refuses, the app retains ownership, shows an error, and retries on subsequent timer checks. Ten minutes is not a guaranteed hard maximum in that failure case.

The visible section is headed **Secure Keyboard Entry**, while its switch's accessibility label is **Temporary keyboard privacy**. A countdown such as **On · 9:59 remaining** indicates RazerCtl owns the temporary request; **Enabled by another app** indicates system-wide secure input with RazerCtl's own switch off.

Turn the switch off to release RazerCtl's request, or use **More → Turn Off Temporary Privacy** while it is active. RazerCtl also attempts to release its request on sleep, user switching, and quit; a failed release is not silently reported as off. The setting is not saved across launches.

Every supported keyboard section observes the same app-wide owner. Adding, removing, or rescanning devices does not create extra requests or reset the countdown. Keeping the panel open is unnecessary. The implementation uses a monotonic deadline and App Nap protection while it owns the request without preventing Mac sleep.

## Understand the status

The displayed Secure Keyboard Entry status is **system-wide**. RazerCtl checks it once a second while the panel is open or temporary mode is active. Another application can keep secure input active after RazerCtl's switch is turned off; RazerCtl only releases its own request.

Open the **ⓘ About keyboard privacy** popover for the disclaimer and details. An enable/disable failure is shown explicitly. **Turning off…** at an expired countdown does not confirm release: if macOS rejected the request, ownership is still retained and retries continue. Try turning it off again or quit RazerCtl as the app advises.

## Limits and interaction with other tools

Secure Keyboard Entry can help block other apps from capturing typing, but does not hide input from the receiving application. It can interfere with global shortcuts, remapping, and accessibility tools. If an assignment or input tool stops responding during temporary mode, turn it off and retry.

Apple recommends enabling secure input in the application receiving sensitive typing. For Terminal, choose **Terminal → Secure Keyboard Entry**; see [Apple's Terminal guide](https://support.apple.com/guide/terminal/use-secure-keyboard-entry-trml109/mac).

RazerCtl's shortcut rules use selected Carbon hotkeys, and its mouse monitor receives extra-button events. Device-command logging is separate from ordinary typing; see [Updates and privacy](Updates-and-Privacy) for what is stored and logged.

[Home](Home) · [Menu-bar app](Menu-Bar-App) · [Keyboard shortcuts](Keyboard-Shortcuts) · [Troubleshooting](Troubleshooting)

Sources: [privacy state, timer, UI, and lifecycle cleanup](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/main.swift) and [project README](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/README.md).
