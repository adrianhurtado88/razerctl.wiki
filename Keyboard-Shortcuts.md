# Keyboard shortcuts

**Availability:** this editor is included starting with v1.5 and remains in v1.6. The older v1.4 release lacks it; [upgrade or build the release source](Installation).

Assignments are Mac-wide shortcuts while RazerCtl runs. They apply across keyboards, including non-Razer keyboards. Rules persist locally in the app's UserDefaults; none are created by default. They are not Ornata firmware remappings, per-device profiles, or multi-step macros.

## Create an assignment

1. Open **Customise shortcuts…** under the keyboard, or **More → Keyboard Shortcuts…**. The More entry also works without a connected Razer keyboard.
2. Choose **Add assignment** or the plus button and give it a name.
3. Under **When I press**, click **Record keys…** and press your trigger.
4. Choose **Send a shortcut**, **Open an app**, or **Open a website** under **Do this**.
5. Record the output keys, choose an installed `.app`, or enter a complete `https://` or `http://` URL.
6. Leave **Enabled** on and choose **Save**.

For the trigger, use an F key (F1–F20 where available), or a combination containing Command, Control, or Option. Ordinary typing keys alone and Shift-only typing combinations are rejected as triggers. The output can be a single nonmodifier key. F1–F12 may need Fn depending on the Mac's keyboard settings. Esc without modifiers cancels recording.

For example, assign F6 to open an installed app, or Control–Option–S to send another key combination. Use a trigger that macOS and your other applications do not already reserve.

## Permissions and execution

Sending a shortcut requires **System Settings → Privacy & Security → Accessibility → RazerCtl**. **Allow Accessibility…** in the editor opens the relevant setting. Opening an app or website does not require this additional permission.

The output shortcut goes to the active application after physical modifiers are released. The runner waits up to three seconds. Switching the active app during that wait cancels the output; continuing to hold modifiers produces a release-keys error. Holding a trigger does not repeatedly fire its assignment.

## Edit, disable, pause, or delete

Select an assignment to edit it and save. Turn off **Enabled** and save to disable one rule; turn on **Pause shortcuts** to suspend all rules. Delete removes the selected assignment. Quitting RazerCtl unregisters its hotkeys.

While keyboard trigger or output keys are recorded, existing keyboard and mouse assignments are suspended. Recording output keys in the mouse editor also suspends keyboard assignments. Pausing, recording keys, saving or deleting an assignment, and shutdown cancel pending output. Merely changing an unsaved draft is not a cancellation step. Disabled or paused rules remain saved and can be re-enabled. **Pause shortcuts** also persists across relaunches: reopening RazerCtl does not unpause it; turn the toggle off explicitly when ready.

Duplicate enabled triggers are rejected. Sending a shortcut that matches any enabled keyboard assignment's trigger is also rejected to prevent direct and indirect loops. macOS-reserved shortcuts and registration conflicts show an error. When shortcuts are active, an edit that cannot register is rejected and the previous saved rule is kept; its registration is restored when possible. Rules saved while paused are checked for registration conflicts when shortcuts resume. A conflict reported at that point does not roll back the already saved edit.

If the editor says saved shortcuts could not be read, the original stored data is retained and writes are blocked. Keep the data for diagnosis; do not clear all preferences as a first troubleshooting step.

The keyboard shortcut implementation registers only chosen Carbon global hotkeys; it does not install a general keyboard event tap or record ordinary typing. Opening websites or apps still has the normal effects of those actions.

Secure Keyboard Entry can interfere with global input tools; see [Keyboard privacy](Keyboard-Privacy) if shortcuts stop responding during temporary privacy.

[Home](Home) · [Mouse buttons](Mouse-Buttons) · [Updates and privacy](Updates-and-Privacy) · [Troubleshooting](Troubleshooting)

Source: [KeyboardShortcuts.swift](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/KeyboardShortcuts.swift).
