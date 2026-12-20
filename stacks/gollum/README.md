# Gollum

Gollum is a Git-powered wiki and an alternative to SaaS tools like Slab, with local plain text files, version control, and multi-format markup support.

- **Version verified:** `6.1.0`
- **Category:** Docs & Wikis
- **Replaces:** Almanac, Nuclino, Slab, YouNeedAWiki
- **License:** MIT
- **Peak RAM:** 374 MB
- **Boot time:** 3s (pull: 43s)
- **Containers:** 1
- **Checks passed:** 14/14 (security findings: 0)
- **Verified on:** `2026-11-01T00:41:52Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/gollum#install
- **Upstream repo:** https://github.com/gollum/gollum

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/gollum#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `4567`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `GOLLUM_AUTHOR_EMAIL` | `admin@example.com` | Git commit author email for wiki edits. |
| `GOLLUM_AUTHOR_USERNAME` | `Gollum Admin` | Git commit author name for wiki edits. |

## First run

1. Gollum is listening locally on 127.0.0.1:4567 without authentication. Access it from outside <your-server> through an SSH tunnel (e.g. ssh -L 4567:localhost:4567 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. On a fresh install, opening the wiki in your browser redirects to /gollum/create/Home to create the initial Home page using the built-in Markdown editor.
3. Edits and page creations are automatically committed to the underlying Git repository using GOLLUM_AUTHOR_USERNAME and GOLLUM_AUTHOR_EMAIL from .env.

## Pinned images

- `gollumwiki/gollum:6.1.0` (`sha256:05f23e49ba475169ef5d42356428d9762e88c94396fd747b0825bddb628141de`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
