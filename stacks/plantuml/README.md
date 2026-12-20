# PlantUML

PlantUML is an alternative to visual tools like Lucidchart, with diagrams as code, compiling version-controlled technical schematics inside developer pipelines.

- **Version verified:** `1.2026.9`
- **Category:** Diagramming & Flowcharts
- **Replaces:** Cacoo, Creately, Gliffy, Lucidchart, OmniGraffle, SmartDraw, Microsoft Visio, Whimsical
- **License:** LGPL-3.0
- **Peak RAM:** 1583 MB
- **Boot time:** 3s (pull: 274s)
- **Containers:** 1
- **Checks passed:** 15/15 (security findings: 0)
- **Verified on:** `2026-11-01T07:51:42Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/plantuml#install
- **Upstream repo:** https://github.com/plantuml/plantuml

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## First run

1. Open http://<your-server>:8080 in your browser; the root URL redirects to /uml/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000 to display the web editor preloaded with a sample sequence diagram.
2. Edit or replace the diagram text in the left pane and preview the rendered SVG, PNG, or ASCII output on the right.
3. Use the HTTP endpoints (e.g. /svg/<encoded>, /png/<encoded>, /txt/<encoded>) to embed dynamic diagrams in documentation or IDE integrations.

## Pinned images

- `plantuml/plantuml-server:jetty-v1.2026.9` (`sha256:065c66adc6728ba6dd353a29d4ada73f8358b68549a0f710c4bf46b43c103618`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
