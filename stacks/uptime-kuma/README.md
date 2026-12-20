# Uptime Kuma

Self-hosted Uptime Kuma is an alternative to UptimeRobot and Pingdom, with 20-second probe intervals, multi-protocol checks, and public status pages.

- **Version verified:** `2.5.9`
- **Category:** Uptime & Status Pages
- **Replaces:** Better Uptime, HetrixTools, Oh Dear, Pingdom, Sematext Synthetics, StatusCake, Statuspage, Uptime Robot
- **License:** MIT
- **Peak RAM:** 1430 MB
- **Boot time:** 4s (pull: 106s)
- **Containers:** 1
- **Checks passed:** 15/15 (security findings: 0)
- **Verified on:** `2026-11-01T15:33:50Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/uptime-kuma#install
- **Upstream repo:** https://github.com/louislam/uptime-kuma

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `3001`.

## First run

1. Open http://<your-server>:3001 immediately after starting the container to choose your database (SQLite or MariaDB) and create the administrator account before anyone else accesses the instance.
2. Set your public URL under Settings → General → Primary Base URL so notifications and status page links resolve properly.
3. Add your first monitor with "Add New Monitor" and configure alert channels under Settings → Notifications.

## Pinned images

- `louislam/uptime-kuma:2.5.9` (`sha256:e88415a90dd2f7efecdbc18de0490aff292764a3ac471531bf1d0481725591bd`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
