# ID Photo Editor: Windows installer

Download the latest version from **[Releases](../../releases/latest)**:
`IDPhotoEditor-Setup-win-x64-vX.Y.Z.exe`

Make ID and passport photos from a whole folder at once: choose the size, remove the background
(transparent, white or any color), check each photo, and export as PNG, JPG or WEBP. Everything runs
on your computer. It works offline and photos are never uploaded.

## Install

1. Download the setup file from the latest release.
2. Run it and click **Next → Install**. No administrator rights are needed (it installs for your user account).
3. Start **ID Photo Editor** from the Start menu or the desktop shortcut.

**Requirements:** Windows 10 or 11, 64-bit. Nothing else needs to be installed. The AI models for
background removal are included (about 330 MB installed). 8 GB of RAM is recommended.

> Windows SmartScreen may show *"Windows protected your PC"* because the installer is not code-signed.
> Click **More info → Run anyway**.

## Updates

The app checks this page for new releases a few seconds after it starts. When one is available, the
**Update** button in the app's header lights up. Click it and the new version is downloaded, verified,
installed and restarted automatically. Your settings are kept. Clicking **Update** at any other time
checks right away.

## Verify a download (optional)

```powershell
Get-FileHash .\IDPhotoEditor-Setup-win-x64-v1.0.0.exe -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` in the same release.

## Third-party software

Electron (MIT), ONNX Runtime (MIT), sharp/libvips (Apache-2.0 / LGPL-3.0), electron-updater (MIT),
MODNet portrait matting model (Apache-2.0), DIS / ISNet segmentation model (Apache-2.0).
