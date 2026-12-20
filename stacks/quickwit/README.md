# Quickwit

Quickwit is an alternative to Elasticsearch clusters: it queries log and trace splits directly on cloud storage, per the project with sub-second latency.

- **Version verified:** `0.9.3`
- **Category:** Search Engines
- **Replaces:** Elasticsearch Service
- **License:** Apache-2.0
- **Peak RAM:** 250 MB
- **Boot time:** 6s (pull: 58s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-02T03:27:50Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/quickwit#install
- **Upstream repo:** https://github.com/quickwit-oss/quickwit

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `7280`.

## First run

1. Quickwit listens locally on http://127.0.0.1:7280 (health check at /health/readyz and version at /api/v1/version).
2. Quickwit provides no native authentication mechanism. Port 7280 is bound to 127.0.0.1: access it from outside <your-server> through an SSH tunnel (ssh -L 7280:127.0.0.1:7280 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
3. Manage indexes and ingest data via the REST API at /api/v1/indexes or integrate with OpenTelemetry collectors pointing to Quickwit's endpoints; index data persists in the quickwit-data volume.

## Pinned images

- `quickwit/quickwit:0.9.3` (`sha256:7c3f5061ea7c00921205c295833f152871d057ec1a9e4c9b1d36131dacc420bd`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
