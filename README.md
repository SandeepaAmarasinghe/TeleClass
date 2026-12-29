# TeleClass for macOS

**Native Finder-style Telegram Cloud Drive & YouTube Class Downloader for macOS.**

Download YouTube lectures/playlists (or drag & drop any local video, PDF, ZIP, or file from Finder) straight into your own private Telegram channel — with **zero permanent local storage**, **instant in-app streaming**, **0.5×–5× playback speed**, and **Google Drive–style single-folder sharing**.

> **Download:** Grab the latest **`TeleClass-1.0.0.zip`** from [**Releases**](https://github.com/SandeepaAmarasinghe/TeleClass/releases/latest).

---

## Features

- **Native macOS Finder UI** — Folders, Grid/List toggle, thumbnails, Info Inspector, search, sorting, right-click menus, and native squircle app icon.
- **Telegram Cloud Drive** — Drag & drop local files from Finder onto the window or any sidebar folder, or press `⌘V` to paste copied Finder files (or a YouTube URL!). Original local files are never deleted.
- **YouTube Class & Playlist Downloader** — Built-in `yt-dlp` (`-4` IPv4 + parallel fragments) & `ffmpeg` (`+faststart`), auto-splits files over `1.90 GB` (free Telegram) or `3.85 GB` (Premium), uploads in parallel, then deletes local temp files.
- **Custom Labels** — Add easy-to-find labels alongside original YouTube titles (searchable & synced to Telegram).
- **Custom Resizable Player Window** — Independent window with compact, 1:1 draggable, auto-hiding floating controls, timeline scrubber + buffer bar, `0.5×`–`5×` playback speed, `-30s/-15s/+15s/+30s` skip, volume/mute, resume prompt, and native Full Screen (`F` / double-click).
- **In-App Update Checker** — Automatically checks GitHub Releases for newer versions.

## Privacy & Single-Folder Sharing (`.tcsetup`)

TeleClass has **no central server** and **never ships hardcoded Telegram keys**. Everything runs locally on your Mac:

1. **Bot Mode — Limited Access (Recommended):** Create a bot via `@BotFather`, add it as Admin to **one private channel** (disable *Delete Messages* for extra safety). The bot cannot read your personal DMs, contacts, or any other chat — yet still supports **2 GB uploads & streaming** via MTProto.
2. **Share ONE Folder with a Friend (`.tcsetup`):** Export a password-protected `.tcsetup` file (AES-256-CTR + HMAC-SHA256) scoped to **only that one shared channel**. Your friend clicks **Import Shared `.tcsetup`…**, enters the password, and immediately shares that folder with you — **zero manual typing** and **zero access** to your personal Telegram or other folders!
3. **Account Mode (QR / Phone / 2FA)** or **Local-Only Mode** are also available in Settings (`⌘,`).

## Install & First Run (macOS 14+)

1. Install dependencies once via [Homebrew](https://brew.sh):
   ```bash
   brew install yt-dlp ffmpeg deno python@3.13
   ```
2. Unzip `TeleClass-1.0.0.zip` and move **`TeleClass.app`** to `/Applications`.
3. First launch: if macOS shows an unidentified developer notice, right-click `TeleClass.app` → **Open** (or run `xattr -dr com.apple.quarantine /Applications/TeleClass.app`).
4. Set up the local Python runtime once:
   ```bash
   mkdir -p "$HOME/Library/Application Support/TeleClass/runtime/backend"
   cp /Applications/TeleClass.app/Contents/Resources/backend/* "$HOME/Library/Application Support/TeleClass/runtime/backend/"
   /opt/homebrew/bin/python3.13 -m venv "$HOME/Library/Application Support/TeleClass/runtime/backend/.venv"
   "$HOME/Library/Application Support/TeleClass/runtime/backend/.venv/bin/pip" install -r "$HOME/Library/Application Support/TeleClass/runtime/backend/requirements.txt"
   ```
5. Open **TeleClass** → configure **Bot Mode**, **Account Mode**, or import a friend's **`.tcsetup`** file!

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘N` | Import YouTube Video / Playlist |
| `⌘U` | Upload Local Files |
| `⌘V` | Paste Finder Files or YouTube Link |
| `⌘⇧N` | New Folder |
| `⌘P` | Play / Open Selected |
| `⌘,` | Settings & `.tcsetup` Sharing |
| `Space` / `←` / `→` | Play/Pause • Skip ±15s (Player) |
| `[` / `]` | Speed ±0.25× (`0.5×`–`5×`) |
| `M` / `F` | Mute • Full Screen |

## Disclaimer

For personal study and archiving of content you are authorized to access. TeleClass is not affiliated with Telegram or YouTube.
