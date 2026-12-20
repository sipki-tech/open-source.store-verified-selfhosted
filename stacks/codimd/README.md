# CodiMD

CodiMD is an open-source, self-hosted alternative to Google Docs for real-time collaborative Markdown editing on your own infrastructure.

- **Version verified:** `2.6.1`
- **Category:** Collaborative Documents
- **Replaces:** Bit.ai, Box Notes, Dropbox Paper, Google Docs, Microsoft Word Online, Quip Docs, Zoho Writer
- **License:** AGPL-3.0
- **Peak RAM:** 1429 MB
- **Boot time:** 9s (pull: 87s)
- **Containers:** 2
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-02T06:19:02Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/codimd#install
- **Upstream repo:** https://github.com/hackmdio/codimd

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/codimd#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CMD_DOMAIN` | `localhost` | Domain name that CodiMD uses to construct its public base URL. |
| `CMD_SERVER_URL` | `http://localhost:3000` | Public URL of the instance; set to your external domain in production. |
| `CMD_SESSION_SECRET` | generate (`hex64`) | Secret key for signing HTTP session cookies. |
| `CODIMD_ADMIN_EMAIL` | `admin@example.com` | Admin email address used by smoke tests to register the initial account. |
| `CODIMD_ADMIN_PASSWORD` | generate (`password`) | Password used by smoke tests to register and authenticate the admin account. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database. |

## First run

1. Open http://<your-server>:3000 in your browser.
2. Click Sign In at the top right and switch to Register to create your account with your email and password.
3. To configure for production, set CMD_DOMAIN and CMD_SERVER_URL to your public domain, and optionally set CMD_ALLOW_EMAIL_REGISTER=false to close public signup.

## Pinned images

- `hackmdio/hackmd:2.6.1` (`sha256:fba91d815ced9e8ef32f4cf3070ebe0d3c6a3f73ab94c27b3a67230f7799f7af`)
- `postgres:15-alpine` (`sha256:54e0dd8e8cddcdbb9156c2486eed5a43eccb7214d7c6828097d41ce049fb3984`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
