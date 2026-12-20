# ERPNext

ERPNext is an open-source ERP alternative to Odoo and NetSuite that unifies accounting, inventory, and payroll with auto-generated REST APIs and webhooks.

- **Version verified:** `16.53.0`
- **Category:** ERP Systems
- **Replaces:** Acumatica, Clover, Epicor ERP, Epos Now, Lightspeed POS, Microsoft Dynamics 365, Oracle NetSuite, Odoo Enterprise, Revel Systems, Sage X3, Shopify POS, Square POS, Toast POS, Vend
- **License:** GPL-3.0
- **Peak RAM:** 2037 MB
- **Boot time:** 37s (pull: 160s)
- **Containers:** 11
- **Checks passed:** 17/17 (security findings: 2)
- **Verified on:** `2026-11-01T19:22:32Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/erpnext#install
- **Upstream repo:** https://github.com/frappe/erpnext

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/erpnext#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Administrator password for ERPNext. |
| `DB_ROOT_PASSWORD` | generate (`password`) | Root password for the bundled MariaDB database. |
| `SERVER_URL` | `http://localhost:8080` | Public URL of the ERPNext instance; set it to your domain or server IP address in production. |

## First run

1. Open http://<your-server>:8080 (or your configured SERVER_URL) and sign in as Administrator with the ADMIN_PASSWORD from .env.
2. Complete the Setup Wizard to configure your country, currency, timezone, and initial company details.
3. Check 'Disable Signup' under Website Settings before exposing the instance publicly, and manage users under Settings → Users.

## Pinned images

- `redis:6.2.16-alpine` (`sha256:eaba718fecd1196d88533de7ba49bf903ad33664a92debb24660a922ecd9cac8`)
- `mariadb:11.8.2` (`sha256:2bcbaec92bd9d4f6591bc8103d3a8e6d0512ee2235506e47a2e129d190444405`)
- `frappe/erpnext:v16.53.0` (`sha256:b192e88b4fb7ec18bd63d1aa01c466010e6a155ec92387ba214afb3c29731a64`)
- `frappe/erpnext:v16.53.0` (`sha256:b192e88b4fb7ec18bd63d1aa01c466010e6a155ec92387ba214afb3c29731a64`)
- `redis:6.2.16-alpine` (`sha256:eaba718fecd1196d88533de7ba49bf903ad33664a92debb24660a922ecd9cac8`)
- `frappe/erpnext:v16.53.0` (`sha256:b192e88b4fb7ec18bd63d1aa01c466010e6a155ec92387ba214afb3c29731a64`)
- `frappe/erpnext:v16.53.0` (`sha256:b192e88b4fb7ec18bd63d1aa01c466010e6a155ec92387ba214afb3c29731a64`)
- `frappe/erpnext:v16.53.0` (`sha256:b192e88b4fb7ec18bd63d1aa01c466010e6a155ec92387ba214afb3c29731a64`)
- `frappe/erpnext:v16.53.0` (`sha256:b192e88b4fb7ec18bd63d1aa01c466010e6a155ec92387ba214afb3c29731a64`)
- `frappe/erpnext:v16.53.0` (`sha256:b192e88b4fb7ec18bd63d1aa01c466010e6a155ec92387ba214afb3c29731a64`)
- `frappe/erpnext:v16.53.0` (`sha256:b192e88b4fb7ec18bd63d1aa01c466010e6a155ec92387ba214afb3c29731a64`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
