# Cube

Cube is an open-source headless semantic layer with pre-aggregations and caching that accelerates warehouse analytics and unifies metric definitions.

- **Version verified:** `1.6.75`
- **Category:** Business Intelligence & BI
- **Replaces:** —
- **License:** Apache-2.0
- **Peak RAM:** 1419 MB
- **Boot time:** 10s (pull: 115s)
- **Containers:** 2
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-10-23T17:02:35Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/cube#install
- **Upstream repo:** https://github.com/cube-js/cube

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/cube#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `4000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CUBEJS_API_SECRET` | generate (`hex64`) | Secret key used for signing Cube JWT tokens and API requests. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database. |

## First run

1. The Cube API is listening at http://<your-server>:4000 with development mode disabled. Put an HTTPS reverse proxy in front of port 4000; do not send tokens over plain http.
2. The bundled PostgreSQL database (`cubedb`) is empty. Update the `CUBEJS_DB_*` environment variables in `compose.yml` to point to your existing data warehouse or database.
3. Put `.yml` cube schema files in `./model` and restart the container (`docker compose restart cube`). Sign API requests with a JWT using the generated `CUBEJS_API_SECRET` and pass it in the Authorization header to `/cubejs-api/v1/load`.

## Pinned images

- `postgres:16-alpine` (`sha256:f4610795587492cd4fb887c2dc3de301b813278bb6f616992061141b5f15ac36`)
- `cubejs/cube:v1.6.75` (`sha256:7c864ee50d13195a8be98f0510b1f6dd694b43860d598e425073d98f5608f27d`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
