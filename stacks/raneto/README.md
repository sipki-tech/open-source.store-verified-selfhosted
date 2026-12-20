# Raneto

Raneto is an MIT-licensed Markdown knowledge base for Node.js: flat-file docs with browser editing and no database to run.

- **Version verified:** `0.18.1`
- **Category:** Docs & Wikis
- **Replaces:** Almanac, KnowledgeOwl, Nuclino
- **License:** MIT
- **Peak RAM:** 1328 MB
- **Boot time:** 4s (pull: 125s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-03T08:55:37Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/raneto#install
- **Upstream repo:** https://github.com/ryanlelek/Raneto

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/raneto#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `SESSION_SECRET` | generate (`hex32`) | Random string of at least 16 characters for signing session cookies. |

## First run

1. Open http://<your-server>:8080 to browse the knowledge base.
2. Sign in at /login with default credentials: username admin and password password.
3. Change the default credentials in your configuration file or mount a custom config.js before exposing the service publicly.

## Pinned images

- `raneto/raneto:0.18.1` (`sha256:75dc64b8c94f0ecba614a4ab08e449761ddbb1cda5613a2f57aaaf5d12caf50c`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
