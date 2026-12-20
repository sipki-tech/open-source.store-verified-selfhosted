# Piwigo

Piwigo is a self-hosted photo gallery, an alternative to Google Photos and Photobucket, with album permissions and uncompressed storage.

- **Version verified:** `16.4.0`
- **Category:** Photo Backup
- **Replaces:** Amazon Photos Backup, Dropbox Photos, Google Photos App, iCloud Photos, OneDrive Photos, Photobucket, Amazon Prime Photos
- **License:** GPL-2.0
- **Peak RAM:** 1379 MB
- **Boot time:** 9s (pull: 57s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-03T06:23:55Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/piwigo#install
- **Upstream repo:** https://github.com/Piwigo/Piwigo

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/piwigo#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DB_USER_PASSWORD` | generate (`password`) | Password for the Piwigo MariaDB database user. |
| `MARIADB_ROOT_PASSWORD` | generate (`password`) | Root administrative password for the MariaDB database server. |
| `TIMEZONE` | `UTC` | Timezone for the application and database container (e.g. UTC). |

## First run

1. Open http://<your-server>:8080 right after starting the container to complete the initial setup wizard (/install.php) before anyone else can claim the administrator account.
2. Enter the database connection details: Host 'piwigo-db:3306', User 'piwigodb_user', Database 'piwigodb', and the database password from DB_USER_PASSWORD in your .env file, then configure your administrator account.
3. After completing the installation, log into the administration panel and immediately disable public registration under Administration → Configuration → Options → Main (uncheck 'Allow user registration').

## Pinned images

- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `piwigo/piwigo:16.4.0` (`sha256:26daede316535ba1f6209aa4cd6a2c595b241dbb423e95da8d46f9e7a083ff0c`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
