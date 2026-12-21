# Sonixy Releases

## v1.4.17

- File: `Sonixy-v1.4.17-code29-release.apk`
- Version name: `1.4.17`
- Version code: `29`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `95727980FB7DFBD685930E9C4D3A309DC6E7827CB1A48EE20182D7F01536EE8B`

**Sonixy Connect 2.0.8** (unchanged, included in this release)
- Windows: `Sonixy-Connect-Setup-2.0.8.exe`, auto-updater `latest.yml`, also on the [Microsoft Store](https://apps.microsoft.com/detail/9N9PR4LNWMGZ)
  - SHA-256: `C96B1B82F183C2136098E1997EDEEB915EDF0E905547F487BFCBA7FBE836FA4E`
- Mac: `Sonixy-Connect-2.0.8-mac.dmg`
  - SHA-256: `66163317A225099982D785E95CD48B61FE0D2238791ACB62017F151722BAD9F9`

### Release Notes

- **One-tap updates:** on Android 12 and newer, tapping Update in Sonixy downloads and installs the new version without Android's "Cancel / Install" screen. Sonixy closes when the update is in; open it again to use the new version. Older Android versions, and some phone brands, still show Android's install screen once.
- **Clearer update screen:** it shows the download progress, then "Installing".
- **Permission asked first:** if Sonixy isn't allowed to install apps yet, it asks before downloading the update, not after.

## v1.4.16

- File: `Sonixy-v1.4.16-code28-release.apk` (also `Sonixy-v1.4.16-code28-release.aab`)
- Version name: `1.4.16`
- Version code: `28`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `5620320F1460821A347119787AED4BB18A7557D618E34FF5AA88BEDB69A4AB18`
- AAB SHA-256: `C7DABC172EBFEFCA47F84370BB8FD25E6AC690CC46EC688DA6A97C06A4250D65`

**Sonixy Connect 2.0.8** (unchanged, included in this release)
- Windows: `Sonixy-Connect-Setup-2.0.8.exe`, auto-updater `latest.yml`, also on the [Microsoft Store](https://apps.microsoft.com/detail/9N9PR4LNWMGZ)
  - SHA-256: `C96B1B82F183C2136098E1997EDEEB915EDF0E905547F487BFCBA7FBE836FA4E`
- Mac: `Sonixy-Connect-2.0.8-mac.dmg`
  - SHA-256: `66163317A225099982D785E95CD48B61FE0D2238791ACB62017F151722BAD9F9`

### Release Notes

- **Download progress in the status bar:** on Android 16 a download shows as a live progress chip in the status bar, and in the island on phones that have one. It reads "Downloading Song A, Song B" with a percent that moves while each song downloads. Older Android versions keep the usual progress notification.
- **The download notification stays put:** it no longer disappears in the middle of a playlist, and the percent never jumps backwards.
- **Recent downloads show covers:** albums and playlists appear in Recent downloads again, with their cover. Single songs show the song's name and cover instead of "Singles".
- **Music videos are back:** downloads run on the engine from 1.4.14 again, which also saves the official music video when that setting is on.
- **Smoother app:** switching between Home, Library and Settings is quicker and smoother, and the toggles have a new springy look.

## v1.4.15

- File: `Sonixy-v1.4.15-code27-release.apk` (also `Sonixy-v1.4.15-code27-release.aab`)
- Version name: `1.4.15`
- Version code: `27`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `0D72458983C5D9418E1935AE0539EB4BFBBE599A2A7C0A9BB402F6C4AB357295`
- AAB SHA-256: `F4683AAC4260FAA67335216313AFB79E1CCE41E1445002AAA34B60E599111207`

**Sonixy Connect 2.0.8** (unchanged, included in this release)
- Windows: `Sonixy-Connect-Setup-2.0.8.exe`, auto-updater `latest.yml`, also on the [Microsoft Store](https://apps.microsoft.com/detail/9N9PR4LNWMGZ)
  - SHA-256: `C96B1B82F183C2136098E1997EDEEB915EDF0E905547F487BFCBA7FBE836FA4E`
- Mac: `Sonixy-Connect-2.0.8-mac.dmg`
  - SHA-256: `97CD8335E5CED4D2A52FB0BBC286F30698C3857172B4275CCC81BD0FE3D66642`

### Release Notes

- **New, faster downloader:** downloads now run on a new engine built for speed. Playlists and albums finish much sooner (in tests up to 4x faster on Spotify and YouTube playlists, and about 9x faster on Mixcloud mixes).
- **More playlists:** Apple Music and TIDAL playlists now download too.
- **Each song keeps its own cover:** songs from a Spotify playlist get their own album cover instead of the playlist picture.
- **Steadier when YouTube is busy:** when YouTube asks Sonixy to slow down, it pauses briefly and tries again instead of failing the song.
- **Dailymotion audio** now saves as a proper audio file, and more songs from Deezer and TIDAL find their match.

## v1.4.13

- File: `Sonixy-v1.4.13-code25-release.apk` (also `Sonixy-v1.4.13-code25-release.aab`)
- Version name: `1.4.13`
- Version code: `25`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `A8542A9BBD638A66D254F3AFD3E47A8D9762083D06F53985B8EEEBBC082AF667`
- AAB SHA-256: `5C220B9E6274FC4DC53981435F376D85F017BAAC1CE4701992A3C9182C5516A2`

**Sonixy Connect 2.0.8** (unchanged, included in this release)
- Windows: `Sonixy-Connect-Setup-2.0.8.exe`, auto-updater `latest.yml`, also on the [Microsoft Store](https://apps.microsoft.com/detail/9N9PR4LNWMGZ)
  - SHA-256: `C96B1B82F183C2136098E1997EDEEB915EDF0E905547F487BFCBA7FBE836FA4E`
- Mac: `Sonixy-Connect-2.0.8-mac.dmg`
  - SHA-256: `97CD8335E5CED4D2A52FB0BBC286F30698C3857172B4275CCC81BD0FE3D66642`

### Release Notes

- **Albums stay together:** songs downloaded from an album link all get the album's real name (not sometimes the single's, named after the song) and one shared album artist, so songs with a featured artist no longer split off into their own album. Reported in [#2](https://github.com/nourddinak/sonixy/issues/2).

## Sonixy Connect 2.0.8 (release `v1.4.12-connect`)

- Windows: `Sonixy-Connect-Setup-2.0.8.exe`, auto-updater `latest.yml`
  - SHA-256: `C96B1B82F183C2136098E1997EDEEB915EDF0E905547F487BFCBA7FBE836FA4E`
- Mac: `Sonixy-Connect-2.0.8-mac.dmg` (built automatically)
- Android: unchanged, still v1.4.12 (the same APK is attached).

### Release Notes

- **Update alerts in the tray:** a green dot on the tray icon while an update is downloading or ready, a line in the tooltip and the menu, and one notification per version. Click it to restart into the update.
- **Website link** to sonixy.bridgeapi.top in the setup steps, Settings and the tray menu.
- Packaged for the **Microsoft Store** too (the Store version gets its updates from the Store).

## v1.4.12

- File: `Sonixy-v1.4.12-code24-release.apk` (also `Sonixy-v1.4.12-code24-release.aab`)
- Version name: `1.4.12`
- Version code: `24`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `32D0D603B91A1B0A004A0EC5BBBC6C04E632A2DB77F2E39F1778707441DDC3FD`
- AAB SHA-256: `B9FE305BA1B5780C442CA0A670B801BCAF7CC73D8984977E2AE2A08488E3930E`

**Sonixy Connect 2.0.7** (Companion for Windows and Mac)
- Windows: `Sonixy-Connect-Setup-2.0.7.exe`, auto-updater `latest.yml`
  - SHA-256: `1DF42A411555D73E77FA15BBD42408ED39A4CACD7E4F4AAEA8EFEC6EDD0AFFDE`
- Mac (universal: Intel & Apple silicon, macOS 12+): `Sonixy-Connect-2.0.7-mac.dmg`
  - SHA-256: `30602ABD9544016D12B00EE4DFD03E7B0933390701E5D8E4B16657DEC0C6DE25`

### Release Notes

- **Watch** (off by default, Settings → Watch tab): music videos as a full-screen vertical feed. Clip sound plays each clip with its own sound; Song plays it over the song. New videos keep their sound; older ones get it with **Get sound**.
- **Artist links** from Spotify, YouTube Music, Deezer, Apple Music and Tidal become a playlist of the artist's 100 most popular songs, named after them.
- **Get music video** for a song (⋯ menu) or a whole playlist (Wi-Fi).
- **Connect with USB** (phone + Connect 2.0.7): play through the computer over a cable, falls back to Wi-Fi when unplugged. **Switch between computers** in one tap.
- **Player bar**: music video and crossfade buttons, endless sideways swipe; the player fits small screens better.
- **Connect mini player**: taskbar thumbnail buttons (Windows) and the song in Windows' media overlay / macOS Now Playing.

## v1.4.11

- File: `Sonixy-v1.4.11-code23-release.apk` (also `Sonixy-v1.4.11-code23-release.aab`)
- Version name: `1.4.11`
- Version code: `23`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `BDA7DE38D85E5437C080C1DB827ABB5D2AEDC4CAA7D164E76C8D31DB47A93295`
- AAB SHA-256: `BAA4A79CAACFD17295363BAD3C3E64C317313B5E73D69198245DB3813E4BD88A`

**Sonixy Connect 2.0.6** is unchanged and attached to this release too (see v1.4.10 for its checksums).

### Release Notes

- **Translate lyrics in one tap**: a Translate pill on the player's lyrics shows each line in your language under the original (14 languages). Translations are kept on the phone and open instantly, even offline.
- **The right artist, not just the right title**: retries used to search the title alone ("ZHU – Faded" became Alan Walker's "Faded", Lionel Richie's "Hello" became Adele's). Every search now combines title and artist, other artists' songs are rejected, a retry keeps the match it already found, and remixes, live or slowed versions are avoided unless asked for.

## v1.4.10

- File: `Sonixy-v1.4.10-code22-release.apk` (also `Sonixy-v1.4.10-code22-release.aab`)
- Version name: `1.4.10`
- Version code: `22`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `6084F32564B9DE14D959293876CFFC013439145234812AC1B34E88E10CEB1B8D`
- AAB SHA-256: `8F13002A6771102794AF817652023C147637229E5B31CC2975738D0AC85AC42B`

**Sonixy Connect 2.0.6** (Companion for Windows and Mac)
- Windows: `Sonixy-Connect-Setup-2.0.6.exe`, auto-updater `latest.yml`
  - SHA-256: `EC4996E34DB2EC4023367BEECB07A6C085B22ABA4F5C64CC26D9719EB06B480D`
- Mac (universal: Intel & Apple silicon, macOS 12+): `Sonixy-Connect-2.0.6-mac.dmg`
  - SHA-256: `1F3A69C242FDCFAB5495438DD977028347A2ACAD8414B7A67BFDD8A5EEAD4C96`

### Release Notes

- **Repeat one works on the PC**: the song starts over on the computer too instead of ending and staying paused.
- **Every seek reaches the PC**: notification, lock screen, Bluetooth headphones and car seeks, not only the in-app slider.
- **Sleep timer and Stop pause the PC** instead of leaving it playing.
- **The PC can't fall behind**: the phone sends its position every few seconds and the PC catches up if it drifted more than 1.5 s or stopped. A pause on the PC itself is respected.
- **A broken stream recovers (Connect)**: after a Wi-Fi hiccup the PC reloads the song where it was.

## v1.4.9

- File: `Sonixy-v1.4.9-code21-release.apk` (also `Sonixy-v1.4.9-code21-release.aab`)
- Version name: `1.4.9`
- Version code: `21`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `9D4900A6F165D98F7BF3D31E68E86A3119E3551ED266138D8AEF728A3BFB2F9A`
- AAB SHA-256: `C99791F32B40E6CD92561468AB2F15FBF06FB867660F3FB3A8FC08EB074CB178`

**Sonixy Connect 2.0.5** is unchanged and attached to this release too (see v1.4.8 for its checksums).

### Release Notes

- **Music videos download in seconds**: the plain video file over 8 connections instead of YouTube's HLS copy, which came down in ~40 small pieces one after another at 200–500 KB/s and held up the rest of the playlist. Often smaller at the same 1080p quality.
- **No more waiting in "Finalizing"**: the lyrics search stops at its time limit instead of waiting for every lyrics site (up to 25 s each).
- **Less overhead**: connections are reused instead of reopened for each piece of a song, the engine no longer rewrites its log file for every line or floods the system log with progress lines, and a playlist's song info is kept for the whole download.
- **Lyrics for YouTube / SoundCloud links**: the best lyrics guess for direct links always failed; fixed.

## v1.4.8

- File: `Sonixy-v1.4.8-code20-release.apk` (also `Sonixy-v1.4.8-code20-release.aab`)
- Version name: `1.4.8`
- Version code: `20`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `4BADAB8DCE4931500720358D30E917FE5C3AE53FDB99A56CD9D1EEF91E401C81`
- AAB SHA-256: `749A467C62EDC32E9BAA7A001FE9292B94858362E7BF0D90422F1A2D1CBFEC57`

**Sonixy Connect 2.0.5** (Companion for Windows and Mac)
- Windows: `Sonixy-Connect-Setup-2.0.5.exe`, auto-updater `latest.yml`
  - SHA-256: `EC5BB9E081752D3677DE3A790BD6F4D3650D781FC0937571FA45BBC431A952F9`
- Mac (universal: Intel & Apple silicon, macOS 12+): `Sonixy-Connect-2.0.5-mac.dmg`
  - SHA-256: `77767D76D67E8DD8B3485AE29ABFEB54E5D1AD0768FAEAD1EAA57A7F686D808E`

### Release Notes

- **Downloads keep going**: a short internet drop (or Wi-Fi napping with the screen off) no longer stops the playlist. Downloads wait and carry on right where they were, instead of getting stuck at "No internet • Paused".
- **Runs in the background**: the first download asks once to run in the background, so phones with their own battery savers (TECNO, Infinix, Xiaomi…) don't freeze downloads with the screen off.
- **Live download speed** on the download card.
- **Download waits for the list**: after pasting a playlist or album, *Download* unlocks once all its songs are loaded.
- **Deleting a playlist removes its folder** too, with its leftover lyrics.
- **Update prompt shows what's new** from the GitHub release.
- **No intro after updates**: the welcome screens only show on a new install.
- **Network settings**: just *Wi-Fi only* and *Offline mode*.
- **Crossfade on the PC (Connect 2.0.5)**: Sonixy Connect fades songs into each other like the phone does, instead of cutting the last song off up to 30 s early. Needs phone v1.4.8.

## v1.4.7

- File: `Sonixy-v1.4.7-code19-release.apk` (also `Sonixy-v1.4.7-code19-release.aab`)
- Version name: `1.4.7`
- Version code: `19`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `032B302EBA5C58FB8CD1246B2564A66FCEF1D5EE93F078F28AAE77A44CC32A36`
- AAB SHA-256: `64401B40CD84D935EE286A2E1121432632891A78206B258A4CCEC96A217CEBBC`

**Sonixy Connect 2.0.4** (Companion for Windows and Mac)
- Windows: `Sonixy-Connect-Setup-2.0.4.exe`, auto-updater `latest.yml`
  - SHA-256: `F692ACE93BE089410063A2B0A3F3AB91DEC9BA77CD088B9992B6EF0676AED2B6`
- Mac (universal: Intel & Apple silicon, macOS 12+): `Sonixy-Connect-2.0.4-mac.dmg`
  - SHA-256: `A502CE4CDDEFC15EA7F35B5670CADC93DD96470CC771CA0F275181774BF63527`

### Release Notes

- **Updates you can see (Connect)**: a banner shows the download, then *Update ready → Restart* installs it. Before, updates downloaded but only installed when the app fully quit, which rarely happens since closing hides it to the tray. Mac shows when a new version is out and opens the download.
- **Settings (Connect)**: *Start with Windows* / *Open at login*, version and *Check for updates*.
- **New port 56481 (Connect)** instead of 8000, which other apps often use. The phone (v1.4.7) uses it for typed addresses without a port; discovery and QR codes always carry the real port.
- **Start with Windows switch fixed (Connect 2.0.4)**: turning it on worked, but the switch flipped back to off, so it looked broken. It now shows the real state, and turning it off removes the startup entry.
- Users on Connect 2.0.2 or older get the update the next time the app fully quits (tray → Quit, or a PC restart).

## v1.4.6

- File: `Sonixy-v1.4.6-code18-release.apk` (also `Sonixy-v1.4.6-code18-release.aab`)
- Version name: `1.4.6`
- Version code: `18`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `9215567964FC8B39BED95EF2F9DE2321E8BDB50FC11D5C99D886CA8EAA7A20F8`
- AAB SHA-256: `1CF1F413021E40A8F178BEA1524CAE1BA37DEDD492E268D24E04A610A4514D88`

**Sonixy Connect 2.0.2** (Companion for Windows and Mac)
- Windows: `Sonixy-Connect-Setup-2.0.2.exe`, auto-updater `latest.yml`
  - SHA-256: `A7BD56587AFB423B117B43120EE88451490CF12DD3AF8F6D0341A784EEB3E755`
- Mac (universal: Intel & Apple silicon, macOS 12+): `Sonixy-Connect-2.0.2-mac.dmg`
  - SHA-256: `FFBA0B1005A9F0DFACE2A70BB77E98A0467EB269269D29B3BCDBC84906506F69`

### Release Notes

- **Show music videos switch**: Settings → Playback. Off shows the cover in the player; saved videos are kept.
- **Crossfade up to 30 seconds**, never more than a third of a song so short tracks don't fade out right away.
- **Smoother player and library**: the idle player and queue went from 11–15% to about 1% slow frames on a mid-range phone; Artists, Albums and Playlists open faster.
- **Older phones and Android versions**: song details read correctly on Android 7–9, screens keep their size on older system WebViews, and music videos download as H.264 on phones without hardware VP9.
- **Sonixy Connect 2.0.2**: album art fades softly into a glow of its own colours instead of a card; the desktop widget was removed.

## v1.4.5

- File: `Sonixy-v1.4.5-code17-release.apk` (also `Sonixy-v1.4.5-code17-release.aab`)
- Version name: `1.4.5`
- Version code: `17`

### Release Notes

- **Music videos**: optionally save a song's official music video (VP9, H.264 fallback; never fan uploads) and play it full-screen behind the player, synced to the music, with a glow in the video's own colours.
- **Music video switch on Home**, quality in Settings, and video progress in the download list.
- **Update alerts**: Sonixy checks for a new version about twice a day and notifies you.
- **Live Updates**: on Android 16 phones that support it, the download notification can show as a status-bar chip.

## v1.4.1

- File: `Sonixy-v1.4.1-code13-release.apk` (also `Sonixy-v1.4.1-code13-release.aab`)
- Version name: `1.4.1`
- Version code: `13`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `5D1097D9E60F2C9B0E7BB0A9169BF6CD9838B4DA39C87E4DCEC32C4A96C9A148`

**Sonixy Connect 2.0.1** (Companion for Windows and Mac)
- Windows: `Sonixy-Connect-Setup-2.0.1.exe`, auto-updater `latest.yml`
  - SHA-256: `D6BB45119594EC6A119D4ACD79C431E628CC7BF10077EDFD7CF6377BE42EE275`

### Release Notes

Sonixy v1.4.1 introduces automatic offline mode detection, fluid swipe-down-to-refresh across the music library, and a redesigned desktop interface for Sonixy Connect matching the mobile app's frosted glass aesthetic.

- **Auto Offline Mode**: When Wi-Fi and cellular connections drop, Sonixy automatically transitions to offline mode, moves you to your local library, and disables network-bound operations. When connectivity returns, the app seamlessly restores full online features and returns you to Home.
- **Library Swipe-Down-To-Refresh**: Added spring-physics pull-to-refresh across all library tabs (Playlists, Songs, Artists, Favorites) and playlist/artist detail screens. Non-passive touch interception guarantees smooth gesture tracking without browser interruption, complete with haptic feedback.
- **Redesigned Sonixy Connect 2.0.1 (Desktop)**: Brand-new companion interface styled with Sonixy's signature frosted glass, matching soft 3D phone artwork, animated album art backdrop blur, custom progress & volume sliders, and cleaner pairing instructions.

## v1.4.0

- File: `Sonixy-v1.4.0-code12-release.apk` (also `Sonixy-v1.4.0-code12-release.aab`)
- Version name: `1.4.0`
- Version code: `12`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `232BFC5D838A85577062CA16A8CB135847588501AD7EC288BDC27092D723CA4A`

**Sonixy Connect 2.0.0** (replaces Sonixy Desktop; Desktop users are updated automatically)
- Windows: `Sonixy-Connect-Setup-2.0.0.exe`, auto-updater `latest.yml`
  - SHA-256: `D1A41287150CCEF0486BC5EF8A93027A3AC8C850B3B8A136D9E07F58A17F40F9`
- Mac (universal: Intel & Apple silicon, macOS 12+): `Sonixy-Connect-2.0.0-mac.dmg`, built by the *Build Sonixy Connect for Mac* workflow
  - SHA-256: `B53694F19E2EBB69C93821C60D7472BA736A03C0293D011110977A1D56106A48`

### Release Notes

Sonixy v1.4.0 brings Sonixy Connect, a new small app for Windows and Mac that plays your phone's Sonixy music through your computer.

- **Sonixy Connect**: pair once (allow the phone on the PC, or scan a QR code), then it reconnects by itself on the same Wi-Fi. Choose on the phone whether it stays silent or plays too; if the PC drops, the music pauses. Fixes Windows Firewall with one admin prompt so it also works on Public networks. Phones need v1.4.0 to pair.
- **More download sources**: YouTube Music, SoundCloud, Bandcamp, Deezer, Apple Music, Tidal, TikTok, Instagram, X, Facebook, Vimeo, Dailymotion, Twitch, Mixcloud and more; playlists and albums expand into full track lists.
- **Redesigned downloader page** with real platform logos and a smooth scrolling platform row.
- **Library fixes**: All Songs plays through your whole library, songs load right away after an update, artist pictures download for every artist, and images no longer flash.
- **Removed** the old desktop extras (export to PC, lyrics on PC, Discord status).

## v1.3.1

- File: `releases/sonixy-v1.3.1-release-signed.apk`
- Version name: `1.3.1`
- Version code: `11`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `D7D393705B1B87F1FDD0134897AA72526734514672D6D9793A73B5322EB9039F`

**Desktop Companion** (unchanged)
- File: `releases/desktop/Sonixy-Desktop-Setup-1.2.6.exe`
- Auto-Updater: `releases/desktop/latest.yml`
- SHA-256: `5739372F94AFCE120A00BC7C1BA233A402DFF077CD74E6FDC98825CBD8E94DC6`

### Release Notes

Sonixy v1.3.1 widens where you can pull music from, with branded source pickers and downloader improvements.

- **More Source Platforms**: YouTube Music, Bandcamp, Deezer, Apple Music, Tidal, Mixcloud, TikTok, Instagram, X, Facebook, Vimeo, Dailymotion and Twitch, plus a "Web link" option for any site yt-dlp supports.
- **Platform Logos**: Each source shows its own logo and colour in the downloader.
- **Downloader & Library Fixes**: Improvements to the download engine, the YouTube path and the library screens.

## v1.3.0

- File: `releases/sonixy-v1.3.0-release-signed.apk`
- Version name: `1.3.0`
- Version code: `10`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `930709D99A124FE09F10A9787E8E05013036110D7350A1DA67C6C436841E0708`

**Desktop Companion**
- File: `releases/desktop/Sonixy-Desktop-Setup-1.2.6.exe`
- Auto-Updater: `releases/desktop/latest.yml`
- SHA-256: `5739372F94AFCE120A00BC7C1BA233A402DFF077CD74E6FDC98825CBD8E94DC6`

### Release Notes

Sonixy v1.3.0 introduces Drive Mode, an enhanced multi-view Library experience, a background download keep-alive service, an in-app feedback hub, and local network pairing with Desktop.

- **Drive Mode Overlay**: Safe, high-contrast AMOLED in-car UI with oversized 80dp touch targets, instant swipe controls, and glanceable track info for hands-free listening.
- **Enhanced Library Navigation**: Redesigned library tabs with dedicated Folders, Artists, Albums, and Playlist filtering for effortless offline collection management.
- **Background Download Keep-Alive Service**: Persistent foreground service keeps downloads running uninterrupted even during deep battery optimization and device sleep.
- **In-App Feedback Hub**: Built-in support to report issues, suggest features, and view diagnostic logs without leaving the app.
- **Sleep Timer & Desktop LAN Sync**: Set bedtime playback countdowns and seamlessly cast/sync playback state with Sonixy Desktop on your local Wi-Fi.

## v1.2.6

- File: `releases/sonixy-v1.2.6-release-signed.apk`
- Version name: `1.2.6`
- Version code: `9`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `0856C348CE725A8E022C62B18638DFA0974F0B3429F57AEFC2CCE1A067723200`

**Desktop Companion**
- File: `releases/desktop/Sonixy-Desktop-Setup-1.2.6.exe`
- Auto-Updater: `releases/desktop/latest.yml`
- SHA-256: `5739372F94AFCE120A00BC7C1BA233A402DFF077CD74E6FDC98825CBD8E94DC6`

### Release Notes

Sonixy v1.2.6 introduces a massive performance overhaul to the mobile library, a premium UI redesign, and a dynamic floating mini player.

- **Super Performance**: Completely rewrote the Library list architecture, ripping out custom paging in favor of pure native Jetpack Compose virtualization and aggressive Coil image caching. Massive libraries now scroll effortlessly at 120fps with zero lag.
- **Premium Glassmorphism UI**: Introduced sleek translucent gradient headers, ExtraBold modern typography, and beautifully rounded track cards for a high-end feel.
- **Floating Pill Mini Player**: Replaced the docked player bar with a gorgeous floating pill that dynamically adapts to your selected theme (Light/Dark/AMOLED) with a stunning, context-aware glowing drop shadow.

## v1.2.5

- File: `releases/sonixy-v1.2.5-release-signed.apk`
- Version name: `1.2.5`
- Version code: `8`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `76CA1012EF03AC609EEAAE1D05F0F0FD8EE088ABA13F6E92B856953B8FC099CF`

**Desktop Companion**
- File: `releases/desktop/Sonixy-Desktop-Setup-1.2.4.exe`
- Auto-Updater: `releases/desktop/latest.yml`
- SHA-256: `41C993C7976E6D7FAB6F52C13598F3054153D930D11B1AA3C04BE403B1CB13B9`

### Release Notes

Sonixy v1.2.5 brings major UI performance enhancements, ultra-smooth player overlay transitions, full isolation for background media, and a redesigned Settings & Update hub.

- **Zero-Stutter Player Overlay**: Completely eliminated open/close lag by removing full-hierarchy recompositions and utilizing hardware-accelerated `Modifier.graphicsLayer` transforms with fluid spring physics.
- **Reels Background & Viewport Fix**: Resolved reels playing when off-screen or peeking into neighboring tabs.
- **Modernized Settings & Update Hub**: Reorganized Settings with prominent in-app App & Python Engine update cards at the top, storage breakdown, and diagnostics.
- **Icon Modernization & Performance**: Updated navigation, playback, and volume icons to AutoMirrored standards and stripped redundant animation wrappers.

## v1.2.4

- File: `releases/sonixy-v1.2.4-release-signed.apk`
- Version name: `1.2.4`
- Version code: `7`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `16E0730643B1342773995E05FBED94C2FF4F0B6A0FF4595FC287DBCDE61FE955`

### Release Notes

Sonixy v1.2.4 contains minor updates and bug fixes.

## v1.2.3

- File: `releases/sonixy-v1.2.3-release-signed.apk`
- Version name: `1.2.3`
- Version code: `6`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `8DCE6594B32081D5E64916706227862676935F3B6908F493EF8EE8551C411C9B`

**Desktop**
- File: `releases/desktop/Sonixy Desktop Setup 1.2.3.exe`
- Auto-Updater: `releases/desktop/latest.yml`

### Release Notes

Sonixy v1.2.3 brings a major overhaul to the Discover Home tab and Onboarding experience, prioritizing ultra-smooth 60fps performance and premium aesthetics.

- Completely rebuilt the Home screen with a new decoupled layout architecture to guarantee zero-lag scrolling and eliminate startup lag.
- Added Global Region filters (Country and Category chips) to the top of the Home feed to instantly discover trending tracks globally.
- Redesigned the main track card into a premium glassmorphic `PremiumTrackCard` with micro-animations.
- Upgraded the Onboarding flow with dynamic content, fluid "breathing" background art, and newly designed premium mock track cards.
- Restyled the `PreviewMiniPlayer` to flawlessly integrate above the global navigation bar.
- Removed all implicit layout nesting bugs that previously caused dropped frames during complex layout evaluations.

## v1.2.2

- File: `releases/sonixy-v1.2.2-release-signed.apk`
- Version name: `1.2.2`
- Version code: `5`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `8853818C20266B32FA210E7392295E1C9647E0FCD4643A638A0C6B2A5BDBF7DD`

### Release Notes

Sonixy v1.2.2 is a visual polish release for the player, library, onboarding, and responsive layouts.

- Added first-install and update onboarding screens that introduce Sonixy and highlight what changed after updates.
- Redesigned the full now-playing overlay with a larger animated cover, smooth wavy progress ring, cleaner controls, and a logo-style scrubber thumb.
- Added a compact Next Song panel with artist artwork, multi-artist support, and a clearer bottom placement.
- Added current-song artist visuals under the title so featured artists feel connected to the playing track.
- Redesigned the volume and sleep timer overlays with theme-aware colors and cleaner icon-led controls.
- Added Favorite Artists support, including a picker page where users can select artists and pin them at the top of the Artists page.
- Improved library, folder, and artist pages with cleaner outlines, smoother search styling, better spacing, full-width banner artwork, and softer image-to-list fades.
- Improved artist image quality and fixed header icon placement on the Artists page.
- Fixed responsive sizing issues across small and large phones, including search text visibility and player spacing.
- Fixed the Downloader page light theme so the Download action remains visible in white mode.

## v1.2.1

- File: `releases/sonixy-v1.2.1-release-signed.apk`
- Version name: `1.2.1`
- Version code: `4`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `F4981246879C4FF4027F055F2EC4467D990507C59B27AC226749B5B680F6A384`

### Release Notes

Sonixy v1.2.1 focuses on a dedicated, distraction-free Offline Mode experience with refined navigation and a floating mini-player, alongside smoother app loads and new features.

- Added the Reels tab to deliver an immersive and interactive music shorts feed.
- Optimized app launching and transition mechanics to make app loads significantly smoother.
- Refactored Offline Mode to keep only the Library page, removing other tabs when offline.
- Completely hid the bottom navigation bar when in Offline Mode for a cleaner experience.
- Repositioned the bottom mini-player (expanded and collapsed modes) to float elegantly at the bottom nav area when offline.
- Updated the back button handler to correctly warn and exit the app from the Library page when offline, instead of forcing navigation to the hidden Home page.

## v1.2

- File: `releases/sonixy-v1.2-release-signed.apk`
- Version name: `1.2`
- Version code: `3`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `0100C3F212CFEB18EC1856C51A1ACEA6095129FA4319DD6101F36D4DF790B54B`

### Release Notes

Sonixy v1.2 improves lyrics recovery, library organization, and the collapsed player experience.

- Added a virtual `No Lyrics` library folder for songs that do not have saved `.lrc` or `.txt` lyrics yet.
- Added lyrics search actions inside folder pages so users can find and save lyrics for a whole folder, selected songs, or one song.
- Added metadata-based lyrics lookup for local songs using their saved artist and title.
- Improved LRCLib search matching with cleaned titles, title-only fallback, and better candidate handling.
- Added detailed lyrics debug logs for LRCLib rows, picked lyrics, HTTP errors, timeouts, and save results.
- Fixed lyrics search so it stops waiting on slower candidate lookups after a good match is found.
- Fixed LRCLib exact lookup so plain lyrics are accepted when synced lyrics are not returned.
- Redesigned the collapsed bottom mini-player into a slim text rail with marquee title, compact controls, and a thin progress line.
- Removed the incompatible `syncedlyrics` Python dependency so Android release builds do not fail on missing `rapidfuzz` wheels.
- Kept Genius removed because it requires API access and is not a free no-token provider.

## v1.1

- File: `releases/sonixy-v1.1-release-signed.apk`
- Version name: `1.1`
- Version code: `2`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `B3E9DDB1231015DA9F8B5009277E4DD641A283B668A339D9BF02AD8B2078D6A9`

### Release Notes

Sonixy v1.1 adds a built-in app updater, smoother library behavior, and a cleaner now-playing experience.

- Added an in-app update option in Settings that checks the latest GitHub release.
- Added APK downloading with progress so users can update directly from inside Sonixy.
- Added installer launch support after an update APK finishes downloading.
- Improved the Library page so automatic reloads happen quietly in the background.
- Kept loading animations only for manual actions like tapping refresh or pulling to refresh.
- Fixed playlist/folder overlays so taps no longer go through to items behind the open folder.
- Added visual feedback for folder Play All and Shuffle actions.
- Fixed Play All so it turns shuffle off and plays the folder in order.
- Fixed Shuffle so it starts folder playback with shuffle enabled.
- Fixed cover cleanup so deleting a song from one folder does not remove its cover if the same song still exists in another folder.
- Improved the now-playing overlay layout with wider title text, better lyrics spacing, and fuller playback controls.

## v1.0

- File: `releases/sonixy-v1.0-release-signed.apk`
- Version name: `1.0`
- Version code: `1`
- Application ID: `com.nourddinak.sonixy`
- SHA-256: `B973FBF07AD4EC28B54B396F2EDD44D81E676FF4C3FE7EABFD0164C99C46CA7E`

### Release Notes

- Initial packaged APK release.
- Includes Spotify link handling, download flow, metadata lookup, lyrics support, and local playback.
- This is a signed release build.
