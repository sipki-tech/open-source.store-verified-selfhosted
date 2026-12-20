# Bagisto

Bagisto is an open-source Laravel eCommerce platform, an alternative to SaaS services like Ecwid, with self-hosted multi-channel stores and zero SKU fees.

- **Version verified:** `2.5.0`
- **Category:** E-commerce Platforms
- **Replaces:** Ecwid, Volusion, Wix eCommerce
- **License:** MIT
- **Peak RAM:** 2257 MB
- **Boot time:** 4s (pull: 202s)
- **Containers:** 1
- **Checks passed:** 27/27 (security findings: 0)
- **Verified on:** `2026-10-31T21:49:17Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/bagisto#install
- **Upstream repo:** https://github.com/bagisto/bagisto

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/bagisto#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used by smoke tests to configure the administrator account. |
| `APP_KEY` | generate (`base64-32`) | Random 32-byte base64 encryption key for sessions and data. |
| `APP_URL` | `http://localhost:8080` | Public URL people use to open Bagisto; set it to your domain (or http://<your-server>:8080 for testing). |

## First run

1. Set APP_URL in .env to http://<your-server>:8080 for testing, then run docker compose up -d. For production put a TLS reverse proxy in front and set APP_URL=https://<your-domain>, because admin login and checkout are cleartext otherwise.
2. Open http://<your-server>:8080/admin/login and sign in with the default administrator credentials (admin@example.com / admin123), then change the email and password immediately under Profile / Account Settings.
3. Configure your store channel, inventory, and currencies under Settings.

## Pinned images

- `webkul/bagisto:2.5.0` (`sha256:f68d1c4b733a35af3bf755359397e987e9057b75cec6e0ca407520aef3e7c9bd`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
