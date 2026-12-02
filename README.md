<div align="center">

<img src=".github/assets/logo.png" alt="Sonixy logo" width="128" height="128" />

# Sonixy

### Free music downloader & offline player for Android, with Sonixy Connect for Windows and Mac

Paste a link from **Spotify, YouTube, SoundCloud, Deezer, Apple Music, TikTok** and more, and get properly tagged tracks with album art and synced lyrics, ready to play offline.

[![Latest Release](https://img.shields.io/github/v/release/nourddinak/sonixy?label=Latest&style=for-the-badge&color=8b5cf6)](https://github.com/nourddinak/sonixy/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/nourddinak/sonixy/total?label=Downloads&style=for-the-badge&color=06b6d4)](https://github.com/nourddinak/sonixy/releases)
[![Stars](https://img.shields.io/github/stars/nourddinak/sonixy?style=for-the-badge&color=eab308)](https://github.com/nourddinak/sonixy/stargazers)
[![License: Freeware](https://img.shields.io/badge/License-Freeware-10b981?style=for-the-badge)](LICENSE)
<br/>
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/nourddinak/sonixy/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/nourddinak/sonixy/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-12%2B-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/nourddinak/sonixy/releases/latest)
<br/>
[<img src="https://get.microsoft.com/images/en-us%20light.svg" alt="Get Sonixy Connect from the Microsoft Store" height="44" />](https://apps.microsoft.com/detail/9N9PR4LNWMGZ)

**[🌐 Website](https://nourddinak.github.io/sonixy/)** ·
**[📥 Download](https://github.com/nourddinak/sonixy/releases/latest)** ·
**[📋 Changelog](RELEASES.md)** ·
**[🐞 Report a bug](https://github.com/nourddinak/sonixy/issues/new)**

<br/>

<img src=".github/assets/screenshots/downloader.jpg" alt="Downloader" width="16%" />
<img src=".github/assets/screenshots/library.jpg" alt="Library" width="16%" />
<img src=".github/assets/screenshots/player.jpg" alt="Player" width="16%" />
<img src=".github/assets/screenshots/drive-mode.jpg" alt="Drive Mode" width="16%" />
<img src=".github/assets/screenshots/desktop-sync.jpg" alt="Desktop sync" width="16%" />
<img src=".github/assets/screenshots/settings.jpg" alt="Settings" width="16%" />

</div>

---

## 📥 Download

| Platform | Version | Size | Download |
| :--- | :---: | :---: | :--- |
| **Android** (7.0+) | **v1.4.12** | ~37.3 MB | [**Sonixy-v1.4.12-code24-release.apk**](https://github.com/nourddinak/sonixy/releases/download/v1.4.12/Sonixy-v1.4.12-code24-release.apk) |
| **Windows** (10 / 11): Sonixy Connect | **v2.0.8** | ~103.7 MB | [**Sonixy-Connect-Setup-2.0.8.exe**](https://github.com/nourddinak/sonixy/releases/download/v1.4.12-connect/Sonixy-Connect-Setup-2.0.8.exe) |
| **macOS** (12+, Intel & Apple silicon): Sonixy Connect | **v2.0.7** | ~210.1 MB | [**Sonixy-Connect-2.0.7-mac.dmg**](https://github.com/nourddinak/sonixy/releases/download/v1.4.12/Sonixy-Connect-2.0.7-mac.dmg) |

<div align="center">

<a href="https://apps.microsoft.com/detail/9N9PR4LNWMGZ"><img src=".github/assets/microsoft-store-icon.png" alt="Sonixy Connect app icon on the Microsoft Store" width="72" height="72" /></a>

<a href="https://apps.microsoft.com/detail/9N9PR4LNWMGZ"><b>Get Sonixy Connect from the Microsoft Store</b></a>

</div>

> Only download Sonixy from this repository's [Releases page](https://github.com/nourddinak/sonixy/releases), the [Microsoft Store](https://apps.microsoft.com/detail/9N9PR4LNWMGZ), or the [official website](https://nourddinak.github.io/sonixy/). Check the SHA-256 hashes [below](#-verify-your-download).

---

## ✨ Why Sonixy

- 🔗 **One link, any source.** Single tracks, albums, playlists and artist pages.
- 🏷️ **Clean files.** Title, artist, album, year, track number and high-res cover art written into every file.
- 🎤 **Synced lyrics.** Karaoke-style timed lyrics, fetched automatically from LRCLib and saved as `.lrc`.
- 📴 **Built for offline.** Your music lives on your device, organized by folders, artists, albums and playlists.
- 🆓 **Free, no ads, no account.**

## 🌍 Supported sources

| Music |
| :--- |
| Spotify · YouTube Music · SoundCloud · Bandcamp · Deezer · Apple Music · Tidal · Mixcloud |

## 🚀 Features

### Downloader
- Fast downloads that keep running with the screen off, thanks to a foreground keep-alive service.
- Smart track matching and metadata tagging, with a logo and colour for each source.

### Android player
- Smooth 60 fps Jetpack Compose UI with a swipe-to-dismiss full-screen player.
- Library tabs for **Folders, Artists, Albums and Playlists**, with batch move, delete and search.
- 🚗 **Drive Mode**: a high-contrast AMOLED in-car screen with big 80 dp touch targets and swipe-to-skip.
- 🎬 **Music videos**: optionally save a song's official music video (VP9, small files) and watch it in the player, synced to the music.
- 🎚️ **Crossfade** up to 30 seconds, gapless playback, and a pause when headphones come out.
- ⏱️ **Sleep timer**, Reels-style music video feed, and an in-app feedback hub.

### Sonixy Connect (Windows & Mac)
- 🔊 Plays whatever Sonixy is playing on your phone through your computer's speakers.
- 📡 Pair once over Wi-Fi (or scan a QR code); after that it reconnects by itself.
- 📱 Choose on the phone whether it stays silent or plays too. If the PC drops, the music pauses.
- 🛡️ Fixes Windows Firewall for you with one admin prompt, so it works on Public networks too.
- 🖼️ Album art that fades softly into a glow of its own colours.
- ⚙️ Settings for *Start with Windows* / *Open at login*, and an update banner: one click to restart into a new version (Mac: one click to download it).
- Automatic updates on Windows.

---

## 📲 Installation

<details open>
<summary><b>Android</b></summary>

1. Download [**`Sonixy-v1.4.12-code24-release.apk`**](https://github.com/nourddinak/sonixy/releases/download/v1.4.12/Sonixy-v1.4.12-code24-release.apk).
2. Open the file from your notifications or file manager.
3. Allow **"Install unknown apps"** if Android asks.
4. Open Sonixy, paste a link, and press download.

</details>

<details>
<summary><b>Windows</b></summary>

1. Install Sonixy Connect from the [**Microsoft Store**](https://apps.microsoft.com/detail/9N9PR4LNWMGZ), or download [**`Sonixy-Connect-Setup-2.0.8.exe`**](https://github.com/nourddinak/sonixy/releases/download/v1.4.12-connect/Sonixy-Connect-Setup-2.0.8.exe).
2. Run the installer (or open the Store page and click **Install**). On first launch, allow the admin prompt once so your phone can reach the PC on any network.
3. On your phone, open the player, tap the cast icon, pick your PC and click **Allow** on the PC.
4. Updates install automatically from then on.

</details>

<details>
<summary><b>Mac</b></summary>

1. Download [**`Sonixy-Connect-2.0.7-mac.dmg`**](https://github.com/nourddinak/sonixy/releases/download/v1.4.12/Sonixy-Connect-2.0.7-mac.dmg) (one file for Intel and Apple silicon).
2. Open it and drag **Sonixy Connect** into Applications.
3. The app isn't notarized by Apple, so macOS blocks the first launch: open **System Settings → Privacy & Security** and click **Open Anyway**. Then allow **Local Network** access.
4. Pair from your phone like on Windows. The Mac version doesn't update itself; download new versions from the Releases page.

</details>

---

## 🔐 Verify your download

```powershell
Get-FileHash -Algorithm SHA256 .\Sonixy-v1.4.12-code24-release.apk
```

On a Mac: `shasum -a 256 Sonixy-Connect-2.0.7-mac.dmg`

| File | SHA-256 |
| :--- | :--- |
| `Sonixy-v1.4.12-code24-release.apk` | `32D0D603B91A1B0A004A0EC5BBBC6C04E632A2DB77F2E39F1778707441DDC3FD` |
| `Sonixy-Connect-Setup-2.0.8.exe` | `C96B1B82F183C2136098E1997EDEEB915EDF0E905547F487BFCBA7FBE836FA4E` |
| `Sonixy-Connect-2.0.7-mac.dmg` | `30602ABD9544016D12B00EE4DFD03E7B0933390701E5D8E4B16657DEC0C6DE25` |

Hashes for older versions are in [`releases/README.md`](releases/README.md).

---

## ❓ FAQ

<details>
<summary><b>Is Sonixy free?</b></summary>
Yes. Sonixy is free to download and use, with no ads, no subscription and no account.
</details>

<details>
<summary><b>Is it on the Google Play Store?</b></summary>
Not yet. Install the APK from the <a href="https://github.com/nourddinak/sonixy/releases/latest">Releases page</a>.
</details>

<details>
<summary><b>Is Sonixy Connect on the Microsoft Store?</b></summary>
Yes. Sonixy Connect for Windows is available on the <a href="https://apps.microsoft.com/detail/9N9PR4LNWMGZ">Microsoft Store</a>. You can also install it with the direct <code>.exe</code> above; both update automatically.
</details>

<details>
<summary><b>Android says the app is from an unknown source. Is it safe?</b></summary>
That warning shows for every app installed outside the Play Store. Download only from this repo or the official website, and compare the SHA-256 hash above.
</details>

<details>
<summary><b>Is the source code available?</b></summary>
No. Sonixy is freeware: the apps are free to use, but the source code is closed. See <a href="LICENSE">LICENSE</a>.
</details>

---

## 🛠️ Built with

**Android:** Kotlin · Jetpack Compose · Media3 / ExoPlayer · Chaquopy (embedded Python) · Coroutines & Flow · Ktor · Material 3
**Desktop (Sonixy Connect):** Electron · React · Vite · WebSockets · Bonjour / mDNS
**Engine:** Python · `yt-dlp` · SpotDL resolver · Mutagen tagger

---

## ⚖️ Disclaimer

Sonixy is a tool for personal use. Respect copyright and the terms of service of the platforms you download from. Only download content you have the right to. Sonixy is not affiliated with Spotify, YouTube, or any other platform named here.

## 📄 License

Sonixy is **freeware**: free to download and use, closed source. Redistribution, resale and reverse engineering are not allowed. See [`LICENSE`](LICENSE) for the full terms.

<div align="center">

<br/>

**If Sonixy is useful to you, please ⭐ star the repo. It helps others find it!**

Made with ❤️ by [nourddinak](https://github.com/nourddinak)

</div>
