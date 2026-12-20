# LibreChat

LibreChat is an alternative to ChatGPT: a self-hosted AI chat interface with multi-provider routing, MCP tools, and LDAP authentication under team control.

- **Version verified:** `0.8.8`
- **Category:** Local & Cloud LLM Interfaces
- **Replaces:** ChatGPT, Claude, Copy.ai Chat, Jasper Chat, Perplexity AI, Phind, Poe
- **License:** MIT
- **Peak RAM:** 1934 MB
- **Boot time:** 10s (pull: 454s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T22:05:26Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/librechat#install
- **Upstream repo:** https://github.com/danny-avila/LibreChat

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/librechat#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used by smoke tests to register the initial administrator account. |
| `ALLOW_REGISTRATION` | `true` | Allow user registration. The first registered user becomes admin; set to false after creating your account to close registration. |
| `CREDS_IV` | generate (`hex32`) | 32-character hex initialization vector for credential encryption. |
| `CREDS_KEY` | generate (`hex64`) | 64-character hex key that encrypts credentials stored in MongoDB. |
| `DOMAIN_CLIENT` | `http://localhost:3080` | Public URL of the web client. Set to your domain or public IP in production. |
| `DOMAIN_SERVER` | `http://localhost:3080` | Public URL of the backend API server. Set to your domain or public IP in production. |
| `JWT_REFRESH_SECRET` | generate (`hex64`) | Secret key used to sign and verify refresh tokens. |
| `JWT_SECRET` | generate (`hex64`) | Secret key used to sign and verify JSON Web Tokens. |
| `SESSION_COOKIE_SECURE` | `false` | Mark auth cookies secure. Default false for local HTTP; set to true when serving over HTTPS. |

## First run

1. Set DOMAIN_CLIENT and DOMAIN_SERVER in .env to your public URL (e.g. http://<your-server>:3080) before starting, and set SESSION_COOKIE_SECURE=true when serving over HTTPS.
2. Open http://<your-server>:3080 right after start and register; the first registered user automatically becomes the system administrator.
3. Set ALLOW_REGISTRATION=false in .env and restart containers (docker compose up -d) to disable open registration and prevent unauthorized accounts.

## Pinned images

- `ghcr.io/librechat-ai/librechat:v0.8.8` (`sha256:5b706bcee1ca154a1e2987303aaeca0eb27f97919cccee4bb604226c2f8abf61`)
- `mongo:8.0.20` (`sha256:098862b1339f031900ca66cf8fef799e616d6324fa41b9a263f2ec899552c1ef`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
