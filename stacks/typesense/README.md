# Typesense

Typesense is an open-source, in-memory search engine and an alternative to Algolia, with typo-tolerant search that, per the project, answers in under 50 ms.

- **Version verified:** `30.2`
- **Category:** Search Engines
- **Replaces:** Algolia, Cludo, Constructor.io, Coveo, Sajari, Searchspring, Swiftype
- **License:** GPL-3.0
- **Peak RAM:** 287 MB
- **Boot time:** 3s (pull: 30s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T15:15:01Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/typesense#install
- **Upstream repo:** https://github.com/typesense/typesense

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/typesense#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8108`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `TYPESENSE_API_KEY` | generate (`hex32`) | Admin API key for authenticating Typesense requests. |

## First run

1. Typesense starts with an empty database and listens on http://127.0.0.1:8108 (health check at /health). Port 8108 is bound to 127.0.0.1: access it from outside <your-server> via an SSH tunnel (ssh -L 8108:127.0.0.1:8108 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. Authenticate API requests by passing the generated TYPESENSE_API_KEY from .env in the X-TYPESENSE-API-KEY header.
3. Create collections and index documents via the REST API or client libraries; generate scoped search-only API keys via POST /keys for client-side search applications.

## Pinned images

- `typesense/typesense:30.2` (`sha256:610f2d34b1f93d00762869da2c67736775e5798d19a2c8b91b014b8a0cc1e110`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
