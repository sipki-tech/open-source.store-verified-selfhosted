# Homer

Homer is an open-source static dashboard for homelabs, as an alternative to cloud startpages like start.me, with fast, local YAML-configured service launchpads.

- **Version verified:** `26.08.3`
- **Category:** Dashboards & Startpages
- **Replaces:** Protopage, start.me
- **License:** Apache-2.0
- **Peak RAM:** 1233 MB
- **Boot time:** 0s (pull: 15s)
- **Containers:** 1
- **Checks passed:** 12/12 (security findings: 0)
- **Verified on:** `2026-11-02T03:37:06Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/homer#install
- **Upstream repo:** https://github.com/bastienwirtz/homer

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## First run

1. Open http://<your-server>:8080 in your browser to view the Homer dashboard with sample service bookmarks and search.
2. Customize the dashboard by editing config.yml inside the assets volume or by bind mounting a directory containing your own assets/config.yml.
3. If deploying on a public server, place Homer behind an authenticating reverse proxy (such as Authelia, Authentik, or HTTP basic auth) to keep private service links confidential.

## Pinned images

- `b4bz/homer:v26.08.3` (`sha256:febc8967c9f7648ec37633ef3ae1ec90dbe8b7c46fecab80299f08f05be7ecb6`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
