# Netbird

NetBird is an open-source WireGuard overlay network and ZTNA alternative to ZeroTier and Twingate with peer-to-peer routing and SSO integration.

- **Version verified:** `0.82.0`
- **Category:** VPN & Mesh Networks
- **Replaces:** Appgate, Cisco Secure Access, Cloudflare Tunnel, Twingate, Zerotier
- **License:** AGPL-3.0-only
- **Peak RAM:** 1375 MB
- **Boot time:** 16s (pull: 22s)
- **Containers:** 3
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T04:32:13Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/netbird#install
- **Upstream repo:** https://github.com/netbirdio/netbird

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/netbird#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used by smoke tests to create the initial admin user via /api/setup. |
| `NETBIRD_AUTH_SECRET` | generate (`hex32`) | Shared secret for relay authentication. |
| `NETBIRD_DATASTORE_ENCRYPTION_KEY` | generate (`base64-32`) | Key that encrypts the SQLite datastore. |
| `NETBIRD_SESSION_COOKIE_ENCRYPTION_KEY` | generate (`base64-32`) | Key that encrypts embedded IdP session cookies. |
| `NETBIRD_URL` | `http://localhost:8080` | Public URL where NetBird is reached (e.g. https://netbird.example.com); set this to your server's public URL. |

## First run

1. Terminate TLS on your own reverse proxy (443 -> 127.0.0.1:8080, with WebSocket and gRPC/HTTP2 support) and set NETBIRD_URL=https://<your-domain> (the same value in the OIDC issuer/redirects); Caddy serves plain HTTP on host port 8080 only and the dashboard login needs HTTPS in the browser.
2. Edit .env to set NETBIRD_URL to the public URL, then run docker compose up -d.
3. Immediately open that URL, which redirects to /setup, and create the first admin account (the first visitor claims it).
4. Open 3478/udp in the firewall.

## Pinned images

- `netbirdio/netbird-server:0.82.0` (`sha256:7b5b53b2dc8bc25639f791cf72d47cf86911894ff3f8a97cb79bab9be958109c`)
- `caddy:2.11.7-alpine` (`sha256:e70b164da81ef698b3ad19af799ea6086ce6d9e48ed4079eb9fe26f6fbf14ee5`)
- `netbirdio/dashboard:v2.96.0` (`sha256:340b13c00b84349572a2acc5605e907cb09250a9e6461c757097eabdb8e02f2c`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
