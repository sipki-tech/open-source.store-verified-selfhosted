# ZincSearch

ZincSearch is a lightweight search engine and an alternative to Elasticsearch Service, for app search, running in megabytes of RAM from a single Go binary.

- **Version verified:** `0.4.10`
- **Category:** Search Engines
- **Replaces:** Elasticsearch Service
- **License:** Apache-2.0
- **Peak RAM:** 268 MB
- **Boot time:** 0s (pull: 15s)
- **Containers:** 1
- **Checks passed:** 22/22 (security findings: 0)
- **Verified on:** `2026-11-01T16:49:50Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/zincsearch#install
- **Upstream repo:** https://github.com/zinclabs/zincsearch

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/zincsearch#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `4080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ZINC_FIRST_ADMIN_PASSWORD` | generate (`password`) | Password for the initial administrator account. |
| `ZINC_FIRST_ADMIN_USER` | `admin` | Username for the initial administrator account. |

## First run

1. ZincSearch starts with an empty database and listens on http://127.0.0.1:4080 (health check at /healthz). Port 4080 is bound to 127.0.0.1: access it from outside <your-server> via an SSH tunnel (ssh -L 4080:127.0.0.1:4080 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. Open http://127.0.0.1:4080 in your browser and sign in using the administrator username configured in ZINC_FIRST_ADMIN_USER ('admin') and the initial password generated in ZINC_FIRST_ADMIN_PASSWORD in .env.
3. Under the Users tab, change the initial admin password or create dedicated service accounts, and ingest documents using the REST API (/api/) or Elasticsearch-compatible endpoints (/es/).

## Pinned images

- `public.ecr.aws/zinclabs/zincsearch:0.4.10` (`sha256:fd865f7d0393428479726117c9f3b827e26eaee7f2fb21a22d8bc894e8f8f40e`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
