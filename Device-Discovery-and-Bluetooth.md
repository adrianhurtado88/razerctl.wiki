# Device discovery and Bluetooth

## Discovery in v1.6

The app scans at launch and checks HID inventory every three seconds. An inventory change triggers firmware and setting reads on the serial device queue. **Detect**, reopening the panel, and completion of a setting command use the same scan path. Overlapping requests are coalesced. Detection does not write lighting, DPI, or other settings.

If the USB device-list command fails or its JSON cannot be decoded, the previous combined inventory remains visible with controls disabled and a retry error. A Bluetooth-wide failure produces its own message and can remove native Bluetooth rows while successfully discovered USB devices remain usable. A successful read enables only the relevant supported controls. Brightness, DPI, stages, polling, and wheel controls require valid reads. USB lighting effects follow the model catalog because the active effect cannot be queried. Native Bluetooth has separate brightness/color read requirements, including the V3 Pro restrictions below; USB effect availability does not describe Bluetooth capability gating.

## Detected versus configurable

HID enumeration includes Razer USB vendor ID `1532` and Bluetooth HID products advertising Razer company ID `068E`. Unknown models show their HID name, connection type, and product ID with an unsupported message. They are never opened or sent USB protocol requests.

Multiple HID collections for an unknown product are grouped by transport, vendor/product ID, and serial number. Identical unknown devices without serial numbers can appear as one entry. Universal detection is not guaranteed: macOS must expose the relevant HID metadata or Bluetooth service.

Known USB profiles require the exact product, interface, usage page, usage, and USB transport. When a recognized USB product ID is present but no matching control collection for that product ID is found, discovery adds one unavailable-control error row. This fallback is product-based, not a count of physical units: if one unit of that product exposes a valid control path, another identical unit lacking its control collection may have no separate error row. If fewer identical devices appear than expected, connect each unit alone and choose **Detect**, comparing its exact ID and connection. A listed unit does not prove every attached unit of the same model was discovered. A USB profile never authorizes sending HID control reports to a Bluetooth collection.

## Multiple devices and exact targeting

Every supported USB control path has an opaque `id`, even for two identical models. The GUI adds that selector to every USB setting command and maintains separate local colors/selections. If the device disappears, its command fails instead of controlling another same-model unit.

For scripts, obtain IDs using `razerctl detect` and pass `--id` to ordinary commands. Treat IDs as opaque and rediscover after reconnects rather than assuming they are permanent serial numbers. `razerctl inventory` returns the same JSON envelope without device setting reads. Both commands enumerate the whole HID inventory; their selectors do not filter it. See [CLI reference](CLI-Reference).

Native Bluetooth uses exact CoreBluetooth UUIDs. The UI merges native Bluetooth results with HID inventory and suppresses Bluetooth HID rows by product ID when a native result for that product exists. That suppression is product-based, not a serial-number match between physical units. Distinct wired connections and multiple native UUIDs remain separate. Bluetooth IDs are for the app backend; they are not USB CLI selectors.

## Set up supported Bluetooth mice

1. Put the mouse in Bluetooth mode and pair/connect it through macOS Bluetooth settings.
2. Allow RazerCtl in **System Settings → Privacy & Security → Bluetooth** when prompted.
3. Open the panel and choose **Detect**. Wake or reconnect the mouse if needed.
4. Use controls that became available after successful reads. Discovery does not pair devices or scan nearby unpaired devices.

The native controller retrieves system-connected peripherals exposing Razer's vendor service. A disabled adapter or denied Bluetooth access produces a visible message while USB controls remain usable. Profile matching uses the following name aliases after lowercasing, removing a `Razer` word, and normalizing punctuation/whitespace:

| Model | Recognized normalized names |
| --- | --- |
| Basilisk V3 X HyperSpeed | `basilisk v3 x hyperspeed`, `bsk v3 x hyperspeed`, `bsk v3 x hs` |
| Basilisk V3 Pro | `basilisk v3 pro`, `bsk v3 pro` |

A custom name outside these aliases can remain unsupported; the vendor service must also be exposed. A similar product name is not enough.

| Bluetooth profile | Company ID:product ID | DPI range | Implemented controls |
| --- | --- | --- | --- |
| Basilisk V3 X HyperSpeed | `068E:00BA` | 100–18000 | DPI presets/custom values, brightness, Static color |
| Basilisk V3 Pro | `068E:00AC` | 100–30000 | DPI presets/custom values, brightness, Static color |

**Both Bluetooth paths require physical-device verification in RazerCtl.** Packet fixtures and an injected backend are tested; these do not establish successful operation on real mice.

## Bluetooth read-back and limits

DPI selection uses an existing matching preset or edits the active stage. It does not provide a full Bluetooth stage-list editor. The GUI sends equal X/Y values; an existing asymmetric DPI read is shown as `X × Y`. Selecting a preset/custom value can therefore replace that stage with symmetric axes. Transport/table preservation details are in [Development](Development).

Basilisk V3 Pro settings require an active-target read confirming the default live/projection bank (`1`). Other banks produce an unsupported-profile message. The app cannot switch banks; restore the default through a device-supported method, then click Detect.

The shared brightness slider requires equal brightness across its three lighting zones. Unequal values disable **both the slider and Static color** in the v1.6 UI, because the color capability is enabled only after the brightness read succeeds. The disabled slider cannot normalize those values; restore equal zone brightness through a device-supported method and retry Detect. A successful Static change applies one color across the supported zones.

Writes require acknowledgements and are read back; failures and mismatches are displayed. After a timeout or mismatch, wake/reconnect and click Detect to inspect the current state. Color reads validate control availability/results but do not populate the UI's local color picker.

Bluetooth polling rate, wheel modes, battery display, remapping, macros, profile-bank switching, and keyboard lighting are outside v1.6's Bluetooth support. The Rust CLI remains a USB controller. A cable/receiver uses a separate USB product ID and must have its own [catalogued profile](Supported-Devices). v1.6 does not include USB profiles for Basilisk V3 Pro or Basilisk V3 X HyperSpeed; switching their connection does not guarantee RazerCtl controls.

[Home](Home) · [Supported devices](Supported-Devices) · [CLI reference](CLI-Reference) · [Troubleshooting](Troubleshooting)

Sources: [project detection guide](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/docs/DEVICE-DETECTION.md), [USB discovery](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/src/discovery.rs), and [native Bluetooth controller](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/Bluetooth.swift). The independently implemented Bluetooth packet format is based on the capture-backed [OpenSnek protocol specification](https://github.com/gh123man/opensnek/blob/main/docs/protocol/BLE_PROTOCOL.md).
