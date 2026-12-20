# Langflow

Langflow is an open-source visual agent builder and self-hosted alternative to OpenAI Assistants API that keeps AI workflows on your own infrastructure.

- **Version verified:** `1.13.0`
- **Category:** AI Agents & Assistants
- **Replaces:** OpenAI Assistants API
- **License:** MIT
- **Peak RAM:** 2612 MB
- **Boot time:** 16s (pull: 138s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 2)
- **Verified on:** `2026-11-01T03:03:13Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/langflow#install
- **Upstream repo:** https://github.com/langflow-ai/langflow

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/langflow#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `7860`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `LANGFLOW_SUPERUSER` | `admin` | Username of the initial administrator account. |
| `LANGFLOW_SUPERUSER_PASSWORD` | generate (`password`) | Password of the initial administrator account. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Open http://<your-server>:7860 in your browser and sign in with username admin and the generated LANGFLOW_SUPERUSER_PASSWORD from .env.
2. Change the administrator password immediately under Settings → General → Password.
3. Plain HTTP on :7860 sends the login unencrypted, put a TLS reverse proxy in front, and OAuth connections need the public HTTPS URL.

## Pinned images

- `langflowai/langflow:1.13.0` (`sha256:ff2716e017f4a4bbb9e83556bf66c3d5d70a1d3eb7cffd893312600ba84e303f`)
- `postgres:16-trixie` (`sha256:1beaa3084eee2676f20a9cd9928f0bf2c5bf674f8e49f81017912183d377c61c`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
