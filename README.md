# Disk Space Checker

A browser extension for Chrome, Edge and Brave that pauses each new download, checks your free disk space, and lets you resume or cancel it before your drive fills up. The disk check runs locally through a small Python helper connected via [Native Messaging](docs/NATIVE_MESSAGING_SETUP.md). Nothing leaves your machine.

<p align="center">
  <img src="docs/screenshots/popup-idle.png" alt="Popup showing available disk space with no active downloads" width="320">
  &nbsp;&nbsp;
  <img src="docs/screenshots/popup-paused-download.png" alt="Popup showing a paused download with resume and cancel buttons" width="320">
</p>

<p align="center"><em>Left: popup with no active downloads. Right: a new download paused and waiting for you to resume or cancel it.</em></p>

---

## ✨ Features

- **Pause on start**: every new download is paused right away, so it can't fill your disk before you decide.
- **Live disk gauge**: shows free, used and total space for your drive.
- **Resume or cancel**: each paused download gets a card with its progress and ▶ / ✕ buttons.
- **Safety buffer**: a download only passes the check if at least **5 GB** would still be free afterwards.
- **Sorted downloads**: files are saved into `Images/`, `Videos/`, `Documents/`, `Archives/`, `Audio/` or `Code/` subfolders based on their extension.
- **Backend counters**: the popup shows how many downloads the native host has paused, resumed and canceled.

---

## 🚀 Quick Start

**Requirements:** Python 3 on your `PATH`, and Chrome, Edge or Brave.

### 1. Load the extension

1. Open your browser's extensions page:
   - **Chrome**: `chrome://extensions/`
   - **Edge**: `edge://extensions/`
   - **Brave**: `brave://extensions/`
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the `extension` folder from this project.
4. Copy the **Extension ID** the browser shows for it. You need it in the next step.

### 2. Install the native host

Open a terminal in the `scripts` folder and run the installer with your Extension ID.

**Windows (PowerShell):**

```powershell
cd path\to\storage-manager\scripts
.\install_host.bat <your-extension-id>
```

> In PowerShell the `.\` prefix is required. Without it you get *"install_host.bat is not recognized"*. In Command Prompt, `install_host.bat <your-extension-id>` works without the prefix.

**macOS / Linux:**

```bash
cd path/to/storage-manager/scripts
./install_native_host.sh <your-extension-id>
```

The installer writes `native-host/com.storagemanager.app.json` with your path and Extension ID, then registers it for each supported browser it finds.

### 3. Restart your browser

Fully close and reopen the browser. Then start any download, and the popup should appear with the download paused.

---

## 🛠️ How It Works

1. When a download starts, the extension **pauses** it and opens the popup. If the popup can't open, a red **!** badge appears on the toolbar icon instead.
2. The popup asks the native host (`native-host/native_host.py`) for disk usage and shows it in the gauge.
3. The host checks whether *download size + 5 GB buffer + space reserved by other active downloads* fits in the free space. If the browser doesn't report a size, it assumes 1 GB.
4. Click **▶** to resume the download or **✕** to cancel it.

### Changing the safety buffer

Edit `RESERVED_SPACE` near the top of `native-host/native_host.py` (default `5 * 1024 ** 3`, which is 5 GB), then reload the extension.

---

## 📁 Project Structure

```
extension/      Browser extension (manifest, background worker, popup UI)
native-host/    Python native messaging host and its launcher
scripts/        Installers for Windows (.bat) and macOS/Linux (.sh)
docs/           Setup, testing, troubleshooting and contributor guides
```

---

## 📚 More Information

- 🔌 [Native Messaging Setup](docs/NATIVE_MESSAGING_SETUP.md)
- 🐞 [Troubleshooting & Known Issues](docs/KNOWN_ISSUES.md)
- 🧪 [Testing Guide](docs/TESTING.md)
- 🤝 [How to Contribute](docs/contributing.md)

## 💬 Community

Join the `linux-storage-extension` channel on our Discord to discuss the project or contribute: https://discord.gg/AVQyybhQ
