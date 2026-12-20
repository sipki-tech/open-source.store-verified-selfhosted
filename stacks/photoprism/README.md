# PhotoPrism

PhotoPrism is a self-hosted alternative to Google Photos that organizes local libraries with on-device facial recognition and zero recurring cloud fees.

- **Version verified:** `261029-963b58c50`
- **Category:** Photo Management
- **Replaces:** Amazon Photos, Flickr, Google Photos, Adobe Lightroom, SmugMug
- **License:** AGPL-3.0
- **Peak RAM:** 1631 MB
- **Boot time:** 12s (pull: 351s)
- **Containers:** 2
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T22:54:49Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/photoprism#install
- **Upstream repo:** https://github.com/photoprism/photoprism

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/photoprism#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `2342`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password of the initial administrator account. |
| `ADMIN_USER` | `admin` | Username of the initial administrator account. |
| `DATABASE_PASSWORD` | generate (`password`) | Password for the photoprism MariaDB user. |
| `DATABASE_ROOT_PASSWORD` | generate (`password`) | Root password for the MariaDB database. |
| `PHOTOPRISM_SITE_URL` | `http://localhost:2342` | Public URL of the PhotoPrism web interface; set this to your domain or public IP in production. |

## First run

1. Set PHOTOPRISM_SITE_URL in .env to your public URL (e.g. http://<your-server>:2342 or https://photos.example.com) before starting.
2. Open http://<your-server>:2342 and sign in with username admin and the ADMIN_PASSWORD generated in your .env file.
3. Change the admin password right away under Settings → Account, and mount your photo collection into the originals volume or upload pictures through the Web UI.

## Pinned images

- `mariadb:12.3` (`sha256:d46e102fa8b9b72bfcdeb56f9dd538742092119dc8b11f31fe662605cd234cd9`)
- `photoprism/photoprism:261029` (`sha256:9409cf8e5a6ebcbe3170d14537556cbc20997aaa307096d6eeedbfc5eeef6719`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
