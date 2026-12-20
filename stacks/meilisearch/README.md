# Meilisearch

Meilisearch is an open-source search engine with typo-tolerant search and hybrid vector querying, an alternative to Algolia.

- **Version verified:** `1.56.0`
- **Category:** Search Engines
- **Replaces:** Algolia, Cludo, Constructor.io, Sajari, Searchspring, Swiftype
- **License:** MIT
- **Peak RAM:** 293 MB
- **Boot time:** 3s (pull: 16s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-01T03:32:22Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/meilisearch#install
- **Upstream repo:** https://github.com/meilisearch/meilisearch

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/meilisearch#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `7700`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `MEILI_MASTER_KEY` | generate (`hex32`) | Master key required to authenticate Meilisearch API requests and access admin endpoints. |

## First run

1. Meilisearch starts with an empty database and listens on http://127.0.0.1:7700 (health check at /health). Port 7700 is bound to 127.0.0.1: access it from outside <your-server> via an SSH tunnel (ssh -L 7700:127.0.0.1:7700 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. All API requests must include the generated MEILI_MASTER_KEY from .env in the Authorization: Bearer <MEILI_MASTER_KEY> header.
3. Call GET /keys with the master key to retrieve the auto-generated Default Search API Key and Default Admin API Key; use the search key in client-side applications and keep the master key secure for administration.

## Pinned images

- `getmeili/meilisearch:v1.56.0` (`sha256:1f578fa865f8251894b3bf38d6668d6209a3f451f8f65ab953e129d4c1db5ef4`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
