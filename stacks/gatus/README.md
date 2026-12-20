# Gatus

Gatus is an automated uptime monitor and status page, an alternative to tools like Better Uptime, with lightweight, code-configured health checks written in Go.

- **Version verified:** `5.38.0`
- **Category:** Uptime & Status Pages
- **Replaces:** Better Uptime, HetrixTools, Oh Dear, Pingdom, Sematext Synthetics, StatusCake, Uptime Robot
- **License:** Apache-2.0
- **Peak RAM:** 1045 MB
- **Boot time:** 0s (pull: 6s)
- **Containers:** 1
- **Checks passed:** 15/15 (security findings: 0)
- **Verified on:** `2026-11-02T02:31:09Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/gatus#install
- **Upstream repo:** https://github.com/TwiN/gatus

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## First run

1. Open http://<your-server>:8080 to access your status dashboard; the page displays real-time health checks and uptime history.
2. Endpoints, intervals, conditions, and alerting providers are defined in /config/config.yaml; edit the config in compose.yml to add your own services.
3. Health check results and uptime history persist in the gatus-data SQLite volume at /data/data.db.

## Pinned images

- `twinproduction/gatus:v5.38.0` (`sha256:085ed63da963728965d00a3c78aa6167e3bf135218485b893201758e079e8415`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
