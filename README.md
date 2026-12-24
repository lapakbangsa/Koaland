# Koaland

<p align="center"><img src="assets/koa-icon-master.png" width="128" alt="Koaland icon: Koa the koala"></p>

<h3 align="center">A living notch for Windows and Mac</h3>

<p align="center">Like the Dynamic Island on a phone, for your computer. A small island hangs from the top of your screen, shows what's playing, counting down and arriving, and opens into quick pages when you point at it.</p>

<p align="center"><sub>Free &nbsp;·&nbsp; Windows 10 and 11 &nbsp;·&nbsp; macOS 14 and later &nbsp;·&nbsp; No Koaland account &nbsp;·&nbsp; Local-first</sub></p>

<p align="center"><a href="https://koaland.id/">Website</a> &nbsp;·&nbsp; <a href="https://github.com/lapakbangsa/Koaland/releases">Download Koaland v0.8.5 for Windows</a> &nbsp;·&nbsp; <a href="https://apps.microsoft.com/detail/9NTSN95W9T5L">Get it from Microsoft Store</a></p>

<p align="center"><sub>Windows, Mac and the Microsoft Store are v0.8.5; Downloader and AI usage are built into the Store version.</sub></p>

<p align="center"><a href="https://github.com/lapakbangsa/Koaland/tree/metrics"><img src="https://raw.githubusercontent.com/lapakbangsa/Koaland/metrics/badge.svg" alt="Koaland download count"></a></p>

## Screenshots

<table>
<tr>
<td><img src="assets/page-home.png" alt="Home page: clock, day summary, music, search, Focus Timer and controls"><br><sub><b>Home</b> — clock, day summary, music, search, Focus Timer and controls</sub></td>
<td><img src="assets/page-music.png" alt="Music page: cover art, transport and synced lyrics"><br><sub><b>Music</b> — what's playing, with synced lyrics</sub></td>
</tr>
<tr>
<td><img src="assets/share-lyrics.png" alt="Share Lyrics Studio: a Doodle lyric card with style, ratio and lyric line choices"><br><sub><b>Share Lyrics Studio</b> — turn selected lyric lines into a card</sub></td>
<td><img src="assets/page-record.png" alt="Record page: Screen, Window and Area choices, camera, microphone and system audio"><br><sub><b>Record</b> — screen, window and area recording</sub></td>
</tr>
<tr>
<td><img src="assets/page-today.png" alt="Today page: a month calendar and today's date"><br><sub><b>Today</b> — local calendar, holidays and events</sub></td>
<td><img src="assets/page-focus.png" alt="Focus page: a 25-minute Pomodoro countdown"><br><sub><b>Focus</b> — 25-minute Pomodoro sessions</sub></td>
</tr>
<tr>
<td><img src="assets/page-weather.png" alt="Weather page: living sky card, 24-hour temperature curve and five days"><br><sub><b>Weather</b> — living sky, hourly curve, air quality and five days</sub></td>
<td><img src="assets/page-trade.png" alt="Trade page: stock list and price chart"><br><sub><b>Trade</b> — IDX, global stocks and crypto</sub></td>
</tr>
<tr>
<td><img src="assets/page-control.png" alt="Control page: Wi-Fi, Bluetooth, dark mode, microphone, brightness and volume"><br><sub><b>Control</b> — quick settings and sound</sub></td>
<td><img src="assets/page-system.png" alt="System page: CPU, GPU, memory, drives, network and top processes"><br><sub><b>System</b> — CPU, GPU, memory, drives, network and processes</sub></td>
</tr>
<tr>
<td><img src="assets/page-clipboard.png" alt="Clipboard page: counted label filters, a compact list and a full preview"><br><sub><b>Clipboard</b>: the last 30 copied texts, links, images and files, kept until the PC restarts</sub></td>
<td><img src="assets/page-downloads.png" alt="Downloads page: Pick media for a mixed photo and video post"><br><sub><b>Downloads</b> — video, sound or image, with Pick media for mixed posts</sub></td>
</tr>
<tr>
<td><img src="assets/page-prayer.png" alt="Prayer page: compact arc schedule with bells and a smooth countdown"><br><sub><b>Prayer</b> — offline prayer times and a smooth countdown</sub></td>
<td><img src="assets/page-caffeine.png" alt="Caffeine page: current level, cup and day curve"><br><sub><b>Caffeine</b> — your level through the day and last call</sub></td>
</tr>
<tr>
<td><img src="assets/page-radio.png" alt="Radio page: country rail, station list and now-playing"><br><sub><b>Radio</b> — every country, favourites and song titles when stations send them</sub></td>
<td><img src="assets/page-ai.png" alt="AI usage page: connect your own AI services"><br><sub><b>AI usage</b> — your own API key or OpenRouter sign-in, no Koaland account</sub></td>
</tr>
<tr>
<td><img src="assets/page-addons.png" alt="Add-ons page: add-on list with on and off switches"><br><sub><b>Add-ons</b> — turn on only what you use</sub></td>
<td><img src="assets/page-settings.png" alt="Settings: theme, idle look and menu tabs"><br><sub><b>Settings</b> — theme, idle look and tabs</sub></td>
</tr>
</table>

Screenshots from Koaland running on Windows.

## What Koaland is

- **No Koaland account, no server.** Everything runs on your computer: no Koaland sign-in, no sync, no subscription. (The AI tab in the Windows installer and Mac versions can connect your own AI services with your own API key or OpenRouter sign-in.) Nothing in the app calls a Koaland server, because there isn't one.
- **Music with synced lyrics and a real disc.** Lyrics from LRCLIB (free, no key), upgraded to word-by-word timings from lrc.red or Better Lyrics when either has the song, with NetEase, QQ Music and KuGou as fallback; a source picked by hand applies to that song only. Each line can show its translation in any of 243 Google Translate languages. When the album has a disc scan in the Cover Art Archive, the half-disc beside the cover is that real scan, found through MusicBrainz; videos get no disc. Romaji for CJK, and the lyrics popup follows the theme you use. Songs in VLC show up through VLC's free Windows SMTC plugin — no port or password to type in.
- **Lyrics popup, redesigned and lighter.** It opens at 390×410 in your Koaland theme, with the title and artist beside the Studio icon; double-click a corner to return to that size. It uses less CPU than before, and the Glass theme stays clear from the moment it opens.
- **Calendar is local.** Events are entered by hand or imported from `.ics` files, with Indonesian national holidays and world days built in. No Google Calendar / Gmail sync.
- **Trade: IDX, global stocks and crypto from Yahoo Finance.** Prices come from Yahoo Finance chart v8 (`query1.finance.yahoo.com`), no key, delayed ~15 minutes; IHSG + up to 10 stocks in each of three lists (IDX, Global, Crypto). Search any listed stock or crypto by code or name, and remove rows in Edit mode. Market cap shows "—" (Yahoo does not provide it).
- **Prayer Times is Indonesia + global.** Kemenag's 517 cities, Muhammadiyah + Hijriah KHGT, plus world cities (Umm al-Qura, MWL, ISNA, Diyanet, MUIS, …) and manual latitude/longitude entry. Kemenag place data is built into Koaland, so Indonesian Prayer times work offline in every current version. The Windows v0.8.5 installer and the Mac v0.8.5 build also include the world-city place files, so choosing a world city works offline there. The Microsoft Store v0.8.5 package also includes those world-city files, so choosing a world city works offline there too. Once a place is chosen, its prayer times are calculated on your computer. Dhuha and Sunrise sit in the small print without bells; the five daily prayers each have a bell under the arc schedule and can use Adhan, Tone or Silent.
- **Control tab.** Wi-Fi (pick networks, connect, disconnect), Bluetooth, Keep awake, Dark mode, Lock, Microphone, Eye breaks, Screenshot, brightness and volume — plus an output-device picker, all in the Koaland theme.
- **Weather.** Open-Meteo, free, no key: a living sky card that follows the hour you hover, a 24-hour temperature curve with condition icons, five complete days and air quality (AQI), with village and district search worldwide.
- **Notifications from other apps, Windows only — now with replies.** Koaland can show them only in a Windows copy with package identity, meaning the Microsoft Store version or the installer version with its sparse identity package registered, and only after you switch Notifications on and allow access in Windows. A Windows copy without package identity cannot read them. The Mac version cannot read other apps' notifications. In Windows v0.8.5 (installer and Microsoft Store), a notice stays for 8 seconds (and stays while you type), you can reply to it right from the notch, click its body to read a long message in full, or press Open to jump into the app. Koaland does not save a history of these notifications, of your replies, or of its own notices.
- **Five themes, one mini strip.** Classic, Koa, Glass, Pill and Diorama; when a window is maximized the island shrinks to a 5-pixel strip that follows the theme. Diorama is now a day/night pixel scene: Koa eats eucalyptus leaves on the left by day, crawls after a glass ball as day turns to night, and sleeps with floating Zzz on the right at night, with the whole background changing with the hour. On Windows, the Glass theme bends the light at its rim like a lens over a live blur of what's behind it — and the notch still shows up in screenshots and recordings from other apps.
- **Clicks pass through beside the panel.** Clicking next to or below the open island reaches the app behind it; the island's own body never lets clicks through, and once it closes back to the small pill, the area it covered is clickable again.
- **Add-ons, only if you switch them on.** Prayer, Caffeine, Script reader, System, Downloader, Radio, AI usage, Japanese readings and Screen recorder live on the Add-ons page. Music, Today, Control, Clipboard, Shelf, Tasks, Focus, Weather and Trade are active by default. Kemenag place data is built into Koaland, so Indonesian Prayer times work offline in every current version. The Windows v0.8.5 installer and the Mac v0.8.5 build also include the world-city place files, so choosing a world city works offline there. The Microsoft Store v0.8.5 package also includes those world-city files, so choosing a world city works offline there too. Once a place is chosen, its prayer times are calculated on your computer. Screen recorder is built into Koaland on Windows, in both the installer and Microsoft Store versions. On Mac, recording needs the separate Koaland Recorder app, about 120 MB, which is not included with Koaland. Japanese readings downloads its files once, the first time you switch it on, in the installer and Mac versions; in the Store package, its files are included. The Downloader is built into the Store version; in the installer and Mac versions, it downloads its files once, the first time you switch it on. Switching an add-on off keeps its downloaded files until Koaland is uninstalled, so switching it back on does not download again (Clipboard still clears its history when switched off). On Windows, switch Screen recorder on and Koaland records the full screen, one window, or an area you pick, with the system sound and microphone mixed in, to an MP4 in Videos\Koaland. The Record page picks the microphone, can composite the webcam into a corner, and Alt+Shift+R / Alt+Shift+P start, stop and pause from any app. In the Windows v0.8.5 installer, recording uses the GPU where available, with a CPU fallback, at 30 or 60 fps (30 by default).
- **Clipboard.** Keep the last 30 copied texts, links, images and files, then search, filter and copy one again. It is active by default and shows in the menu bar from the first install. The history stays after you quit and reopen Koaland, kept in a temporary copy on this PC only, and clears when the PC restarts, when Clipboard is switched off, or when you clear it.
- **Radio add-on.** A quiet internet radio list, off by default: every country by its full name, stations loaded when you pick a country or category, your home country first, favourites, a sleep timer, and the song title running in now-playing when the station sends one. Free streams, no account.
- **Downloader add-on.** Paste a public link — YouTube, TikTok, Instagram, X, Threads, Facebook, Pinterest or Reddit — and save its video, sound or images. A single image saves straight away; a carousel or mixed post opens Pick media so you choose which items to save, and videos offer a resolution choice where the site provides more than one. Sound is saved as it is, with no MP3 conversion. Free, no account.
- **Local-first by design.** On Windows, data lives in `%LOCALAPPDATA%\Koaland\` (cache, log, add-ons) and `%APPDATA%\Koaland\` (settings, tasks). On a Mac, in `~/Library/Application Support/Koaland/` (settings, data), `~/Library/Caches/Koaland/` and `~/Library/Logs/Koaland/`.

## Install

Windows 10/11: download `Koaland-Setup-0.8.5.exe` from [Releases](https://github.com/lapakbangsa/Koaland/releases) and run it. It installs just for you; it may ask once for administrator approval so Windows can grant notification access. Installing over an older version is enough — no need to uninstall first, and your settings stay. If Windows SmartScreen asks, choose "More info" → "Run anyway" — the installer is not code-signed. Settings and tasks live in `%APPDATA%\Koaland\`; cache, add-on files and the log (`koaland.log`) live in `%LOCALAPPDATA%\Koaland\`.

Microsoft Store: [Koaland on Microsoft Store](https://apps.microsoft.com/detail/9NTSN95W9T5L). The Store version is v0.8.5, with Downloader and AI usage built in.

Mac (macOS 14 and later, Apple Silicon and Intel): download `Koaland-0.8.5-mac.dmg` from [Releases](https://github.com/lapakbangsa/Koaland/releases), open it and drag Koaland into Applications. The Mac build is not signed with an Apple Developer ID yet, so the first time you open it, right-click the app → Open (or System Settings → Privacy & Security → Open Anyway).

## Status

Windows, Mac and Microsoft Store v0.8.5 are released — see [Releases](https://github.com/lapakbangsa/Koaland/releases). The Windows build is tested on a Windows PC; the Mac build is built on a Codemagic macOS machine and has not yet been tested on a real Mac.

## Translations

Koaland's interface translations are being prepared and reviewed on Crowdin — they are not part of the released v0.8.5 yet. If you are a native speaker of Indonesian, Spanish, Brazilian Portuguese, German, French, Japanese, Korean, Simplified Chinese or Traditional Chinese, you can help correct the draft translations here: [Koaland on Crowdin](https://crowdin.com/project/koaland).

## Licence

MIT — see [`LICENSE`](LICENSE) and [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt). Koaland's own brand (name, koala mark, installer art) is Koaland's; the underlying code keeps the MIT licence and the Jatevo Labs attribution. The Glass theme's lens backdrop is based on D-Island by h7 (ibuildrigs) - https://github.com/H7gamer/d-island, under the D-Island License 1.0; Koaland is a modified version of that part, not an official D-Island release — see [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt). The adzan audio in the Prayer add-on is CC BY-SA 4.0 (Atcovi, via Wikimedia Commons) — see [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

