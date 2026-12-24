<div align="center">

<img src="./assets/sonara-logo.jpg" alt="Sonara logo" width="220" />

### Lavalink tools for Discord music bots.

[**SonaLink**](https://github.com/SonaraHQ/SonaLink) · [**SonaraSrc**](https://github.com/SonaraHQ/SonaraSrc) · [**SonaLyrics**](https://github.com/SonaraHQ/SonaLyrics) · [**Sonara-API**](https://github.com/SonaraHQ/Sonara-API) · [**SonaPanel**](https://github.com/SonaraHQ/SonaPanel) · [**SonaPlayer**](https://github.com/SonaraHQ/SonaPlayer)

</div>

---

### About

SonaraHQ maintains six open-source projects for Discord music bots built on Lavalink. SonaLink sends the audio to Discord, SonaraSrc finds the tracks, SonaLyrics serves the lyrics, Sonara-API resolves Spotify on a server you host, SonaPanel changes the SonaraSrc settings from a window, and SonaPlayer carries Lavaplayer fixes upstream has not released yet.

You can take only the ones you need: SonaLink runs any Lavalink plugin, and SonaraSrc and SonaLyrics load into a stock Lavalink. SonaPanel is optional and needs SonaraSrc.

### Repositories

| Repository | Role | Language | What it is |
|---|---|---|---|
| [**SonaLink**](https://github.com/SonaraHQ/SonaLink) | Server | Kotlin | Audio sending node for Discord, forked from Lavalink and up to date with 4.3.0. It keeps the v4 REST and WebSocket API, so Lavalink clients and plugins connect unchanged. |
| [**SonaraSrc**](https://github.com/SonaraHQ/SonaraSrc) | Plugin | Java | Lavalink plugin that loads tracks from Spotify, Apple Music, Deezer, Tidal, SoundCloud and 11 more services, and plays them directly or through mirror providers such as YouTube. Forked from PulseLink. |
| [**SonaLyrics**](https://github.com/SonaraHQ/SonaLyrics) | Plugin | Java, Kotlin | Fork of LavaLyrics, the Lavalink lyrics plugin, with fixes still waiting upstream. Same packages, plugin name and API, published under its own JitPack coordinates. |
| [**Sonara-API**](https://github.com/SonaraHQ/Sonara-API) | Service | TypeScript | Self-hosted Spotify resolver for playlists, albums, artist top tracks, search, recommendations and lyrics, with an anonymous token endpoint. |
| [**SonaPanel**](https://github.com/SonaraHQ/SonaPanel) | App | Rust | Native app for Windows and Linux that shows and changes the SonaraSrc settings of your nodes while they play. |
| [**SonaPlayer**](https://github.com/SonaraHQ/SonaPlayer) | Library | Java | Fork of Lavaplayer 2.2.7 with fixes still waiting upstream. Same packages and API, published under its own JitPack coordinates. |

### What each project adds

#### SonaLink

- Pauses, skips and gaps between tracks no longer build up delay in Discord clients, so playback stops speeding up to catch up.
- Discord gets the speaking stop signal again.
- Java 25, Spring Boot 4.2 and Kotlin 2.5.
- Docker images for amd64 and arm64, in Ubuntu, Alpine and distroless variants.
- It starts when a plugin repository is unreachable, and keeps the installed plugin until the new version is downloaded.

#### SonaraSrc

- Spotify without a third-party server: the official Web API covers tracks, albums, artists and search, and your Sonara-API covers playlists, recommendations and lyrics.
- Spotify-made playlists (Daily Mix, Discover Weekly, Top 50, radios) load through Sonara-API, although the public Web API blocks them.
- An optional SonaMeta server loads Spotify, Deezer and Apple Music links, playlists, searches and recommendations before the native sources, without the Spotify Web API.
- Mirrored tracks play the same recording: a karaoke, sped up or remix version found by a title search no longer replaces the song.
- Lyrics from Spotify, Deezer, LRCLIB, Genius and YouTube Music, served through SonaLyrics.
- Logins in configured URLs go out as headers and stay out of the logs.
- Settings change at runtime without cutting the music, behind their own password.

#### SonaLyrics

- When a lyrics source fails, the next one is asked, and a song no source has lyrics for gets "no lyrics" instead of an error.
- Live lyrics report "no lyrics" when every source failed, instead of staying silent.
- A live lyrics subscription ends with its player, so a new player in the same guild doesn't get lyrics it never asked for.
- On SonaLink, live lyrics follow a backwards seek, using SonaPlayer's seek events.

#### Sonara-API

- No Spotify developer account needed: playlists up to 10,000 tracks, albums, search and recommendations run on anonymous tokens.
- Responses follow the Spotify Web API format.
- Memory and disk cache, retries, optional API key, rate limit, Prometheus metrics and a Docker image.

#### SonaPanel

- One window for all your nodes: apply a change to one of them or to all.
- Keys and tokens stay on the node: the app shows whether they are filled, never their value.
- A button copies the lines for `application.yml` that make a change permanent.
- Eight languages, starting with the one of your system.

#### SonaPlayer

- Marker handlers learn about every seek, so live lyrics (with SonaLyrics) keep working after seeking backwards.
- HTTP 308 redirects work, and partial responses no longer cut tracks short.
- Ogg files with several streams play, including files with cover art before the audio.
- Untagged local files use their file name as the title.
- SoundCloud tracks play again: SoundCloud now serves them only as AAC over HLS.

### Getting started

1. Start SonaLink with your `application.yml`:

```bash
docker run -d -p 2333:2333 -v ./application.yml:/opt/Lavalink/application.yml ghcr.io/sonarahq/sonalink:1
```

Without Docker, put `SonaLink.jar`, `start.bat` or `start.sh` from the [latest release](https://github.com/SonaraHQ/SonaLink/releases/latest) and your `application.yml` in one folder. Double-click `start.bat` on Windows, or run `sh start.sh` on Linux and macOS.

2. Add SonaraSrc, and SonaLyrics for lyrics, to the same `application.yml`:

```yaml
lavalink:
  plugins:
    - dependency: "com.github.SonaraHQ:SonaraSrc:1.5.0"
      repository: "https://jitpack.io"
    - dependency: "com.github.SonaraHQ.SonaLyrics:lavalyrics-plugin:1.1.0"
      repository: "https://jitpack.io"
```

3. Configure SonaraSrc under `plugins.sonara`, using [`application.example.yml`](https://github.com/SonaraHQ/SonaraSrc/blob/main/application.example.yml) as the reference.
4. For Spotify, host your own Sonara-API with its [README](https://github.com/SonaraHQ/Sonara-API#readme).
5. To change the SonaraSrc settings from a window, download [SonaPanel](https://github.com/SonaraHQ/SonaPanel/releases/latest). This step is optional.

Any Lavalink client connects to SonaLink, and the [Lavalink documentation](https://lavalink.dev) covers the server configuration.

### Contributing

Start from the `dev` branch of the repository you want to change, and open your pull request against it. `dev` is kept up to date with the main branch, and every change is tested there before a release.

### Credits

SonaraHQ builds on the work of others:

- [Lavalink](https://github.com/lavalink-devs/Lavalink) and [Lavaplayer](https://github.com/lavalink-devs/lavaplayer) by lavalink-devs, which SonaLink and SonaPlayer fork
- [Koe](https://github.com/KyokoBot/koe) by KyokoBot, SonaLink's Discord voice library
- [PulseLink](https://github.com/ItzRandom23/PulseLink) by ItzRandom23, which SonaraSrc forks (Apache 2.0)
- [LavaSrc](https://github.com/topi314/LavaSrc) and [LavaLyrics](https://github.com/topi314/LavaLyrics) by topi314 and contributors, which SonaraSrc builds on and SonaLyrics forks
- [anonify](https://github.com/devoxin/anonify) by devoxin, the base of Sonara-API's token server

---

<div align="center">
  <sub>Built for the Lavalink ecosystem.</sub>
</div>
