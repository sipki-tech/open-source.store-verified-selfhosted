# Miniflux

Miniflux is a self-hosted, lightweight RSS reader replacing Feedly with single-binary Go performance, PostgreSQL storage, and zero subscription paywalls.

- **Version verified:** `2.3.5`
- **Category:** RSS Feed Readers
- **Replaces:** Feedbin, Feeder, Feedly, Inoreader, Netvibes, NewsBlur, The Old Reader
- **License:** Apache-2.0
- **Peak RAM:** 1302 MB
- **Boot time:** 9s (pull: 18s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T06:56:38Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/miniflux#install
- **Upstream repo:** https://github.com/miniflux/v2

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/miniflux#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial administrator password. |
| `ADMIN_USERNAME` | `admin` | Initial administrator username. |
| `BASE_URL` | `http://localhost:8080` | Public base URL of the Miniflux instance. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the internal PostgreSQL database. |

## First run

1. Open http://<your-server>:8080 and sign in with the configured ADMIN_USERNAME and ADMIN_PASSWORD.
2. Change the administrator password or configure authentication settings under Settings → Authentication.
3. Set BASE_URL in .env to your public domain when placing Miniflux behind a reverse proxy.

## Pinned images

- `postgres:17-alpine` (`sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b`)
- `miniflux/miniflux:2.3.5` (`sha256:8fd6c3c434ecc3d4083306f83e03c0bb74c632e0f8378da5ead7e1773b0b89c9`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
