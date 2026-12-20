# Authentik

Authentik is a self-hosted alternative to Okta providing SSO and forward-auth reverse proxying.

- **Version verified:** `2026.8.5`
- **Category:** Authentication & Identity
- **Replaces:** Okta
- **License:** GPL-3.0
- **Peak RAM:** 3784 MB
- **Boot time:** 42s (pull: 168s)
- **Containers:** 3
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-10-31T21:54:43Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/authentik#install
- **Upstream repo:** https://github.com/goauthentik/authentik

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/authentik#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `9000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `AUTHENTIK_BOOTSTRAP_EMAIL` | `admin@example.com` | Email address for the default akadmin administrator account. |
| `AUTHENTIK_BOOTSTRAP_PASSWORD` | generate (`password`) | Initial password for the default akadmin administrator account. |
| `AUTHENTIK_BOOTSTRAP_TOKEN` | generate (`hex64`) | Bootstrap API token for the akadmin administrator account, used for initial setup and smoke checks. |
| `AUTHENTIK_SECRET_KEY` | generate (`hex64`) | Secret key used for session signing and internal cryptography. |
| `AUTHENTIK_WEB__BASE_URL` | `http://localhost:9000` | Set to your public https://host, scheme and host only. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Put authentik behind an HTTPS reverse proxy (such as Traefik, Caddy, or Nginx) passing Host, X-Forwarded-Proto, and X-Forwarded-For headers (or use an SSH tunnel to :9000 for the first login); the proxy's address must be inside AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS (default covers only private ranges) or X-Forwarded-* headers are ignored.
2. Open https://<your-server>/ (or http://localhost:9000 over an SSH tunnel) and sign in as akadmin with AUTHENTIK_BOOTSTRAP_PASSWORD from .env, then change the password right away in account settings.
3. Under Admin Interface → System → Settings, set Base URL to your public https://host URL (matching AUTHENTIK_WEB__BASE_URL).
4. In the admin UI go to Directory → Tokens and App passwords and delete the authentik-bootstrap-token token, and delete AUTHENTIK_BOOTSTRAP_TOKEN from .env after setup.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `ghcr.io/goauthentik/server:2026.8.5` (`sha256:602227a86455d6772e3d16b7d852713c4f864f40df5df894abd1285bb53979a5`)
- `ghcr.io/goauthentik/server:2026.8.5` (`sha256:602227a86455d6772e3d16b7d852713c4f864f40df5df894abd1285bb53979a5`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
