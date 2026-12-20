# Odoo Community

Odoo Community is an open-source ERP and an alternative to Odoo Enterprise and NetSuite, with self-hosted inventory, CRM, sales, and modular business apps.

- **Version verified:** `20.0`
- **Category:** ERP Systems
- **Replaces:** Acumatica, Clover, Epicor ERP, Epos Now, Infor CloudSuite, Lightspeed POS, Microsoft Dynamics 365, Oracle NetSuite, Odoo Enterprise, Revel Systems, Sage X3, SAP ERP, Shopify POS, Square POS, Toast POS, Vend
- **License:** LGPL-3.0
- **Peak RAM:** 1312 MB
- **Boot time:** 10s (pull: 173s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T22:05:47Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/odoo-community#install
- **Upstream repo:** https://github.com/odoo/odoo

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/odoo-community#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8069`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used only by automated smoke checks to set up the administrator account in the test database; not read by Odoo or compose.yml. |
| `ODOO_ADMIN_PASSWD` | generate (`password`) | Master password protecting the database manager. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |

## First run

1. Open http://<your-server>:8069 to launch the database setup assistant.
2. Choose a database name, enter ODOO_ADMIN_PASSWD from .env as the Master Password, and provide an administrator email and password.
3. Sign in to your new database with your administrator credentials and install apps from the Apps menu.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `odoo:20.0-20261015` (`sha256:d5e3a26baa044867c826dddc09058f10e2582706bf83c146ea04fea889720c76`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
