# Device discovery and Bluetooth

## Discovery in v1.6

The app scans at launch and checks HID inventory every three seconds. An inventory change triggers firmware and setting reads on the serial device queue. **Detect**, reopening the panel, and completion of a setting command use the same scan path. Overlapping requests are coalesced. Detection does not write lighting, DPI, or other settings.

An unsuccessful scan retains the previous inventory, disables its controls, and shows an error so you can retry. A successful read enables only the relevant supported controls. Brightness, DPI, stages, polling, and wheel controls require valid reads; lighting effects follow the model catalog because their current state cannot be queried.

## Detected versus configurable

HID enumeration includes Razer USB vendor ID `1532` and Bluetooth HID products advertising Razer company ID `068E`. Unknown models show their HID name, connection type, and product ID with an unsupported message. They are never opened or sent USB protocol requests.

Multiple HID collections for an unknown product are grouped by transport, vendor/product ID, and serial number. Identical unknown devices without serial numbers can appear as one entry. Universal detection is not guaranteed: macOS must expose the relevant HID metadata or Bluetooth service.

Known USB profiles require the exact product, interface, usage page, usage, and USB transport. A recognized PID with an unavailable control collection is shown as an error rather than silently absent. A USB profile never authorizes sending HID control reports to a Bluetooth collection.

## Multiple devices and exact targeting

Every supported USB control path has an opaque `id`, even for two identical models. The GUI adds that selector to every USB setting command and maintains separate local colors/selections. If the device disappears, its command fails instead of controlling another same-model unit.

For scripts, obtain IDs using `razerctl detect` and pass `--id` to ordinary commands. Treat IDs as opaque and rediscover after reconnects rather than assuming they are permanent serial numbers. `razerctl inventory` returns the same JSON envelope without device setting reads. Both commands enumerate the whole HID inventory; their selectors do not filter it. See [CLI reference](CLI-Reference).

Native Bluetooth uses exact CoreBluetooth UUIDs. The UI merges native Bluetooth results with HID inventory, removes duplicate Bluetooth HID rows for native models, and retains distinct wired connections and multiple native UUIDs. Bluetooth IDs are for the app backend; they are not USB CLI selectors.

## Set up supported Bluetooth mice

1. Put the mouse in Bluetooth mode and pair/connect it through macOS Bluetooth settings.
2. Allow RazerCtl in **System Settings → Privacy & Security → Bluetooth** when prompted.
3. Open the panel and choose **Detect**. Wake or reconnect the mouse if needed.
4. Use controls that became available after successful reads. Discovery does not pair devices or scan nearby unpaired devices.

The native controller retrieves system-connected peripherals exposing Razer's vendor service. A disabled adapter or denied Bluetooth access produces a visible message while USB controls remain usable. Exact known name aliases plus the service identify a profile, so a renamed device can remain unsupported.

| Bluetooth profile | Company ID:product ID | DPI range | Implemented controls |
| --- | --- | --- | --- |
| Basilisk V3 X HyperSpeed | `068E:00BA` | 100–18000 | DPI presets/custom values, brightness, Static color |
| Basilisk V3 Pro | `068E:00AC` | 100–30000 | DPI presets/custom values, brightness, Static color |

**Both Bluetooth paths require physical-device verification in RazerCtl.** Packet fixtures and an injected backend are tested; these do not establish successful operation on real mice.

## Bluetooth read-back and limits

DPI changes first read the existing stage table. The implementation preserves visible stage IDs, X/Y values, and reserved bytes, then selects a matching symmetric preset or edits the active stage. Missing inactive slots in a short reply are filled from the final visible stage. This is not a Bluetooth stage-list editor.

Basilisk V3 Pro settings require an active-target read confirming the default live/projection bank (`1`). Other banks produce an unsupported-profile message. Its shared brightness slider also requires equal brightness across all three lighting zones; unequal values make that control unavailable. Static color applies across the supported zones.

The controller enables notifications before exchanging requests, serializes operations, correlates response IDs, requires complete responses and write acknowledgements, and times out with an error. Writes are read back; failures and mismatches are displayed. A successful UI action is not assumed solely from sending a packet.

Bluetooth polling rate, wheel modes, battery display, remapping, macros, profile-bank switching, and keyboard lighting are outside v1.6's Bluetooth support. The Rust CLI remains a USB controller. Unknown Bluetooth keyboards and mice may be visible without hardware customization; try a catalogued USB cable or receiver path where available.

[Home](Home) · [Supported devices](Supported-Devices) · [CLI reference](CLI-Reference) · [Troubleshooting](Troubleshooting)

Sources: [project detection guide](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/docs/DEVICE-DETECTION.md), [USB discovery](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/discovery.rs), and [native Bluetooth controller](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/Bluetooth.swift). The independently implemented Bluetooth packet format is based on the capture-backed [OpenSnek protocol specification](https://github.com/gh123man/opensnek/blob/main/docs/protocol/BLE_PROTOCOL.md).
