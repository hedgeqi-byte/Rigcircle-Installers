# Rig Circle installers

Official desktop installers for **[Rig Circle](https://rigcircle.live)**: pool your computers into one private system for running and training AI models.

**Downloads:** see the [latest release](https://github.com/hedgeqi-byte/Rigcircle-Installers/releases/latest).
**Documentation:** [rigcircle.live/docs.html](https://rigcircle.live/docs.html)

## Rig Circle 1.1.0

| Platform | File | Size |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | [`RigCircle-1.1.0-windows-setup.exe`](https://github.com/hedgeqi-byte/Rigcircle-Installers/releases/download/v1.1.0/RigCircle-1.1.0-windows-setup.exe) | 37 MB |
| Ubuntu / Debian (x86_64) | [`RigCircle-1.1.0-linux-x64.deb`](https://github.com/hedgeqi-byte/Rigcircle-Installers/releases/download/v1.1.0/RigCircle-1.1.0-linux-x64.deb) | 165 MB |
| Other Linux (x86_64) | [`RigCircle-1.1.0-linux-x64.tar.gz`](https://github.com/hedgeqi-byte/Rigcircle-Installers/releases/download/v1.1.0/RigCircle-1.1.0-linux-x64.tar.gz) | 232 MB |
| macOS | Coming soon. Use the Python package in the meantime. | |

## Install

### Windows
1. Download and run `RigCircle-1.1.0-windows-setup.exe`.
2. If Windows SmartScreen says *"Windows protected your PC"*, click **More info → Run anyway**. (The installer is not code-signed yet.)
3. Open **Rig Circle** from the Start menu.

### Ubuntu / Debian
```bash
sudo apt install ./RigCircle-1.1.0-linux-x64.deb
rigcircle
```
Uninstall with `sudo apt remove rigcircle`.

### Other Linux
No administrator rights needed. Requires glibc 2.38+ (Ubuntu 24.04, Debian 13, Fedora 39 or newer).
```bash
tar xzf RigCircle-1.1.0-linux-x64.tar.gz
cd RigCircle-1.1.0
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
54dc69f0b2a9bdfcd978de50b0cf793b5e509b9994a6821fd861aa5316ad48f4  RigCircle-1.1.0-windows-setup.exe
57daccd63c9014b4483445ba7d3278bae7d82919fd740fee8dd35004b17fcdb8  RigCircle-1.1.0-linux-x64.deb
4d590dbbde2b524d453999fc2bfa2e747ffcb9faaf40d5996cb1d9de228166fb  RigCircle-1.1.0-linux-x64.tar.gz
```

- Windows (PowerShell): `Get-FileHash .\RigCircle-1.1.0-windows-setup.exe`
- Linux: `sha256sum RigCircle-1.1.0-linux-x64.deb`

## Status

Rig Circle is in **beta**. Creating and joining circles, serving models (including splitting a model across machines) and chat are tested. Training and some advanced features are still beta. See the [docs](https://rigcircle.live/docs.html) for details.

This repository holds release files only. The application source is not published here.
