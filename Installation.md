# Installation

## Choose the right build

The [v1.6 release](https://github.com/adrianhurtado88/razerctl/releases/tag/v1.6) provides the lighting and mouse performance app plus its CLI. It contains **arm64 executables for Apple Silicon**. The GUI executable has a **macOS 27.0 deployment target**, while `Info.plist` declares 12.0. Treat the executable's requirement as the constraint; this download is not a verified macOS 12–26 or Intel build.

Version 1.6 includes the assignment editors and product photos introduced in v1.5, plus discovery, additional profiles, native Bluetooth controls, temporary keyboard privacy, and updater safeguards. You can upgrade using **Check for Updates…**, subject to the platform requirements below. The updater used during an upgrade is the currently running version; v1.6 safeguards apply after v1.6 is installed.

For the full compatibility evidence, see [Supported devices](Supported-Devices).

## Install the v1.6 release

Download `RazerCtl-v1.6.zip` from the release page. Extract it and move `RazerCtl.app` to `/Applications`. The app is not notarized; the project's installation procedure removes quarantine from this specific bundle. Do this only for a copy downloaded from the project's release.

The equivalent Terminal procedure uses a fresh temporary download directory and the exact v1.6 URL:

```sh
razerctl_download_dir="$(mktemp -d)"
cd "$razerctl_download_dir"
curl -fL -o RazerCtl-v1.6.zip \
  https://github.com/adrianhurtado88/razerctl/releases/download/v1.6/RazerCtl-v1.6.zip
ditto -x -k RazerCtl-v1.6.zip .
mv RazerCtl.app /Applications/
xattr -dr com.apple.quarantine /Applications/RazerCtl.app
open /Applications/RazerCtl.app
```

If an older `RazerCtl.app` is already installed, quit it and keep a backup before replacing it. Finder can handle replacement if the `mv` command refuses an existing destination. A user-owned `~/Applications` location is another option; use that path consistently when launching or accessing the bundled CLI.

## Build the v1.6 source

Use the published tag for this guide. To intentionally try later development changes, clone the default branch instead and consult its current source.

You need a Mac, a Rust toolchain with Cargo, and Xcode command-line tools including `swiftc`, `sips`, `iconutil`, and `codesign`. Install Apple's command-line tools with `xcode-select --install` if needed. Obtain Rust from [rustup](https://rustup.rs/).

```sh
git clone --branch v1.6 --depth 1 https://github.com/adrianhurtado88/razerctl.git
cd razerctl
./build-widget.sh
open "${TMPDIR:-/tmp}/RazerCtl.app"
```

The script builds the Rust core and all Swift files, assembles the bundle outside the checkout, and verifies and signs it. It does not install into `/Applications`. Move the built app to your intended installation location before granting permissions. Quit any existing copy before launching the build; keep only one running copy to avoid competing device commands and assignments.

Supported build overrides:

| Variable | Purpose |
| --- | --- |
| `CARGO` | Cargo executable; default is `$HOME/.cargo/bin/cargo` |
| `WIDGET_APP` | Output bundle path; default is `${TMPDIR:-/tmp}/RazerCtl.app` |
| `SIGN_IDENTITY` | Code-signing identity; otherwise the script looks for a Developer ID Application identity and falls back to ad-hoc signing |

Choose an unused `WIDGET_APP` path: the build script removes the existing bundle at that path before assembling a new one. Keep it outside iCloud-synced folders. Ad-hoc rebuilds can invalidate macOS privacy grants; see [Troubleshooting](Troubleshooting).

The Swift build has no explicit deployment target or universal-binary step. Building on another Mac uses its toolchain and architecture; an Intel or older-system source build is not a verified compatibility guarantee.

## Grant permissions for the features you use

| Feature | macOS permission |
| --- | --- |
| Supported USB keyboard lighting/control | Input Monitoring for RazerCtl |
| Supported USB mouse hardware controls | No keyboard Input Monitoring requirement documented |
| Native Bluetooth detection and supported mouse controls | Bluetooth |
| Keyboard assignment that sends a shortcut | Accessibility |
| Keyboard assignment that opens an app or website | No additional Accessibility grant required |
| Mouse button recording or assignments, for any action | Accessibility |

Open **System Settings → Privacy & Security** and enable the relevant entries for RazerCtl. Relaunch if necessary. Permission prompts and naming can vary by macOS version. Running the CLI directly may require permission for the launching terminal context; granting the GUI permission does not establish that Terminal has it.

## Access the bundled CLI

Installing the app does not add `razerctl` to your shell's `PATH`. The core has a different filename to avoid a case-insensitive collision with the GUI:

```sh
CLI="/Applications/RazerCtl.app/Contents/MacOS/razerctl-core"
"$CLI"
"$CLI" list
"$CLI" detect
```

For a source build use `CLI="$(pwd)/target/release/razerctl"` from the checkout, or point at the temporary app's `Contents/MacOS/razerctl-core`. The [CLI reference](CLI-Reference) uses `razerctl` as the command's logical name.

[Home](Home) · [Quick start](Quick-Start) · [Troubleshooting](Troubleshooting)

Sources: [build script](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/build-widget.sh), [app metadata](https://github.com/adrianhurtado88/razerctl/blob/d11cd2a1e317f175a563253f2482127ca979fe15/menu-bar/Info.plist), and [v1.6 tag](https://github.com/adrianhurtado88/razerctl/tree/v1.6). Release architecture and deployment targets were inspected directly in the v1.6 ZIP.
