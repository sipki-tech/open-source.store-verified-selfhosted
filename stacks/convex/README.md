# Convex

Convex is a source-available reactive database and backend runtime, an alternative to Supabase, with end-to-end TypeScript functions and live WebSocket queries.

- **Version verified:** `precompiled-2026-10-22-1447815`
- **Category:** Backend-as-a-Service
- **Replaces:** AppWrite, Fauna, Firebase, MongoDB, Supabase
- **License:** FSL-1.1-ALv2
- **Peak RAM:** 1488 MB
- **Boot time:** 6s (pull: 48s)
- **Containers:** 2
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-02T02:20:15Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/convex#install
- **Upstream repo:** https://github.com/get-convex/convex-backend

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/convex#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3210`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CONVEX_CLOUD_ORIGIN` | `http://localhost:3210` | Public URL where the Convex backend API is reachable. |
| `CONVEX_SITE_ORIGIN` | `http://localhost:3211` | Public URL for Convex HTTP actions site proxy. |
| `INSTANCE_NAME` | `convex-self-hosted` | Identifier name for this self-hosted Convex deployment. |
| `INSTANCE_SECRET` | generate (`hex64`) | 64-character secret key used to authenticate instances and issue admin keys. |
| `NEXT_PUBLIC_DEPLOYMENT_URL` | `http://localhost:3210` | Public backend URL accessed by the web dashboard in the browser. |

## First run

1. Configure CONVEX_CLOUD_ORIGIN (http://<your-server>:3210), CONVEX_SITE_ORIGIN (http://<your-server>:3211), and NEXT_PUBLIC_DEPLOYMENT_URL in .env with your public domain or server IP, then run `docker compose up -d`.
2. Generate an admin deployment key by running: docker compose exec backend ./generate_admin_key.sh
3. Open the web dashboard at http://<your-server>:6791 and paste your backend URL (http://<your-server>:3210) and the generated admin key to manage your deployment.

## Pinned images

- `ghcr.io/convex/convex-backend:1447815c8c697c55a35ab0fff64aa7580ca01cc8` (`sha256:d52c213b4c24b49f5b60bd2ca4eec66f164e137e37c5237e924da2489ce357a1`)
- `ghcr.io/convex/convex-dashboard:1447815c8c697c55a35ab0fff64aa7580ca01cc8` (`sha256:20a5e507c559af44877d85787c13d15405374b19b198e95aac91da202fc23dae`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
