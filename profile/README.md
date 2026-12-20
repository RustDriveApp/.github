<p align="center">
  <img src="https://raw.githubusercontent.com/RustDriveApp/.github/main/profile/assets/banner.svg" alt="RustDrive â€” your Telegram channel, mounted as a real Windows drive" width="100%">
</p>

<p align="center">
  <a href="https://github.com/RustDriveApp/RustDrive/releases/latest"><img src="https://img.shields.io/github/v/release/RustDriveApp/RustDrive?style=flat-square&color=2f9bff&label=release" alt="Latest release"></a>
  <a href="https://github.com/RustDriveApp/RustDrive/blob/main/LICENSE"><img src="https://img.shields.io/github/license/RustDriveApp/RustDrive?style=flat-square&color=2f9bff" alt="Apache-2.0"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&logo=windows" alt="Windows 10 and 11 x64">
  <img src="https://img.shields.io/badge/built%20with-Rust-orange?style=flat-square&logo=rust" alt="Built with Rust">
  <img src="https://img.shields.io/badge/storage-Telegram-26A5E4?style=flat-square&logo=telegram" alt="Telegram storage">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs welcome">
</p>

<h3 align="center">Your Telegram channel, mounted as a real Windows drive.</h3>

<p align="center">
  Copy files in Explorer. They live in <b>your own Telegram channel</b>.<br>
  No server. No subscription. No extra account.
</p>

<p align="center">
  <a href="https://github.com/RustDriveApp/RustDrive/releases/latest"><b>Download for Windows</b></a>
  &nbsp;Â·&nbsp;
  <a href="https://rustdriveapp.github.io/">Website</a>
  &nbsp;Â·&nbsp;
  <a href="https://github.com/RustDriveApp/RustDrive">Source code</a>
  &nbsp;Â·&nbsp;
  <a href="https://github.com/RustDriveApp/RustDrive/issues">Report a bug</a>
</p>

---

## âœ¨ What is RustDrive?

**RustDrive turns your own Telegram channel into a real Windows drive letter.**

Mount it once and `W:\` (or any letter you pick) appears in Explorer as a **local disk**. Drag files in, create folders, rename, delete, and open files from any Windows application â€” Word, a backup tool, a game save folder or a media player.

Everything is stored as messages in **your** Telegram channel. RustDrive runs entirely on your PC: there is no cloud backend, no account to create and nothing to pay for.

<p align="center">
  <img src="https://raw.githubusercontent.com/RustDriveApp/.github/main/profile/assets/app-connect.png" alt="RustDrive desktop app â€” Telegram API keys and QR sign in on the Connect page" width="880">
</p>

---

## âš¡ Two upload modes, one drive letter

| | **Direct upload** | **Disk cache** |
|---|---|---|
| **Mount** | WinFsp FUSE local disk | rclone + WinFsp (`--vfs-cache-mode=full`) |
| **Copy speed** | Streams at your real Telegram upload speed | Full local disk speed |
| **When it finishes** | The copy window waits until Telegram has the file | Upload continues in the background |
| **Best for** | Knowing a file is safely in Telegram, large archives, slow connections | Fast saves, many small files, apps that expect instant writes |
| **File size** | Any size â€” large files split automatically | Any size â€” large files split automatically |

Both modes show up in Windows as a **real local disk**, not a network location.

---

## ðŸš€ Highlights

- **Real drive letter, real local disk** â€” Explorer sees a WinFsp filesystem with a 1 PB virtual capacity.
- **Live streaming writes** â€” writes go to Telegram while the copy is still running, with backpressure so the copy never races ahead of your connection.
- **Overwrite without re-downloading** â€” a lazy spool fetches only the untouched blocks of a file you edit.
- **Fast, correct reads** â€” an 8 MB read-ahead cache per handle keeps hashing, previews and media playback smooth.
- **Large files split automatically** â€” files above Telegram's per-file limit are uploaded in parts and rejoined on open.
- **Your index follows you** â€” the file list is backed up to your channel. Sign in on another PC and your folders come back.
- **Optional AES-256 encryption** â€” encrypt files before they leave your PC. The key never goes to Telegram.
- **Telegram-native sign in** â€” scan a QR code or use your phone number. Two-step verification is never stored.
- **Stays out of the way** â€” runs in the tray, can start with Windows, keeps a plain activity log.

---

## ðŸ–¥ï¸ Get RustDrive

> **Windows 10 / 11 Â· 64-bit Â· free and open source**

| | Installer (recommended) | Portable |
|---|---|---|
| **File** | [`RustDrive-Setup.exe`](https://github.com/RustDriveApp/RustDrive/releases/download/v0.2.0/RustDrive-Setup.exe) | [`RustDrive-Portable.zip`](https://github.com/RustDriveApp/RustDrive/releases/download/v0.2.0/RustDrive-Portable.zip) |
| **Size** | 25.5 MB | 32.9 MB |
| **What it does** | Installs RustDrive for your user, adds a Start menu entry and tray icon. Bundles WinFsp and rclone. | Unzip and run `RustDrive.exe`. Settings, index and cache stay next to the executable. |

All builds: **[GitHub Releases](https://github.com/RustDriveApp/RustDrive/releases)** Â· The installer is unsigned, so SmartScreen may ask for confirmation.

---

## ðŸ§­ Quick start

1. **Get free Telegram API keys** â€” open [my.telegram.org](https://my.telegram.org) â†’ **API development tools** â†’ create an app. Copy the **API ID** and **API Hash**.
2. **Connect RustDrive** â€” paste both values into the Connect page, press **Save + Connect**, then sign in with **QR** or your phone number.
3. **Mount your drive** â€” press **Mount drive**, open `W:\` in Explorer and start copying.

That's it. RustDrive creates its channel on first use and keeps the index backed up there.

---

## ðŸ› ï¸ Built in the open

RustDrive is written in **Rust** with **egui**, talks to Telegram over **MTProto** via `grammers`, and mounts the drive with **WinFsp** (direct mode) or **rclone** (cache mode).

```text
Windows Explorer / any app
        â”‚
        â–¼
  WinFsp FUSE  â”€â”€orâ”€â”€  rclone VFS
        â”‚                  â”‚
        â””â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
               â–¼
     Loopback WebDAV server (127.0.0.1)
               â”‚
               â–¼
        Telegram MTProto
```

- Source, build instructions and architecture: **[RustDriveApp/RustDrive](https://github.com/RustDriveApp/RustDrive)**
- License: **Apache-2.0** â€” use it, modify it, ship it, including commercially.
- Contributions welcome: bug reports, docs, translations, testing on different Windows setups and pull requests.

---

<p align="center">
  <b>Your files, in your chat. No server. No subscription.</b><br>
  <sub>Made with â¤ï¸ and Rust for people who want their data close.</sub>
</p>
