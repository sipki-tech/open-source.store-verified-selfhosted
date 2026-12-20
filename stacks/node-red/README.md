# Node-RED

Node-RED is an alternative to cloud services like IFTTT, with self-hosted visual automation that runs event-driven flows locally.

- **Version verified:** `5.0.9`
- **Category:** Workflow Automation
- **Replaces:** IFTTT, Make, Workato, Zapier
- **License:** Apache-2.0
- **Peak RAM:** 354 MB
- **Boot time:** 4s (pull: 46s)
- **Containers:** 1
- **Checks passed:** 14/14 (security findings: 0)
- **Verified on:** `2026-11-01T04:41:09Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/node-red#install
- **Upstream repo:** https://github.com/node-red/node-red

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/node-red#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `1880`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `TZ` | `UTC` | Timezone for Node-RED scheduling and timestamps. |

## First run

1. Node-RED listens locally on 127.0.0.1:1880 without authentication. Because the flow editor allows running arbitrary code (via Function and Exec nodes), port 1880 is bound to 127.0.0.1: access it from outside <your-server> through an SSH tunnel (ssh -L 1880:127.0.0.1:1880 user@<your-server>) or place an authenticating reverse proxy with TLS in front of it.
2. On a fresh install, open http://localhost:1880 (via the SSH tunnel) to see the empty visual flow canvas and the node palette ready for building automations.
3. To secure the editor with a password instead of or in addition to a reverse proxy, configure adminAuth in /data/settings.js in the node-red-data volume using a bcrypt hash generated with node-red-admin hash-pw.

## Pinned images

- `nodered/node-red:5.0.9` (`sha256:2ccd38b4066648bd5e17430c50a2f8102c566a82fd4f2fc5c342e61664d6896f`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
