# Draw.io

Draw.io is an open-source diagramming tool, an alternative to Lucidchart and Visio, with a client-side editor that saves to your own storage.

- **Version verified:** `32.6.9`
- **Category:** Diagramming & Flowcharts
- **Replaces:** Cacoo, Creately, Gliffy, Lucidchart, OmniGraffle, SmartDraw, Microsoft Visio, Whimsical
- **License:** Apache-2.0
- **Peak RAM:** 1595 MB
- **Boot time:** 3s (pull: 45s)
- **Containers:** 1
- **Checks passed:** 11/11 (security findings: 0)
- **Verified on:** `2026-11-02T07:45:51Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/draw-io#install
- **Upstream repo:** https://github.com/jgraph/drawio

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/draw-io#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DRAWIO_SERVER_URL` | `http://localhost:8080/` | Public URL where Draw.io is accessed, ending with a trailing slash. |

## First run

1. Open http://<your-server>:8080 in your browser to start creating diagrams immediately.
2. Set DRAWIO_SERVER_URL in .env to your public URL (with trailing slash) if hosting behind a reverse proxy or domain.
3. Diagrams are saved locally in the browser or exported to your device; no server-side user registration or database setup is needed.

## Pinned images

- `jgraph/drawio:32.6.9` (`sha256:77bf6d04657320efc972575327461b5e3acc04a123182faf907f13fc7d75200b`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
