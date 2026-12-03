# World Web Radio

Bilingual (Arabic RTL / English LTR), responsive web radio directory and player.

## Features
- Dark/light themes and Arabic/English interface.
- Radio Browser station directory with paginated discovery.
- Search by station name, country, language and tags; sort by popularity, name, votes or bitrate.
- Morocco, North Africa and Arab-region country shortcuts.
- Local-only favorites in browser storage; no accounts or cloud sync.
- HTML audio player, volume, bounded reconnect attempts and Media Session controls where supported.
- PWA manifest and service worker for caching the app shell.
- Safe DOM text rendering, HTTP(S) stream/image URL validation, API mirror fallback and cancellation of stale searches.

## Run locally
Serve the repository root over HTTP (ES modules and service workers do not work from file://):
```sh
python3 -m http.server 8080
```
Open http://localhost:8080.

## Radio availability and background playback
Station metadata comes from the community-maintained [Radio Browser](https://www.radio-browser.info/) API. Streams are provided by third parties; availability, codecs, CORS and regional restrictions are outside this app's control. Browser HTML audio can continue in the background on supported platforms, and Media Session adds lock-screen/headset controls where available. A service worker cannot keep audio playing by itself.

## Favorites and privacy
Favorites, theme, language and volume are stored locally in localStorage on this browser/device. No login or cloud synchronization is configured. Clearing site data removes local favorites.

## Deployment
Deploy as a static HTTPS site. The current asset and service-worker paths assume the site is served from the domain root. For subpath deployment, adjust paths in index.html, manifest.json and service-worker.js.

## Attribution
Radio directory metadata: Radio Browser. Station metadata and stream URLs are community submitted; verify licensing before redistribution or commercial use.
