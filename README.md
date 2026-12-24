<p align="center">
  <img src="assets/logo.png" alt="PNGuin logo" width="160">
</p>

<h1 align="center">PNGuin</h1>

<p align="center">
  Screenshots of your iPhone and iPad from the Mac menu bar or the command line.<br>
  No tunnel daemon, no <code>sudo</code>, no Python – just Xcode's own <code>devicectl</code>.
</p>

PNGuin (say *penguin*) delivers PNGs from your devices. It is two things built on the same core:

- **A menu-bar app** that lists your paired iPhones and iPads with their state (ready, locked, not
  reachable), shows a preview of the selected device the moment you open the menu, and saves a
  screenshot with one click. Running iPhone and iPad simulators sit in a second tab, with an optional
  9:41 status bar and transparent rounded corners.
- **`iphone-screenshot`, a CLI** that prints the path of the captured PNG and uses meaningful exit
  codes. It is made for scripts and for AI agents: *"take a screenshot of my iPhone and have a look"*.

<p align="center">
  <img src="assets/menu-screenshot.png" alt="The PNGuin menu: paired devices with their state and a live preview of the selected iPhone" width="386">
  <img src="assets/menu-simulators.png" alt="The Simulators tab: running iPhone and iPad simulators with a live preview of the selected iPad" width="386">
</p>

## Requirements

- macOS 15 or later (the app targets macOS 26), **Xcode 27 or later** (`devicectl device capture` ships with it).
- iPhones/iPads that are paired and trusted with the Mac, with Developer Mode enabled.
- A device must be unlocked to be captured.

## Install

### Menu-bar app via Homebrew Cask

After the app archive and cask have been published (see the release workflow below):

```sh
brew trust --cask mickeyl/formulae/pnguin
brew install --cask mickeyl/formulae/pnguin
```

The cask installs `PNGuin.app` into `/Applications` and requires macOS 26 or later.
To uninstall: `brew uninstall --cask pnguin`. Settings and saved screenshots are retained;
`--zap` additionally removes preferences and cached previews, but never your saved screenshots.

### CLI via Homebrew

```sh
brew tap mickeyl/formulae
brew trust mickeyl/formulae
brew install --formula pnguin
```

The formula installs the `iphone-screenshot` command. Existing installations of the former
`iphone-screenshot` formula migrate to `pnguin` through Homebrew updates.

To uninstall: `brew uninstall --formula pnguin`.

### From source

```sh
git clone https://github.com/mickeyl/PNGuin.git && cd PNGuin
make install-cli   # iphone-screenshot -> ~/.local/bin
make install       # PNGuin.app   -> /Applications (needs xcodegen and shark, see below)
```

`make help` lists all targets. The app project is generated with [XcodeGen](https://github.com/yonaskolb/XcodeGen)
and localised with [Shark](https://github.com/kaandedeoglu/Shark) 2.2.0 or later (`brew install xcodegen kaandedeoglu/formulae/shark`); put your signing team
into `App/Config/Local.xcconfig` (`DEVELOPMENT_TEAM = …`).

## The menu-bar app

- Open the menu: devices appear immediately, readiness is checked one device at a time (selected device first), and a preview of the
  most recently used ready device is captured and shown within a second.
- Switch between *Devices* and *Simulators* at the top; each tab shows how many it has and remembers its selection.
- Click a row to preview another device; click the camera button to save a screenshot.
- Click the preview to copy it, or drag it into another app (it arrives as a PNG named like a saved capture).
- Rows are ordered by most recent use (a saved screenshot, or a copied or dragged preview).
- After a capture you get a thumbnail with *Show in Finder*, *Copy* and *Open*.
- Settings: output folder (default `~/Desktop`), copy to clipboard, continuous preview refresh
  (about one frame per second while the menu is open – off by default, it keeps the phone busy), launch at login,
  and for simulators: a clean status bar (9:41, full battery and bars) and transparent rounded corners. Both
  also apply to the preview, so a copied or dragged preview looks exactly like a saved capture. The clean
  status bar is put on the previewed simulator and removed again when you switch away or close the menu;
  status-bar overrides you set yourself are never touched.
- Previews live in `~/Library/Caches/PNGuin` and never end up in your screenshot folder.
- English and German.

The app polls only while its menu is open, so it costs nothing in the background.

## The CLI

```sh
iphone-screenshot                           # capture the only ready device to ~/Desktop
iphone-screenshot --device "My iPhone"      # by name or UDID
iphone-screenshot --output-dir /tmp --name home.png
iphone-screenshot list                      # name, udid, ready|locked|unreachable, os (TSV)
iphone-screenshot list --json
iphone-screenshot --simulator               # the only running iPhone/iPad simulator
iphone-screenshot --simulator --device "iPhone 18 Pro" --clean-status-bar --mask-corners
iphone-screenshot list --simulators         # running simulators (always ready)
```

On success the only line on stdout is the path of the PNG. Errors go to stderr.

| Exit code | Meaning |
| --- | --- |
| 0 | Screenshot saved |
| 1 | Capture failed (see stderr) |
| 3 | Device or simulator not found or not running, or several are ready and none was chosen |
| 4 | Device is locked – unlock it and retry |
| 64 | Usage error |
| 127 | Xcode tools not found (Xcode 27+ required) |

`$IPHONE_SCREENSHOT_DEVICE_NAME` sets a default (physical) device. `list --no-probe` returns instantly without
checking readiness.

### Using it from an AI agent

The [iPhone Screenshot skill](skill/SKILL.md) covers target selection, capture and inspecting the resulting PNG. Link the repository’s `skill/` directory as `iphone-screenshot` in your agent’s skills directory.

## How it works

`xcrun devicectl list devices` lists every paired device, whether it is nearby or not, and its
`tunnelState` only reflects the most recently used tunnel. PNGuin therefore probes each device with
`devicectl device info lockState` (about 0.6 s, one device at a time, 5 s timeout): success with
`passcodeRequired: false` means *ready*, a passcode requirement or CoreDevice error 10003 means *locked*,
anything else *unreachable*. Screenshots use `devicectl device capture screenshot`, about 0.7 s each.

Simulators come from `xcrun simctl list -j` (booted iPhones and iPads only) and are captured with
`simctl io <udid> screenshot`, also about 0.7 s; the clean status bar is `simctl status_bar … override`.

`devicectl` offers no event stream, so there is no true live video; the optional continuous preview
simply takes screenshots in a loop. The `devicectl` JSON is not a documented contract, so it is parsed
defensively and covered by fixture tests.

## Limitations

- The app launches `xcrun`, so it cannot be sandboxed and is not Mac App Store material.
- Only the default display is captured (relevant for multi-display devices).
- iOS devices must be unlocked; a locked device simply reports *locked*.

## Development

```sh
make test      # PNGuinKit unit tests
make build     # generate the Xcode project and build the app
make run       # build and launch with trace logging
```

Layout: `Sources/PNGuinKit` (UI-free core), `Sources/iphone-screenshot` (CLI), `App/` (SwiftUI menu-bar
app). See [PLAN.md](PLAN.md) for the design notes and [HIG.md](HIG.md) for the UI tokens.

### Publishing the menu-bar app

The cask needs a Developer ID signed, notarized universal app archive. The CLI formula and app cask
can both use the name `pnguin`; select them explicitly with `--formula` or `--cask`.

```sh
make app-release NOTARY_PROFILE=NOTARIZE
make app-upload
cp build/dist/pnguin.rb ../homebrew-formulae/Casks/pnguin.rb
```

`app-release` builds both Apple Silicon and Intel slices with the resolved package versions, verifies
the signature, notarizes and staples the app, and generates the cask from the final ZIP's version and
SHA-256. `SIGN_IDENTITY` and `NOTARY_PROFILE` are overridable; notarization credentials stay in the
Keychain. `app-upload` verifies the app again and uploads the ZIP to the `v<version>` GitHub release,
creating that release at the existing remote tag if necessary. It refuses to create a missing tag or
overwrite an existing asset; authentication and network errors stop publication. Do not publish the
cask before that upload succeeds.

Release notes for a new release live in `Packaging/releases/<version>.md`.

Review and commit `Casks/pnguin.rb` in the tap, then push it and run `brew update` before installing.
An existing manually installed `/Applications/PNGuin.app` can be replaced with
`brew install --cask --force mickeyl/formulae/pnguin`; this preserves preferences and saved screenshots.
The release ZIP and generated cask remain under the ignored `build/dist/` directory.

## License

MIT, see [LICENSE](LICENSE).
