# Dragonfly

Dragonfly is a source-available in-memory cache. From v2.1 the Dragonfly Source-Available License limits production use to 100 vCPUs.

- **Version verified:** `2.0.2`
- **Category:** Caching & In-Memory
- **Replaces:** Couchbase Capella
- **License:** LicenseRef-Dragonfly-Source-Available-License-1.0
- **Peak RAM:** 254 MB
- **Boot time:** 0s (pull: 18s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-10-23T17:13:48Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/dragonfly-cache#install
- **Upstream repo:** https://github.com/dragonflydb/dragonfly

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/dragonfly-cache#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `6379`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DRAGONFLY_PASSWORD` | generate (`password`) | Password required for Redis clients and the HTTP API. |

## First run

1. Connect to Dragonfly at redis://127.0.0.1:6379 using any Redis-compatible client with DRAGONFLY_PASSWORD from your .env file (e.g. redis-cli -h 127.0.0.1 -p 6379 -a <DRAGONFLY_PASSWORD>).
2. Because port 6379 is bound to 127.0.0.1, access it from outside <your-server> via an SSH tunnel or place a reverse proxy with TLS and authentication in front of it.
3. From the server (or over an SSH tunnel) use http://127.0.0.1:6379/metrics and POST http://127.0.0.1:6379/api with Basic Auth user default and DRAGONFLY_PASSWORD; /metrics needs no password so it must not be exposed without an authenticating reverse proxy.

## Pinned images

- `docker.dragonflydb.io/dragonflydb/dragonfly:v2.0.2` (`sha256:061f00b201b58e12f974e4e96c761a881ee1c05e9d8ee967466a604b7299753b`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
