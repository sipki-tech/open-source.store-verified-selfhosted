# FerretDB

FerretDB is an open-source proxy that runs MongoDB workloads on PostgreSQL, eliminating dedicated document database bills without changing client drivers.

- **Version verified:** `2.7.0`
- **Category:** Managed Databases
- **Replaces:** MongoDB Atlas
- **License:** Apache-2.0
- **Peak RAM:** 478 MB
- **Boot time:** 7s (pull: 72s)
- **Containers:** 2
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-02T04:26:46Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/ferretdb#install
- **Upstream repo:** https://github.com/FerretDB/FerretDB

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/ferretdb#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8088`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `POSTGRES_DB` | `postgres` | PostgreSQL database name with DocumentDB extension pre-installed. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |
| `POSTGRES_USER` | `ferretdb` | Username for the PostgreSQL database user. |

## First run

1. Verify FerretDB is running by checking the readiness probe at http://127.0.0.1:8088/debug/readyz or Prometheus metrics at http://127.0.0.1:8088/debug/metrics on <your-server>; FerretDB and PostgreSQL have no built-in web login and are bound to 127.0.0.1 for security.
2. Connect MongoDB client applications, mongosh, or GUI tools locally via mongodb://${POSTGRES_USER}:${POSTGRES_PASSWORD}@127.0.0.1:27017/postgres; from outside <your-server>, connect through an SSH tunnel (ssh -L 27017:127.0.0.1:27017 -L 8088:127.0.0.1:8088 user@<your-server>) or an authenticating TLS reverse proxy.
3. Underlying document data is persisted in the ferretdb-postgres-data named volume managed by PostgreSQL with the DocumentDB extension; back up this volume or the PostgreSQL database with pg_dump for disaster recovery.

## Pinned images

- `ghcr.io/ferretdb/postgres-documentdb:17-0.107.0-ferretdb-2.7.0` (`sha256:2386795ec2aa7ae559304361979f1dc5708d383ee9020ae63dadc2940dfe58f7`)
- `ghcr.io/ferretdb/ferretdb:2.7.0` (`sha256:5706414241eb84f0515512c37b46db0f1b1eac9e5ceb7e4c2523211c184b1985`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
