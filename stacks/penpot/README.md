# Penpot

Penpot is an open-source UI/UX design and prototyping tool, an alternative to Figma, with web standards, native CSS Grid layouts, and self-hosted control.

- **Version verified:** `2.18.5`
- **Category:** UI/UX Design
- **Replaces:** Adobe XD, Axure RP, Figma, Framer, InVision Studio, Marvel, Sketch, UXPin
- **License:** MPL-2.0
- **Peak RAM:** 3098 MB
- **Boot time:** 6s (pull: 560s)
- **Containers:** 8
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T23:00:52Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/penpot#install
- **Upstream repo:** https://github.com/penpot/penpot

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/penpot#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `9001`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `PENPOT_PUBLIC_URI` | `http://localhost:9001` | Public URL people use to open Penpot; set it to your domain or server URL. |
| `PENPOT_SECRET_KEY` | generate (`hex64`) | Random key that signs sessions and tokens. |
| `PENPOT_VERSION` | `2.18.5` | Penpot image tag for all Penpot services. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Set PENPOT_PUBLIC_URI in .env to your domain or server URL (e.g. http://<your-server>:9001).
2. Open http://<your-server>:9001 and click 'Create account' to register your initial account; email verification is disabled for self-hosting.
3. Public registration stays open by default: add `disable-registration` to PENPOT_FLAGS in compose.yml after creating your accounts to close it. Put Penpot behind an HTTPS reverse proxy and remove `disable-secure-session-cookies` for production.

## Pinned images

- `axllent/mailpit:v1.33.0` (`sha256:9b3a463be15354c0f0eba91697d80e3e0d8a5623ef0e627cacc836bc17fd5231`)
- `postgres:15` (`sha256:40e8c839f86c404f9bd1c456bb83f11b205f2cd95d753b34c2d074e89ecee786`)
- `penpotapp/admin-console:2.18.5` (`sha256:5935b5adbf33eb7abaabfab657fe8f5d465cac08e62e340f932ddb35ce0f311f`)
- `penpotapp/exporter:2.18.5` (`sha256:8c341d6d40f234d33e4272f87c6f53fdde839546e4c758872cebf175bddb8c71`)
- `penpotapp/backend:2.18.5` (`sha256:20d2325ec8e00f4be5f65e543d5618b585598facff404cf06446e91b5ead9036`)
- `penpotapp/mcp:2.18.5` (`sha256:61fc7b2b727593670159966998fb197b2d282330ec7dbffc09a3e6374e0ce39d`)
- `penpotapp/frontend:2.18.5` (`sha256:9bc0c288985d2d18a2c3e7b849d8edda317e1bfd99ec6dd494e5bfdcfe411f06`)
- `valkey/valkey:8.1` (`sha256:8f836008e0986c36adf50da714c7060cf689dbb335f61fe077939d90fa650809`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
