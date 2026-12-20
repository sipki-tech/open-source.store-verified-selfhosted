# Weaviate

Weaviate is an open-source Go vector database and an alternative to Pinecone, with self-hosted hybrid search, in-VPC data privacy, and unified document storage.

- **Version verified:** `1.40.3`
- **Category:** Vector Databases
- **Replaces:** Elasticsearch Vector, Pinecone, Vespa Cloud, Weaviate Cloud
- **License:** BSD-3-Clause
- **Peak RAM:** 280 MB
- **Boot time:** 3s (pull: 200s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T15:48:03Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/weaviate#install
- **Upstream repo:** https://github.com/weaviate/weaviate

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/weaviate#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `WEAVIATE_API_KEY` | generate (`hex32`) | API key for authenticating admin requests to Weaviate. |

## First run

1. Weaviate starts with an empty database and listens on http://127.0.0.1:8080 (REST API) and port 50051 (gRPC API). Ports are bound to 127.0.0.1: access from outside <your-server> via an SSH tunnel (ssh -L 8080:127.0.0.1:8080 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. Authenticate API requests using the generated WEAVIATE_API_KEY from .env in the Authorization: Bearer <key> header (or as the apiKey parameter in Weaviate client libraries).
3. Connect using any official Weaviate client (Python, TypeScript, Go, Java) pointing to http://127.0.0.1:8080 or your reverse proxy domain to create collections and insert objects.

## Pinned images

- `semitechnologies/weaviate:1.40.3` (`sha256:e96e2e04ee6f401a8dcdf89adb80b610516e1491a33769dfed6d1318801e1129`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
