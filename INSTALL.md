# Installing SHAKS

## Windows

1. Download `SHAKS-<version>.msi` from the [latest release](https://github.com/Vaishakkr/shaks-app/releases/latest).
2. Open it. SHAKS installs for your user account only, so it does not ask for administrator rights.
3. Windows may show **"Windows protected your PC"**. This appears for new apps that are not yet
   widely downloaded; it is not a virus warning.
   - Click **More info**.
   - Check that the publisher line or file name says SHAKS, then click **Run anyway**.
4. Open SHAKS from the Start menu or the desktop shortcut.

If your browser blocks the download, choose **Keep** (Edge: the **…** menu next to the download,
then **Keep**, then **Show more → Keep anyway**).

## macOS

1. Download `SHAKS-<version>.dmg` and open it.
2. Drag **SHAKS** into **Applications**.
3. Open SHAKS from Applications. The first time, macOS says it **cannot check SHAKS for malicious
   software**, because the app is not yet notarised by Apple.
   - Click **Done** (not Move to Bin).
   - Open **System Settings → Privacy & Security**, scroll down to the message about SHAKS and
     click **Open Anyway**, then confirm with your password or Touch ID.
4. From then on SHAKS opens normally.

## Ubuntu and Debian

```
sudo apt install ./shaks_<version>_amd64.deb
```

SHAKS appears in the applications menu under Office.

## Checking the download (optional)

Each release has `SHA256SUMS.txt` with the checksum of every file, signed by K R Vaishak
(`SHA256SUMS.txt.sig`). To compare:

- Windows (PowerShell): `Get-FileHash SHAKS-<version>.msi`
- macOS: `shasum -a 256 SHAKS-<version>.dmg`
- Linux: `sha256sum shaks_<version>_amd64.deb`

## First start

SHAKS shows its licence and privacy notice, asks which optional connections you allow, and asks
you to set a password that encrypts your projects. Write down the recovery key it shows you: it is
the only way back in if you forget the password. Then SHAKS downloads the writing model and LaTeX,
sized to your computer.

## Removing SHAKS

- Windows: **Settings → Apps → SHAKS → Uninstall**.
- macOS: move SHAKS from Applications to the Bin.
- Linux: `sudo apt remove shaks`.

Your projects stay in `Documents/SHAKS`, and the model and tools in the `.shaks` folder in your
home folder; delete them too if you want everything gone.
