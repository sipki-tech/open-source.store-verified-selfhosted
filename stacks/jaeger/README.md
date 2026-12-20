# Jaeger

Self-hosted alternative to Honeycomb and Datadog Tracing, Jaeger delivers OTLP-native distributed tracing and dependency mapping on OpenTelemetry.

- **Version verified:** `2.22.0`
- **Category:** Distributed Tracing
- **Replaces:** AWS X-Ray, Google Cloud Trace, Datadog Tracing, Dynatrace Tracing, Honeycomb, Lightstep Tracing, Logz.io Distributed Tracing, New Relic Tracing
- **License:** Apache-2.0
- **Peak RAM:** 274 MB
- **Boot time:** 0s (pull: 9s)
- **Containers:** 1
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-11-01T01:59:52Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/jaeger#install
- **Upstream repo:** https://github.com/jaegertracing/jaeger

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `16686`.

## First run

1. Access the Jaeger UI at http://127.0.0.1:16686 on the server via an SSH tunnel (ssh -L 16686:127.0.0.1:16686 user@server) or an authenticating TLS reverse proxy; on a fresh install the UI is empty until telemetry is ingested.
2. Configure applications or OpenTelemetry SDKs on the local host to export OTLP traces to 127.0.0.1:4317 (gRPC) or http://127.0.0.1:4318 (HTTP); remote senders must go through an SSH tunnel or an authenticated proxy.
3. Storage is in-memory by default and traces are lost on restart; to persist traces across restarts, add your own configuration file, bind mount it into the container, and pass --config in compose.yml.

## Pinned images

- `jaegertracing/jaeger:2.22.0` (`sha256:836b967b5abcf1f7758066aa6b348619267a2f1459f72d472840570f9bd88a17`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
