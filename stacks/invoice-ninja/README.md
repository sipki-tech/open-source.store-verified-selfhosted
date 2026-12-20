# Invoice Ninja

Invoice Ninja is a source-available, self-hosted invoicing and billing platform, an alternative to single-rail tools, with multi-gateway client management.

- **Version verified:** `5.13.53`
- **Category:** Payments & Billing
- **Replaces:** PayPal
- **License:** Elastic-2.0
- **Peak RAM:** 1909 MB
- **Boot time:** 17s (pull: 175s)
- **Containers:** 4
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-02T05:41:58Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/invoice-ninja#install
- **Upstream repo:** https://github.com/invoiceninja/invoiceninja

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/invoice-ninja#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_KEY` | generate (`base64-32`) | 32-byte base64 encryption key for application data and sessions. |
| `APP_URL` | `http://localhost:8080` | Public URL where Invoice Ninja is accessible; set to your public URL (e.g. https://invoicing.example.com). |
| `DB_PASSWORD` | generate (`password`) | Database password for the Invoice Ninja MariaDB user. |
| `DB_ROOT_PASSWORD` | generate (`password`) | Root password for the bundled MariaDB database. |
| `IN_PASSWORD` | generate (`password`) | Initial password for the administrator account. |
| `IN_USER_EMAIL` | `admin@example.com` | Email address of the initial administrator account. |

## First run

1. Open http://<your-server>:8080 and sign in with the initial admin credentials configured in your environment (default email admin@example.com and the generated IN_PASSWORD).
2. Change your administrator password immediately under Settings → User Details.
3. Set APP_URL in .env to your public domain (e.g. https://invoicing.example.com) and configure a reverse proxy with TLS termination in front of Invoice Ninja.

## Pinned images

- `invoiceninja/invoiceninja-debian:5.13.53` (`sha256:217a0f2d45403b9562f90af51762cdd22bc6d9728c9a8751571ff6bfefc51f64`)
- `mariadb:10.11.11` (`sha256:96be0d3dfbeb07bc420e5fb8a6dc05c492676f1f89980a497a55e6fbbba3f1c4`)
- `redis:7.4-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)
- `nginx:1.27-alpine` (`sha256:65645c7bb6a0661892a8b03b89d0743208a18dd2f3f17a54ef4b76fb8e2f2a10`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
