# Milvus

Milvus is an open-source distributed vector database, an alternative to Pinecone, with GPU-accelerated indexing, hybrid search, and decoupled cloud-scaling.

- **Version verified:** `3.0.5`
- **Category:** Vector Databases
- **Replaces:** Elasticsearch Vector, Kdb+, Pinecone, Qdrant Cloud, SingleStore, Vespa Cloud, Milvus Zilliz
- **License:** Apache-2.0
- **Peak RAM:** 463 MB
- **Boot time:** 7s (pull: 256s)
- **Containers:** 4
- **Checks passed:** 15/15 (security findings: 0)
- **Verified on:** `2026-11-01T03:54:23Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/milvus#install
- **Upstream repo:** https://github.com/milvus-io/milvus

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/milvus#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `19530`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `MINIO_ACCESS_KEY` | generate (`hex32`) | Access key for the bundled MinIO storage service. |
| `MINIO_SECRET_KEY` | generate (`password`) | Secret key for the bundled MinIO storage service. |

## First run

1. Milvus starts with an empty vector database and listens on http://127.0.0.1:19530 (health check at /v1/vector/collections).
2. Because Milvus has no authentication enabled by default, port 19530 is bound to 127.0.0.1. Access it from outside <your-server> through an SSH tunnel (ssh -L 19530:127.0.0.1:19530 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it; if exposed on a public port, firewall it to trusted application IPs to prevent unauthorized data access.
3. Connect using the Milvus SDK (e.g. pymilvus MilvusClient(uri="http://127.0.0.1:19530")) or RESTful API v2 endpoints under /v2/vectordb/*; for multi-user access control, enable authorization in milvus.yaml before exposing to untrusted networks.

## Pinned images

- `milvusdb/milvus:v3.0.5` (`sha256:b9b79b4a284b41cd12d60abc418310f84621fa4c977d409b38f501519a7ccf8a`)
- `milvusdb/milvus:v3.0.5` (`sha256:b9b79b4a284b41cd12d60abc418310f84621fa4c977d409b38f501519a7ccf8a`)
- `quay.io/coreos/etcd:v3.5.25` (`sha256:52f17f7e56e4f7239f0320dbfcbcc24721163d7d78ae710b466af3254ccf6366`)
- `milvusdb/minio:RELEASE.2024-12-18T13-15-44Z` (`sha256:1dce27c494a16bae114774f1cec295493f3613142713130c2d22dd5696be6ad3`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
