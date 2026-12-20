# Grafana Loki

Grafana Loki is a log aggregation engine and an alternative to Splunk and CloudWatch Logs, with cost-effective label indexing and native S3 object storage.

- **Version verified:** `3.7.9`
- **Category:** Log Management
- **Replaces:** AWS CloudWatch Logs, Coralogix, Loggly, Logz.io, Mezmo, Papertrail, Splunk, Sumo Logic
- **License:** AGPL-3.0
- **Peak RAM:** 289 MB
- **Boot time:** 18s (pull: 7s)
- **Containers:** 1
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-11-01T03:24:03Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/loki#install
- **Upstream repo:** https://github.com/grafana/loki

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `3100`.

## First run

1. Verify Loki is ready on the server by checking http://127.0.0.1:3100/ready (returns 'ready'); on a fresh install, label indexes and queries are empty until log streams are pushed.
2. Loki provides no native authentication. Port 3100 is bound to 127.0.0.1: reach it from outside <your-server> via an SSH tunnel (ssh -L 3100:127.0.0.1:3100 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it; if exposed on a public port, firewall it to trusted forwarders to prevent unauthenticated log injection and data exposure.
3. Point Grafana or log forwarders (Grafana Alloy, Promtail, Fluentd) to http://127.0.0.1:3100 (or your authenticated reverse proxy URL) for LogQL queries and log pushes to /loki/api/v1/push; data persists in the loki-data volume.

## Pinned images

- `grafana/loki:3.7.9` (`sha256:0db216b630ae1f348a1584c67f3cead8b4c1fc839169a39501db664744158e28`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
