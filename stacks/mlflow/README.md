# MLflow

MLflow is an alternative to Weights & Biases, with a self-hosted platform for ML experiment tracking, model registry governance, and agent observability.

- **Version verified:** `3.17.2`
- **Category:** ML Experiment Tracking
- **Replaces:** ClearML Pro, Comet ML, DataRobot, Domino Data Lab, Neptune.ai, Valohai, Verta AI, Weights & Biases
- **License:** Apache-2.0
- **Peak RAM:** 2577 MB
- **Boot time:** 13s (pull: 369s)
- **Containers:** 4
- **Checks passed:** 15/15 (security findings: 0)
- **Verified on:** `2026-11-01T04:09:10Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/mlflow#install
- **Upstream repo:** https://github.com/mlflow/mlflow

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/mlflow#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `5000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `AWS_ACCESS_KEY_ID` | generate (`hex32`) | Access key for the internal RustFS artifact storage. |
| `AWS_SECRET_ACCESS_KEY` | generate (`hex64`) | Secret key for the internal RustFS artifact storage. |
| `MLFLOW_SERVER_ALLOWED_HOSTS` | `localhost,127.0.0.1,localhost:5000,127.0.0.1:5000` | Allowed hostnames for the MLflow server (comma-separated); set your public domain or reverse proxy hostname when accessing remotely. |
| `MLFLOW_TRACKING_URI` | `http://localhost:5000` | Public URL where the MLflow tracking server is reached; set to your public domain or reverse proxy URL. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database. |

## First run

1. MLflow provides no native authentication by default and starts with an empty default experiment. Port 5000 is bound to 127.0.0.1: reach the tracking UI at http://127.0.0.1:5000 from outside <your-server> through an SSH tunnel (ssh -L 5000:127.0.0.1:5000 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. If exposing MLflow behind a reverse proxy or accessing by domain name, configure MLFLOW_SERVER_ALLOWED_HOSTS in .env with your public domain (e.g. mlflow.example.com) to satisfy MLflow 3.x host allow-list validation.
3. Point your MLflow tracking client to your server (export MLFLOW_TRACKING_URI=http://127.0.0.1:5000 or your authenticated reverse proxy URL) to log runs, parameters, metrics, and models using mlflow.start_run().

## Pinned images

- `rustfs/rustfs:1.0.0-alpha.83` (`sha256:1cfa82fb394a7c6a4ffc24f5333b52afee608d258503f94b37fcce5cc965c896`)
- `amazon/aws-cli:2.33.25` (`sha256:5b5e45b2dd31d950a08450df8ac276314b8e5104ce86dd415f52ebf40efcf7f0`)
- `ghcr.io/mlflow/mlflow:v3.17.2-full` (`sha256:f922dce73c12026ce7e6b8e3e0740a657db3162910d4368f67dddc86af8b3d10`)
- `postgres:15` (`sha256:40e8c839f86c404f9bd1c456bb83f11b205f2cd95d753b34c2d074e89ecee786`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
