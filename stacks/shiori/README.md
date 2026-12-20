# Shiori

Shiori is a self-hosted bookmark manager and Pinboard alternative written in Go, featuring a CLI, web UI, and offline reader archives.

- **Version verified:** `1.8.0`
- **Category:** Bookmarks & Read-it-Later
- **Replaces:** Diigo, Instapaper, Pinboard, Pocket, Raindrop.io
- **License:** MIT
- **Peak RAM:** 1277 MB
- **Boot time:** 0s (pull: 9s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T03:49:17Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/shiori#install
- **Upstream repo:** https://github.com/go-shiori/shiori

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/shiori#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `SHIORI_HTTP_SECRET_KEY` | generate (`hex32`) | Secret key used to encrypt HTTP session data and sign tokens. |

## First run

1. Open http://<your-server>:8080 and sign in with the default credentials: username shiori and password gopher.
2. Change the default admin password immediately under Settings → Accounts.
3. Start adding bookmarks, organizing tags, or importing bookmarks from Pocket or HTML exports.

## Pinned images

- `ghcr.io/go-shiori/shiori:alpine-v1.8.0` (`sha256:79ca8588c0abc5cc1ccad11ce5ab7f9bab393966b699d60be9c82aa6b356fd3a`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
