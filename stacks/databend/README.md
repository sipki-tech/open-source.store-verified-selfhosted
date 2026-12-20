# Databend

According to the project, Databend is an open-core alternative to Snowflake that runs elastic SQL analytics and vector search on your own cloud object storage.

- **Version verified:** `1.2.881`
- **Category:** Managed Databases
- **Replaces:** BigQuery, RedShift, Snowflake
- **License:** Apache-2.0
- **Peak RAM:** 1356 MB
- **Boot time:** 6s (pull: 163s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T07:12:42Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/databend#install
- **Upstream repo:** https://github.com/datafuselabs/databend

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/databend#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `QUERY_DEFAULT_PASSWORD` | generate (`password`) | Password for the Databend default user. |
| `QUERY_DEFAULT_USER` | `databend` | Default username for Databend database authentication. |

## First run

1. Connect to the Databend HTTP API at http://<your-server>:8000 using HTTP Basic authentication with username 'databend' and the generated QUERY_DEFAULT_PASSWORD from .env.
2. Execute SQL queries by sending POST requests to http://<your-server>:8000/v1/query with JSON payload {"sql": "SELECT 1;"}, or connect with the BendSQL CLI tool.
3. For production use, place an authenticating reverse proxy with TLS in front of port 8000, create granular database users via SQL (CREATE USER), and configure cloud object storage (S3, GCS, Azure Blob, or MinIO) in your configuration.

## Pinned images

- `datafuselabs/databend:v1.2.881` (`sha256:847b20b0cfbadaa8dd87fc5c023db1d07042e9be6231dfc8303e75feefd94bf8`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
