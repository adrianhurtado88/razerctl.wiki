# Installation

## Choose the right build

The [v1.6 release](https://github.com/adrianhurtado88/razerctl/releases/tag/v1.6) provides the lighting and mouse performance app plus its CLI. It contains **arm64 executables for Apple Silicon**. The GUI executable has a **macOS 27.0 deployment target**, while `Info.plist` declares 12.0. Treat the executable's requirement as the constraint; this download is not a verified macOS 12–26 or Intel build.

Version 1.6 includes the assignment editors and product photos introduced in v1.5, plus discovery, additional profiles, native Bluetooth controls, temporary keyboard privacy, and updater safeguards. You can upgrade using **Check for Updates…**, subject to the platform requirements below. The updater used during an upgrade is the currently running version; v1.6 safeguards apply after v1.6 is installed.

For the full compatibility evidence, see [Supported devices](Supported-Devices).

## Install the v1.6 release

Download `RazerCtl-v1.6.zip` from the release page. Quit any running RazerCtl copy, extract the ZIP, and move `RazerCtl.app` to `/Applications`. If replacing an installation, keep the old app as a backup first. Launch the installed copy and look for its keyboard-shaped menu-bar icon; there is no Dock icon.

The app is not notarized. If macOS blocks this project download, the documented procedure removes quarantine from that specific installed bundle:

```sh
xattr -dr com.apple.quarantine /Applications/RazerCtl.app
open /Applications/RazerCtl.app
```

Do this only for the copy obtained from the project's release. A user-owned `~/Applications` location is another option if `/Applications` is not writable; use that location consistently for launch, permissions, updates, and the CLI.

### Optional Terminal installation

This fresh-install sequence stops on an error and refuses an existing destination. For an upgrade, quit the old copy and move it to a backup location first, or use Finder to handle replacement. The parentheses keep the temporary directory and shell options local to the sequence:

```sh
(
  set -eu
  razerctl_app_path='/Applications/RazerCtl.app'
  if [ -e "$razerctl_app_path" ]; then
    printf '%s\n' \
      'RazerCtl already exists. Quit it and keep a backup first.' >&2
    exit 1
  fi
  razerctl_download_dir="$(mktemp -d)"
  printf 'Downloading into %s\n' "$razerctl_download_dir"
  cd "$razerctl_download_dir"
  curl -fL -o RazerCtl-v1.6.zip \
    https://github.com/adrianhurtado88/razerctl/releases/download/v1.6/RazerCtl-v1.6.zip
  printf '%s  %s\n' \
    '56ab209930794c894d2ce1cfa28bc8ebe5ebabdc9b3308fcb9dd7f5066b85129' \
    'RazerCtl-v1.6.zip' | shasum -a 256 -c -
  ditto -x -k RazerCtl-v1.6.zip .
  test -x RazerCtl.app/Contents/MacOS/RazerCtl
  test -x RazerCtl.app/Contents/MacOS/razerctl-core
  mv RazerCtl.app "$razerctl_app_path"
  xattr -dr com.apple.quarantine "$razerctl_app_path"
  open "$razerctl_app_path"
)
```

The SHA-256 check compares the ZIP with the digest published for [v1.6](https://github.com/adrianhurtado88/razerctl/releases/tag/v1.6) and should print `RazerCtl-v1.6.zip: OK`. A mismatch stops before extraction: discard the incomplete or mismatched download and obtain the intended release again rather than skipping the check. This verifies matching published archive bytes, not code-signing validity, notarization, platform compatibility, or physical-device support. The digest and ZIP come from the same project release, so this is not an independent trust check.

The downloaded ZIP is left in the printed temporary directory for inspection. A failed download, checksum, extraction, or move stops before launching another installed copy. See [Troubleshooting](Troubleshooting) for launch, permission, and update failures.

## Build the v1.6 source

Use the published tag for this guide. To intentionally try later development changes, clone the default branch instead and consult its current source.

You need a Mac, Rust/Cargo, and Apple's command-line tools (`git`, `swiftc`, `sips`, `iconutil`, and `codesign`). Install Apple's tools with `xcode-select --install` if needed; obtain Rust from [rustup](https://rustup.rs/). The project does not declare a minimum Rust version or an older-macOS build target. Source compilation on an Intel/older Mac is still an unverified configuration.

Check the selected toolchain before cloning/building:

```sh
xcode-select -p
xcrun --find swiftc
rustc --version
cargo --version
```

Python 3 is also needed to run the widget regression script, though it is not needed by `build-widget.sh`. See [Development](Development) for test prerequisites. Do not use `publish.sh` to install or test: it changes version metadata and publishes a release.

```sh
(
  set -eu
  git clone --branch v1.6 --depth 1 https://github.com/adrianhurtado88/razerctl.git
  cd razerctl
  razerctl_build_dir="$(mktemp -d "${TMPDIR:-/tmp}/razerctl-build.XXXXXX")"
  CARGO="$(command -v cargo)" \
    WIDGET_APP="$razerctl_build_dir/RazerCtl.app" ./build-widget.sh
)
```

This example uses the Cargo on your `PATH` and an unused temporary output directory. The script prints the completed bundle path; without `WIDGET_APP`, its default is `${TMPDIR:-/tmp}/RazerCtl.app`. It does not install into `/Applications`. After a successful build, quit any running RazerCtl copy and move the new bundle to its final location before launching or granting permissions. Use an empty checkout destination; if you already cloned the repo, select the v1.6 tag deliberately instead of rerunning the clone block.

Supported build overrides:

| Variable | Purpose |
| --- | --- |
| `CARGO` | Cargo executable; default is `$HOME/.cargo/bin/cargo`, even if another Cargo is on `PATH` |
| `WIDGET_APP` | Output bundle path; default is `${TMPDIR:-/tmp}/RazerCtl.app` |
| `SIGN_IDENTITY` | Code-signing identity; otherwise the script looks for a Developer ID Application identity and falls back to ad-hoc signing |

Choose an unused `WIDGET_APP` path: the build script removes an existing bundle there. If Cargo is installed elsewhere, run `CARGO="$(command -v cargo)" ./build-widget.sh` from inside the checkout. Keep bundle output outside iCloud-synced folders. Ad-hoc rebuilds can invalidate privacy grants and may fail the public release updater's identity requirement; use [Troubleshooting](Troubleshooting) and the manual installation path when needed.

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

Grant permissions to the copy at its final installation location in **System Settings → Privacy & Security**, then relaunch when required. Do not grant every permission merely to use basic USB mouse controls. Names/prompts can vary with macOS. Direct CLI execution uses the launching terminal's permission context; granting the GUI permission does not establish that Terminal has it.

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
