# Getting Started

Install a packaged **Fotella 1.1.0** release or build directly from source.

## Install a Release

Download the installer for your OS from the [latest release](https://github.com/joshuadsutcliff/fotella-releases/releases/latest):

| Platform | Package | Signing Status |
| :--- | :--- | :--- |
| **macOS (Apple Silicon)** | `Fotella-1.1.0-macos-arm64.dmg` | Developer ID signed and notarized |
| **Windows (x86-64)** | `Fotella-1.1.0-windows-x86_64.msi` | Unsigned |
| **Linux (x86-64)** | `Fotella-1.1.0-linux-x86_64.AppImage` | Unsigned |

Releases also include `Fotella-1.1.0-macos-arm64.app.tar.gz`, `.minisig` verification signatures, and the `latest.json` update feed. Upgrading from 1.0.2 or earlier requires a one-time manual install of 1.1.0; future versions update in-app (see [Updates](Updates)).

- **macOS:** Open the `.dmg` and drag **Fotella** to **Applications**. Verify notarization with `spctl -a -vv /Applications/Fotella.app` (expect `accepted` and `source=Notarized Developer ID`).
- **Windows:** Run the `.msi`. It installs per-user under `%LOCALAPPDATA%\Programs\Fotella` without administrator rights. If SmartScreen prompts, click **More info** and then **Run anyway**.
- **Linux:** Run `chmod +x Fotella-1.1.0-linux-x86_64.AppImage` and launch it. On systems without FUSE 2, pass `--appimage-extract-and-run`.

For OS version requirements, see [Status and Platforms](Status-and-Platforms).

## Build from Source

Fotella requires Rust 1.95 or newer (pinned in `rust-toolchain.toml`, installed automatically by `rustup`).

```sh
git clone https://github.com/joshuadsutcliff/Fotella.git
cd Fotella
scripts/build-app.sh             # debug build
scripts/build-app.sh --release   # release build
```

`scripts/build-app.sh` compiles both `fotella` and the `fotella-raw-worker` RAW decoder and places the worker beside the main binary. Running `cargo build -p fotella-app` alone builds without the worker, causing Fotella to launch with a "RAW support unavailable" notice (see [RAW Support](RAW-Support)).

## Launch

| Platform | Command |
| :--- | :--- |
| **macOS / Linux** | `./run-fotella.sh [--release] [folder]` builds if needed and opens the folder. |
| **Windows** | `powershell -ExecutionPolicy Bypass -File .\run-fotella.ps1 [folder]` (requires Git for Windows). |
| **Direct Binary** | `target/debug/fotella <folder>` or `target/release/fotella <folder>`. |

Without a folder argument, Fotella opens your configured library folders (falling back to Pictures or your home directory). First launch runs a short Setup Wizard. For CLI flags, see [Command Line](Command-Line).

## Try with Generated Sample Photos

Test Fotella without touching your personal photo library:

```sh
python3 scripts/make-sample-photos.py /tmp/fotella-samples
target/debug/fotella /tmp/fotella-samples
```

This generates 17 synthetic test images across three folders (`Landscapes`, `Patterns`, and `Colour Studies`) plus a `PROVENANCE.txt`. On macOS, `sips` converts samples to JPEG and TIFF; elsewhere they remain PNG. Every screenshot in this wiki uses this sample library.

## Files Written by Fotella

Opening a root folder places a `.fotella-root` marker inside it, and editing saves non-destructive `.fotella.ini` sidecars next to edited photos. Indexes and thumbnail caches live in your OS cache directory, and preferences live in your OS config directory. See [Files Fotella Writes](Files-Fotella-Writes).

## Contributor Checks

Before opening a pull request, run:

```sh
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --no-fail-fast
```

See [Contributing](Contributing) for full details.
