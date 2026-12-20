# Joomla

Joomla is a self-hosted CMS, an alternative to platforms like Adobe Experience Manager, with native REST APIs and granular permissions.

- **Version verified:** `6.2.0`
- **Category:** CMS Core
- **Replaces:** Adobe Experience Manager, HubSpot CMS Hub, Kentico Xperience, Optimizely Content Cloud, Sitecore Experience Platform, Squarespace CMS, Wix CMS
- **License:** GPL-2.0
- **Peak RAM:** 1577 MB
- **Boot time:** 9s (pull: 122s)
- **Containers:** 2
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-03T02:43:59Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/joomla#install
- **Upstream repo:** https://github.com/joomla/joomla-cms

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/joomla#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `JOOMLA_ADMIN_EMAIL` | `admin@example.com` | Contact email address for the initial administrator account. |
| `JOOMLA_ADMIN_PASSWORD` | generate (`password`) | Password for the initial administrator account. |
| `JOOMLA_ADMIN_USER` | `Administrator` | Full display name for the initial administrator account. |
| `JOOMLA_ADMIN_USERNAME` | `admin` | Login username for the initial administrator account. |
| `JOOMLA_DB_PASSWORD` | generate (`password`) | Password for the Joomla database user. |
| `JOOMLA_SITE_NAME` | `Joomla` | Name of the website displayed across the frontend and administrator panel. |
| `JOOMLA_SITE_URL` | `http://localhost:8080` | Public URL where Joomla is accessible (e.g. http://<your-server>:8080); set this to your server's public URL. |
| `MARIADB_ROOT_PASSWORD` | generate (`password`) | Root administrative password for the MariaDB database server. |

## First run

1. Open http://<your-server>:8080/administrator and sign in with the username from JOOMLA_ADMIN_USERNAME (default: admin) and the password generated in JOOMLA_ADMIN_PASSWORD.
2. Configure your site parameters and update JOOMLA_SITE_URL to your server's public URL in .env.
3. Manage users, extensions, and content under the Content and System administrator menus.

## Pinned images

- `joomla:6.2.0-apache` (`sha256:d27fff30aac7260164723983ea5eab832e3093785cbb903ad711964302d77354`)
- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
