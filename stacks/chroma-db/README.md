# Chroma

Chroma is a self-hosted vector database and an alternative to cloud services like Weaviate Cloud, with in-process, sub-10ms search on local HNSW indexes.

- **Version verified:** `1.5.9`
- **Category:** Vector Databases
- **Replaces:** Weaviate Cloud, Milvus Zilliz
- **License:** Apache-2.0
- **Peak RAM:** 251 MB
- **Boot time:** 0s (pull: 25s)
- **Containers:** 1
- **Checks passed:** 15/15 (security findings: 0)
- **Verified on:** `2026-10-24T11:09:15Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/chroma-db#install
- **Upstream repo:** https://github.com/chroma-core/chroma

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## First run

1. Chroma is listening locally on 127.0.0.1:8000 without authentication. Verify the server is running with curl http://127.0.0.1:8000/api/v2/heartbeat.
2. Because Chroma 1.0+ has no native authentication, port 8000 is bound to 127.0.0.1. Access it from outside <your-server> through an SSH tunnel (e.g. ssh -L 8000:localhost:8000 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
3. Connect your application using the official client pointing to your local tunnel or authenticated proxy URL (e.g. in Python: chromadb.HttpClient(host='localhost', port=8000) or in JavaScript: new ChromaClient({ path: 'http://localhost:8000' })).

## Pinned images

- `chromadb/chroma:1.5.9` (`sha256:1e0b73a187a28757c572acba508c46f48c9e8b0acaf5c20e6d95cdedce1acdf6`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
