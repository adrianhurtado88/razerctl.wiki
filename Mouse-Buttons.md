# Mouse buttons

**Availability:** this editor is included starting with v1.5 and remains in v1.6. The older v1.4 release lacks it; [upgrade or build the release source](Installation).

Assignments replace selected middle, side, or extra button-click events across **all mice on this Mac** while RazerCtl runs. They are saved locally, and no rules are installed by default. They do not rewrite the Basilisk's onboard button mappings.

## Create an assignment

1. Open **Customise buttons…** under the mouse, or **More → Mouse Buttons…**. The More entry is available without a connected Razer mouse.
2. Use **Allow Accessibility…** and enable RazerCtl in **System Settings → Privacy & Security → Accessibility**. Return to the editor and choose **Retry** if necessary.
3. Add an assignment and name it.
4. Choose **Middle click**, **Side button 1**, or **Side button 2**, or choose **Record a mouse button…** and click the intended physical button within ten seconds.
5. Choose **Send a shortcut**, **Open an app**, or **Open a website**, then record the keys, select an installed app, or enter a complete HTTP(S) address.
6. Keep **Enabled** on and choose **Save**.

Recording is the best way to identify a physical control: macOS button numbers do not establish where that button is positioned on a particular mouse. Internally middle is button 2, side buttons are 3 and 4, and validated assignable events range from 2 through 31.

## How clicks behave

An assigned click's down/up events are consumed, and its action runs **once on release**. Related drags are consumed while that assigned button is held. Unassigned clicks pass through. The app preserves left and right clicks and does not subscribe to pointer motion or scroll-wheel events.

Mouse-button recording pauses assigned mouse actions, consumes the captured click, and does not run its action. Recording an output key combination suspends mouse actions and keyboard hotkeys while keys are captured. Recording a keyboard assignment trigger or output also suspends mouse actions in v1.6. Closing the editor or moving focus away cancels button recording. A ten-second timeout reports that no button was detected.

All mouse assignments require Accessibility, including actions that open apps or websites, because the app must intercept the original click. Sending a shortcut also uses the action runner's modifier-release and focus checks described in [Keyboard shortcuts](Keyboard-Shortcuts).

## Pause and recovery

Turn on **Pause assignments** to suspend all mouse rules, or disable one rule and save. The global pause state persists across relaunches; reopening RazerCtl does not unpause it. Turn the toggle off explicitly when ready. Deleting or disabling a rule restores ordinary button behavior. If the rule changes while its click is held, the already-consumed release is drained and the pending action is cancelled. Quitting RazerCtl removes its event handling.

Duplicate enabled assignments for the same button are rejected. The editor reports permission/monitor failures, invalid rules, and action errors. In v1.6, access is rechecked every half-second while the editor is open. **Retry** tears down the old monitor and rechecks access; after an interrupted button capture it starts recording again. If recovery still fails, quit and reopen RazerCtl as the editor advises. Unreadable saved-rule data is retained and protected against overwriting.

## Physical controls that may not be assignable

DPI buttons, scroll-mode controls, and wheel tilt may be handled inside the mouse or emit something other than macOS extra-button events. If recording sees no click, this editor cannot assign that control. It does not establish physical button behavior merely from the Basilisk model name. Existing DPI and scroll-mode device controls remain available separately.

The regression suite checks routing using fake input and monitors; the native window, actual permissions, and physical Basilisk buttons require hands-on verification.

[Home](Home) · [Keyboard shortcuts](Keyboard-Shortcuts) · [Troubleshooting](Troubleshooting)

Source: [MouseButtons.swift](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/MouseButtons.swift).
