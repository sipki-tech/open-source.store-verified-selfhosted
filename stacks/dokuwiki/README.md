# DokuWiki

DokuWiki is a flat-file open-source wiki for team documentation and runbooks, an alternative to Confluence, with no database required.

- **Version verified:** `2026-07-14c`
- **Category:** Team Wikis & Knowledge
- **Replaces:** Archbee, Confluence, Document360, GitBook, Notion, Slite
- **License:** GPL-2.0
- **Peak RAM:** 1545 MB
- **Boot time:** 1s (pull: 45s)
- **Containers:** 1
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-03T03:41:32Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/dokuwiki#install
- **Upstream repo:** https://github.com/dokuwiki/dokuwiki

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/dokuwiki#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Administrator password used by smoke tests during the initial installer setup. |
| `PHP_TIMEZONE` | `UTC` | Server timezone used by PHP (e.g. UTC, Europe/Berlin). |

## First run

1. Open http://<your-server>:8080/install.php in your browser to run the initial DokuWiki setup wizard.
2. Enter your Wiki Name, set up the administrator account (username, full name, email, and password), select the ACL policy (e.g., Public wiki or Closed wiki), and uncheck user registration if you want a private or curated wiki.
3. After completing installation, verify that the installer is disabled and access your wiki at http://<your-server>:8080/doku.php.

## Pinned images

- `dokuwiki/dokuwiki:2026-07-14c` (`sha256:cdff2da12458b91ad7bb2bd14a1b45c451f1a112891d7a29b5f63b6c160bc8c2`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
