# Wallabag

Wallabag is an open-source, self-hosted read-it-later alternative to Pocket that extracts clean articles and syncs across mobile devices and e-readers.

- **Version verified:** `2.6.15`
- **Category:** Bookmarks & Read-it-Later
- **Replaces:** Diigo, Instapaper, Pinboard, Pocket, Raindrop.io, Readwise, Readwise Reader
- **License:** MIT
- **Peak RAM:** 1293 MB
- **Boot time:** 12s (pull: 28s)
- **Containers:** 3
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T01:56:07Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/wallabag#install
- **Upstream repo:** https://github.com/wallabag/wallabag

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/wallabag#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | generate (`password`) | Root password for the bundled MariaDB database. |
| `SYMFONY__ENV__DATABASE_PASSWORD` | generate (`password`) | Password for the Wallabag database user. |
| `SYMFONY__ENV__DOMAIN_NAME` | `http://localhost` | Public URL where Wallabag is reached; change to your domain in production. |
| `SYMFONY__ENV__SECRET` | generate (`hex32`) | Random secret key used by Symfony to generate security tokens. |

## First run

1. Open http://<your-server> and sign in with default credentials: username wallabag and password wallabag.
2. Change the default administrator password immediately under Config → Account.
3. Configure SYMFONY__ENV__DOMAIN_NAME in .env with your public domain before connecting browser extensions or mobile apps.

## Pinned images

- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `redis:7-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)
- `wallabag/wallabag:2.6.15` (`sha256:d54d48f58503505192c8c283f575d7b90e116ae43ec90e54afadf7d279bfe106`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
