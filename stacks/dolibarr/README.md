# Dolibarr

Dolibarr is a lightweight open-source ERP and CRM alternative to Odoo and NetSuite, delivering modular invoicing and inventory with low server overhead.

- **Version verified:** `24.0.2`
- **Category:** ERP Systems
- **Replaces:** Acumatica, Microsoft Dynamics 365, Oracle NetSuite, Odoo Enterprise, Sage X3
- **License:** GPL-3.0
- **Peak RAM:** 1666 MB
- **Boot time:** 27s (pull: 54s)
- **Containers:** 3
- **Checks passed:** 19/19 (security findings: 2)
- **Verified on:** `2026-11-02T20:34:58Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/dolibarr#install
- **Upstream repo:** https://github.com/Dolibarr/dolibarr

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/dolibarr#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DOLI_ADMIN_LOGIN` | `admin` | Username of the initial administrator account. |
| `DOLI_ADMIN_PASSWORD` | generate (`password`) | Password of the initial administrator account. |
| `DOLI_COMPANY_NAME` | `MyCompany` | Organization or company name configured during initial bootstrap. |
| `DOLI_CRON_KEY` | generate (`hex32`) | Security key protecting automated background cron jobs. |
| `DOLI_DB_PASSWORD` | generate (`password`) | Password for the Dolibarr MariaDB database user. |
| `DOLI_INSTANCE_UNIQUE_ID` | generate (`hex32`) | Unique instance secret used for database encryption and security hashes. |
| `DOLI_URL_ROOT` | `http://localhost:8080` | Public URL of the Dolibarr instance; update to your domain (e.g. https://erp.example.com) when behind a reverse proxy. |
| `MYSQL_ROOT_PASSWORD` | generate (`password`) | Root administrative password for the MariaDB database server. |

## First run

1. Open http://<your-server>:8080 in your browser and sign in using the administrator credentials configured in DOLI_ADMIN_LOGIN (admin) and DOLI_ADMIN_PASSWORD in .env.
2. Change the default administrator password immediately under Home → Users & Groups → admin → Modify.
3. Update DOLI_URL_ROOT in .env to your public URL (e.g. https://erp.example.com) when serving behind a reverse proxy or domain name.

## Pinned images

- `dolibarr/dolibarr:24.0.2` (`sha256:66d666bbd00b626fb497366936719490808589043311a75e220e6b976943c4da`)
- `dolibarr/dolibarr:24.0.2` (`sha256:66d666bbd00b626fb497366936719490808589043311a75e220e6b976943c4da`)
- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
