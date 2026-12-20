# LinkStack

LinkStack is an open-source, self-hosted alternative to Linktree that offers customizable bio pages and vCard contacts.

- **Version verified:** `4.8.8`
- **Category:** Link-in-Bio Builders
- **Replaces:** Beacons, Biolinky, Campsite.bio, ContactInBio, Linktree, Lnk.Bio, Milkshake, Taplink
- **License:** AGPL-3.0
- **Peak RAM:** 2474 MB
- **Boot time:** 1s (pull: 156s)
- **Containers:** 1
- **Checks passed:** 16/16 (security findings: 0)
- **Verified on:** `2026-11-03T06:02:32Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/linkstack#install
- **Upstream repo:** https://github.com/LinkStackOrg/LinkStack

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/linkstack#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_URL` | `http://localhost:8080` | Public URL where LinkStack is reached; set to your public domain (e.g. https://links.example.com) in production. |
| `HTTPS_SERVER_NAME` | `localhost:8443` | Domain name or IP address for HTTPS requests; set to your public domain in production. |
| `HTTP_SERVER_NAME` | `localhost:8080` | Domain name or IP address for HTTP requests; set to your public domain in production. |
| `SERVER_ADMIN` | `admin@example.com` | Email address of the server administrator. |

## First run

1. Open http://<your-server>:8080 in your browser immediately after startup to complete the installation wizard; the initial setup is unauthenticated and open until completed, allowing the first visitor to create the administrator account.
2. Set APP_URL and HTTP_SERVER_NAME in .env to your public domain (e.g. https://<your-server> or http://<your-server>:8080) so links and redirects resolve properly.
3. Sign in at http://<your-server>:8080/login with your administrator credentials to configure your bio links, themes, and registration settings in the dashboard.

## Pinned images

- `linkstackorg/linkstack:v4.8.8` (`sha256:deba986fc1f7391af629c0bbcca67a1508284176bd3accf69d041ecc887dc7dd`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
