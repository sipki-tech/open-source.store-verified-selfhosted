# Qdrant

Qdrant is an open-source Rust vector database, an alternative to Pinecone, with self-hosted high-throughput retrieval, on-disk quantization, and filtering.

- **Version verified:** `1.20.0`
- **Category:** Vector Databases
- **Replaces:** Elasticsearch Vector, Pinecone, Qdrant Cloud, Vespa Cloud, Weaviate Cloud, Milvus Zilliz
- **License:** Apache-2.0
- **Peak RAM:** 245 MB
- **Boot time:** 0s (pull: 62s)
- **Containers:** 1
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-02T00:51:43Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/qdrant#install
- **Upstream repo:** https://github.com/qdrant/qdrant

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/qdrant#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `6333`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `QDRANT_API_KEY` | generate (`hex32`) | API key for authenticating REST and gRPC requests to Qdrant. |

## First run

1. Qdrant starts with an empty vector database and listens on http://127.0.0.1:6333 (REST API and web UI at /dashboard) and port 6334 (gRPC API). Ports are bound to 127.0.0.1: access from outside <your-server> via an SSH tunnel (ssh -L 6333:127.0.0.1:6333 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. Authenticate API requests using the generated QDRANT_API_KEY from .env via the 'api-key: <key>' header or 'Authorization: Bearer <key>'.
3. Access the web dashboard at http://127.0.0.1:6333/dashboard or connect using official client libraries (Python, TypeScript, Go, Rust, Java, C#) to create collections and query vectors.

## Pinned images

- `qdrant/qdrant:v1.20.0` (`sha256:9bfc89f9914fc14876a88c05270685921a55b8877b254a98bcc1cc2f0a424cd2`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
