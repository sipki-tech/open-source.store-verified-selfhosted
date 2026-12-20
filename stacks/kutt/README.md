# Kutt

Kutt is an open-source URL shortener and an alternative to Bitly, offering custom branded domains, QR codes, and click analytics without monthly link limits.

- **Version verified:** `3.2.6`
- **Category:** URL Shorteners
- **Replaces:** Bitly, BL.INK, Ow.ly, Rebrandly, Short.io, Sniply, T2M URL Shortener, TinyURL
- **License:** MIT
- **Peak RAM:** 1512 MB
- **Boot time:** 4s (pull: 27s)
- **Containers:** 1
- **Checks passed:** 23/23 (security findings: 0)
- **Verified on:** `2026-11-02T04:04:24Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/kutt#install
- **Upstream repo:** https://github.com/thedevs-network/kutt

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/kutt#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used only by verification smoke steps to complete the initial admin setup; the operator sets their own credentials on first visit. |
| `DEFAULT_DOMAIN` | `localhost:3000` | Domain and port where Kutt is hosted, without protocol (e.g. your-server.com:3000); set to your public domain in production. |
| `JWT_SECRET` | generate (`hex64`) | Random secret key used to sign authentication tokens and sessions. |
| `SITE_URL` | `http://localhost:3000` | Public base URL of the instance; set to your public URL (e.g. https://your-server.com) in production. |

## First run

1. Open http://<your-server>:3000 in your browser immediately after startup to create the initial admin account; the setup screen (/create-admin) is unauthenticated and open until the first user signs up, claiming administrator privileges.
2. Set DEFAULT_DOMAIN to your public host (e.g. link.example.com or <your-server>:3000) and SITE_URL to your full public URL (e.g. https://link.example.com) in .env, then restart with docker compose up -d so shortened URLs and redirects use your real domain.
3. Manage users, custom domains, and shortened links from the Admin panel in the top navigation; anonymous link creation and public user registration are disabled by default.

## Pinned images

- `kutt/kutt:v3.2.6` (`sha256:fa3d24a89b04e0feb542ed7d3c77993d58dbcc1406e5291a369595d543886146`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
