# Seafile

Seafile is an open-source file sync and cloud storage system, an alternative to Dropbox, with client-side encryption, virtual drives, and self-hosted control.

- **Version verified:** `13.0.28`
- **Category:** Cloud Storage & Sync
- **Replaces:** Box, Dropbox, Google Drive, Apple iCloud Drive, Mega, Microsoft OneDrive, pCloud, Sync.com
- **License:** GPL-2.0
- **Peak RAM:** 2110 MB
- **Boot time:** 12s (pull: 34s)
- **Containers:** 3
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T09:51:44Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/seafile#install
- **Upstream repo:** https://github.com/haiwen/seafile

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/seafile#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DB_PASSWORD` | generate (`password`) | Password for the seafile database user. |
| `INIT_SEAFILE_ADMIN_PASSWORD` | generate (`password`) | Initial password for the default admin account. |
| `JWT_PRIVATE_KEY` | generate (`hex64`) | Secret key for signing internal tokens and session data. |
| `MYSQL_ROOT_PASSWORD` | generate (`password`) | Root password of the bundled MariaDB database. |
| `REDIS_PASSWORD` | generate (`password`) | Password for the bundled Redis cache service. |
| `SEAFILE_SERVER_HOSTNAME` | `127.0.0.1` | Public domain or IP where Seafile is reached (e.g. seafile.example.com or your server IP); set this to your server's public domain or IP so file download and upload links resolve correctly. |

## First run

1. Set SEAFILE_SERVER_HOSTNAME in .env to <your-server>:8080 when accessing port 8080 directly (or seafile.example.com behind a reverse proxy) and run docker compose up -d to apply the change.
2. Open http://<your-server>:8080 and sign in with admin@example.com and the generated INIT_SEAFILE_ADMIN_PASSWORD from .env.
3. Change the administrator password right away under System Admin → Users, and review registration and notification settings under System Admin → Settings.

## Pinned images

- `seafileltd/seafile-mc:13.0.28` (`sha256:b0c90832126bf432db908449f1bb450211e6bbf75a2193bab3399e2a9636eccf`)
- `mariadb:10.11.19` (`sha256:d769e37960821dfdcf096954f6e7ac89f747e116c1bba98e48edd265dfc7deae`)
- `redis:7.4-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
