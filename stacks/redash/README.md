# Redash

Redash is a self-hosted SQL analytics tool, an alternative to Looker, with direct database connections and automated alerts.

- **Version verified:** `26.9.0`
- **Category:** Business Intelligence & BI
- **Replaces:** Domo, Looker, MicroStrategy, Mode, Power BI, Qlik Sense, Sisense, Tableau
- **License:** BSD-2-Clause
- **Peak RAM:** 2275 MB
- **Boot time:** 13s (pull: 60s)
- **Containers:** 6
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T09:09:35Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/redash#install
- **Upstream repo:** https://github.com/getredash/redash

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/redash#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `5000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database. |
| `REDASH_COOKIE_SECRET` | generate (`hex32`) | Secret key used for signing session cookies. |
| `REDASH_HOST` | `http://localhost:5000` | Base public URL where Redash is reached (e.g. http://<your-server>:5000 or https://redash.example.com); set this to your server's public URL. |
| `REDASH_SECRET_KEY` | generate (`hex32`) | Secret key used for encrypting sensitive data in database. |

## First run

1. Set REDASH_HOST in .env to your public URL (e.g. http://<your-server>:5000 or https://redash.example.com) before opening Redash.
2. Open http://<your-server>:5000 and complete the setup wizard right after start (the first visitor claims the admin account and organization; further signups are invite-only).
3. Connect your database under Settings → Data Sources to start creating queries and dashboards.

## Pinned images

- `redash/redash:26.9.0` (`sha256:fced015dbdb8bf171cbffe73e7841c9331c088b0fbf9542427cf4e72daa7f3c3`)
- `postgres:15-alpine` (`sha256:54e0dd8e8cddcdbb9156c2486eed5a43eccb7214d7c6828097d41ce049fb3984`)
- `redis:7-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)
- `redash/redash:26.9.0` (`sha256:fced015dbdb8bf171cbffe73e7841c9331c088b0fbf9542427cf4e72daa7f3c3`)
- `redash/redash:26.9.0` (`sha256:fced015dbdb8bf171cbffe73e7841c9331c088b0fbf9542427cf4e72daa7f3c3`)
- `redash/redash:26.9.0` (`sha256:fced015dbdb8bf171cbffe73e7841c9331c088b0fbf9542427cf4e72daa7f3c3`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
