# Headscale

Headscale is a self-hosted control server for Tailscale clients that provides private WireGuard mesh networking without external coordination clouds.

- **Version verified:** `0.29.7`
- **Category:** VPN & Mesh Networks
- **Replaces:** Perimeter 81, Tailscale Corporate, Twingate VPN
- **License:** BSD-3-Clause
- **Peak RAM:** 1305 MB
- **Boot time:** 3s (pull: 15s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-01T01:00:42Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/headscale#install
- **Upstream repo:** https://github.com/juanfont/headscale

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/headscale#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `HEADSCALE_SERVER_URL` | `http://localhost:8080` | Public URL where Headscale is reached (e.g. https://<your-domain>); set this to your server's public URL. |

## First run

1. Set HEADSCALE_SERVER_URL in .env to your public URL (e.g. https://<your-domain>); some clients (such as Apple iOS and macOS Tailscale clients) require HTTPS via a reverse proxy.
2. Create an initial user with docker compose exec headscale headscale users create <username>.
3. Run docker compose exec headscale headscale users list to find the numeric user ID, then generate a pre-authenticated key with docker compose exec headscale headscale preauthkeys create --user <USER_ID>. Join nodes using tailscale up --login-server https://<your-domain> --authkey <key>.

## Pinned images

- `headscale/headscale:0.29.7` (`sha256:11f81665e842809db9fe3006a38c56a66e968baa5abd4bac498e86445572b970`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
