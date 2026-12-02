<div align="center">

<img src="./assets/sonara-logo.jpg" alt="Sonara logo" width="220" />

### Lavalink tools for Discord music bots.

[**SonaLink**](https://github.com/SonaraHQ/SonaLink) · [**SonaraSrc**](https://github.com/SonaraHQ/SonaraSrc) · [**SonaPlayer**](https://github.com/SonaraHQ/SonaPlayer) · [**Sonara-API**](https://github.com/SonaraHQ/Sonara-API)

</div>

---

### About

SonaraHQ maintains four open-source projects for Discord music bots built on Lavalink. SonaLink sends the audio to Discord, SonaraSrc finds the tracks, SonaPlayer carries Lavaplayer fixes upstream has not released yet, and Sonara-API resolves Spotify on a server you host.

Each project also works alone: SonaLink runs any Lavalink plugin, and SonaraSrc loads into a stock Lavalink.

### Repositories

| Repository | Language | What it is |
|---|---|---|
| [**SonaLink**](https://github.com/SonaraHQ/SonaLink) | Kotlin | Audio sending node for Discord, forked from Lavalink 4.2.2. It keeps the v4 REST and WebSocket API, so Lavalink clients and plugins connect unchanged. |
| [**SonaraSrc**](https://github.com/SonaraHQ/SonaraSrc) | Java | Lavalink plugin that loads tracks from Spotify, Apple Music, Deezer, Tidal, SoundCloud and 11 more services, and plays them directly or through mirror providers such as YouTube. Forked from PulseLink. |
| [**SonaPlayer**](https://github.com/SonaraHQ/SonaPlayer) | Java | Fork of Lavaplayer 2.2.7 with fixes still waiting upstream. Same packages and API, published under its own JitPack coordinates. |
| [**Sonara-API**](https://github.com/SonaraHQ/Sonara-API) | TypeScript | Self-hosted Spotify resolver for playlists, albums, artist top tracks, search, recommendations and lyrics, with an anonymous token endpoint. |

### What each project adds

#### SonaLink

- Pauses, skips and gaps between tracks no longer build up delay in Discord clients, so playback stops speeding up to catch up.
- Discord gets the speaking stop signal again.
- Java 25, Spring Boot 4.2 and Kotlin 2.4, with a jar 6 MB lighter than Lavalink's.
- Docker images for amd64 and arm64, in Ubuntu, Alpine and distroless variants.

#### SonaraSrc

- Spotify without a third-party server: the official Web API covers tracks, albums, artists and search, and your Sonara-API covers playlists, recommendations and lyrics.
- Spotify-made playlists (Daily Mix, Discover Weekly, Top 50, radios) load through Sonara-API, although the public Web API blocks them.
- Lyrics from Spotify, Deezer, LRCLIB, Genius and YouTube Music. The bundled LavaLyrics build asks the next source when one fails and keeps live lyrics in sync after a backwards seek.
- Logins in configured URLs go out as headers and stay out of the logs.

#### SonaPlayer

- Marker handlers learn about every seek, so live lyrics keep working after seeking backwards.
- HTTP 308 redirects work, and partial responses no longer cut tracks short.
- Ogg files with several streams play, including files with cover art before the audio.
- Untagged local files use their file name as the title.

#### Sonara-API

- No Spotify developer account needed: playlists up to 10,000 tracks, albums, search and recommendations run on anonymous tokens.
- Responses follow the Spotify Web API format.
- Memory and disk cache, retries, optional API key, rate limit, Prometheus metrics and a Docker image.

### Getting started

1. Start SonaLink with your `application.yml`:

```bash
docker run -d -p 2333:2333 -v ./application.yml:/opt/Lavalink/application.yml ghcr.io/sonarahq/sonalink:1
```

2. Add SonaraSrc to the same `application.yml`:

```yaml
lavalink:
  plugins:
    - dependency: "com.github.SonaraHQ:SonaraSrc:1.1.2"
      repository: "https://jitpack.io"
```

3. Configure SonaraSrc under `plugins.sonara`, using [`application.example.yml`](https://github.com/SonaraHQ/SonaraSrc/blob/main/application.example.yml) as the reference.
4. For Spotify, host your own Sonara-API with its [README](https://github.com/SonaraHQ/Sonara-API#readme).

Any Lavalink client connects to SonaLink, and the [Lavalink documentation](https://lavalink.dev) covers the server configuration.

### Credits

SonaraHQ builds on the work of others:

- [Lavalink](https://github.com/lavalink-devs/Lavalink) and [Lavaplayer](https://github.com/lavalink-devs/lavaplayer) by lavalink-devs, which SonaLink and SonaPlayer fork
- [Koe](https://github.com/KyokoBot/koe) by KyokoBot, SonaLink's Discord voice library
- [PulseLink](https://github.com/ItzRandom23/PulseLink) by ItzRandom23, which SonaraSrc forks (Apache 2.0)
- [LavaSrc](https://github.com/topi314/LavaSrc) and [LavaLyrics](https://github.com/topi314/LavaLyrics) by topi314 and contributors
- [anonify](https://github.com/devoxin/anonify) by devoxin, the base of Sonara-API's token server

---

<div align="center">
  <sub>Built for the Lavalink ecosystem.</sub>
</div>
