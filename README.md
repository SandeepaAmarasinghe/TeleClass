# TeleClass for macOS

**A native Finder-style Telegram Cloud Drive, Class Sharer & YouTube Downloader for macOS.**

Store YouTube class recordings, playlists, PDFs, images, ZIP files, notes, and any local file inside your own private Telegram cloud — with **zero permanent local disk usage**, **instant in-app video streaming (`0.5×`–`5×`)**, and **Google Drive–style folder sharing**.

> **Download latest version:** [**TeleClass-1.0.0.zip**](https://github.com/SandeepaAmarasinghe/TeleClass/releases/latest)

---

## Step-by-Step Guide (Install & First Use)

### Step 1 — Install required tools (one time only)
Open **Terminal** on your Mac and paste:
```bash
# Install Homebrew (skip if already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install tools needed for YouTube downloads & local runtime
brew install yt-dlp ffmpeg deno python@3.13
```

### Step 2 — Install `TeleClass.app`
1. Download **`TeleClass-1.0.0.zip`** from [**Releases**](https://github.com/SandeepaAmarasinghe/TeleClass/releases/latest).
2. Double-click the `.zip` to extract **`TeleClass.app`**, then drag it into **`/Applications`**.
3. If macOS says the app is from an unidentified developer, open **Terminal** and run once:
   ```bash
   xattr -dr com.apple.quarantine /Applications/TeleClass.app
   ```

### Step 3 — Set up the local engine (one time only)
Paste these lines into **Terminal**:
```bash
mkdir -p "$HOME/Library/Application Support/TeleClass/runtime/backend"
cp /Applications/TeleClass.app/Contents/Resources/backend/* "$HOME/Library/Application Support/TeleClass/runtime/backend/"
/opt/homebrew/bin/python3.13 -m venv "$HOME/Library/Application Support/TeleClass/runtime/backend/.venv"
"$HOME/Library/Application Support/TeleClass/runtime/backend/.venv/bin/pip" install --no-input setuptools wheel
"$HOME/Library/Application Support/TeleClass/runtime/backend/.venv/bin/pip" install --no-input --no-build-isolation --prefer-binary -r "$HOME/Library/Application Support/TeleClass/runtime/backend/requirements.txt"
```

### Step 4 — Get your free Telegram API keys (takes 1 minute)
1. Go to [**my.telegram.org**](https://my.telegram.org) and sign in with your Telegram phone number *(the login code arrives inside the **Telegram app**, not SMS)*.
2. Click **API development tools**.
3. Enter any App title (e.g. `TeleClass`) and Short name (e.g. `teleclass`), select **Desktop**, and click **Create application**.
4. Copy your **`api_id`** (numbers) and **`api_hash`** (letters & numbers).

### Step 5 — Sign in to TeleClass
1. Open **`TeleClass`** from Applications.
2. Paste your **`api_id`** and **`api_hash`** in **Settings (`⌘,`)**.
3. Click **Generate QR Code**, then scan it on your phone:
   **Telegram › Settings › Devices › Link Desktop Device** *(or log in with Phone Number)*.
4. If your Telegram has a **2FA Cloud Password**, enter it when prompted.
5. Done! Your login is saved locally and reconnects automatically next time.

---

## How to Use

### Import YouTube Videos / Playlists
- Click **`+` › Import YouTube Video…** (or press **`⌘N`**).
- Paste any YouTube video, live recording, or playlist link → click **Fetch Info**.
- Pick a folder, optional **Custom Label** (easy name to search later), and quality (**`720p`** recommended for smooth streaming!).
- TeleClass downloads it, optimizes it with `ffmpeg +faststart`, auto-splits files over **1.90 GB** (free Telegram) or **3.85 GB** (Premium), uploads in parallel to Telegram, and **immediately deletes the local temp file**.

### Upload Any Local File (PDFs, Images, ZIPs, Notes, Videos)
- **Drag & Drop** any file from Finder onto the main window or directly onto a folder in the sidebar.
- **OR Copy & Paste (`⌘V`)** files copied in Finder (or paste a YouTube URL to open Import!).
- **OR** press **`⌘U`** / click **`+` › Upload Local Files…**.
- Images and PDFs display thumbnail previews right in the grid/list; other files show clean file-type icons. Double-click any non-video file to download & open it (or right-click → **Save Copy As…**). Your original local files are **never** deleted.

### Custom Labels
- Right-click any item → **`Set Custom Label…`** (or edit **Custom Label** in the right-hand Inspector).
- Search matches both your easy **Custom Label** and the original YouTube title!

### Share a Folder with a Friend (No Telegram App Needed!)
1. **You:** Create a folder (`⌘⇧N`) with **`Create as a separate private Telegram channel`** checked.
2. Right-click that folder → **`Share Folder & Lock…`**.
3. Enter your friend's **`@username`** (or `+94...` phone number), pick **`View Only`** or **`Upload (No Delete)`**, and click **Add**.
4. *(Optional)* Toggle **Lock Channel** ON to block forwarding & saving inside Telegram.
5. **Your Friend:** Opens TeleClass → clicks **`+`** next to **`Shared Folders`** → clicks **`Join & Sync`** next to your folder!
   *(Zero bot tokens, zero passwords, and zero access to any of your other folders or personal chats!)*

### Watch & Stream (Custom Player Window)
- Double-click any video to open the standalone, freely resizable **TeleClass Player** window.
- Compact, **1:1 draggable** floating control bar (double-click the grip handle to reset to bottom-center).
- Controls auto-hide after 2.5s of playback (cursor also hides in Full Screen).
- Playback speed from **`0.5×` to `5×`**, resume from last position, timeline scrubber with buffer indicator, volume/mute, and multi-part switching.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘N` | Import YouTube Video / Playlist |
| `⌘U` | Upload Local Files |
| `⌘V` | Paste Finder Files or YouTube Link |
| `⌘⇧N` | New Folder |
| `⌘P` | Play / Open Selected Item |
| `⌘,` | Telegram & App Settings |
| `Space` / `←` / `→` | Play/Pause • Skip ±15s (Player) |
| `[` / `]` | Speed ±0.25× (`0.5×`–`5×`) |
| `M` / `F` | Mute • Toggle Full Screen |

---

## Privacy & Security

- **No central server.** TeleClass runs 100% locally on your Mac.
- **No hardcoded keys.** Every user enters their own `api_id` / `api_hash` from `my.telegram.org`.
- All keys, sessions, and the local SQLite database stay strictly in `~/Library/Application Support/TeleClass/` (`0700` folder / `0600` credential file).
- The local helper backend listens only on `127.0.0.1` with a random per-launch auth token.
- Built-in **In-App Update Checker** checks this repo's GitHub Releases (read-only) and shows a banner whenever a newer version is available.

---

*For personal study and archiving of content you are authorized to access. Not affiliated with Telegram or YouTube.*
