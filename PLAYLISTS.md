# Playlists for INDirect

This guide is for people who write their own M3U playlist. If your provider gave you a link or a login, you don't need
it: go to **Settings → Add playlist** and fill it in.

INDirect takes:

- **an M3U link or file.** Under **Load** you can choose everything, live TV only, or movies and series only.
- **an Xtream Codes login:** server, username and password.
- **a Stalker portal:** the portal's address and your MAC address.

To start from something that works, take a file from [examples](examples): `my-channels.m3u` has a commented example of
every kind of entry, and `vod-sample.m3u` plays open test films.

## Movies and series

One M3U can hold channels, movies and series together. INDirect sorts each entry by its link:

| Goes to | When |
| --- | --- |
| Movies | the link is a video file (`.mp4`, `.mkv`, `.avi`, `.m4v`, `.mov`), or the entry says `type="movie"` |
| Series | the link is a video file and the name has `S01E02` in it, or the entry says `type="series"` |
| Live TV | everything else (`.m3u8`, `.mpd`, `.ts`), or the entry says `type="live"` |

HLS and DASH movies and episodes look like channels, so give them `type="movie"` or `type="series"`:

```m3u
#EXTINF:-1 type="movie" tvg-logo="https://cdn.example.com/posters/big-film.jpg" group-title="Action",Big Film (2024)
https://cdn.example.com/vod/big-film/manifest.mpd
#EXTINF:-1 type="series" tvg-logo="https://cdn.example.com/posters/my-show.jpg" group-title="Drama",My Show S01E01
https://cdn.example.com/vod/my-show/s01e01/index.m3u8
#EXTINF:-1 type="series" group-title="Drama",My Show S01E02
https://cdn.example.com/vod/my-show/s01e02/index.m3u8
```

- The text after the comma is the title, and `(2024)` at the end is the year.
- `tvg-logo` is the poster and `group-title` the category.
- Episodes with the same show name and the same `group-title` become one series.

### Plot, cast and posters

These come from [TheMovieDB](https://www.themoviedb.org) by themselves. INDirect looks for the title by name, and the name
has to be the same as on TheMovieDB. Capitals, punctuation and tags such as `[4K]` or `1080p` don't matter. Add the year
when more titles have the same name.

When it finds the wrong title or none, add an id. Names that aren't in Latin letters, such as Hindi ones, always need an
id. For a series, put it on the first episode.

| Attribute | Also works | Example |
| --- | --- | --- |
| `tvg-tmdb` | `tmdb`, `tmdb-id`, `tmdb_id` | `27205`, or the link of the page on TheMovieDB |
| `tvg-imdb` | `imdb`, `imdb-id`, `imdb_id` | `tt1375666`, or the link of the page on IMDb |

## Protected channels

INDirect reads the same lines as Kodi, TiviMate and OTT Navigator:

```m3u
#KODIPROP:inputstream.adaptive.license_type=clearkey
#KODIPROP:inputstream.adaptive.license_key=<key id>:<key>
#EXTINF:-1 tvg-id="ch1" group-title="Movies",Channel One
https://example.com/channel1/manifest.mpd

#KODIPROP:inputstream.adaptive.license_type=com.widevine.alpha
#KODIPROP:inputstream.adaptive.license_key=https://licence.example.com/wv|X-Token=abc|R{SSM}|
#EXTINF:-1,Channel Two
https://example.com/channel2/manifest.mpd
```

- **ClearKey:** `key id:key` pairs in hex or base64 (several with commas between them), JSON key sets, or the address of
  your key server.
- **Widevine:** the address of the licence server, also in Kodi's form `address|headers|body|response`. Without one,
  INDirect uses the address in the stream itself, if it has one.
- `inputstream.adaptive.drm_legacy` and the newer `inputstream.adaptive.drm` work too.

Protected channels can't be recorded.

## Headers

A channel can send its own headers. All of these work:

```m3u
#EXTVLCOPT:http-user-agent=MyIPTV/1.0
#EXTVLCOPT:http-referrer=https://www.example.com/
#EXTHTTP:{"cookie":"session=abc123"}
#KODIPROP:inputstream.adaptive.stream_headers=User-Agent=MyIPTV/1.0&Referer=https://www.example.com/
https://cdn.example.com/live/movies/index.m3u8|User-Agent=MyIPTV/1.0&Referer=https://www.example.com/
```

## Backup links

Put more addresses of the same channel between `#EXTINF` and the link. INDirect tries them in order when the channel
can't be played:

```m3u
#EXTINF:-1 tvg-id="news.mychannels" group-title="News",My News
#EXTBACKUP:https://backup.example.com/live/news/index.m3u8
#EXTBACKUP:https://third.example.com/news.m3u8|User-Agent=MyApp
https://cdn.example.com/live/news/index.m3u8
```

A backup uses the channel's own headers and DRM lines, unless it has headers of its own after `|`.

## YouTube channels

A YouTube link plays in YouTube's own player inside INDirect and is listed like any live channel:

```m3u
#EXTINF:-1 type="youtube" tvg-logo="https://cdn.example.com/logo.png" group-title="YouTube",My Live Channel
https://www.youtube.com/channel/UCxxxxxxxxxxxxxxxxxxxxxx/live
```

`youtube.com/watch?v=…`, `youtu.be/…` and `/live/…` links work too. `@name` links don't: use the channel's `UC…` id. The
channel's owner has to allow embedding, and these channels can't be recorded.

## Provider logo

Put your logo on the picture of every channel in the playlist, on the first line:

```m3u
#EXTM3U x-watermark="https://cdn.example.com/logo.png" x-watermark-opacity="0.8" x-watermark-width="160" x-watermark-position="bottom-right" x-watermark-margin="48,40"
```

| Attribute | Without it | Values |
| --- | --- | --- |
| `x-watermark` | | the address of the picture; a PNG with transparency looks best |
| `x-watermark-opacity` | `0.8` | `0` to `1`, or `80%` |
| `x-watermark-width` | `160` | pixels on a 1920×1080 picture, or `%` of its width |
| `x-watermark-height` | from the logo's shape | the same, of its height |
| `x-watermark-position` | `bottom-right` | `top-left`, `top-right`, `bottom-left`, `bottom-right`, or `1700,60` (from the left and the top) |
| `x-watermark-margin` | `48,40` | distance from the edges: `x,y`, or one number for both |

The logo doesn't show in multi-view, on radio channels, or on movies, series and recordings.
