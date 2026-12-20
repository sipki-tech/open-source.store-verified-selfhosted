# OpenObserve

OpenObserve is an alternative to Splunk, with an S3-native log and telemetry engine that uses Parquet columnar storage and SQL to lower infrastructure costs.

- **Version verified:** `1.1.2`
- **Category:** Log Management
- **Replaces:** Coralogix, Mezmo, Splunk, Sumo Logic
- **License:** AGPL-3.0
- **Peak RAM:** 1514 MB
- **Boot time:** 3s (pull: 19s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 2)
- **Verified on:** `2026-11-01T05:46:40Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/openobserve#install
- **Upstream repo:** https://github.com/openobserve/openobserve

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/openobserve#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `5080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ZO_ROOT_USER_EMAIL` | `root@example.com` | Email address for the initial root admin user. |
| `ZO_ROOT_USER_PASSWORD` | generate (`base64-32`) | Initial password for the root admin user. |
| `ZO_WEB_URL` | `http://localhost:5080` | Public URL for web UI access, redirects, and alert links. |

## First run

1. Set ZO_WEB_URL in .env to your public URL (e.g. http://<your-server>:5080 or https://openobserve.example.com).
2. Open http://<your-server>:5080 in your browser and sign in with root@example.com and the generated ZO_ROOT_USER_PASSWORD from .env.
3. Under Management → Users, rotate the root password or create personal admin accounts; note that /metrics is exposed without authentication by design, so protect port 5080 with a reverse proxy or firewall if telemetry should not be public.

## Pinned images

- `openobserve/openobserve:v1.1.2` (`sha256:4a154849432f75c4fb024de32fe34163c02406c905dab22bf8d213d2e3386392`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
