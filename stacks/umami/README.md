# Umami

Umami is an open-source web analytics platform with cookieless tracking and custom events, an alternative to Google Analytics.

- **Version verified:** `3.4.1`
- **Category:** Web Analytics
- **Replaces:** Clicky, Fathom Analytics, Google Analytics, GoSquared, Kissmetrics, Simple Analytics, Statcounter
- **License:** MIT
- **Peak RAM:** 1651 MB
- **Boot time:** 18s (pull: 226s)
- **Containers:** 2
- **Checks passed:** 17/17 (security findings: 2)
- **Verified on:** `2026-11-01T15:30:30Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/umami#install
- **Upstream repo:** https://github.com/umami-software/umami

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/umami#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_SECRET` | generate (`hex32`) | Random string that signs login sessions. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `TWO_FACTOR_ENCRYPTION_KEY` | generate (`hex64`) | 64-character hex key that encrypts two-factor secrets. |

## First run

1. Open http://<your-server>:3000 and sign in with the default credentials: username admin and password umami.
2. Change the default admin password immediately under Settings → Profile → Change password.
3. Add your website under Settings → Websites and paste the tracking snippet into your pages.

## Pinned images

- `ghcr.io/umami-software/umami:3.4.1` (`sha256:e69d1a7932e9dab0fc523edc7be1f3a53f3c261f57856fc2167ae74a8fc022e8`)
- `postgres:15-alpine` (`sha256:54e0dd8e8cddcdbb9156c2486eed5a43eccb7214d7c6828097d41ce049fb3984`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
