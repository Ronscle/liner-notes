# Liner Notes

An open-source yearly music recap for people who don't use Spotify, or are leaving it. It reads your listening year from Last.fm, ListenBrainz or a data export, and plays it back as a swipeable booklet: running time, a lineup poster, your tracklist, a sound map of how your artists connect, what your plays actually paid the artists, and a thank-you list with ways to support them directly (Bandcamp, official sites, Musikhjälpen).

## Where the data comes from

| Service | How |
| --- | --- |
| ListenBrainz | Connect with a username. Free, no key. |
| Qobuz, TIDAL, Deezer | Log plays to ListenBrainz with the Web Scrobbler browser extension or Roon, or import Last.fm plays into ListenBrainz. Then connect. |
| Last.fm | Import into ListenBrainz and connect, or upload a CSV. Direct Last.fm connect switches on when a Last.fm API key is added (Last.fm now requires a Pro subscription for keys). |
| Navidrome, Jellyfin | Turn on ListenBrainz logging, then connect. |
| Spotify | Upload the "Extended streaming history" zip from your privacy settings. |
| Apple Music | Upload the zip from privacy.apple.com. |
| YouTube Music | Upload watch-history.json from Google Takeout (JSON format). |
| Anything else | Upload a CSV with artist, track and date columns. |

Everything runs in the browser. Uploaded files never leave your device, and Connect reads only public play history.

## Run it

It's one static file. Open `index.html` in a browser, or host it anywhere static (GitHub Pages, Cloudflare Pages, Netlify).

ListenBrainz Connect works out of the box. To also switch on direct Last.fm Connect, put a Last.fm API key in the `lastfm-api-key` meta tag at the top of `index.html` (Last.fm requires an active Pro subscription for API keys since December 2026).

## Notes

- Per-stream payouts are estimates from Benn Jordan's analysis of 2024 royalty statements ([MusicRadar, Jan 2025](https://musicradar.com/music-industry/streaming-sharing/which-streaming-service-pays-artists-the-most-per-stream-benn-jordan-has-crunched-the-numbers-and-the-answer-will-surprise-you)). Bandcamp's 82% figure is from [bandcamp.com/about](https://bandcamp.com/about).
- The sound map uses Claude for genres and suggestions when the page runs inside Claude. Elsewhere it groups artists you play back to back.

## Adding a source

Sources live in two places in `index.html`: `ADAPTERS` (file formats) and `CONNECTORS` (username-based pulls). Each turns a service's data into plain listens: `{artist, track, ts, ms?, mbid?}`.

## License

MIT
