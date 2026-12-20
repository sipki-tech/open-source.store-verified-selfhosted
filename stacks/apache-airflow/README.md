# Apache Airflow

Apache Airflow runs data pipelines on your own infrastructure, an alternative to managed services like Astronomer Cloud.

- **Version verified:** `3.3.2`
- **Category:** Data Orchestration
- **Replaces:** Activeeon, Astronomer Cloud, AWS Step Functions, Control-M, Dagster Cloud, Prefect Cloud, Rundeck Enterprise, Stonebranch Universal Controller
- **License:** Apache-2.0
- **Peak RAM:** 2855 MB
- **Boot time:** 45s (pull: 404s)
- **Containers:** 8
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-10-23T20:03:23Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/apache-airflow#install
- **Upstream repo:** https://github.com/apache/airflow

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/apache-airflow#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial password for the default administrator account (airflow). |
| `AIRFLOW_BASE_URL` | `http://localhost:8080` | Public URL where Airflow is reached; change to your domain or reverse proxy address. |
| `FERNET_KEY` | generate (`base64-32`) | 32-byte url-safe base64 key used to encrypt connection passwords and sensitive metadata. |
| `JWT_SECRET` | generate (`hex32`) | Secret key for signing Airflow API JWT authentication tokens. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the PostgreSQL database user. |

## First run

1. Open http://<your-server>:8080 in your browser and sign in with username airflow and the generated ADMIN_PASSWORD.
2. Change the admin password right away in the UI, and if accessing through a reverse proxy or public domain, set AIRFLOW_BASE_URL in .env to that public URL.
3. Place your workflow DAG Python files in the ./dags directory next to compose.yml.

## Pinned images

- `postgres:16-alpine` (`sha256:f4610795587492cd4fb887c2dc3de301b813278bb6f616992061141b5f15ac36`)
- `apache/airflow:3.3.2` (`sha256:e9982ad3f49a60418622e1baf80c34b0daf3fa5091a336cb5ee61f0cdd189371`)
- `apache/airflow:3.3.2` (`sha256:e9982ad3f49a60418622e1baf80c34b0daf3fa5091a336cb5ee61f0cdd189371`)
- `redis:7.2-alpine` (`sha256:f8548b29a1f1cb358b5fcfec1e0126beab57ad15776c1e87623f865579f16c5a`)
- `apache/airflow:3.3.2` (`sha256:e9982ad3f49a60418622e1baf80c34b0daf3fa5091a336cb5ee61f0cdd189371`)
- `apache/airflow:3.3.2` (`sha256:e9982ad3f49a60418622e1baf80c34b0daf3fa5091a336cb5ee61f0cdd189371`)
- `apache/airflow:3.3.2` (`sha256:e9982ad3f49a60418622e1baf80c34b0daf3fa5091a336cb5ee61f0cdd189371`)
- `apache/airflow:3.3.2` (`sha256:e9982ad3f49a60418622e1baf80c34b0daf3fa5091a336cb5ee61f0cdd189371`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
