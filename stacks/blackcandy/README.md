# Black Candy

Black Candy is an open-source self-hosted music streaming server featuring dedicated mobile apps, automated metadata fetching, and web playback.

- **Version verified:** `3.2.1`
- **Category:** Music Self-Hosted
- **Replaces:** —
- **License:** MIT
- **Peak RAM:** 1530 MB
- **Boot time:** 3s (pull: 20s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-03T04:13:58Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/blackcandy#install
- **Upstream repo:** https://github.com/blackcandy-org/blackcandy

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/blackcandy#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `SECRET_KEY_BASE` | generate (`hex64`) | Random secret key used by Rails to sign sessions and cookies. |

## First run

1. Open http://<your-server>:3000 and sign in with the default administrator credentials: email admin@admin.com and password foobar.
2. Change the administrator password immediately under Settings → Users to secure your installation.
3. Configure your music media folder in Settings or mount your audio directory to scan files into the music library.

## Pinned images

- `ghcr.io/blackcandy-org/blackcandy:3.2.1` (`sha256:996bef686b0907f5c35fd4f1d660dca5d48474098cec2df78968f381c482d580`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
