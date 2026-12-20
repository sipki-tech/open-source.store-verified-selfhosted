# Dashy

Dashy is a self-hosted dashboard, an alternative to cloud startpages, with a private, YAML-configured launchpad featuring real-time health checks and widgets.

- **Version verified:** `4.9.0`
- **Category:** Dashboards & Startpages
- **Replaces:** Netvibes Dashboard, Protopage, start.me
- **License:** MIT
- **Peak RAM:** 1336 MB
- **Boot time:** 3s (pull: 88s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-10-31T22:43:39Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/dashy#install
- **Upstream repo:** https://github.com/Lissy93/dashy

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/dashy#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `BASIC_AUTH_PASSWORD` | generate (`password`) | Password for HTTP basic authentication. |
| `BASIC_AUTH_USERNAME` | `admin` | Username for HTTP basic authentication. |

## First run

1. Open http://<your-server>:8080 to access your dashboard.
2. Your browser will ask for a login on load: use BASIC_AUTH_USERNAME (admin) and BASIC_AUTH_PASSWORD from .env; put an HTTPS reverse proxy in front before using it over the internet.
3. Edit items and sections using the configuration menu in the top right corner; your dashboard config persists in the dashy_data volume.

## Pinned images

- `ghcr.io/lissy93/dashy:4.9.0` (`sha256:e8725dc24acc9a1d6f09c2ed0499b596af5a1b4eac8c83e912c213da06011356`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
