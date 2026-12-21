# ImgLocalLens — Official Desktop Releases

**Find the exact manga panel or source image in your local library from a screenshot, crop, or text description — 100% offline, zero upload.**

This repository hosts the official signed desktop installers and update manifest (`latest.json`) for **ImgLocalLens** (ImgLLS) by DienJVo. Source code is maintained separately.

- **Website & screenshots:** https://imglls.dienjvo.com
- **More projects by DienJVo:** https://dienjvo.com/kho-xuong#imglls

---

## Download (Latest: v1.3.0)

| Platform | Installer | Size | Requirements |
| --- | --- | --- | --- |
| **Windows (x64)** | [ImgLocalLens_1.3.0_x64-setup.exe](https://github.com/HKLVoDien/imglocallens-releases/releases/latest/download/ImgLocalLens_1.3.0_x64-setup.exe) | 79.9 MB | Windows 10 / 11 (64-bit) |
| **macOS (Apple Silicon)**\* | [ImgLocalLens_1.3.0_aarch64.dmg](https://github.com/HKLVoDien/imglocallens-releases/releases/latest/download/ImgLocalLens_1.3.0_aarch64.dmg) | 79.1 MB | macOS 14+ (M1 or newer) |
| **Linux (x64)** | [ImgLocalLens_1.3.0_amd64.AppImage](https://github.com/HKLVoDien/imglocallens-releases/releases/latest/download/ImgLocalLens_1.3.0_amd64.AppImage) | 168.2 MB | Ubuntu 22.04+ / Linux 64-bit |

\* *macOS build is currently experimental (not yet notarized with Apple).*

All releases and checksums: [Releases page](https://github.com/HKLVoDien/imglocallens-releases/releases) · [SHA256SUMS.txt](https://github.com/HKLVoDien/imglocallens-releases/releases/latest/download/SHA256SUMS.txt)

---

## Supported Formats

- **Images:** JPG, JPEG, PNG, WebP, AVIF, BMP, HEIC, HEIF
- **Archives & documents (read directly, no extraction):** ZIP, CBZ, RAR, CBR, 7Z, CB7, EPUB, PDF

---

## First-Run Notes & Verification

Because ImgLocalLens is an independent tool without a commercial EV code-signing certificate yet:

- **Windows:** if SmartScreen displays *"Windows protected your PC"*, click **More info → Run anyway**.
- **macOS:** allow in *System Settings → Privacy & Security → Open Anyway*. If macOS reports the app as *"damaged"*, run:
  ```bash
  xattr -cr /Applications/ImgLocalLens.app
  ```
- **Linux:** make the AppImage executable, then launch it:
  ```bash
  chmod +x ImgLocalLens_1.3.0_amd64.AppImage
  ./ImgLocalLens_1.3.0_amd64.AppImage
  ```

### Verify SHA-256 checksum

Compare your downloaded file against [SHA256SUMS.txt](https://github.com/HKLVoDien/imglocallens-releases/releases/latest/download/SHA256SUMS.txt):

```powershell
# Windows (PowerShell)
Get-FileHash .\ImgLocalLens_1.3.0_x64-setup.exe -Algorithm SHA256
```

```bash
# macOS / Linux
shasum -a 256 ImgLocalLens_1.3.0_aarch64.dmg
sha256sum ImgLocalLens_1.3.0_amd64.AppImage
```

---

## Privacy & Network Connections

Your images, archives, folder paths, and search indexes **never leave your device**. ImgLocalLens only connects to the internet to download public files (zero telemetry, zero uploads):

1. Downloading search pack weights from Hugging Face on first-time setup (~177 MB for image search; text search pack is optional and downloaded on demand).
2. Checking for app updates (`latest.json` + signed installer) from this repository — can be turned off in the app's Help dialog.

### Local data location

- **Windows:** `%LOCALAPPDATA%\ImgLLS\`
- **macOS:** `~/Library/Application Support/com.dienjvo.imglls/`
- **Linux:** `~/.local/share/com.dienjvo.imglls/`

Your original images and archives are never moved or deleted by the app or its uninstaller.

---

## Issues & Feedback

Found a bug or have a feature request? Please open an issue on the [Issues tab](https://github.com/HKLVoDien/imglocallens-releases/issues) (if enabled) or reach out via https://dienjvo.com/kho-xuong#imglls.
