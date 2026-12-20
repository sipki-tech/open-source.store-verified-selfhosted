# Heimdall

Heimdall is an open-source startpage that is an alternative to cloud bookmark managers, with a private, self-hosted dashboard featuring live service API tiles.

- **Version verified:** `2.8.4`
- **Category:** Dashboards & Startpages
- **Replaces:** Protopage, start.me
- **License:** MIT
- **Peak RAM:** 1229 MB
- **Boot time:** 5s (pull: 14s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-02T07:54:55Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/heimdall#install
- **Upstream repo:** https://github.com/linuxserver/Heimdall

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/heimdall#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Admin password used by smoke test to secure the default account. |

## First run

1. Open http://<your-server>:80 in your browser.
2. Click the Users icon in the lower-right corner and edit the default admin user to set a password immediately.
3. Optionally enable 'Allow public access to front' if you want anonymous visitors to view the dashboard without being able to modify items or settings.

## Pinned images

- `linuxserver/heimdall:2.8.4` (`sha256:80c6a91e8d14e7ac5b7461a0877b8db8bca659e62ddc944d1f37e5159e7efa55`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
