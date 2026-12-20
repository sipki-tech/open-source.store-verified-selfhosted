# Prefect

Prefect is an open-source workflow framework for data pipelines in Python, an alternative to rigid DAG frameworks, with automated retries.

- **Version verified:** `3.9.1`
- **Category:** Data Orchestration
- **Replaces:** Activeeon, Astronomer Cloud, AWS Step Functions, Control-M, Dagster Cloud, Prefect Cloud, Rundeck Enterprise, Stonebranch Universal Controller
- **License:** Apache-2.0
- **Peak RAM:** 1515 MB
- **Boot time:** 6s (pull: 54s)
- **Containers:** 2
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-01T08:05:19Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/prefect#install
- **Upstream repo:** https://github.com/PrefectHQ/prefect

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/prefect#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `4200`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `PREFECT_SERVER_API_AUTH_STRING` | generate (`password`) | Password for HTTP Basic Authentication to the Prefect API and UI (username: admin). |
| `PREFECT_UI_API_URL` | `http://localhost:4200/api` | Public API URL used by the web UI in the browser; set this to your server's public URL. |

## First run

1. Open http://<your-server>:4200 and authenticate using username admin and the generated password from PREFECT_SERVER_API_AUTH_STRING in .env.
2. Set PREFECT_UI_API_URL in .env to your public API URL (e.g. http://<your-server>:4200/api) so the browser UI can connect to the server.
3. Configure your local client with: prefect config set PREFECT_API_URL="http://<your-server>:4200/api" && prefect config set PREFECT_API_AUTH_STRING="admin:<password>"

## Pinned images

- `prefecthq/prefect:3.9.1-python3.12` (`sha256:affb0ef57af6237c9f37d4e3e37cdf5501b69fd61720649b0ccc17978a14ae69`)
- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
