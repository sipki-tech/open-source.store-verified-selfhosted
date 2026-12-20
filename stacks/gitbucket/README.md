# GitBucket

Self-hosted Git platform powered by Scala with GitHub API compatibility and pull requests.

- **Version verified:** `4.48.0`
- **Category:** Git Platforms
- **Replaces:** Assembla Git, Bitbucket
- **License:** Apache-2.0
- **Peak RAM:** 1734 MB
- **Boot time:** 3s (pull: 120s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T07:13:52Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/gitbucket#install
- **Upstream repo:** https://github.com/gitbucket/gitbucket

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/gitbucket#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `GITBUCKET_BASE_URL` | `http://localhost:8080` | Public URL where GitBucket is reached (e.g. http://<your-server>:8080 or https://git.example.com); set this to your server's public URL. |

## First run

1. Open http://<your-server>:8080 and sign in with the default credentials: username root and password root.
2. Change the default root administrator password immediately under Account settings → Change password.
3. Configure your instance settings under Administration → System settings, ensuring Base URL matches your public URL (GITBUCKET_BASE_URL in .env). Account registration is disabled by default; Git operations use HTTP on port 8080.

## Pinned images

- `ghcr.io/gitbucket/gitbucket:4.48.0` (`sha256:4383274e7b3bc089633d2626167f3365d16e90d00b49d9c60dce2948a9aab230`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
