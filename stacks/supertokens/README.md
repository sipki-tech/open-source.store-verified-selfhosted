# SuperTokens

SuperTokens is a self-hosted Auth0 alternative. The core is Apache-2.0; ee/ is under the SuperTokens Enterprise License. It provides login SDKs and local session verification.

- **Version verified:** `12.4.1`
- **Category:** Authentication & Identity
- **Replaces:** Auth0, Clerk, Firebase Auth, FusionAuth, Kinde, Stytch
- **License:** Apache-2.0
- **Peak RAM:** 1608 MB
- **Boot time:** 9s (pull: 82s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T11:12:10Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/supertokens#install
- **Upstream repo:** https://github.com/supertokens/supertokens-core

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/supertokens#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3567`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the bundled PostgreSQL database user. |
| `SUPERTOKENS_API_KEY` | generate (`hex32`) | API key required for backend SDKs and clients to authenticate with the core. |

## First run

1. SuperTokens Core starts with an empty database and listens on http://<your-server>:3567 (verify health by opening http://<your-server>:3567/hello, which returns 'Hello').
2. Configure your backend application SDK with connectionURI 'http://<your-server>:3567' and the generated SUPERTOKENS_API_KEY from .env.
3. SuperTokens Core is an internal backend service and should not be exposed to the public internet; firewall port 3567 to allow incoming connections only from your trusted backend application servers.

## Pinned images

- `supertokens/supertokens-postgresql:12.4.1` (`sha256:c74eef1f69b78388d6a3b5af142c8338be7824e532fe6d9e778a932227151637`)
- `postgres:15-alpine` (`sha256:54e0dd8e8cddcdbb9156c2486eed5a43eccb7214d7c6828097d41ce049fb3984`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
