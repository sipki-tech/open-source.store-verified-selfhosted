# MediaWiki

MediaWiki is an open-source wiki engine with self-hosted hypertext and visual editing, an alternative to KnowledgeOwl.

- **Version verified:** `1.46.2`
- **Category:** Docs & Wikis
- **Replaces:** Almanac, Coda, Flowlu, KnowledgeOwl, Nuclino, Slab, YouNeedAWiki
- **License:** GPL-2.0
- **Peak RAM:** 1978 MB
- **Boot time:** 9s (pull: 45s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-03T02:29:09Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/mediawiki#install
- **Upstream repo:** https://github.com/wikimedia/mediawiki

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/mediawiki#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `MARIADB_ROOT_PASSWORD` | generate (`password`) | Root administrative password for the MariaDB database server. |
| `MEDIAWIKI_ADMIN_PASSWORD` | generate (`password`) | Password for the initial administrator account created at startup. |
| `MEDIAWIKI_ADMIN_USER` | `Admin` | Username for the initial administrator account created at startup. |
| `MEDIAWIKI_DB_PASSWORD` | generate (`password`) | Password for the MediaWiki database user. |
| `MEDIAWIKI_SECRET_KEY` | generate (`hex64`) | Cryptographic secret key used by MediaWiki for signing sessions and tokens. |
| `MEDIAWIKI_SITE_NAME` | `MediaWiki` | Name of the wiki displayed in page titles and navigation. |
| `MEDIAWIKI_SITE_URL` | `http://localhost:8080` | Public URL where MediaWiki is accessible (e.g. http://<your-server>:8080); set this to your server's public URL. |

## First run

1. Open http://<your-server>:8080 and sign in with username Admin and the password generated in MEDIAWIKI_ADMIN_PASSWORD in your .env file.
2. Set MEDIAWIKI_SITE_URL in .env to your public URL (e.g. http://<your-server>:8080 or https://wiki.example.com).
3. By default, anonymous account creation and editing are disabled; modify LocalSettings.php to enable public contributions if desired.

## Pinned images

- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `mediawiki:1.46.2` (`sha256:13e538ae39045e78a7219269d036db3328f980f1a94ef1faabde075ba46eeb59`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
