# Gitea

Gitea provides lightweight self-hosted Git hosting, issue tracking, and CI/CD, as an alternative to heavy Jira stacks, with a single low-footprint Go binary.

- **Version verified:** `28.2.0`
- **Category:** Issue & Bug Tracking
- **Replaces:** Assembla, Axosoft, Backlog, DevTrack, Jira, Linear, Shortcut, YouTrack
- **License:** MIT
- **Peak RAM:** 1483 MB
- **Boot time:** 9s (pull: 41s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T00:41:54Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/gitea#install
- **Upstream repo:** https://github.com/go-gitea/gitea

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/gitea#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `GITEA_ROOT_URL` | `http://localhost:3000` | Public URL where Gitea is reached (e.g. https://git.example.com); set this to your server's public URL. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Set GITEA_ROOT_URL in .env to your public URL (e.g. http://<your-server>:3000 or https://git.example.com).
2. Open http://<your-server>:3000 to complete the setup wizard; database settings are pre-filled from compose, and the first visitor creates the administrator account under Administrator Account Settings — claim it immediately after start. In the wizard set Server Domain to your server's host name or IP and SSH Server Port to 222 (host port of the SSH mapping) so clone URLs are correct; the admin account fields are required because registration is disabled.
3. Public registration is disabled by default to protect a public server; create additional users from Site Administration. Git over SSH listens on port 222.

## Pinned images

- `docker.gitea.com/gitea:28.2.0` (`sha256:30777c91280d973fa02be48b1ade735bd6859e8f6f7af3b4444d519437852504`)
- `docker.io/library/postgres:18` (`sha256:3a4264520e121176619f54ff867d12774bc81e95e7b84db58d63bccdb6144b81`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
