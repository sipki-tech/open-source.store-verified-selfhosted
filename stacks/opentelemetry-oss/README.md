# OpenTelemetry Collector

OpenTelemetry Collector is an open-source telemetry proxy replacing proprietary APM forwarders with vendor-neutral trace, metric, and log routing.

- **Version verified:** `0.164.0`
- **Category:** Application Performance Monitoring
- **Replaces:** AppDynamics, AppOptics, Dynatrace APM, Instana, Lightstep
- **License:** Apache-2.0
- **Peak RAM:** 237 MB
- **Boot time:** 0s (pull: 20s)
- **Containers:** 1
- **Checks passed:** 15/15 (security findings: 0)
- **Verified on:** `2026-11-02T20:42:46Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/opentelemetry-oss#install
- **Upstream repo:** https://github.com/open-telemetry/opentelemetry-collector

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `4318`.

## First run

1. OpenTelemetry Collector has no native authentication. Ports 4318 (OTLP/HTTP) and 4317 (OTLP/gRPC) are bound to 127.0.0.1: access them locally, via an SSH tunnel (ssh -L 4318:127.0.0.1:4318 -L 4317:127.0.0.1:4317 user@<your-server>), or place an authenticating TLS reverse proxy in front of them.
2. Verify the collector is running on <your-server> by sending a test telemetry payload via HTTP POST to http://127.0.0.1:4318/v1/traces with Content-Type: application/json.
3. Configure your applications and OpenTelemetry SDKs to export telemetry to http://127.0.0.1:4318 (HTTP) or 127.0.0.1:4317 (gRPC). The collector routes ingested traces, metrics, and logs to the configured exporters in /etc/otelcol/config.yaml.

## Pinned images

- `otel/opentelemetry-collector:0.164.0` (`sha256:28b6d41ac51bff6b41ba5e8fe503569ffb9d6a1ea90f7a78419e86f34e44f750`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
