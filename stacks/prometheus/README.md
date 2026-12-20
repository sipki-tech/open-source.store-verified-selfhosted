# Prometheus

An open-source monitoring system with a dimensional data model.

- **Version verified:** `3.15.1`
- **Category:** Monitoring & Observability
- **Replaces:** Datadog
- **License:** Apache-2.0
- **Peak RAM:** 288 MB
- **Boot time:** 0s (pull: 43s)
- **Containers:** 1
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-11-01T08:05:33Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/prometheus#install
- **Upstream repo:** https://github.com/prometheus/prometheus

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `9090`.

## First run

1. Prometheus has no built-in authentication. Port 9090 is bound to 127.0.0.1: access it from outside <your-server> through an SSH tunnel (ssh -L 9090:127.0.0.1:9090 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. On a fresh install, access the web UI at http://127.0.0.1:9090 (or http://localhost:9090 via your SSH tunnel) to query PromQL metrics; Status → Targets lists the default active scrape target (Prometheus scraping itself).
3. The default configuration scrapes Prometheus itself; because /etc/prometheus/prometheus.yml is not mounted, any edits inside the container are lost on restart. To add custom scrape targets or alerting rules, mount a host configuration file into /etc/prometheus/prometheus.yml in compose.yml and restart Prometheus or reload via SIGHUP (docker compose kill -s HUP prometheus).

## Pinned images

- `prom/prometheus:v3.15.1` (`sha256:fa3302279710be2f21a8301ec17a8b4f2301fd829bd113839b3b6b02b6f191a2`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
