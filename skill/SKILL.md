---
name: iphone-screenshot
description: Use PNGuin to capture and inspect a PNG from an attached iPhone or iPad, or a booted iOS simulator. Use for requests such as “Screenshot vom angeschlossenen iPhone” or clean simulator screenshots.
metadata:
  short-description: Capture iPhone and iPad screenshots with PNGuin
---

# iPhone Screenshot

Use PNGuin's `iphone-screenshot` CLI (Xcode 27+). The standalone Homebrew formula is installed with `brew install --formula mickeyl/formulae/pnguin`. From a PNGuin checkout, `make cli` builds `.build/release/iphone-screenshot`. Check `iphone-screenshot capture --help` when simulator options are missing from the executable on PATH.

For a physical device, capture directly when the request identifies it or only one device is ready. For an inspection, write to a temporary directory and open the PNG at the path printed on stdout. Omit `--output-dir` to save to the Desktop, or use the user's requested destination.

```sh
iphone-screenshot --output-dir "${TMPDIR:-/tmp}"
iphone-screenshot list --json
iphone-screenshot --device "My iPad" --output-dir "${TMPDIR:-/tmp}" --name settings.png
```

For a simulator, list booted devices and select one by name or UDID. Apply the presentation options when the user wants a clean status bar or rounded corners.

```sh
iphone-screenshot list --simulators --json
iphone-screenshot --simulator --device "iPhone 18 Pro" --clean-status-bar --mask-corners
```

Exit 3 means the target is missing or ambiguous. List the appropriate device class and resolve the selection. Exit 4 requires unlocking the named device. Exit 127 means the required Xcode tools are unavailable. For other failures, read stderr. The physical-device path uses CoreDevice directly.
