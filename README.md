# TeleClass for macOS

**Native Finder-style Telegram Cloud Drive, Class Sharer & YouTube Downloader for macOS.**

Download YouTube lectures/playlists (or drag & drop any local video, PDF, ZIP, or file from Finder) straight into your own private Telegram channels — with **zero permanent local storage**, **instant in-app streaming**, **0.5×–5× playback speed**, and **built-in Google Drive–style folder sharing & channel locking**.

> **Download:** Grab the latest **`TeleClass-1.0.0.zip`** from [**Releases**](https://github.com/SandeepaAmarasinghe/TeleClass/releases/latest).

---

## Features

- **Native macOS Finder UI** — Folders, Grid/List toggle, thumbnails, Info Inspector, search, sorting, right-click menus, and native squircle app icon.
- **Telegram Cloud Drive** — Drag & drop local files from Finder onto the window or any sidebar folder, or press `⌘V` to paste copied Finder files (or a YouTube URL!). Original local files are never deleted.
- **YouTube Class & Playlist Downloader** — Built-in `yt-dlp` (`-4` IPv4 + parallel fragments) & `ffmpeg` (`+faststart`), auto-splits files over `1.90 GB` (free Telegram) or `3.85 GB` (Premium), uploads in parallel, then deletes local temp files.
- **In-App Folder Sharing & Locking (No Telegram App Needed!)** — Right-click any folder → **`Share Folder & Lock…`**:
  - Create a dedicated private Telegram channel for that folder in 1 click.
  - Add friends by `@username` or phone number with **`View Only`** or **`Upload (No Delete)`** permissions.
  - **Lock Channel** (`noforwards`) to block forwarding or saving videos inside Telegram.
  - Copy the **Channel Share ID** — friends link it in **New Folder (`⌘⇧N`)** and auto-sync via pinned `teleclass-index.json`!
  - Zero bot tokens or passwords ever need to be shared!
- **Custom Labels** — Add easy-to-find labels alongside original YouTube titles (searchable & synced).
- **Custom Resizable Player Window** — Independent window with compact, 1:1 draggable, auto-hiding floating controls, timeline scrubber + buffer bar, `0.5×`–`5×` playback speed, `-30s/-15s/+15s/+30s` skip, volume/mute, resume prompt, and native Full Screen (`F` / double-click).
- **In-App Update Checker** — Automatically checks GitHub Releases for newer versions.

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
5. Open **TeleClass** → enter your free `api_id` & `api_hash` from [my.telegram.org](https://my.telegram.org) → sign in with **QR Code** or **Phone**!

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘N` | Import YouTube Video / Playlist |
| `⌘U` | Upload Local Files |
| `⌘V` | Paste Finder Files or YouTube Link |
| `⌘⇧N` | New Folder (Create or Link Shared Channel) |
| `⌘P` | Play / Open Selected |
| `⌘,` | Settings & Sync |
| `Space` / `←` / `→` | Play/Pause • Skip ±15s (Player) |
| `[` / `]` | Speed ±0.25× (`0.5×`–`5×`) |
| `M` / `F` | Mute • Full Screen |

## Disclaimer

TeleClass has no central server and stores all credentials locally on your Mac (`0600`). For personal study and archiving of content you are authorized to access. Not affiliated with Telegram or YouTube.
