# Athens Research

Athens Research is an open-source, local-first alternative to Roam Research that stores bidirectional notes on your desktop in an offline graph database.

- **Version verified:** `2.0.0`
- **Category:** Personal Knowledge Management (PKM)
- **Replaces:** Dynalist, Reflect, RemNote, Roam Research, Tana, WorkFlowy
- **License:** MIT
- **Peak RAM:** 2901 MB
- **Boot time:** 12s (pull: 124s)
- **Containers:** 3
- **Checks passed:** 12/12 (security findings: 0)
- **Verified on:** `2026-11-02T23:35:25Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/athens#install
- **Upstream repo:** https://github.com/athensresearch/athens

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/athens#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ATHENS_PASSWORD` | generate (`password`) | Server password required by Athens clients to join and sync the collaborative graph. |

## First run

1. Open http://<your-server> in your browser or connect using the Athens desktop app via DB Picker → Join.
2. Enter http://<your-server> as the remote address and use the generated ATHENS_PASSWORD to join the collaborative graph.

## Pinned images

- `ghcr.io/athensresearch/athens:v2.0.0` (`sha256:3f287459871210a60ffade81d5aad277005dc49b4b2b6c9cd823583161c23d18`)
- `ghcr.io/athensresearch/nginx:v2.0.0` (`sha256:04b6ba2bc355e816f13c6038c846c04d387d50bc866d29621a82407a880fcae2`)
- `fluree/ledger:1.0.0-beta17` (`sha256:c7073720fd4be432d8e3ffbc59417a92b2d69464eed41ce24b2e54dc06502ed1`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
