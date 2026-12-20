# Shaarli

Shaarli is a database-free bookmark manager and self-hosted alternative to Pinboard, storing links and notes in portable flat files on your own server.

- **Version verified:** `0.16.10`
- **Category:** Bookmarks & Read-it-Later
- **Replaces:** Diigo, Instapaper, Pinboard, Pocket, Raindrop.io
- **License:** Zlib
- **Peak RAM:** 1268 MB
- **Boot time:** 0s (pull: 24s)
- **Containers:** 1
- **Checks passed:** 22/22 (security findings: 0)
- **Verified on:** `2026-11-03T06:04:58Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/shaarli#install
- **Upstream repo:** https://github.com/shaarli/Shaarli

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/shaarli#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Administrator password used by smoke tests during the initial installation setup. |
| `SHAARLI_URL` | `http://localhost:8080` | Public URL where Shaarli is accessed (e.g. http://<your-server>:8080 or https://shaarli.example.com). |

## First run

1. Open http://<your-server>:8080 in your browser to access the initial Shaarli installation page. The first visitor claims the administrator account, so complete the setup immediately after starting the container.
2. Enter your desired administrator username and password, select your timezone and language, and optionally check 'Enable REST API' if you plan to connect mobile apps or browser extensions.
3. Click 'Install' to finalize configuration and begin saving bookmarks in your personal library.

## Pinned images

- `ghcr.io/shaarli/shaarli:v0.16.10` (`sha256:48a1a8962c58c74c5c36d4927a7c2dcb5bf191a93b83dc480d9827f383ada903`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
