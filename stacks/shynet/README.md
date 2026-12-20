# Shynet

Shynet provides self-hosted, cookie-free web analytics as an alternative to Google Analytics, tracking site hits via lightweight scripts or pixel beacons.

- **Version verified:** `0.13.1`
- **Category:** Web Analytics
- **Replaces:** Clicky, Fathom Analytics, Google Analytics, Simple Analytics, Statcounter
- **License:** Apache-2.0
- **Peak RAM:** 1152 MB
- **Boot time:** 10s (pull: 216s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-03T08:26:35Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/shynet#install
- **Upstream repo:** https://github.com/milesmcc/shynet

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/shynet#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ALLOWED_HOSTS` | `*` | Comma-separated hostnames Shynet is allowed to serve; set to your public domain in production. |
| `CSRF_TRUSTED_ORIGINS` | `http://localhost:8080` | Comma-separated list of trusted origins for CSRF protection, including scheme and port (e.g. http://localhost:8080 or https://analytics.example.com). |
| `DJANGO_SECRET_KEY` | generate (`hex64`) | Secret key for Django cryptographic signing and sessions. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the bundled PostgreSQL database user. |

## First run

1. Register an admin user by running `docker compose exec shynet ./manage.py registeradmin <your-email>` and note the generated temporary password.
2. Open http://<your-server>:8080 and sign in with your email and temporary password, then change your password under your account settings.
3. Configure ALLOWED_HOSTS and CSRF_TRUSTED_ORIGINS in .env with your public domain before exposing Shynet behind a reverse proxy, and add your tracked websites under Services.

## Pinned images

- `milesmcc/shynet:v0.13.1` (`sha256:ba54f7797a6bd8bcdbe6906aeed3d55e5c62e9de00aedd1d2a6b3cd8e4c17379`)
- `postgres:15-alpine` (`sha256:54e0dd8e8cddcdbb9156c2486eed5a43eccb7214d7c6828097d41ce049fb3984`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
