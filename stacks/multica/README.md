# Multica

Source-available self-hosted platform to orchestrate AI coding agents like Claude Code and Codex as teammates on a shared Kanban board.

- **Version verified:** `0.7.2`
- **Category:** AI Agents & Assistants
- **Replaces:** Humanloop
- **License:** LicenseRef-Multica
- **Peak RAM:** 3937 MB
- **Boot time:** 15s (pull: 97s)
- **Containers:** 3
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T20:45:41Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/multica#install
- **Upstream repo:** https://github.com/multica-ai/multica

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/multica#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `FRONTEND_ORIGIN` | `http://localhost:3000` | Public URL of the web frontend, used for CORS allowed origins (set to your public domain in production). |
| `JWT_SECRET` | generate (`hex64`) | Secret key used to sign and verify JWT authentication tokens. |
| `MULTICA_APP_URL` | `http://localhost:3000` | Canonical URL of the web application, used for email links and redirects (set to your public domain in production). |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |

## First run

1. Open http://<your-server>:3000 in your browser, enter your email address to register the first account, and retrieve the one-time verification code from backend container logs (`docker compose logs backend`).
2. For remote or production access, set FRONTEND_ORIGIN and MULTICA_APP_URL in .env to your public domain (e.g. https://<your-server>:3000).
3. To restrict user registration, configure ALLOWED_EMAILS or ALLOWED_EMAIL_DOMAINS in the backend environment.

## Pinned images

- `ghcr.io/multica-ai/multica-web:v0.7.2` (`sha256:0b4a3be703053269fe6c68a9e8a70b9248a2bfd69c85a484c0992eafa8e55f73`)
- `pgvector/pgvector:0.8.0-pg17` (`sha256:40b404964359299eefdd5f8518facf1886c562848cf4de13b6eaf91cb70c2b87`)
- `ghcr.io/multica-ai/multica-backend:v0.7.2` (`sha256:29a8c3c2d3ca90d87e43058dc7317765ec11cd44e9e63d46afa01a5d23146fae`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
