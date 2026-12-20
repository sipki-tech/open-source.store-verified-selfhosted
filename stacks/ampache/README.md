# Ampache

Ampache is an open-source web application for streaming audio and video; according to the project, it presents an already organized collection of files.

- **Version verified:** `8.3.0`
- **Category:** Music Self-Hosted
- **Replaces:** Amazon Music, Apple Music, Deezer, Pandora, Qobuz, Spotify, Tidal, YouTube Music
- **License:** AGPL-3.0-or-later
- **Peak RAM:** 839 MB
- **Boot time:** 27s (pull: 241s)
- **Containers:** 1
- **Checks passed:** 23/23 (security findings: 0)
- **Verified on:** `2026-11-03T06:39:50Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/ampache#install
- **Upstream repo:** https://github.com/ampache/ampache

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/ampache#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `AMPACHE_ADMIN_EMAIL` | `admin@example.com` | Email address for the initial Ampache administrator account. |
| `AMPACHE_ADMIN_PASSWORD` | generate (`password`) | Password for the initial Ampache administrator account. |
| `AMPACHE_ADMIN_USER` | `admin` | Username for the initial Ampache administrator account. |
| `AMPACHE_DB_PASSWORD` | generate (`password`) | Password for the Ampache database user. |
| `MYSQL_PASSWORD` | generate (`password`) | Administrative password for the bundled MariaDB database. |

## First run

1. Open http://<your-server> and sign in with the administrator credentials configured in .env (default username: admin).
2. Change the administrator password or add new streaming users under Administration → Users.
3. Add a media catalog under Administration → Catalogs pointing to the /media directory, and place Ampache behind an HTTPS reverse proxy for streaming.

## Pinned images

- `ampache/ampache:8.3.0` (`sha256:806948d8c9bd54923ae40fb4b4a64d5238e0c6be8655a43ea47a398cd32d0ef7`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
