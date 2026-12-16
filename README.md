# Forge releases

Downloads and the update feed for **Forge**, a desktop app for coding agents.
The source code lives in a private repository; this one only holds releases.

- **Install:** download `Forge_<version>_x64-setup.exe` (Windows) or `Forge_<version>_android.apk` (Android) from the [latest release](https://github.com/hectoragofi/forge-releases/releases/latest).
- **Updates:** Forge checks `releases/latest/download/latest.json` here and installs signed updates when you choose Restart.
- Releases marked *pre-release* are test builds. Don't install them.

## Verify downloads

Every release includes a `SHA256SUMS.txt` manifest with SHA-256 checksums for all published assets (`Forge_<version>_x64-setup.exe`, `Forge_<version>_android.apk`, and `latest.json`).

Download `SHA256SUMS.txt` from the same release into the folder where you saved the installer or APK, then verify the file before installing:

### Windows (PowerShell)

```powershell
Get-FileHash .\Forge_<version>_x64-setup.exe -Algorithm SHA256
Select-String -Path .\SHA256SUMS.txt -Pattern 'Forge_<version>_x64-setup.exe'
```

Confirm that the `Hash` value printed by `Get-FileHash` matches the checksum in `SHA256SUMS.txt` (case-insensitive).

### Linux / Unix

```sh
sha256sum -c --ignore-missing SHA256SUMS.txt
```

If you downloaded all release assets, you can run `sha256sum -c SHA256SUMS.txt`.

### macOS

```sh
shasum -a 256 -c --ignore-missing SHA256SUMS.txt
```

Confirm that your downloaded file reports `OK`.
