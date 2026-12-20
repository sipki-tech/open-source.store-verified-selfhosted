# Excalidraw

Excalidraw is an open-source virtual whiteboard for sketching architecture diagrams and wireframes with an open JSON format and real-time collaboration.

- **Version verified:** `master-2026-05-06`
- **Category:** Prototyping & Wireframing
- **Replaces:** Balsamiq Wireframes
- **License:** MIT
- **Peak RAM:** 1284 MB
- **Boot time:** 0s (pull: 86s)
- **Containers:** 1
- **Checks passed:** 11/11 (security findings: 0)
- **Verified on:** `2026-11-01T19:10:27Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/excalidraw#install
- **Upstream repo:** https://github.com/excalidraw/excalidraw

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## First run

1. Open http://<your-server>:3000 in your browser. On a fresh install, Excalidraw opens an empty whiteboard canvas ready for drawing; serve over HTTPS behind a reverse proxy to enable the File System Access API and clipboard integration in modern browsers.
2. Drawings, scenes, and custom libraries are stored locally in your browser (IndexedDB and localStorage); no data is sent to or saved on the server.
3. Save or export your work to .excalidraw JSON files, PNG images, or SVG vector graphics from the canvas menu in the upper-left corner.

## Pinned images

- `excalidraw/excalidraw@sha256:f7ee194addd607bf831d2af0f0a34463dd4225e426cf35199ef0b12a803398e9` (`sha256:f7ee194addd607bf831d2af0f0a34463dd4225e426cf35199ef0b12a803398e9`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
