# Installation

## Choose the right build

The [v1.5 release](https://github.com/adrianhurtado88/razerctl/releases/tag/v1.5) provides the lighting and mouse performance app plus its CLI. It contains **arm64 executables for Apple Silicon**. The GUI executable has a **macOS 27.0 deployment target**, while `Info.plist` declares 12.0. Treat the executable's requirement as the constraint; this download is not a verified macOS 12–26 or Intel build.

The keyboard shortcut editor, mouse button editor, and product photos are included in v1.5 and current `main`. The older v1.4 release lacks them. You can upgrade from that release using **Check for Updates…**, subject to the platform requirements below.

For the full compatibility evidence, see [Supported devices](Supported-Devices).

## Install the v1.5 release

Download `RazerCtl-v1.5.zip` from the release page. Extract it and move `RazerCtl.app` to `/Applications`. The app is not notarized; the project's installation procedure removes quarantine from this specific bundle. Do this only for a copy downloaded from the project's release.

The equivalent Terminal procedure uses a fresh temporary download directory and the exact v1.5 URL:

```sh
razerctl_download_dir="$(mktemp -d)"
cd "$razerctl_download_dir"
curl -fL -o RazerCtl-v1.5.zip \
  https://github.com/adrianhurtado88/razerctl/releases/download/v1.5/RazerCtl-v1.5.zip
ditto -x -k RazerCtl-v1.5.zip .
mv RazerCtl.app /Applications/
xattr -dr com.apple.quarantine /Applications/RazerCtl.app
open /Applications/RazerCtl.app
```

If an older `RazerCtl.app` is already installed, quit it and keep a backup before replacing it. Finder can handle replacement if the `mv` command refuses an existing destination. A user-owned `~/Applications` location is another option; use that path consistently when launching or accessing the bundled CLI.

## Build current source

You need a Mac, a Rust toolchain with Cargo, and Xcode command-line tools including `swiftc`, `sips`, `iconutil`, and `codesign`. Install Apple's command-line tools with `xcode-select --install` if needed. Obtain Rust from [rustup](https://rustup.rs/).

```sh
git clone https://github.com/adrianhurtado88/razerctl.git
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
| Ornata keyboard lighting/control | Input Monitoring for RazerCtl |
| Basilisk DPI, polling, scroll mode, and lighting | No Input Monitoring requirement documented for its control collection |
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
```

For a source build use `CLI="$(pwd)/target/release/razerctl"` from the checkout, or point at the temporary app's `Contents/MacOS/razerctl-core`. The [CLI reference](CLI-Reference) uses `razerctl` as the command's logical name.

[Home](Home) · [Quick start](Quick-Start) · [Troubleshooting](Troubleshooting)

Sources: [build script](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/build-widget.sh), [app metadata](https://github.com/adrianhurtado88/razerctl/blob/0bcd6ee0fad3ada19701263cf244b19ac4647802/menu-bar/Info.plist), and [v1.5 tag](https://github.com/adrianhurtado88/razerctl/tree/v1.5). Release architecture and deployment targets were inspected directly in the v1.5 ZIP.
