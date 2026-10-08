# Menu-bar app

RazerCtl is a native SwiftUI/AppKit menu-bar app. Click the keyboard-shaped icon to show or hide the panel. The bundle uses `LSUIElement`, so a missing Dock icon is expected.

## Device sections

The panel shows a section for each supported device that communicates successfully, or an error section for a detected device that cannot be reached. With no supported devices, it shows an empty state. Version 1.5 and current `main` include product photos for exact known model names and generic symbols when artwork is unavailable; the older v1.4 tag predates these photos.

Each communicating device has:

- A **Lighting** menu restricted to its known effects.
- A color picker when **Static** is selected.
- A **Brightness** slider from 0 to 100%.

Pointer dragging updates the slider display continuously and commits one device command on release. Keyboard and accessibility adjustments commit immediately. Color changes are debounced for 0.25 seconds, and all core commands run sequentially on a background queue.

The GUI initializes effect selections locally as Spectrum; it cannot query the device's active lighting effect or color. Opening the panel does not itself apply that initial selection. Brightness is seeded from real read-back on the first successful status response; later external changes are not continuously synchronized into the sliders. The raw mouse brightness read comes from the scroll-wheel LED.

## Mouse performance

Expand **Mouse performance** to reveal:

| Control | Behavior |
| --- | --- |
| DPI preset | Uses the device-reported stage values, with 400/800/1600/3200/6400 as a UI fallback; choosing a value sends a DPI command |
| Custom DPI | Use the documented Basilisk range of 100–26000 and choose Apply or press Return; the GUI accepts integers from 1, but values below 100 are outside that documented hardware range |
| Polling rate | 125, 500, or 1000 Hz |
| Free-spin scroll | On selects free-spin; off selects tactile mode |

The GUI changes current DPI, not the full onboard stage list. Use CLI `stages` to configure that list or its active index. The CLI also supports separate X and Y DPI values.

## Assignments

**Customise shortcuts…** under the keyboard and **Customise buttons…** under the mouse open their respective editors. The same editors can be opened from **More**, including when the corresponding Razer device is absent. These features are included starting with v1.5 and in current `main`; they are absent from the older v1.4 release.

The panel shows a needs-attention message when an assignment or mouse monitor reports a problem. Open its editor to inspect the error.

## More menu and updates

The **More** button offers **Check for Updates…**, **About RazerCtl**, and **Quit RazerCtl**. Version 1.5 and current `main` also offer **Keyboard Shortcuts…** and **Mouse Buttons…**.

The footer displays the embedded version, a manual update-check result, an available release with an **Update** button, or an update error. An update relaunches the app and shows a completion banner. Read [Updates and privacy](Updates-and-Privacy) for timing, network use, and signing limitations.

Status refresh occurs at launch, on opening the panel, and after a GUI device command. There is no continuous device-status polling or hot-plug listener. Close and reopen the panel after plugging in a device or using another controller.

[Home](Home) · [Lighting](Lighting) · [Keyboard shortcuts](Keyboard-Shortcuts) · [Mouse buttons](Mouse-Buttons)

Source: [menu-bar/main.swift](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/menu-bar/main.swift).
