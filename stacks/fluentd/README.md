# Fluentd

Fluentd is an open-source log collector that unifies data routing across infrastructure as an alternative to proprietary SaaS ingestion pipelines.

- **Version verified:** `1.20.1`
- **Category:** Log Management
- **Replaces:** Logz.io, Papertrail
- **License:** Apache-2.0
- **Peak RAM:** 372 MB
- **Boot time:** 3s (pull: 15s)
- **Containers:** 1
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-11-01T19:40:19Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/fluentd#install
- **Upstream repo:** https://github.com/fluent/fluentd

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `9880`.

## First run

1. Verify Fluentd is running on <your-server> by checking http://127.0.0.1:9880/fluentd.healthcheck (or through an SSH tunnel: ssh -L 9880:127.0.0.1:9880 -L 24224:127.0.0.1:24224 user@<your-server>).
2. Fluentd provides no built-in authentication. Ports 9880 (HTTP) and 24224 (TCP/UDP forward) are bound to 127.0.0.1: access them via an SSH tunnel or place an authenticating reverse proxy with TLS in front of them; if exposed on public interfaces, firewall both ports to trusted log forwarders only.
3. On a fresh install, the log buffer is empty; ingest test logs by sending an HTTP POST to http://127.0.0.1:9880/<tag> with a JSON payload (e.g. curl -X POST -H 'Content-Type: application/json' -d '{"message":"hello"}' http://127.0.0.1:9880/app.log), and verify ingested logs in the fluentd-log volume at /fluentd/log/data.log.

## Pinned images

- `fluent/fluentd:v1.20.1-debian-1.0` (`sha256:188ca130e9998adb2587cfa09416336b6d3bc309153b4564c48f9023fda12124`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
