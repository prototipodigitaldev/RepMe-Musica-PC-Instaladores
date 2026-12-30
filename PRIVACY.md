# RepMe Música for PC Privacy Policy

**Effective date:** 2026-12-30

## Summary

- RepMe **has no servers of its own**. The developer does not receive any of your data.
- Your session, your history, your library and your settings are stored **on your PC**.
- The app talks directly to YouTube/Google for music, to LRCLIB for lyrics and to GitHub to check for updates.
- There are no analytics, no crash reports and no ads.

## What is stored on your PC

- **Your YouTube session** (if you sign in): the access keys issued by Google, encrypted with Windows' protection for your user account. If encryption is not available, they are not saved. They are never sent to the developer. You sign in on Google's official page; RepMe never sees your password.
- **Your listening history** (the last 200 songs), your recent searches and the songs you marked as "not interested".
- **The library you create without an account:** liked songs, playlists, albums and artists.
- **Your settings**, the play queue, the list of your downloads and some temporary data (for example, recommendations and artist photos).
- **Your downloads**, in the folder you choose (by default, `RepMe` inside your Music folder), and their lyrics.

Except for the session, these files are not encrypted. They are in `%APPDATA%\repme-musica-pc`.

**How to delete it:**
- History: open the full list of "Recently played" and choose "Clear history".
- Session: sign out in RepMe. It deletes the session from your PC and asks Google to revoke the access.
- Everything: sign out, uninstall RepMe and delete the `%APPDATA%\repme-musica-pc` folder. Uninstalling does not delete that folder by itself.

## Services it connects to

- **YouTube / Google** (youtube.com, googlevideo.com, image servers and other Google servers): for music, searches, recommendations, images and sign-in. Google may receive your IP address, what you search for and what you play. If you sign in, the changes you make to your playlists, liked songs and saved artists are also sent to your account. [Google Privacy Policy](https://policies.google.com/privacy)
- **LRCLIB** (lrclib.net): to find lyrics when you open them or download a song. It receives the song's title, artist, album and duration, and the app's name and version. No account data is sent. It can see your IP address. [LRCLIB](https://lrclib.net)
- **GitHub** (github.com and its download servers): to find out whether there is a new version, at most every 12 hours, and to download it if you accept. No account data is sent. [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
- RepMe does not send anything to VirusTotal: it reads the scan result published on GitHub. If you open the report, it opens in your browser.

If the separate program yt-dlp is in the `yt-dlp_win` folder of your Windows user, RepMe may use it to get a song's audio from YouTube. RepMe does not include or install it.

## What RepMe does not do

- It does not use analytics.
- It does not show its own or third-party ads.
- It does not sell your data; the developer does not receive it.
- It does not use your location, camera or microphone.

## Children

RepMe is not directed at children under 13. Content and minimum age are governed by YouTube and Google.

## Changes and contact

If this policy changes, the date above will be updated. For questions, open an Issue: https://github.com/prototipodigitaldev/RepMe-Musica-PC-Instaladores/issues

## Notice

RepMe is an **unofficial** client, not affiliated with Google or YouTube. YouTube is a trademark of Google LLC.
