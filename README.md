# TeleClass for macOS

**A native Finder-style Telegram Cloud Drive, Class Sharer & YouTube Downloader for macOS.**

Store YouTube class recordings, playlists, PDFs, images, ZIP files, notes, and any local file inside your own private Telegram cloud — with **zero permanent local disk usage**, **instant in-app video streaming (`0.5×`–`5×`)**, and **Google Drive–style folder sharing**.

> **Download latest version:** [**TeleClass-1.0.0.zip**](https://github.com/SandeepaAmarasinghe/TeleClass/releases/latest)

---

## Install & First Use (Zero Manual Engine Setup!)

### Step 1 — Download & Open `TeleClass.app`
1. Download **`TeleClass-1.0.0.zip`** from [**Releases**](https://github.com/SandeepaAmarasinghe/TeleClass/releases/latest).
2. Double-click the `.zip` to extract **`TeleClass.app`**, then drag it into **`/Applications`**.
3. Open **`TeleClass`**.
   - *First time only:* If macOS warns about an unidentified developer, right-click **`TeleClass.app`** → **Open** *(or run `xattr -dr com.apple.quarantine /Applications/TeleClass.app`)*.
   - On first launch, **TeleClass automatically sets up its own local engine inside the app** (Python runtime, `yt-dlp`, `ffmpeg`, `deno` — takes ~1 minute once only!). Every launch after that opens in **< 1 second**.
   - *(Note: If you don't have [Homebrew](https://brew.sh) yet and `ffmpeg` isn't installed, installing Homebrew once lets TeleClass auto-install `ffmpeg`/`deno` for you.)*

### Step 2 — Get free Telegram API keys (takes 1 minute)
1. Go to [**my.telegram.org**](https://my.telegram.org) and sign in with your Telegram phone number *(the code arrives inside the **Telegram app**, not SMS)*.
2. Click **API development tools**.
3. Enter App title `TeleClass`, Short name `teleclass`, Platform **Desktop**, and click **Create application**.
4. Copy **`api_id`** (numbers) and **`api_hash`** (letters & numbers).

### Step 3 — Sign in!
1. Paste **`api_id`** & **`api_hash`** into TeleClass **Settings (`⌘,`)**.
2. Click **Generate QR Code** and scan with **Telegram › Settings › Devices › Link Desktop Device** *(or log in with Phone Number)*.
3. Enter your **2FA Cloud Password** if enabled.
4. Done! Login fields hide automatically and your account reconnects every time you open TeleClass.

---

## How to Use

### Import YouTube Videos / Playlists
- Click **`+` › Import YouTube Video…** (**`⌘N`**).
- Paste any YouTube video, live recording, or playlist link → click **Fetch Info**.
- Pick a folder, optional **Custom Label** (easy name to search later), and quality (**`720p`** recommended for smooth streaming!).
- Downloads in parallel, remuxes with `ffmpeg +faststart`, auto-splits files over **1.90 GB** (free Telegram) or **3.85 GB** (Premium), uploads in parallel, and **deletes the local temp file immediately**.

### Upload Any Local File (PDFs, Images, ZIPs, Notes, Videos)
- **Drag & Drop** any file from Finder onto the main window or directly onto any folder in the sidebar.
- **OR Copy & Paste (`⌘⇧V`)** files copied in Finder (or paste a YouTube URL!).
- **OR** press **`⌘U`** / click **`+` › Upload Local Files…**.
- Images and PDFs show real thumbnail previews; other files show clean file-type icons. Double-click any file to download & open it (or right-click → **Save Copy As…**). Original local files are **never** deleted.

### Share a Folder with a Friend (No Telegram App Needed!)
1. **You:** Create a folder (**`⌘⇧N`**) with **`Create as a separate private Telegram channel`** checked.
2. Right-click that folder → **`Share Folder & Lock…`**.
3. Add your friend by **`@username`** (or phone number) → choose **`View Only`** or **`Upload (No Delete)`** → click **Add**.
4. *(Optional)* Toggle **Lock Channel** ON to block forwarding & saving inside Telegram.
5. **Your Friend:** Opens TeleClass → clicks **`+`** next to **`Shared Folders`** → clicks **`Join & Sync`**!
   *(Zero bot tokens, zero Channel IDs to copy, zero access to your other folders or personal chats!)*

### Watch & Stream (Custom Player Window)
- Double-click any video to open the standalone, freely resizable **TeleClass Player** window.
- Compact, **1:1 draggable** floating control bar (double-click the grip handle to reset position).
- Auto-hides after 2.5s of playback (cursor also hides in Full Screen).
- Speed **`0.5×`–`5×`**, resume prompt, timeline scrubber with buffer bar, volume/mute, and multi-part switching.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘N` | Import YouTube Video / Playlist |
| `⌘U` | Upload Local Files |
| `⌘⇧V` | Paste Finder Files or YouTube Link to Drive |
| `⌘⇧N` | New Folder |
| `⌘P` | Play / Open Selected Item |
| `⌘,` | Telegram & App Settings |
| `Space` / `←` / `→` | Play/Pause • Skip ±15s (Player) |
| `[` / `]` | Speed ±0.25× (`0.5×`–`5×`) |
| `M` / `F` | Mute • Toggle Full Screen |

---

## Privacy & Security

- **No central server.** Runs 100% locally on your Mac.
- **No hardcoded keys.** Every user enters their own `api_id` / `api_hash` from `my.telegram.org`.
- Credentials, sessions, and SQLite database stay strictly in `~/Library/Application Support/TeleClass/` (`0700` folder / `0600` files).
- Built-in **In-App Update Checker** checks GitHub Releases automatically (read-only).

*For personal study and archiving of content you are authorized to access. Not affiliated with Telegram or YouTube.*
