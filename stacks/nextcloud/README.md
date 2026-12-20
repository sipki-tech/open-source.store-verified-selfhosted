# Nextcloud

Nextcloud is an open-source Dropbox and Google Drive alternative that pairs private cloud file sync with integrated office editing and calendar apps.

- **Version verified:** `35.0.2`
- **Category:** Cloud Storage & Sync
- **Replaces:** Box, Dropbox, Google Drive, Apple iCloud Drive, Mega, Microsoft OneDrive, pCloud, Sync.com
- **License:** AGPL-3.0
- **Peak RAM:** 1662 MB
- **Boot time:** 22s (pull: 123s)
- **Containers:** 4
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-02T00:38:38Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/nextcloud#install
- **Upstream repo:** https://github.com/nextcloud/server

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/nextcloud#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `NEXTCLOUD_ADMIN_PASSWORD` | generate (`password`) | Initial administrator password for the Nextcloud admin user. |
| `NEXTCLOUD_TRUSTED_DOMAINS` | `localhost 127.0.0.1` | Space-separated list of hostnames allowed to access Nextcloud; add your server domain or IP address here. |
| `OVERWRITECLIURL` | `http://localhost:8080` | Base URL used by Nextcloud for CLI operations and link generation; set this to your server's public URL (e.g. http://<your-server>:8080). |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the bundled PostgreSQL database user. |

## First run

1. Set NEXTCLOUD_TRUSTED_DOMAINS and OVERWRITECLIURL in .env to your domain or server IP before first start (or run 'docker compose exec --user www-data app php occ config:system:set trusted_domains 2 --value=<your-server>' if already started).
2. Open http://<your-server>:8080 and sign in with username admin and the NEXTCLOUD_ADMIN_PASSWORD generated in .env.
3. Change the administrator password under Personal Settings → Security.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `redis:7.4-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)
- `nextcloud:35.0.2-apache` (`sha256:e0b1a2af52c82c07b7a0e8e59878bd8769e704447734d5d238a836982f51b9c8`)
- `nextcloud:35.0.2-apache` (`sha256:e0b1a2af52c82c07b7a0e8e59878bd8769e704447734d5d238a836982f51b9c8`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
