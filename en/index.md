---
title: Arrfin · Support
lang: en
---

# Arrfin

Arrfin is a player for **your own** [Jellyfin](https://jellyfin.org) server, on iPhone and Apple TV. It doesn't include any content: it plays what's on your server.

[Version française](../)

## Support

A question, a problem, an idea? Write to **[maxenceleber.pro@gmail.com](mailto:maxenceleber.pro@gmail.com)** and mention your device (iPhone or Apple TV) and your version of Arrfin (Settings › About).

### Frequently asked questions

**Arrfin can't find my server.**
Enter the address you use in a browser, for example `192.168.1.20:8096`. Your iPhone or Apple TV must be on the same network as the server, or the server must be reachable from the internet. Also allow Arrfin in Settings › Privacy & Security › Local Network.

**The QR code on Apple TV doesn't work.**
Your iPhone and Apple TV must be on the same Wi-Fi network, and Arrfin must be installed and signed in on the iPhone. To sign in without a password, turn on Quick Connect in Jellyfin (Dashboard › General).

**Where do I get a TMDB key?**
Create a free account on [themoviedb.org](https://www.themoviedb.org), then go to Settings › API. Paste the "API key" into Arrfin.

**Where do I find my Radarr or Sonarr key?**
In each of them: Settings › General › API Key.

**The subtitles are out of sync.**
The subtitle file was probably made for another version of the movie. During playback, open Audio and subtitles › Sync:
- if the gap grows during the movie, choose the speed "23.976 file → 25 fps video" (Arrfin does it for you when it's certain);
- if the gap stays the same, move the subtitles earlier or later in steps of 0.5 s or 5 s.

The setting is remembered for that movie.

**I bought Arrfin+ but it's locked.**
Settings › Arrfin+ › Restore purchases, with the same Apple Account you used to buy it. A subscription or a lifetime purchase unlocks both iPhone and Apple TV.

**How does the free trial work?**
The yearly subscription starts with a free week, once per Apple Account. To pay nothing, cancel at least 24 hours before the trial ends: iPhone Settings › your name › Subscriptions.

**I was given a code.**
Settings › Arrfin+ › Redeem a code, on iPhone. Arrfin+ is then unlocked on your Apple TV too.

## Privacy

Arrfin collects no data. [Read the privacy policy](privacy.html).

## Credits and trademarks

- Catalog, images and details: [The Movie Database (TMDB)](https://www.themoviedb.org). Arrfin uses the TMDB API but is not endorsed or certified by TMDB.
- Streaming availability: [JustWatch](https://www.justwatch.com), via TMDB.
- Netflix, Disney+, Prime Video, Apple TV+, Max, Paramount+, Canal+ and the other services mentioned are trademarks of their respective owners. Their names and logos are only used to show where a title is available. Arrfin is not affiliated with or endorsed by any of them.
- [Jellyfin](https://jellyfin.org), [Radarr](https://radarr.video) and [Sonarr](https://sonarr.tv) are free, open-source projects independent of Arrfin.
