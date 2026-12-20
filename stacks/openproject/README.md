# OpenProject

OpenProject is a self-hosted project management alternative to Jira that combines native Gantt charts and agile boards.

- **Version verified:** `17.9.6`
- **Category:** Issue & Bug Tracking
- **Replaces:** Assembla, Axosoft, Backlog, DevTrack, Jira, Linear, Shortcut, YouTrack
- **License:** GPL-3.0
- **Peak RAM:** 3753 MB
- **Boot time:** 40s (pull: 276s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T22:19:15Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/openproject#install
- **Upstream repo:** https://github.com/opf/openproject

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/openproject#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial password for the default administrator account (username: admin). |
| `OPENPROJECT_HOST__NAME` | `127.0.0.1:8080` | Public domain or IP and port where OpenProject is reached (e.g. openproject.example.com or <your-server>:8080); set this to your server's public host. |
| `SECRET_KEY_BASE` | generate (`hex64`) | Random 64-character secret key used to encrypt session cookies and tokens. |

## First run

1. Set OPENPROJECT_HOST__NAME in .env to your public domain or host (e.g. openproject.example.com or <your-server>:8080) so host validation and links work, then start with docker compose up -d.
2. Open http://<your-server>:8080 and sign in with username admin and the ADMIN_PASSWORD generated in .env.
3. Change the admin password under My account, and disable public self-registration if not desired under Administration → Authentication.

## Pinned images

- `openproject/openproject:17.9.6` (`sha256:c4802aca392506c389ff10a2766caf949000383f20ac752ee5913e1793fdff98`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
