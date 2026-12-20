# Gogs

A lightweight self-hosted Git service in Go that is an alternative to AWS CodeCommit, with low-memory single-binary deployments and native webhooks.

- **Version verified:** `0.14.3`
- **Category:** Git Platforms
- **Replaces:** Assembla Git, AWS CodeCommit, Azure DevOps, Bitbucket, GitHub Enterprise, GitLab SaaS, Phabricator Enterprise, Rhodecode Enterprise
- **License:** MIT
- **Peak RAM:** 1317 MB
- **Boot time:** 6s (pull: 28s)
- **Containers:** 2
- **Checks passed:** 22/22 (security findings: 2)
- **Verified on:** `2026-11-01T20:27:20Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/gogs#install
- **Upstream repo:** https://github.com/gogs/gogs

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/gogs#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_URL` | `http://localhost:3000` | Public URL where Gogs is reached (e.g. http://<your-server>:3000); entered during web installation and used by smoke test. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Open http://<your-server>:3000 to complete the installation wizard: select PostgreSQL, set Host to db:5432, User to gogs, Password to POSTGRES_PASSWORD from .env, and Database Name to gogs.
2. Set Domain and Application URL to your public URL (http://<your-server>:3000), expand Server and Other Services Settings and check Disable Self-registration, expand Admin Account Settings to create your administrator account immediately, and click Install Gogs.
3. SSH port 22 is not published so Git operations use HTTP. Upstream Gogs exposes Go pprof debugging endpoints at /debug/pprof/ without authentication; block /debug/pprof at your reverse proxy on public servers.

## Pinned images

- `gogs/gogs:0.14.3` (`sha256:3c7dbdf05a64471296eddf510312589aa8f478c795387993fabcf5d54c68e5cd`)
- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
