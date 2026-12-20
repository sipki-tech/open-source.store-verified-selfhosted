# EspoCRM

Self-hosted CRM alternative to HubSpot. EspoCRM provides custom sales pipelines and client portals.

- **Version verified:** `10.0.11`
- **Category:** CRM Core & Sales
- **Replaces:** Close, Copper, Freshsales, HubSpot, Keap, Pipedrive, Salesforce, Zoho CRM
- **License:** AGPL-3.0
- **Peak RAM:** 1597 MB
- **Boot time:** 12s (pull: 236s)
- **Containers:** 3
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-03T07:11:55Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/espocrm#install
- **Upstream repo:** https://github.com/espocrm/espocrm

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/espocrm#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ESPOCRM_ADMIN_PASSWORD` | generate (`password`) | Password for the initial administrator account. |
| `ESPOCRM_ADMIN_USERNAME` | `admin` | Username for the initial administrator account. |
| `ESPOCRM_SITE_URL` | `http://localhost:8080` | Public URL of the EspoCRM instance; change to your domain in production. |
| `MARIADB_PASSWORD` | generate (`password`) | Database user password for the espocrm user. |
| `MARIADB_ROOT_PASSWORD` | generate (`password`) | Root password for the bundled MariaDB database. |

## First run

1. Open http://<your-server>:8080 and sign in with username 'admin' and your generated ESPOCRM_ADMIN_PASSWORD.
2. Review your site settings and update the site URL under Administration → Settings to your public domain.
3. Verify the background daemon is processing scheduled jobs under Administration → Scheduled Jobs.

## Pinned images

- `espocrm/espocrm:10.0.11` (`sha256:8e1c7e97e0a1a08953a86af89c3808cb95410b6a5eb487d1e3475d2c7289357d`)
- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `espocrm/espocrm:10.0.11` (`sha256:8e1c7e97e0a1a08953a86af89c3808cb95410b6a5eb487d1e3475d2c7289357d`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
