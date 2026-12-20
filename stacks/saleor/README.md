# Saleor

Saleor is an open-source headless commerce platform with a GraphQL API; according to the project, it is API-only and built for composable commerce.

- **Version verified:** `3.23.45`
- **Category:** E-commerce Platforms
- **Replaces:** BigCommerce, Magento Commerce, Salesforce Commerce Cloud, SAP Commerce Cloud, Shopify
- **License:** BSD-3-Clause
- **Peak RAM:** 2368 MB
- **Boot time:** 66s (pull: 28s)
- **Containers:** 6
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T09:46:20Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/saleor#install
- **Upstream repo:** https://github.com/saleor/saleor

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/saleor#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password for the initial Saleor admin account (admin@example.com). |
| `ALLOWED_CLIENT_HOSTS` | `localhost,127.0.0.1` | Allowed client hostnames for storefront and dashboard redirect validation in emails. |
| `ALLOWED_HOSTS` | `*` | Allowed hostnames for the public API server; set to your public API hostname in production. |
| `API_URL` | `http://localhost:8000/graphql/` | Public URL of the Saleor GraphQL API used by the dashboard. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |
| `PUBLIC_URL` | `http://localhost:8000/` | Public URL of the Saleor API; set to your public API URL. |
| `SECRET_KEY` | generate (`hex64`) | Secret key for Django session signing and cryptography. |

## First run

1. Set API_URL (e.g. http://<your-server>:8000/graphql/ or your HTTPS URL), PUBLIC_URL, ALLOWED_HOSTS, and ALLOWED_CLIENT_HOSTS in .env and run docker compose up -d before opening http://<your-server>:9000 to sign in as admin@example.com and change the password.
2. Sign in to the dashboard at http://<your-server>:9000 using admin@example.com and the password configured in ADMIN_PASSWORD, then change the administrator password immediately under Profile.

## Pinned images

- `postgres:15-alpine` (`sha256:54e0dd8e8cddcdbb9156c2486eed5a43eccb7214d7c6828097d41ce049fb3984`)
- `redis:7-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)
- `ghcr.io/saleor/saleor:3.23.45` (`sha256:e2fa142c005ca8a859e0ed716229beb594f19a51712713df4e259afe15893f57`)
- `ghcr.io/saleor/saleor:3.23.45` (`sha256:e2fa142c005ca8a859e0ed716229beb594f19a51712713df4e259afe15893f57`)
- `ghcr.io/saleor/saleor:3.23.45` (`sha256:e2fa142c005ca8a859e0ed716229beb594f19a51712713df4e259afe15893f57`)
- `ghcr.io/saleor/saleor-dashboard:3.23.41` (`sha256:083f2a80a8e2f137353c2efcd5dca790ee2a79832661fd55019ab162f5d238cb`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
