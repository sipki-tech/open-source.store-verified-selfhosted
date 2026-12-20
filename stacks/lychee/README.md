# Lychee

Lychee is an alternative to Google Photos: a self-hosted web gallery with no recurring storage fees, password-protected albums, and full EXIF metadata.

- **Version verified:** `7.12.0`
- **Category:** Photo Management
- **Replaces:** Amazon Photos, Flickr, Google Photos, SmugMug
- **License:** MIT
- **Peak RAM:** 1823 MB
- **Boot time:** 17s (pull: 73s)
- **Containers:** 3
- **Checks passed:** 22/22 (security findings: 0)
- **Verified on:** `2026-11-03T04:44:49Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/lychee#install
- **Upstream repo:** https://github.com/LycheeOrg/Lychee

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/lychee#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used during verification smoke checks to create the initial administrator; not read by compose.yml. |
| `APP_KEY` | generate (`base64-32`) | 32-byte base64 encryption key for Laravel sessions and caches. |
| `APP_URL` | `http://localhost:8000` | Public URL where Lychee is accessible; update with your domain or IP in production. |
| `DB_PASSWORD` | generate (`password`) | Password for the Lychee MariaDB database user. |
| `DB_ROOT_PASSWORD` | generate (`password`) | Root password for the MariaDB database server. |

## First run

1. Set APP_URL in .env to your public URL (e.g. http://<your-server>:8000 or https://photos.example.com) before launching.
2. Open http://<your-server>:8000 right after start to create the initial administrator account. The setup wizard is unauthenticated on a fresh installation, and the first visitor claims the admin account.
3. Navigate to Settings → Users to manage user permissions and disable open registration or public sharing if you want a private photo library.

## Pinned images

- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `ghcr.io/lycheeorg/lychee:v7.12.0` (`sha256:4bcaa1757ac1919a1cba19428a7a97628aecebee8b178778478a88c08d6312cb`)
- `ghcr.io/lycheeorg/lychee:v7.12.0` (`sha256:4bcaa1757ac1919a1cba19428a7a97628aecebee8b178778478a88c08d6312cb`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
