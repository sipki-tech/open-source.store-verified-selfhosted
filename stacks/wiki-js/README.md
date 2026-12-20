# Wiki.js

Wiki.js is an alternative to Confluence, with a self-hosted team wiki featuring Git storage sync, multiple editor engines, and database control on your servers.

- **Version verified:** `3.0.1`
- **Category:** Team Wikis & Knowledge
- **Replaces:** Archbee, Confluence, Document360, GitBook, Guru, Kipwise, Notion, Slite
- **License:** AGPL-3.0
- **Peak RAM:** 1621 MB
- **Boot time:** 9s (pull: 101s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 4)
- **Verified on:** `2026-11-01T23:39:39Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/wiki-js#install
- **Upstream repo:** https://github.com/Requarks/wiki

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/wiki-js#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_EMAIL` | `admin@example.com` | Email address of the initial administrator account created at startup. |
| `ADMIN_PASSWORD` | generate (`password`) | Password of the initial administrator account created at startup. |
| `DB_PASS` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Open http://<your-server> and sign in with the administrator email (admin@example.com) and the password set in ADMIN_PASSWORD in your .env file.
2. Change the administrator email and password if needed under Administration → Users.
3. Under Administration → Security, enable Trust X-Forwarded-* Proxy Headers if running behind a reverse proxy.

## Pinned images

- `postgres:17-alpine` (`sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b`)
- `ghcr.io/requarks/wiki:3.0.1` (`sha256:6e9987cc7f0f583f73591fbdf318fe94c6ba76616913e6c8f833b7a1960cd31d`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
