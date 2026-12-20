# OpenSearch

OpenSearch is an alternative to Elasticsearch Service, with community-driven search and log analytics, eliminating license fees with vector search and SQL.

- **Version verified:** `3.9.0`
- **Category:** Search Engines
- **Replaces:** Algolia, Cludo, Constructor.io, Coveo, Elasticsearch Service, Sajari, Searchspring, Swiftype
- **License:** Apache-2.0
- **Peak RAM:** 1623 MB
- **Boot time:** 12s (pull: 94s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-01T06:06:33Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/opensearch#install
- **Upstream repo:** https://github.com/opensearch-project/OpenSearch

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/opensearch#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `9200`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `OPENSEARCH_INITIAL_ADMIN_PASSWORD` | generate (`password`) | Initial password seed for the OpenSearch admin user (appended with _Aa1! in compose to satisfy complexity rules). |

## First run

1. OpenSearch starts with an empty cluster and listens on http://127.0.0.1:9200 (health check at /_plugins/_security/health). Port 9200 is bound to 127.0.0.1: access it from outside <your-server> via an SSH tunnel (ssh -L 9200:127.0.0.1:9200 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. Authenticate API requests using HTTP Basic Auth with username 'admin' and the initial password from .env (OPENSEARCH_INITIAL_ADMIN_PASSWORD with '_Aa1!' appended). To change the admin password, send a PUT request to http://127.0.0.1:9200/_plugins/_security/api/account with {"current_password": "<current>", "password": "<new>"}.
3. Demo configuration leaves non-admin demo users active with publicly known default passwords. Using admin credentials, DELETE http://127.0.0.1:9200/_plugins/_security/api/internalusers/<name> for anomalyadmin, kibanaro, logstash, readall, and snapshotrestore (kibanaserver is reserved and cannot be changed via the API; only Dashboards uses it, so keep port 9200 behind an SSH tunnel or authenticating TLS proxy).

## Pinned images

- `opensearchproject/opensearch:3.9.0` (`sha256:3b55f6b6249cfdb92b52ee59adc8a266203ba9ef9f5d82544fad6f1af2f3609e`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
