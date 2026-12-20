# Drupal

Drupal is a self-hosted open-source CMS, an alternative to Adobe Experience Manager, with code-driven YAML configuration and fine-grained data modeling.

- **Version verified:** `11.4.11`
- **Category:** CMS Core
- **Replaces:** Adobe Experience Manager, HubSpot CMS Hub, Kentico Xperience, Optimizely Content Cloud, Sitecore Experience Platform
- **License:** GPL-2.0-or-later
- **Peak RAM:** 2017 MB
- **Boot time:** 10s (pull: 64s)
- **Containers:** 2
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-03T05:31:48Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/drupal#install
- **Upstream repo:** https://github.com/drupal/drupal

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/drupal#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DRUPAL_ADMIN_PASSWORD` | generate (`password`) | Password for the initial administrator account. |
| `DRUPAL_ADMIN_USER` | `admin` | Login username for the initial administrator account. |
| `DRUPAL_DB_PASSWORD` | generate (`password`) | Password for the Drupal PostgreSQL database user. |
| `DRUPAL_HASH_SALT` | generate (`hex64`) | Cryptographic salt for Drupal security hashing and CSRF tokens. |
| `DRUPAL_SITE_URL` | `http://localhost:8080` | Public URL of the Drupal site (e.g. http://<your-server>:8080); set this to your server's public URL. |

## First run

1. Open http://<your-server>:8080/user/login and sign in with the username from DRUPAL_ADMIN_USER (default: admin) and the password generated in DRUPAL_ADMIN_PASSWORD in your .env file.
2. Set DRUPAL_SITE_URL in .env to your server's public URL (e.g. http://<your-server>:8080) so that links, redirects, and trusted host headers work correctly.
3. Configure your site title, regional settings, and user registration policy under Manage → Configuration → System and People.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `drupal:11.4.11-php8.4-apache-bookworm` (`sha256:169ad5eb864298a67efef65c3293cebfd47c17cbf2ccd2f47756e8ef6b79ff31`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
