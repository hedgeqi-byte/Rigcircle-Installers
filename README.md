# Rig Circle installers

Official desktop installers for **[Rig Circle](https://rigcircle.live)**: pool your computers into one private system for running and training AI models.

**Downloads:** see the [latest release](https://github.com/hedgeqi-byte/Rigcircle-Installers/releases/latest).
**Documentation:** [rigcircle.live/docs.html](https://rigcircle.live/docs.html)

## Rig Circle 0.1

| Platform | File | Size |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | [`RigCircle-0.1-windows-setup.exe`](https://github.com/hedgeqi-byte/Rigcircle-Installers/releases/download/v0.1/RigCircle-0.1-windows-setup.exe) | 37 MB |
| Ubuntu / Debian (x86_64) | [`RigCircle-0.1-linux-x64.deb`](https://github.com/hedgeqi-byte/Rigcircle-Installers/releases/download/v0.1/RigCircle-0.1-linux-x64.deb) | 165 MB |
| Other Linux (x86_64) | [`RigCircle-0.1-linux-x64.tar.gz`](https://github.com/hedgeqi-byte/Rigcircle-Installers/releases/download/v0.1/RigCircle-0.1-linux-x64.tar.gz) | 232 MB |
| macOS 13.3+ (Apple Silicon and Intel) | [`RigCircle-0.1-mac.dmg`](https://github.com/hedgeqi-byte/Rigcircle-Installers/releases/download/v0.1/RigCircle-0.1-mac.dmg) | 122 MB |

## Install

### Windows
1. Download and run `RigCircle-0.1-windows-setup.exe`.
2. If Windows SmartScreen says *"Windows protected your PC"*, click **More info → Run anyway**. (The installer is not code-signed yet.)
3. Open **Rig Circle** from the Start menu.

### Ubuntu / Debian
```bash
sudo apt install ./RigCircle-0.1-linux-x64.deb
rigcircle
```
Uninstall with `sudo apt remove rigcircle`.

Upgrading from 1.1.0? Run `sudo apt remove rigcircle` first. apt sees 0.1 as an older version and won't replace 1.1.0 on its own.

### macOS
1. Open `RigCircle-0.1-mac.dmg` and drag **Rig Circle** into **Applications**.
2. Open it from Applications. If macOS says it can't check the app, click **Done**, then go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

### Other Linux
No administrator rights needed. Requires glibc 2.38+ (Ubuntu 24.04, Debian 13, Fedora 39 or newer).
```bash
tar xzf RigCircle-0.1-linux-x64.tar.gz
cd RigCircle-0.1
./install.sh
```
Uninstall with `~/.local/opt/rigcircle/uninstall.sh --remove`.

### Python package (Windows, Linux, macOS Apple Silicon)
```bash
pip install rigcircle
```
Requires Python 3.10 or newer. See the [docs](https://rigcircle.live/docs.html) for the Python API and the `rig` command.

## Get started
1. Install Rig Circle on every computer you want in the circle.
2. On one computer, click **Create circle** and share the secret it shows (`rig-xxxx-xxxx-…`) privately.
3. On the others, paste the secret and click **Join**.
4. Pick a model to serve, then chat with it, or point any OpenAI-compatible app at `http://127.0.0.1:7788/v1`.

Only share your circle's secret with people you trust: members can see the prompts and data their own machine processes.

## Verify your download (SHA-256)

```
60f1482109ac76dc71a341e4c30fc00f03d6b67033a37bdf0dcc2c37300e7bf1  RigCircle-0.1-windows-setup.exe
e130ff8e4c956df63efd1b168f4bf177cace5457b0d6c3db4750521b997988c2  RigCircle-0.1-mac.dmg
f2b1c522b51a452f9c0c189fd0e70430d02bf606e7f087613cec759a0285fb9a  RigCircle-0.1-linux-x64.deb
016cd164a1b4b8e5e94ab2d60aa53a496fe6e7c3216b501ab473d1e7191c45d1  RigCircle-0.1-linux-x64.tar.gz
```

- Windows (PowerShell): `Get-FileHash .\RigCircle-0.1-windows-setup.exe`
- macOS: `shasum -a 256 RigCircle-0.1-mac.dmg`
- Linux: `sha256sum RigCircle-0.1-linux-x64.deb`

## Status

Rig Circle is in **beta**. With the Python package, creating and joining circles, serving models (including splitting a model across two machines) and chat are tested. The desktop apps, training and some advanced features are still under stable development (beta). See the [docs](https://rigcircle.live/docs.html) for details.

This repository holds release files only. The application source is not published here.

## License

Copyright © 2026 Rig Circle. All rights reserved. Rig Circle is proprietary software, free to download and use.
