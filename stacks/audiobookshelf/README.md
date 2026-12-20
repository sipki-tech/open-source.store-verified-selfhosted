# Audiobookshelf

Audiobookshelf is a self-hosted alternative to Audible for streaming audiobooks and podcasts with multi-user sync and offline mobile playback.

- **Version verified:** `2.37.2`
- **Category:** Audiobooks & Podcasts
- **Replaces:** Apple Books, Audible, Audiobooks.com, Google Play Books, Kobo, Libby by OverDrive, Scribd, Storytel
- **License:** GPL-3.0
- **Peak RAM:** 1446 MB
- **Boot time:** 4s (pull: 52s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-10-23T20:33:08Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/audiobookshelf#install
- **Upstream repo:** https://github.com/advplyr/audiobookshelf

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/audiobookshelf#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `13378`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ROOT_PASSWORD` | generate (`password`) | Password used by automated smoke checks to initialize the root administrator account. |

## First run

1. Open http://<your-server>:13378 right after start to create the root administrator account; the initial setup wizard is unauthenticated and the first visitor claims full server access.
2. Place your audiobooks and podcasts into the audiobooks and podcasts directories next to compose.yml (mounted inside the container at /audiobooks and /podcasts).
3. Create libraries pointing to /audiobooks or /podcasts, and put Audiobookshelf behind an HTTPS reverse proxy with WebSocket support enabled for remote streaming.

## Pinned images

- `ghcr.io/advplyr/audiobookshelf:2.37.2` (`sha256:b897c33f05972fb1bf484f7487bc878fa91ec8691335c1db6e2929c3a7658efa`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
