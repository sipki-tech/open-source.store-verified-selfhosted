# Grafana

Grafana is an open-source observability platform and an alternative to proprietary APM tools, with decoupled, high-performance dashboards over any database.

- **Version verified:** `13.3.0`
- **Category:** Application Performance Monitoring
- **Replaces:** Coralogix, Databox, Looker, New Relic, Paessler PRTG, Power BI, Splunk, Tableau
- **License:** AGPL-3.0
- **Peak RAM:** 1737 MB
- **Boot time:** 3s (pull: 52s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T00:49:00Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/grafana#install
- **Upstream repo:** https://github.com/grafana/grafana

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/grafana#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `GF_SECURITY_ADMIN_PASSWORD` | generate (`password`) | Initial password for the default admin user account. |
| `GF_SECURITY_SECRET_KEY` | generate (`hex32`) | Secret key used for signing session cookies and encrypting data source secrets. |
| `GF_SERVER_ROOT_URL` | `http://localhost:3000` | Public URL where Grafana is reached (e.g. http://<your-server>:3000 or https://grafana.example.com); set this to your server's public URL. |

## First run

1. Set GF_SERVER_ROOT_URL in .env to your public URL (e.g. http://<your-server>:3000 or https://grafana.example.com).
2. Open http://<your-server>:3000 and sign in as admin using the generated GF_SECURITY_ADMIN_PASSWORD from .env.
3. Add your first data source under Connections → Data sources (such as Prometheus, Loki, or PostgreSQL) and create dashboards.

## Pinned images

- `grafana/grafana:13.3.0` (`sha256:488984b716c0862639f91a698adbe2862677a5a07bad42da5f03f3030883b205`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
