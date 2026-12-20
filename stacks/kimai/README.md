# Kimai

Kimai is a self-hosted time tracker for agencies with invoicing and a JSON API, an alternative to Clockify.

- **Version verified:** `2.71.0`
- **Category:** Time Tracking & Timesheet
- **Replaces:** Clockify, Everhour, Harvest, Hubstaff, Time Doctor, Toggl Track
- **License:** AGPL-3.0
- **Peak RAM:** 1547 MB
- **Boot time:** 20s (pull: 252s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-03T02:51:36Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/kimai#install
- **Upstream repo:** https://github.com/kimai/kimai

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/kimai#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8001`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_EMAIL` | `admin@example.com` | Email address for the initial administrator user. |
| `ADMIN_PASSWORD` | generate (`password`) | Password for the initial administrator account. |
| `APP_SECRET` | generate (`hex64`) | Secret key for CSRF protection and session encryption. |
| `DATABASE_PASSWORD` | generate (`password`) | Password of the Kimai database user. |
| `DATABASE_ROOT_PASSWORD` | generate (`password`) | Root password of the bundled MySQL database. |
| `DEFAULT_URI` | `http://localhost:8001` | Public base URL of the Kimai installation. |

## First run

1. Open http://<your-server>:8001 in your browser and log in with username admin (or your ADMIN_EMAIL) and the ADMIN_PASSWORD generated in .env.
2. Change your administrator password and review account settings under your user profile.
3. Set DEFAULT_URI in .env to your public domain (e.g. https://kimai.example.com) for correct link generation in emails and exports.

## Pinned images

- `kimai/kimai2:2.71.0` (`sha256:19b34043e7631b122c5e5aca27c3f3caa0bb37d2bce1478342c666bcdfe84f48`)
- `mysql:8.3` (`sha256:9de9d54fecee6253130e65154b930978b1fcc336bcc86dfd06e89b72a2588ebe`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
