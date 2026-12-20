# Laminar

Laminar is an open-source, self-hosted LLMOps observability platform providing OpenTelemetry tracing, evaluations, and loop detection for AI agents.

- **Version verified:** `0.3.3`
- **Category:** LLMOps & Evaluation
- **Replaces:** LangChain, Pinecone
- **License:** Apache-2.0
- **Peak RAM:** 724 MB
- **Boot time:** 35s (pull: 187s)
- **Containers:** 5
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-03T07:44:30Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/laminar#install
- **Upstream repo:** https://github.com/lmnr-ai/lmnr

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/laminar#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `5667`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `AEAD_SECRET_KEY` | generate (`hex64`) | 32-byte (64 hex characters) AEAD encryption key for sensitive credentials. |
| `CLICKHOUSE_PASSWORD` | generate (`password`) | Password for ClickHouse user. |
| `CLICKHOUSE_USER` | `ch_user` | Default user for ClickHouse analytics store. |
| `NEXTAUTH_SECRET` | generate (`hex32`) | Secret key used to encrypt and sign authentication sessions and tokens. |
| `NEXTAUTH_URL` | `http://localhost:5667` | Canonical URL where the frontend web UI is reached. Set to your public domain in production. |
| `NEXT_PUBLIC_URL` | `http://localhost:5667` | Public URL for links and redirects. Set to your public domain in production. |
| `POSTGRES_DB` | `postgres` | Database name for PostgreSQL. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for PostgreSQL database. |
| `POSTGRES_USER` | `postgres` | Username for PostgreSQL database. |
| `SHARED_SECRET_TOKEN` | generate (`hex32`) | Shared secret token between frontend and backend services. |

## First run

1. Ports 5667 (web UI), 8000 (HTTP SDK/evaluations), and 8001 (gRPC OTLP) are bound to 127.0.0.1 because passwordless local-email login is enabled and port 8000 serves unauthenticated internal /api/v1/* routes. Access the UI at http://localhost:5667 (or http://<your-server>:5667) via an SSH tunnel (e.g. ssh -L 5667:127.0.0.1:5667 user@your-server) or behind an authenticating reverse proxy that blocks external access to /api/v1/* on port 8000.
2. To secure sign-in on a public server, configure an OAuth provider in the frontend environment (e.g. AUTH_GITHUB_ID/AUTH_GITHUB_SECRET, AUTH_GOOGLE_ID/AUTH_GOOGLE_SECRET, Okta, Keycloak, or Entra ID) and set NEXTAUTH_URL and NEXT_PUBLIC_URL to your public domain in .env, which disables passwordless local-email login.
3. Connect Laminar SDK clients using your project API key with httpPort 8000 for HTTP evaluations and REST ingestion (e.g. baseUrl http://localhost:8000) or grpcPort 8001 for OTLP traces.

## Pinned images

- `ghcr.io/lmnr-ai/app-server:v0.3.3` (`sha256:f98dade091979db2c2d24ce21dd30f9140aab9c4404afdff07a21f810dc30adf`)
- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `clickhouse/clickhouse-server:26.5` (`sha256:84d05b9c205e8de9d8e471fc8fbb3aaf0c07a8bec1bd57ac3a4a4ac2399abe38`)
- `quickwit/quickwit:v0.9.1` (`sha256:3e0f079eb57dd5563f36a457e9a7a2963ff882316d6c77e3180ac3c59767a68f`)
- `ghcr.io/lmnr-ai/frontend:v0.3.3` (`sha256:4b2b1b1b708b365a7c57cd4b22d6d3a6b6bb31db47c5b8bdb8a39cfbfc55374f`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
