# Langfuse

Langfuse is an open-source LLM observability platform and LangSmith alternative that delivers fast trace ingestion and self-hosted ClickHouse analytics.

- **Version verified:** `4.72.0`
- **Category:** LLMOps & Evaluation
- **Replaces:** Arize AI, Braintrust, DeepEval Pro, Helicone Pro, HoneyHive, LangSmith, Portkey, Vellum
- **License:** MIT
- **Peak RAM:** 3333 MB
- **Boot time:** 17s (pull: 148s)
- **Containers:** 6
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-02T00:54:47Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/langfuse#install
- **Upstream repo:** https://github.com/langfuse/langfuse

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/langfuse#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CLICKHOUSE_PASSWORD` | generate (`password`) | Password for the ClickHouse analytics database. |
| `ENCRYPTION_KEY` | generate (`hex64`) | 64-character hex key used to encrypt sensitive application data. |
| `LANGFUSE_INIT_PROJECT_PUBLIC_KEY` | `pk-lf-oss-verify-project-key` | Public API key for the initial project. |
| `LANGFUSE_INIT_PROJECT_SECRET_KEY` | generate (`password`) | Secret API key for the initial project. |
| `LANGFUSE_INIT_USER_EMAIL` | `admin@example.com` | Email address for the initial administrator user. |
| `LANGFUSE_INIT_USER_PASSWORD` | generate (`password`) | Password for the initial administrator user. |
| `MINIO_ROOT_PASSWORD` | generate (`password`) | Root password for the bundled MinIO S3 object storage. |
| `NEXTAUTH_SECRET` | generate (`hex32`) | Secret used to sign session cookies. |
| `NEXTAUTH_URL` | `http://localhost:3000` | Public URL of the Langfuse application; update to your domain in production. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database. |
| `REDIS_AUTH` | generate (`password`) | Authentication password for the Redis cache. |
| `SALT` | generate (`hex32`) | Salt used to hash API keys securely. |

## First run

1. Open http://<your-server>:3000 and sign in with the initial admin email from .env (admin@example.com) and the generated LANGFUSE_INIT_USER_PASSWORD.
2. Set NEXTAUTH_URL in .env to your public URL (e.g. https://langfuse.example.com) so links, session cookies, and redirects work correctly.
3. Public signup is disabled by default (AUTH_DISABLE_SIGNUP: "true"). Initial project API keys (LANGFUSE_INIT_PROJECT_PUBLIC_KEY / LANGFUSE_INIT_PROJECT_SECRET_KEY) can be rotated under Project Settings → API Keys.

## Pinned images

- `redis:7-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)
- `postgres:17-alpine` (`sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b`)
- `docker.langfuse.com/langfuse/langfuse:4.72.0` (`sha256:c311fd9db4b69f6514fdcb1b86a2a105d5a4ed51fbf0ded033ff2722459c804a`)
- `docker.langfuse.com/langfuse/langfuse-worker:4.72.0` (`sha256:aa1724b989a00f1e4ca9930709202489c73deaaf2f1116bbd3d71c77edb8fedb`)
- `clickhouse/clickhouse-server:25.12` (`sha256:8a790dd3468db22b1d4e7b18a176f378ff5ff6053b9c48dd4ea1fa71a24c5ba6`)
- `cgr.dev/chainguard/minio@sha256:0a01100085e30fb08d2f39e39c9f5c9d83a95707f220b007d813b690cd41622d` (`sha256:0a01100085e30fb08d2f39e39c9f5c9d83a95707f220b007d813b690cd41622d`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
