# Grist

Grist is an open-source relational spreadsheet, an alternative to Smartsheet and Airtable, with Python formulas, SQLite storage, and self-hosted data ownership.

- **Version verified:** `1.7.22`
- **Category:** No-Code Databases
- **Replaces:** Airtable, Coda Tables, Quickbase, Smartsheet
- **License:** Apache-2.0
- **Peak RAM:** 1572 MB
- **Boot time:** 3s (pull: 37s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T02:59:08Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/grist#install
- **Upstream repo:** https://github.com/gristlabs/grist-core

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/grist#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8484`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_HOME_URL` | `http://localhost:8484` | Public URL where users access this Grist instance; change to your public domain when hosting behind a reverse proxy. |
| `GRIST_BOOT_KEY` | generate (`password`) | Initial setup secret used to authenticate the operator on first boot. |
| `GRIST_SESSION_SECRET` | generate (`hex32`) | Random secret key used to sign and encrypt browser session cookies. |
| `GRIST_SINGLE_ORG` | `docs` | Single organization / team site name for this installation. |

## First run

1. Open http://<your-server>:8484 and enter the boot key from GRIST_BOOT_KEY (or find the generated key in container logs).
2. Enter your administrator email address to claim the instance and complete the Quick Setup wizard.
3. Configure an authentication provider (SAML, OIDC, or reverse-proxy forward authentication) under Admin Panel to manage user accounts.

## Pinned images

- `gristlabs/grist:1.7.22` (`sha256:c2221950675081c79a06a44c27f8c65cc96c43d93d76f2b3214d8dbdff709355`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
