# Grafana Tempo

Grafana Tempo replaces costly APM tracing SaaS like Honeycomb by streaming OpenTelemetry spans into cheap object storage using Apache Parquet.

- **Version verified:** `3.1.1`
- **Category:** Distributed Tracing
- **Replaces:** AWS X-Ray, Google Cloud Trace, Datadog Tracing, Honeycomb, Lightstep Tracing, Logz.io Distributed Tracing, New Relic Tracing
- **License:** AGPL-3.0
- **Peak RAM:** 277 MB
- **Boot time:** 0s (pull: 7s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-03T01:29:04Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/tempo#install
- **Upstream repo:** https://github.com/grafana/tempo

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `3200`.

## First run

1. Verify Tempo is ready on the server by checking http://127.0.0.1:3200/ready (returns 'ready'); on a fresh install, trace storage and queries are empty until span batches are pushed.
2. Tempo provides no native authentication. Ports 3200 (HTTP API), 4317 (OTLP/gRPC), and 4318 (OTLP/HTTP) are bound to 127.0.0.1: reach them from outside <your-server> via an SSH tunnel (ssh -L 3200:127.0.0.1:3200 user@<your-server>) or place an authenticating reverse proxy with TLS in front of them; if exposed on a public port, firewall it to trusted forwarders to prevent unauthenticated trace injection and data exposure.
3. Point Grafana (Tempo data source) to http://127.0.0.1:3200 (or your authenticated reverse proxy URL) for TraceQL queries, and configure OpenTelemetry collectors or application SDKs to export traces to http://127.0.0.1:4318 (OTLP/HTTP) or 127.0.0.1:4317 (OTLP/gRPC); traces persist in the tempo-data volume.

## Pinned images

- `grafana/tempo:3.1.1` (`sha256:64e2fbd56d9c2b3412a4b430a58ea59e91a670b1e75f920a0c702213ad145044`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
