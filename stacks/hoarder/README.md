# Hoarder

Hoarder is an open-source bookmark and read-it-later tool, an alternative to Raindrop, with self-hosted privacy, local AI tagging, and full-page web archiving.

- **Version verified:** `0.34.1`
- **Category:** Bookmarks & Read-it-Later
- **Replaces:** Diigo, Dropmark, Instapaper, Papaly, Pinboard, Pocket, Raindrop.io, Readwise, Readwise Reader
- **License:** AGPL-3.0
- **Peak RAM:** 2249 MB
- **Boot time:** 10s (pull: 101s)
- **Containers:** 3
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-01T01:02:13Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/hoarder#install
- **Upstream repo:** https://github.com/hoarder-app/hoarder

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/hoarder#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DISABLE_SIGNUPS` | `false` | Set to true after registering the admin account to disable open user registration. |
| `MEILI_MASTER_KEY` | generate (`hex32`) | Master key for Meilisearch authentication. |
| `NEXTAUTH_SECRET` | generate (`hex32`) | Random secret key used to sign session cookies. |
| `NEXTAUTH_URL` | `http://localhost:3000` | Public URL where Hoarder is reached (e.g. http://<your-server>:3000); set this to your server's public URL. |

## First run

1. Set NEXTAUTH_URL in .env to your public URL (e.g. http://<your-server>:3000 or https://hoarder.example.com) before starting.
2. Open http://<your-server>:3000 right after start and register; the first account created claims the administrator role.
3. Set DISABLE_SIGNUPS=true in .env and restart containers (docker compose up -d) to disable open registration.

## Pinned images

- `ghcr.io/karakeep-app/karakeep-chrome:156.0.8078.47-r1` (`sha256:4ad61127638dd27bfe685222787c5780dd1d083d23a7658c39af657775814c44`)
- `getmeili/meilisearch:v1.41.0` (`sha256:860fa4baed04ae1c235de870edab0c8006227546dea1bbb6411fbfc5e27cf1db`)
- `ghcr.io/karakeep-app/karakeep:0.34.1` (`sha256:69ae5315c618b7c14c1af3e34c6e211acdb231793af424ecd1cab0b70691d987`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
