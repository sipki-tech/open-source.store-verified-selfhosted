# Rivet

Rivet is an open-source actor runtime, an alternative to Cloudflare Workers Durable Objects, with self-hosted stateful processes and per-actor SQLite storage.

- **Version verified:** `3.0.0`
- **Category:** AI Agents & Assistants
- **Replaces:** Cloudflare Workers
- **License:** Apache-2.0
- **Peak RAM:** 1252 MB
- **Boot time:** 0s (pull: 60s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T23:36:59Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/rivet#install
- **Upstream repo:** https://github.com/rivet-dev/rivet

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/rivet#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `6420`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `RIVET_ADMIN_TOKEN` | generate (`hex32`) | Admin authentication token for managing namespaces, node pools, and actors. |

## First run

1. The Rivet control plane is listening on http://<your-server>:6420 with Bearer token authentication.
2. Create the default node pool: curl -X PUT http://<your-server>:6420/pools/default?namespace=default -H 'Authorization: Bearer <your-admin-token>' -H 'Content-Type: application/json' -d '{}'
3. Connect your RivetKit worker nodes using endpoint http://default:<your-admin-token>@<your-server>:6420 or issue scoped JWT tokens via POST /auth/tokens.

## Pinned images

- `rivetdev/engine:3.0.0` (`sha256:5ae3c24275eeff87ad1962f4d66fcdb85786fc1397feeeb55afc2ca1f7ccf6f2`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
