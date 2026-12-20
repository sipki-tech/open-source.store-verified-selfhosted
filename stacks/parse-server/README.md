# Parse Server

Parse Server is an alternative to hosted BaaS platforms like Parse Cloud, with an open-source Node.js framework for databases, auth, and real-time APIs.

- **Version verified:** `9.10.7`
- **Category:** Backend-as-a-Service
- **Replaces:** Backendless, Kinvey, Parse Cloud
- **License:** Apache-2.0
- **Peak RAM:** 1554 MB
- **Boot time:** 9s (pull: 88s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T22:51:05Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/parse-server#install
- **Upstream repo:** https://github.com/parse-community/parse-server

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/parse-server#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `1337`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `PARSE_SERVER_APPLICATION_ID` | generate (`hex32`) | Application identifier for Parse Server clients. |
| `PARSE_SERVER_MAINTENANCE_KEY` | generate (`hex32`) | Maintenance key for low-level internal schema tasks. |
| `PARSE_SERVER_MASTER_KEY` | generate (`hex32`) | Master key that overrides ACL and security checks. |
| `PARSE_SERVER_URL` | `http://localhost:1337/parse` | Public URL of the Parse Server API; set this to your server's public URL. |

## First run

1. Set PARSE_SERVER_URL in .env to your public URL (e.g. http://<your-server>:1337/parse) and verify the API health at http://<your-server>:1337/parse/health.
2. Connect client SDKs using the PARSE_SERVER_APPLICATION_ID from .env; user signups and logins are handled through the /parse/users API.
3. Administrative operations and schema modifications require PARSE_SERVER_MASTER_KEY and are restricted to localhost (127.0.0.1) by default; manage them locally or over an SSH tunnel.

## Pinned images

- `parseplatform/parse-server:9.10.7` (`sha256:5ea340f64201caba5919f1969320636c9ede944e1cf6f70d6fbe5d4a700de2fa`)
- `mongo:8.0.20` (`sha256:098862b1339f031900ca66cf8fef799e616d6324fa41b9a263f2ec899552c1ef`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
