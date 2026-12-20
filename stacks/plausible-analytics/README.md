# Plausible Analytics (Community Edition)

Plausible Analytics is an open-source, privacy-first alternative to Google Analytics, offering lightweight cookieless tracking with a simple dashboard.

- **Version verified:** `3.2.1`
- **Category:** Web Analytics
- **Replaces:** Clicky, Fathom Analytics, Google Analytics, GoSquared, Kissmetrics, Simple Analytics, Statcounter
- **License:** AGPL-3.0
- **Peak RAM:** 1958 MB
- **Boot time:** 12s (pull: 267s)
- **Containers:** 3
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-01T07:51:39Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/plausible-analytics#install
- **Upstream repo:** https://github.com/plausible/analytics

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/plausible-analytics#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `BASE_URL` | `http://localhost:8000` | Public URL where Plausible is reached (e.g. http://<your-server>:8000 or https://plausible.example.com); set this to your server's public URL. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `SECRET_KEY_BASE` | generate (`hex64`) | Random 64-character key that signs sessions and cookies. |

## First run

1. Set BASE_URL in .env to your public URL (e.g. http://<your-server>:8000 or https://<your-server>) before opening Plausible.
2. Open http://<your-server>:8000 and register the first account right after start (the first visitor claims the owner account; further registration is invite-only by default).
3. Add your website domain under Sites and paste the JavaScript tracking snippet into your HTML pages before sending real traffic.

## Pinned images

- `ghcr.io/plausible/community-edition:v3.2.1` (`sha256:33e60bfb40f2df5da00f8753b76fad04f67dba3abe6d73eb516e440e3fb62985`)
- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `clickhouse/clickhouse-server:24.12-alpine` (`sha256:cd450891db46cc6ffe313ca2b0fb7dbfb897a6873ca74a724cbe050a2cf62621`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
