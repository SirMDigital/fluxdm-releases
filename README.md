<div align="center">

<a href="https://sirmdigital.github.io/fluxdm-releases/"><picture><source media="(max-width: 767px)" srcset="docs/readme/hero-ph.webp"><img src="docs/readme/hero-pc.webp" width="100%" alt="FluxDM. Downloads, done beautifully. A fast download manager for your PC and phone."></picture></a>

<a href="https://github.com/SirMDigital/fluxdm-releases/releases/latest"><img src="docs/readme/btn-windows.png" height="50" alt="Download FluxDM for Windows"></a>
<a href="https://github.com/SirMDigital/fluxdm-releases/releases/latest"><img src="docs/readme/btn-android.png" height="50" alt="Download FluxDM for Android"></a>
<a href="https://sirmdigital.github.io/fluxdm-releases/"><img src="docs/readme/btn-website.png" height="50" alt="Visit the FluxDM website"></a>
<a href="https://sirmdigital.github.io/fluxdm-releases/donate/"><img src="docs/readme/btn-donate.png" height="50" alt="Donate to FluxDM"></a>

Free. No account. No ads.

https://github.com/user-attachments/assets/6fbeb10b-6161-4400-9927-72eb52ae2c5f

<sub>Music: <a href="https://ncs.io/underskin">WHVTHEDUCK - underskin</a>, provided by NoCopyrightSounds</sub>

<picture><source media="(max-width: 767px)" srcset="docs/readme/duo-ph.webp"><img src="docs/readme/duo-pc.webp" width="100%" alt="Your PC and phone, together. Send files straight between them."></picture>

<picture><source media="(max-width: 767px)" srcset="docs/readme/many-ph.webp"><img src="docs/readme/many-pc.webp" width="100%" alt="One file. Up to 64 connections. When one finishes early, it helps the slowest."></picture>

</div>

<details>
<summary><b>How to install</b></summary>
<br>

| | |
|---|---|
| **Windows 10 / 11** | `FluxDM-Setup-<version>.exe` from the [latest release](https://github.com/SirMDigital/fluxdm-releases/releases/latest). Installs for your account only, no admin needed. |
| **Android 7 or newer** | `FluxDM-Android-<version>.apk` from the same release, or scan the QR code in FluxDM on your PC (**Devices → Get the Android app → More**). |

Both update from inside the app: FluxDM checks for a new version every day and verifies its signature. On a PC it can
install it by itself when nothing is downloading and its window is closed; Android asks you to confirm. The files aren't code-signed, so Windows SmartScreen may say "Windows protected your PC": click
**More info → Run anyway**. On Android, allow installing apps from your browser or file manager when asked.

FluxDM needs nothing else installed. On Windows it uses Microsoft Edge WebView2, which comes with Windows 11 and
current Windows 10 (the setup adds it if it's missing).

</details>

<details>
<summary><b>All features</b></summary>
<br>

#### Fast, reliable downloads
- **Up to 64 connections per file.** A connection that finishes early takes over half of the slowest one's work.
- **Survives anything:** pause, crash, reboot or a dropped connection, and the download continues where it stopped.
- **Mirrors** are used in parallel, each one checked to serve the same file first.
- **Expired links** can be refreshed without losing what's already downloaded.
- **Checksums** (MD5, SHA-1, SHA-256, SHA-512) are verified, and Hugging Face's published hashes are picked up automatically.
- **Clear problems, automatic fixes:** temporary failures retry by themselves, stuck connections are replaced, and the
  **Health** page tells you exactly what went wrong with a one-click fix.

#### Videos and audio
- YouTube, public Telegram posts and 1000+ other sites, up to 4K, audio-only MP3/M4A, or whole playlists.
- On Windows, yt-dlp and FFmpeg are fetched from their official releases the first time you need them. On Android everything needed is already in the app.

#### Built-in torrent client
- Magnet links and `.torrent` files, with TCP + µTP, DHT, UPnP and fast resume.
- Handles huge torrents and magnet links with thousands of files: a Files tab with folders, **search, Select all / none**, and smooth scrolling.
- Pick the files you want, **download in order** to watch a video while it downloads, and set separate upload limits
  for downloading and seeding, with a ratio or time target.
- Recheck, reannounce, add trackers, move data, export the `.torrent` or copy the magnet link.

#### Organised your way
- **Queues** with a scheduler (days, start and stop times), their own speed limits and retry rules.
- **Speed limits** globally, per queue and per download, plus a speed schedule.
- **When a queue finishes:** exit, sleep, hibernate, shut down or restart, with a countdown you can cancel.
- Categories, sorting, grouping, a table view and **statistics** of what you downloaded.

#### Get files out
- **Copy files** (right-click or Ctrl+C) and paste them in Explorer, or **drag** finished downloads onto Explorer or the desktop. **Show in folder** scrolls to the file.

#### Looks good
- **Game and app artwork:** downloads get their real banner and icon from Steam, the Microsoft Store, PlayStation,
  GOG and more, including covers for Switch, Wii, GameCube, Wii U, DS, 3DS, PS1-PS3, PSP and retro consoles, and the window takes on the colours of what you're downloading.
- **Arabic** on the PC too, with a right-to-left layout (**Settings → General**).
- Ten ready-made looks, accent and app icon colours in **Settings → Appearance**; its **Advanced** part holds glass themes (Frost, Aurora, Smoke, Crystal, Obsidian), panel, edge, blur and menu opacity, wallpaper and background colours.

#### Catches downloads for you
- The **browser extension** for Firefox, Waterfox and similar browsers (signed by Mozilla), and for Chrome, Edge, Brave, Opera
  and Vivaldi. **Settings → Browser → Set up** adds it for you in most of them. In Chrome, Edge, Brave and Opera that also turns
  on Developer mode, which has to stay on; in Vivaldi you add it by hand, step by step.
- **Fresh links:** when a link expires, open the download page and click Download again, and FluxDM resumes with the new link. Downloading an unfinished file again asks before adding it twice. Sites that make the download themselves stay in the browser.
- Copy a link and FluxDM offers to download it. Drag links, `.txt` lists or `.torrent` files onto the window.
- FluxDM can be your `magnet:` link handler.

#### Your PC and phone, together
- **Devices:** FluxDM finds your other PCs and your phone on your home network. Pair once, like Bluetooth. Away from home, paired devices can also reach each other over [Tailscale](https://tailscale.com), if you use it on both.
- **See and control** another device's downloads live, right in your own list. Remove them with a confirmation, or move them to a folder, USB drive or SD card on that device (both devices need 3.6.0 or newer). Choose which files of another device's torrent to download, and set its speed limits and banners.
- **Download on another device:** pick it under "Download on" in the Add window.
- **Send files and folders** between devices, with progress on both screens; a broken transfer resumes.
- **Discord notifications** when downloads finish or fail.

<div align="center">
<img src="docs/screenshots/pc-movie.png" width="440" alt="A finished film with its poster and banner">
<img src="docs/screenshots/pc-add.png" width="440" alt="The Add window">
<br>
<img src="docs/screenshots/pc-settings.png" width="440" alt="Settings, Appearance page">
<img src="docs/screenshots/pc-devices.png" width="440" alt="Devices window with a paired laptop and phone">
</div>

</details>

<details>
<summary><b>FluxDM on Android</b></summary>
<br>

The same engine with its own phone screens: Downloads, Browse, Queues and Devices tabs, a download page with
Open and Share, swipe to pause or remove, and a notification per download.

- Queues can wait for **Wi-Fi, the charger or a battery level**, and scheduled queues start on time even after a restart.
- **Settings → On this phone → Background downloads** shows what can stop downloads in the background (battery
  optimization, the Restricted battery setting, notifications, pausing unused apps), with rows for the phone maker's
  own switches on Samsung, Xiaomi, Huawei, Honor, Oppo, Realme, OnePlus, Vivo, Asus, Tecno, Infinix and itel phones,
  and tips for Lenovo. When FluxDM was closed mid-download, it offers to resume those downloads the next time it opens.
- A built-in **browser** keeps sites' sign-ins, so protected downloads just work.
- Links and `.torrent` files shared from other apps open in FluxDM.
- **Arabic** with a right-to-left layout, and layouts for **tablets and landscape**.

<div align="center">
<img src="docs/screenshots/phone-downloads.png" width="200" alt="Downloads tab on Android">
<img src="docs/screenshots/phone-add.png" width="200" alt="Add screen on Android">
<img src="docs/screenshots/phone-queues.png" width="200" alt="Queues tab on Android">
<img src="docs/screenshots/phone-settings.png" width="200" alt="Settings on Android">
</div>

<sub>The games and films in these pictures are made up for the demo.</sub>

Videos download on the phone too. The browser extension is only for browsers on a PC: on the phone, share a link to
FluxDM or use its Browse tab. **Settings → On this phone** lists what else the phone app leaves out.

</details>

<details>
<summary><b>Privacy and security</b></summary>
<br>

- No account, no ads, no telemetry. Your download list and settings stay on your devices.
- Artwork lookups send a download's name to the store it searches (Steam, Microsoft Store…); turn off **Find game pictures online** in **Settings → Appearance → Advanced** to stop them.
- Updates are signed (Ed25519) and checked before they install.
- Devices work together only after you pair them on both screens. They talk directly over your home network, or over Tailscale or another VPN if you use one. FluxDM has no server in between.
- The browser extension hands links, page addresses and the site's cookies only to FluxDM on the same PC.

What's new in each version: [CHANGELOG.md](CHANGELOG.md). Found a bug or have an idea?
[Open an issue](https://github.com/SirMDigital/fluxdm-releases/issues/new/choose).

</details>

<details>
<summary><b>Command line</b></summary>
<br>

| | |
|---|---|
| `FluxDM.exe <url or magnet or .torrent path>` | opens the Add window (or hands it to the running copy) |
| `FluxDM.exe --tray` | starts hidden in the tray (used by *Start with Windows*) |
| `FluxDM.exe --exit` | asks the running copy to pause everything, save and quit |
| `FLUXDM_DATA=<folder>` | uses another data folder; such a copy runs beside the normal one (for testing) |

</details>

<details>
<summary><b>Credits</b></summary>
<br>

[librqbit](https://github.com/ikatson/rqbit) (Apache-2.0), [yt-dlp](https://github.com/yt-dlp/yt-dlp)
(Unlicense, downloaded on Windows and bundled on Android), [FFmpeg](https://ffmpeg.org) builds by gyan.dev (GPL, downloaded on
Windows only), [Tauri](https://tauri.app) (MIT/Apache-2.0). Android also bundles CPython (PSF) and QuickJS (MIT); see [third-party notices](THIRD_PARTY_NOTICES.md).

</details>

<div align="center">

<a href="https://sirmdigital.github.io/fluxdm-releases/donate/"><img src="docs/readme/heart.webp" width="100%" alt="Keep FluxDM free. If you like it, support it. Even $1 helps."></a>

<a href="https://sirmdigital.github.io/fluxdm-releases/donate/"><img src="docs/readme/btn-donate.png" height="50" alt="Donate to FluxDM"></a>

<sub>Website not opening? <a href="DONATE.md">Donate here</a>.</sub>

</div>

## License

[MIT](LICENSE) © 2026 Mohammad Fakih and SirMDigital. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for what FluxDM uses and their licences.
