# Navidrome

Navidrome is an open-source music server and streamer you host yourself; according to the project, it plays your own collection in any browser or mobile device.

- **Version verified:** `0.64.2`
- **Category:** Music Self-Hosted
- **Replaces:** Amazon Music, Apple Music, Deezer, Qobuz, Spotify, Tidal, YouTube Music
- **License:** GPL-3.0
- **Peak RAM:** 1291 MB
- **Boot time:** 3s (pull: 14s)
- **Containers:** 1
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T04:30:20Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/navidrome#install
- **Upstream repo:** https://github.com/navidrome/navidrome

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/navidrome#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `4533`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Not used by Navidrome; only the automated smoke test uses it. No account exists until you create the admin in the browser. |
| `PASSWORD_ENCRYPTION_KEY` | generate (`hex32`) | Secret key used to encrypt passwords and tokens in the database. |

## First run

1. Open http://<your-server>:4533 right after start to create the administrator account; the setup screen is unauthenticated and the first visitor creates the admin and claims the server. Login is plain HTTP on :4533, so a TLS reverse proxy should be put in front before real use.
2. The .env file must be kept (it holds PASSWORD_ENCRYPTION_KEY, which is required to decrypt passwords and tokens in the database).
3. Put your audio files into the music folder next to compose.yml (it is mounted read-only at /music); Navidrome automatically scans and organizes the library, which you can stream via the web player or Subsonic clients.

## Pinned images

- `navidrome/navidrome:0.64.2` (`sha256:38dc2727bfcfd5ede290f8ada114fc90368146f265ae4701ddddbcbe2a44ee52`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
