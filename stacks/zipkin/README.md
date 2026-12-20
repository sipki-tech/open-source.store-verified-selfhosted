# Zipkin

Zipkin is a self-hosted distributed tracing system, an alternative to AWS X-Ray, with no per-trace fees, pluggable Elasticsearch storage, and dependency graphs.

- **Version verified:** `3.6.1`
- **Category:** Distributed Tracing
- **Replaces:** AWS X-Ray, Google Cloud Trace, Dynatrace Tracing, Logz.io Distributed Tracing
- **License:** Apache-2.0
- **Peak RAM:** 538 MB
- **Boot time:** 3s (pull: 41s)
- **Containers:** 1
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-11-01T16:59:59Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/zipkin#install
- **Upstream repo:** https://github.com/openzipkin/zipkin

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `9411`.

## First run

1. Zipkin provides no native authentication. Port 9411 is bound to 127.0.0.1: access the Zipkin UI from outside <your-server> through an SSH tunnel (ssh -L 9411:127.0.0.1:9411 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it; if exposed on a public interface, firewall it to trusted instrumentation clients to prevent unauthenticated span injection and trace data exposure.
2. On a fresh install, access http://127.0.0.1:9411 (or http://localhost:9411 via your SSH tunnel) to view the Zipkin Lens UI; the trace view is empty until client applications or collectors push trace spans.
3. Configure applications or OpenTelemetry collectors to export Zipkin v2 spans to http://127.0.0.1:9411/api/v2/spans (or via your authenticated reverse proxy); the default setup uses transient in-memory storage (STORAGE_TYPE=mem), so traces are lost on container restart unless configured for persistent storage like Elasticsearch or Cassandra.

## Pinned images

- `openzipkin/zipkin:3.6.1` (`sha256:d17e856dcbba7ffeefbbfc252f89ab78a4ab6faed47e646d46daad78f91b5ee2`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
