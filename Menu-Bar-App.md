# Menu-bar app

RazerCtl is a native SwiftUI/AppKit menu-bar app. Click the keyboard-shaped icon to show or hide the panel. The bundle uses `LSUIElement`, so a missing Dock icon is expected.

## Device sections and discovery

Version 1.6 shows discovered Razer devices with model name, connection type, and appropriate controls or an error/unsupported message. Known artwork is used when available; other models get generic symbols. No detected devices produces an empty state.

Discovery runs at launch, on panel open, through **Detect**, and when the three-second inventory check sees a change. It reads firmware and settings without applying defaults. A failed or undecodable USB device-list result retains the previous combined inventory with controls disabled. A Bluetooth-wide failure has a separate message and can remove native Bluetooth rows while USB remains usable. Overlapping scans are coalesced.

Each supported USB control path or native Bluetooth UUID has a separate state store. Commands target that exact device, including when two identical models are connected. Local color/effect choices remain independent and survive rescans while the same device ID remains present. If its entry disappears and later returns, its local choices reset. All device operations share a serial background queue. See [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

## Lighting

A Lighting menu offers the effects in the device's profile. It initially says **Choose** because the current effect cannot be queried. Choosing **Static** reveals the picker immediately and schedules the local picker color using the same 0.25-second debounce as subsequent color changes. A 0–100% Brightness slider is shown only after a valid brightness read. Effect/color selections are session state; they are not saved across launches or populated from firmware color reads.

Pointer dragging updates the display and sends one command on release. Keyboard and accessibility adjustments commit immediately. Static-color changes are debounced for 0.25 seconds; pending changes are cancelled when the selected effect changes or that device disappears. Successful detection reads update brightness, including after external changes followed by Detect.

USB Basilisk V3's **Rainbow** is a static preset across 11 side-strip zones; **Spectrum** animates. Bluetooth profiles currently offer Static color. Viper V2 Pro and DeathAdder V3 Pro USB profiles have no lighting controls. See [Lighting](Lighting).

## Mouse performance

Expand **Mouse performance** when at least one supported setting was read successfully:

| Control | Availability and behavior |
| --- | --- |
| DPI preset | Uses device-reported stage values when available. Otherwise offers 400/800/1600/3200/6400 as suggested values, not a recovered onboard stage list. Appears only when current DPI was read successfully and selects a DPI value |
| Custom DPI | Enforces 100–26000 for USB Basilisk V3, 100–30000 for USB Viper V2 Pro/DeathAdder V3 Pro, or the Bluetooth profile's documented range; choose Apply or press Return |
| Polling rate | USB profiles: 125, 500, or 1000 Hz when a valid rate was read |
| Free-spin scroll | USB Basilisk V3 only, after a valid scroll-mode read; off selects tactile mode |

For USB mice, the app displays the X-axis DPI and stage values only. Choosing a preset or applying a custom DPI value writes equal X/Y values, including when the previous setting was asymmetric. Use CLI `info`/`status` to inspect both axes and `dpi <x> <y>` when you want distinct values.

Unreadable settings do not become fabricated slider values or enabled controls. Use **Detect** to retry. The GUI changes current DPI; USB CLI `stages` configures the full stage list and active index, and CLI `dpi` also supports separate X/Y values. Bluetooth DPI behavior and read-back requirements are covered in [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth).

## Assignments and keyboard privacy

**Customise shortcuts…** and **Customise buttons…** open the local assignment editors. **More → Keyboard Shortcuts…** and **Mouse Buttons…** work even without a connected Razer device. They were introduced in v1.5 and remain available in v1.6.

Needs-attention messages point to editor errors. Key recording suspends the relevant keyboard and mouse assignments to prevent accidental actions. See [Keyboard shortcuts](Keyboard-Shortcuts) and [Mouse buttons](Mouse-Buttons).

Under supported keyboards, **Secure Keyboard Entry** requests temporary privacy with a ten-minute countdown. Every keyboard section observes the same app-wide request. It continues when the panel closes. RazerCtl attempts release at the deadline and on sleep, user switching, or quit; a macOS disable failure leaves an error and ownership retained for retry. The status can remain active because another app owns secure input. See [Keyboard privacy](Keyboard-Privacy) for limitations and recovery.

## More menu and updates

**More** contains **Keyboard Shortcuts…**, **Mouse Buttons…**, **Check for Updates…**, **About RazerCtl**, and **Quit RazerCtl**. While temporary privacy is active it also offers **Turn Off Temporary Privacy**.

The footer displays the embedded version, update-check result, available release and **Update** button, or an update error. The v1.6 updater validates the downloaded app and retains a rollback backup until the successor confirms its launch. See [Updates and privacy](Updates-and-Privacy).

[Home](Home) · [Lighting](Lighting) · [Device discovery and Bluetooth](Device-Discovery-and-Bluetooth) · [Keyboard privacy](Keyboard-Privacy)

Source: [menu-bar/main.swift](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/main.swift).
