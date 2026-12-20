# HedgeDoc

HedgeDoc is a self-hosted collaborative markdown editor, an alternative to Dropbox Paper and Google Docs, with real-time editing.

- **Version verified:** `1.12.0`
- **Category:** Collaborative Documents
- **Replaces:** Bit.ai, Box Notes, Dropbox Paper, Fellow, Google Docs, Quip Docs, Zoho Writer
- **License:** AGPL-3.0
- **Peak RAM:** 1576 MB
- **Boot time:** 12s (pull: 65s)
- **Containers:** 2
- **Checks passed:** 24/24 (security findings: 0)
- **Verified on:** `2026-11-02T21:32:31Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/hedgedoc#install
- **Upstream repo:** https://github.com/hedgedoc/hedgedoc

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/hedgedoc#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CMD_ALLOW_EMAIL_REGISTER` | `true` | Set to true to allow registration of new accounts with email. Set to false to close public registration after creating the initial account. |
| `CMD_DOMAIN` | `localhost` | Domain name that HedgeDoc uses to construct its public base URL; set to your public domain in production. |
| `CMD_PROTOCOL_USESSL` | `false` | Set to true to use HTTPS for generated URLs and resources when running behind a TLS reverse proxy. |
| `CMD_SERVER_URL` | `http://localhost:3000` | Public URL of the instance; HedgeDoc constructs this from CMD_DOMAIN, CMD_PROTOCOL_USESSL, and CMD_URL_ADDPORT. |
| `CMD_SESSION_SECRET` | generate (`hex64`) | Secret key for signing HTTP session cookies. |
| `CMD_URL_ADDPORT` | `true` | Set to true to append the port number to generated URLs (disable when using standard ports 80/443). |
| `HEDGEDOC_ADMIN_EMAIL` | `admin@example.com` | Admin email address used by smoke tests to register the initial account. |
| `HEDGEDOC_ADMIN_PASSWORD` | generate (`password`) | Password used by smoke tests to register and authenticate the admin account. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database. |

## First run

1. Before starting, configure CMD_DOMAIN in .env with your public domain (and set CMD_PROTOCOL_USESSL=true and CMD_URL_ADDPORT=false when serving over HTTPS behind a reverse proxy).
2. Open http://<your-server>:3000 (or your configured HTTPS domain), click Sign In at the top right, switch to Register, and create your initial admin account immediately.
3. Set CMD_ALLOW_EMAIL_REGISTER=false in .env and recreate the container with docker compose up -d to close public registration.

## Pinned images

- `quay.io/hedgedoc/hedgedoc:1.12.0` (`sha256:202460cadb220ca568328045827f49a6e5575cb33de337b7ee59e6a5f9b79509`)
- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
