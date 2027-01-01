# Trilogy Save Editor
A save editor for Mass Effect Trilogy (and Legendary)

![Screenshot](misc/screenshots/ME3_General.png)

## Features
This software is similar to Gibbed's save editors (and forks) but adds a lot of stuff.

- Support for the 2 Mass Effect Trilogies (Original and Legendary)
- 100% of the saves can be edited (except ME1OT)
- Thousands of plot flags
- Bioware's plot database
- Import / Export head morph
- ME1LE inventory management
- Multiple bonus powers for all games (except ME1OT)
- Xbox 360 and PS4 support
- Free (as freedom) and open-source software with [CeCILL license](https://en.wikipedia.org/wiki/CeCILL)

## Frequently Asked Questions
You can read the [FAQ here](https://github.com/KarlitosVII/trilogy-save-editor/wiki/Frequently-Asked-Questions).

## Command line usage
```
USAGE:
    trilogy_save_editor(.exe) [FLAGS] [SAVE]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <SAVE>    Mass Effect save file
```

## Acknowledgments

- The whole ME3Explorer team (https://github.com/ME3Explorer/ME3Explorer)
- Gibbed (https://github.com/gibbed)
- Bioware / EA (https://github.com/electronicarts/MELE_ModdingSupport)

Without them I could not have done anything.

## Compile from source

```sh
rustup target add wasm32-unknown-unknown
npm install
cargo install cargo-make
cargo make release
```
***On a Mac, use [Building on a Mac](#building-on-a-mac) instead - This is an unofficial, modified version by [CarolinaJones](https://github.com/CarolinaJones/trilogy-save-editor-mac), of the  [Trilogy Save Editor by Karlitos](https://github.com/KarlitosVII/trilogy-save-editor) (Who deserves all the credit for the editor itself.)***
## Building on a Mac

**What's different:** it uses a native Mac window, which stops the window toolbar flashing rapidly on MacOS. How saves are read and written has not been changed.

**Tested with:** Mass Effect 3 (Legendary Edition) saves on an Apple Silicon Mac. Please back up your saves first. This version comes with no warranty, as set out in Articles 8 and 9 of the [licence](LICENSE.txt).
<img width="1920" height="1402" alt="Screenshot 2026-12-31 at 16 57 00" src="https://github.com/user-attachments/assets/f9736134-0b9b-41a8-997a-f213876645e8" />
You need the Xcode command line tools, [Homebrew](https://brew.sh), and Rosetta if your Mac has Apple Silicon.

Use the versions below. Current Rust refuses to compile the version of `wasm-bindgen` this project depends on, and that version has no Apple Silicon download, so the Intel one is used.

**1. Install the tools**

```sh
brew install rustup node trunk
export PATH="$(brew --prefix rustup)/bin:$PATH"
rustup toolchain install 1.76.0 --profile minimal --target wasm32-unknown-unknown
curl -fL https://github.com/rustwasm/wasm-bindgen/releases/download/0.2.78/wasm-bindgen-0.2.78-x86_64-apple-darwin.tar.gz | tar xz -C /tmp
export PATH="/tmp/wasm-bindgen-0.2.78-x86_64-apple-darwin:$PATH"
```

**2. Build and run**, in the same Terminal window

```sh
git clone https://github.com/CarolinaJones/trilogy-save-editor-mac.git
cd trilogy-save-editor-mac
rustup override set 1.76.0
npm ci &&
npm run release &&
trunk build --release --dist target/dist &&
touch app/src/main.rs &&
cargo build -p app --release &&
cp -R databases target/release/ &&
./target/release/trilogy-save-editor
```

The `touch` matters when rebuilding: without it, Cargo doesn't notice that the interface files have changed.

**3. Make it an app** (optional)

```sh
APP="Trilogy Save Editor.app"
mkdir -p "$APP/Contents/MacOS" "$APP/Contents/Resources"
cp target/release/trilogy-save-editor "$APP/Contents/MacOS/"
cp -R databases "$APP/Contents/MacOS/"
sips -s format icns misc/tse.png --out "$APP/Contents/Resources/tse.icns"
cat > "$APP/Contents/Info.plist" <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleName</key><string>Trilogy Save Editor</string>
    <key>CFBundleIdentifier</key><string>local.trilogy-save-editor</string>
    <key>CFBundleExecutable</key><string>trilogy-save-editor</string>
    <key>CFBundleIconFile</key><string>tse</string>
    <key>CFBundlePackageType</key><string>APPL</string>
    <key>CFBundleShortVersionString</key><string>2.2.2</string>
    <key>NSHighResolutionCapable</key><true/>
</dict>
</plist>
EOF
open "$APP"
```

You can then drag the app to your Applications folder.

### Good to know

- The Open dialog can't look inside a Wine wrapper's `.app`. If your saves are in one, pass the save's path on the command line instead (see [Command line usage](#command-line-usage)).
- The keyboard shortcuts for copy, paste and quit may not work, because the editor has no Mac menu bar.
