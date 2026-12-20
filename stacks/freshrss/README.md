# FreshRSS

FreshRSS is a self-hosted RSS aggregator and an alternative to Feedly and Inoreader, with unlimited feeds, WebSub push updates, and Google Reader API sync.

- **Version verified:** `1.30.4`
- **Category:** RSS Feed Readers
- **Replaces:** Feedbin, Feeder, Feedly, Inoreader, Netvibes, NewsBlur, The Old Reader
- **License:** AGPL-3.0
- **Peak RAM:** 1219 MB
- **Boot time:** 0s (pull: 52s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-01T20:13:04Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/freshrss#install
- **Upstream repo:** https://github.com/FreshRSS/FreshRSS

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## First run

1. Open http://<your-server>:8080 (or your public HTTPS URL) to complete the setup wizard; on a fresh install, the installer is unauthenticated and the first visitor configures the database (SQLite by default) and creates the administrator account.
2. After completing the installer, sign in and go to Administration → Users to ensure user registration is disabled if you want a private instance; feeds refresh automatically by cron at minutes 3 and 33.

## Pinned images

- `ghcr.io/freshrss/freshrss:1.30.4` (`sha256:af44385229541bee24aa9148d0ff8f3b40e095373c63a2c0f74e09a27d3c59df`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
