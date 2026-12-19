# Installation & Updates

Lap is distributed for **macOS**, **Windows**, and **Linux** (both x64 and ARM64). All official packages are published on the [GitHub Releases](https://github.com/julyx10/lap/releases) page.

---

## macOS

### Homebrew (recommended)

```bash
brew install --cask lap
```

### Manual DMG install

1. Download `Lap_<version>_aarch64.dmg` (Apple Silicon) or `Lap_<version>_x64.dmg` (Intel) from [Releases](https://github.com/julyx10/lap/releases/latest).
2. Open the `.dmg` file and drag **Lap** into `/Applications`.
3. Launch **Lap** from Applications or Spotlight.

---

## Windows

1. Download `Lap_<version>_x64_en-US.msi` (x64) or `Lap_<version>_arm64_en-US.msi` (ARM64) from [Releases](https://github.com/julyx10/lap/releases/latest).
2. Run the `.msi` installer and follow the setup wizard.
3. Launch **Lap** from the Start menu.

---

## Linux

### Debian / Ubuntu / Linux Mint (`.deb`)

1. Download `Lap_<version>_amd64.deb` (x64) or `Lap_<version>_arm64.deb` (ARM64) from [Releases](https://github.com/julyx10/lap/releases/latest).
2. Install via your package manager or terminal:
   ```bash
   sudo apt install ./Lap_0.4.2_amd64.deb
   ```
   *(Replace with `_arm64.deb` on ARM64 systems.)*
3. Launch **Lap** from your applications menu.

### AppImage (x64 / ARM64)

1. Download `Lap_<version>_amd64.AppImage` (x64) or `Lap_<version>_aarch64.AppImage` (ARM64) from [Releases](https://github.com/julyx10/lap/releases/latest).
2. Make it executable:
   ```bash
   chmod +x Lap_0.4.2_amd64.AppImage
   ```
3. Run the AppImage directly or integrate it with AppImageLauncher.

### Video playback codecs on Linux

Lap uses system GStreamer libraries for video playback on Linux (including AppImage builds). For broad video codec support on Ubuntu, Debian, and Linux Mint, install:

```bash
sudo apt install gstreamer1.0-libav gstreamer1.0-plugins-good
```

---

## Updating Lap

### macOS, Windows, and `.deb`

- Open **Settings → About → Updates** to check manually (**Check for updates**) or toggle **Auto-check for updates**.
- When an update is ready, an update badge appears at the top of the left sidebar; click **Install & restart** to apply it.
- You can also download and install the latest package directly over an existing installation — your catalog databases and settings are preserved, and schema migrations run automatically on startup.

### Linux AppImage

Do **not** use the built-in in-app updater for AppImage installations. Instead:

- Download the new `.AppImage` from [Releases](https://github.com/julyx10/lap/releases/latest), **or**
- Use an external delta-update tool such as **AppImageUpdate** or **AppImageLauncher** — Lap's AppImages embed update metadata and ship with companion `.zsync` files.

---

## Interface Languages

Lap supports **19 UI languages** under **Settings → General → Language & region → Select language**:

English, Česky (Czech), Deutsch (German), Español (Spanish), Français (French), Italiano (Italian), Magyar (Hungarian), Nederlands (Dutch), Polski (Polish), Português (Portuguese), Türkçe (Turkish), Русский (Russian), Українська (Ukrainian), Tiếng Việt (Vietnamese), 中文简体 (Simplified Chinese), 中文繁體 (Traditional Chinese), 日本語 (Japanese), 한국어 (Korean), and العربية (Arabic).

You can also choose whether dates and times follow your operating system locale (**Follow system**) or the selected UI language (**Follow app language**).
