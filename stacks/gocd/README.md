# GoCD

GoCD is an open-source continuous delivery server replacing TeamCity with native value stream mapping, fan-in dependencies, and unlimited build agents.

- **Version verified:** `26.1.0`
- **Category:** CI/CD Platforms
- **Replaces:** AppVeyor, TeamCity
- **License:** Apache-2.0
- **Peak RAM:** 1274 MB
- **Boot time:** 15s (pull: 196s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-02T21:08:53Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/gocd#install
- **Upstream repo:** https://github.com/gocd/gocd

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8153`.

## First run

1. GoCD starts with no authentication enabled by default and all users are treated as administrators. Port 8153 is bound to 127.0.0.1: access it from outside <your-server> through an SSH tunnel (ssh -NL 8153:127.0.0.1:8153 user@<your-server>) or configure an authenticating reverse proxy with TLS in front of it.
2. Open http://localhost:8153/go in your browser to access the GoCD pipelines dashboard.
3. Secure the server immediately: navigate to Admin → Security → Authorization Configuration to add an authentication method (such as the built-in Password File Authentication Plugin), then grant administrator privileges to your user under Admin → Users Management.

## Pinned images

- `gocd/gocd-server:v26.1.0` (`sha256:720d1012b93f740faae8159ee4854194229de05cf7228a46ac0ba64a2aec4460`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
