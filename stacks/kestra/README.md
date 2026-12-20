# Kestra

Kestra is an alternative to cloud orchestration like Prefect Cloud: a self-hosted, visual platform that runs declarative YAML workflows in your private network.

- **Version verified:** `2.0.8`
- **Category:** Data Orchestration
- **Replaces:** Activeeon, Astronomer Cloud, AWS Step Functions, Control-M, Dagster Cloud, Prefect Cloud, Rundeck Enterprise, Stonebranch Universal Controller, Workato
- **License:** Apache-2.0
- **Peak RAM:** 2064 MB
- **Boot time:** 12s (pull: 150s)
- **Containers:** 2
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-02T01:48:29Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/kestra#install
- **Upstream repo:** https://github.com/kestra-io/kestra

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/kestra#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_EMAIL` | `admin@example.com` | Administrator email address used for Kestra web UI and API authentication. |
| `ADMIN_PASSWORD` | generate (`password`) | Administrator password for Kestra web UI and API authentication. |
| `KESTRA_ENCRYPTION_SECRET_KEY` | generate (`base64-32`) | Base64-encoded 32-byte key used to encrypt secrets and sign CSRF tokens. |
| `KESTRA_URL` | `http://localhost:8080` | Public URL where Kestra is accessed; set to your domain or public IP in production. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |

## First run

1. Open http://<your-server>:8080 and sign in with the administrator email and password from your .env file.
2. Set KESTRA_URL in your .env file to your public domain or IP address before running in production.
3. Navigate to Flows to create, monitor, and manage your orchestration workflows.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `kestra/kestra:v2.0.8-slim` (`sha256:d7bb1af55f4b5730247e5c8c852e2c912ccd36a58c7846ac96d2d749295ba365`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
