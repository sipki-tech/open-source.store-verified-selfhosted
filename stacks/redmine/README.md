# Redmine

Redmine is an open-source project tracker, an alternative to Jira, with built-in time tracking and multi-project management.

- **Version verified:** `7.0.2`
- **Category:** Issue & Bug Tracking
- **Replaces:** Assembla, Axosoft, Backlog, DevTrack, Jira, Linear, Shortcut, YouTrack
- **License:** GPL-2.0
- **Peak RAM:** 1528 MB
- **Boot time:** 9s (pull: 183s)
- **Containers:** 2
- **Checks passed:** 21/21 (security findings: 4)
- **Verified on:** `2026-11-03T00:48:48Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/redmine#install
- **Upstream repo:** https://github.com/redmine/redmine

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/redmine#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `SECRET_KEY_BASE` | generate (`hex64`) | Secret key used by Rails to encode session cookies. |

## First run

1. Open http://<your-server>:3000 and sign in with the default administrator credentials: username admin and password admin.
2. Change the default administrator password immediately under My account (top right) or Administration → Users → admin.
3. Configure your server host name, protocol (HTTP/HTTPS), and application title under Administration → Settings → General.

## Pinned images

- `postgres:17-alpine` (`sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b`)
- `redmine:7.0.2` (`sha256:c1b36522283c1b38e557bb43f6b6992771b800146fdc3bb327bc1be77a42e341`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
