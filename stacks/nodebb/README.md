# NodeBB

NodeBB is an open-source, real-time forum platform built on Node.js and WebSockets, offering a high-performance alternative to Discourse Cloud.

- **Version verified:** `4.16.7`
- **Category:** Forums & Communities
- **Replaces:** Circle, Discourse Cloud, Invision Community Forum, Mighty Networks, Reddit Communities, Vanilla Forums, vBulletin, XenForo
- **License:** GPL-3.0
- **Peak RAM:** 1627 MB
- **Boot time:** 23s (pull: 53s)
- **Containers:** 2
- **Checks passed:** 18/18 (security findings: 2)
- **Verified on:** `2026-11-01T04:52:34Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/nodebb#install
- **Upstream repo:** https://github.com/NodeBB/NodeBB

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/nodebb#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `4567`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Admin password for the initial administrator account. |
| `NODEBB_URL` | `http://localhost:4567` | Public URL of the forum (e.g. http://<your-server>:4567) used for links, redirects, and CORS. |

## First run

1. Set NODEBB_URL in .env to your public URL (e.g. http://<your-server>:4567) before starting.
2. Open http://<your-server>:4567 and sign in with username admin and the generated ADMIN_PASSWORD from .env, then change the password under your user profile.
3. To restrict public registration, go to Admin Control Panel (ACP) → Settings → User → Registration and set Registration Type to Invite Only or Admin Approval.

## Pinned images

- `ghcr.io/nodebb/nodebb:4.16.7` (`sha256:0f011ebeba66740a98254aaa7d10159c4bbcb1b3462913492bf1079644ad9dac`)
- `redis:8.10.1-alpine` (`sha256:ef216d85ec44f4fdf7c0e6df2d1757a4734ed32fbb278cabd3181b5a27353b79`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
