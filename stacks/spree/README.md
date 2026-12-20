# Spree Commerce

Spree Commerce is a self-hosted headless e-commerce platform, an alternative to hosted monoliths, with a decoupled Next.js storefront and zero transaction fees.

- **Version verified:** `6.0.1`
- **Category:** Digital Downloads & Sales
- **Replaces:** —
- **License:** BSD-3-Clause
- **Peak RAM:** 2261 MB
- **Boot time:** 15s (pull: 40s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T23:47:44Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/spree#install
- **Upstream repo:** https://github.com/spree/spree

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/spree#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | generate (`hex32`) | Deterministic key for Active Record encryption of sensitive data. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | generate (`hex32`) | Key derivation salt for Active Record encryption. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | generate (`hex32`) | Primary key for Active Record encryption of sensitive data at rest. |
| `ADMIN_EMAIL` | `admin@example.com` | Email address of the initial administrator account created on startup. |
| `ADMIN_PASSWORD` | generate (`password`) | Password of the initial administrator account created on startup. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database user. |
| `SECRET_KEY_BASE` | generate (`hex64`) | Secret key for Rails session signing and encryption. |
| `SPREE_DASHBOARD_URL` | `http://localhost:3000/dashboard` | Public URL of the admin dashboard; set this to your server's public URL (e.g. http://<your-server>:3000/dashboard). |
| `SPREE_HOST` | `localhost:3000` | Public hostname and port where the store is reached (e.g. store.example.com or localhost:3000, without scheme); set this to your server's host and port. |

## First run

1. Set SPREE_HOST='<your-server>:3000' (no http://) and SPREE_DASHBOARD_URL='http://<your-server>:3000/dashboard' in .env before accessing the store in production.
2. Open http://<your-server>:3000/dashboard and sign in with the ADMIN_EMAIL and generated ADMIN_PASSWORD from .env.
3. Configure your store settings, payment methods, shipping zones, and product catalog in the admin dashboard.

## Pinned images

- `postgres:18-alpine` (`sha256:10a5c69a83035ab5239f5620d708520e8b28f5aa1f2b20143e6024532edadfb5`)
- `ghcr.io/spree/spree:6.0.1` (`sha256:ab79ba921b70ec44851d04de40e9ebe0397207750d2efdf7f78e823bd4615db4`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
