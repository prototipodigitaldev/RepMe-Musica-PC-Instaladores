<img src="docs/logo.png" width="96" alt="RepMe logo">

# RepMe Música for PC

RepMe's music, now on your PC. Listen to YouTube Music on Windows, with your playlists and downloads all in one place.

> RepMe is an independent project. **It is not affiliated with Google or YouTube.**

## Screenshots

<p align="center">
  <img src="docs/capturas/01-home.png" width="100%" alt="Home screen with quick picks and recently played songs">
</p>
<p align="center">
  <img src="docs/capturas/02-search.png" width="49%" alt="Song search results">
  <img src="docs/capturas/03-playlist.png" width="49%" alt="An open playlist with its songs">
</p>
<p align="center">
  <img src="docs/capturas/04-lyrics.png" width="49%" alt="Full-size player with synced lyrics and the queue">
  <img src="docs/capturas/05-right-click-download.png" width="49%" alt="Downloading an album with a right-click">
</p>
<p align="center">
  <img src="docs/capturas/06-downloads.png" width="100%" alt="Downloads screen with songs grouped by artist">
</p>

## What you can do

- **Search** for songs, artists, albums and playlists, with suggestions as you type. The search bar is always at the top; click it without typing to see your recent searches and categories.
- **Browse by genre or mood:** pick a card in Search, like Rock, Salsa or Anime, and discover music.
- **Discover music** from a home screen built around what you listen to: your artists, mixes made for you and songs similar to the ones you like.
- **Sign in, if you want,** to see your liked songs and your YouTube Music playlists. RepMe gives you a code to enter on Google's page and never sees your password. Liking a song no longer reloads your whole library.
- **Create and organize playlists.** They are always on the left, with their covers, and the "+" button creates a new one. With your account, changes also show up in YouTube Music.
- **See the lyrics** while a song plays, when available. If they are synced, they scroll on their own and highlight the current line.
- **Crossfade between songs:** as one ends, it fades out while the next one fades in. Turn it on in the player bar and choose the seconds in Settings.
- **Download** songs, albums and playlists to listen offline. For a whole album or playlist, right-click it. You choose the format (Opus, M4A or MP3), the quality and the folder.
- **Pick up where you left off:** when you reopen RepMe, you'll find the same queue and the same song.
- **Use it in English or Spanish.** Switch languages with the button at the top.

## How to install

You need 64-bit Windows 10 or 11.

1. Open the [latest version](https://github.com/prototipodigitaldev/RepMe-Musica-PC-Instaladores/releases/latest).
2. Download the file ending in `-instalador.exe`.
3. Open it, choose the folder where you want to install RepMe and follow the steps.

Windows may warn you that it doesn't recognize the author, because the installer doesn't have a Windows signing certificate. Download it only from this page. Every version is scanned on VirusTotal before it is published, and the link to the report is in its release notes.

## How it updates

RepMe checks for new versions on its own and lets you know when there is one. Before deciding, you can see what's new and the VirusTotal result. It only downloads the update if you click "Update", and before installing it checks that it is the file published here. Then it closes, updates and reopens on its own.

## VirusTotal

Every installer is uploaded to [VirusTotal](https://www.virustotal.com) before publishing. If any engine flags it as malicious or suspicious, the version is not published. When it comes back clean, the release notes include the result and a link to the report.

To check it yourself:

- Compute the sha256 of the downloaded installer (in PowerShell: `Get-FileHash file.exe -Algorithm SHA256`).
- Paste it into the search box on virustotal.com, or open `https://www.virustotal.com/gui/file/<sha256>`. You can also upload the installer from the "File" tab.
- The sha256 must match the one in `update.json`, which is attached to the release.

## Privacy

RepMe has no servers of its own and the developer receives no data from you. What is stored on your PC and which services the app connects to are explained in the [privacy policy](PRIVACY.md).

## Responsible use

Music and lyrics belong to their authors. Respect their rights and YouTube's terms, especially when downloading.

The source code of RepMe Música for PC is not in this repository.

## License

RepMe Música for PC is free to use. Its source code is not public. The third-party software it includes keeps its own licenses, listed in `LICENCIAS.txt` inside the installation folder.

## Credits

- [YouTube.js](https://github.com/LuanRT/YouTube.js), to connect to YouTube Music.
- [LRCLIB](https://lrclib.net), for the lyrics.
- [Electron](https://www.electronjs.org), the base of the app.
- [Mediabunny](https://mediabunny.dev), [LAME](https://lame.sourceforge.io) and [opus-decoder](https://github.com/eshaz/wasm-audio-decoders), to convert downloads.
- [Figtree](https://github.com/erikdkennedy/figtree), the typeface.

## Support the project

RepMe is free. If you find it useful and want to help it keep growing, you can support its development with a donation:

- [Ko-fi](https://ko-fi.com/prototipoimperfecto)
- [Cafecito](https://cafecito.app/clauxito)
