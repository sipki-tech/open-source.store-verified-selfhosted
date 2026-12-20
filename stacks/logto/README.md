# Logto

Logto is an open-source Auth0 alternative providing self-hosted OIDC, multi-tenant organizations, and enterprise SSO backed by PostgreSQL.

- **Version verified:** `1.45.0`
- **Category:** Authentication & Identity
- **Replaces:** Auth0, AWS Cognito, Clerk, Okta, Stytch
- **License:** MPL-2.0
- **Peak RAM:** 1789 MB
- **Boot time:** 10s (pull: 53s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T03:42:13Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/logto#install
- **Upstream repo:** https://github.com/logto-io/logto

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/logto#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3001`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_ENDPOINT` | `http://localhost:3002` | Public URL for the Logto Admin Console; update with your public domain for production. |
| `ENDPOINT` | `http://localhost:3001` | Public URL for the Logto core service (OIDC issuer); update with your public domain for production. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the bundled PostgreSQL database user. |

## First run

1. Put a TLS reverse proxy in front of 3001 and 3002 (e.g. https://auth.example.com and https://admin.example.com), set ENDPOINT and ADMIN_ENDPOINT in .env to those URLs, and run `docker compose up -d` to recreate the app. The Admin Console requires HTTPS because browser crypto.subtle is unavailable on plain HTTP, so plain http://<your-server>:3002 IP access will not work; alternatively, before the reverse proxy exists, keep the defaults and reach both ports through `ssh -L 3001:localhost:3001 -L 3002:localhost:3002 <server>`, create the admin at http://localhost:3002, then switch ENDPOINT/ADMIN_ENDPOINT to the public HTTPS URLs.
2. Open the ADMIN_ENDPOINT URL (or http://localhost:3002 over the SSH tunnel) right away to create the admin account before a stranger does; the first visitor claims the admin account.
3. End-user self-registration on the 3001 sign-in page appears open by default; review or close it in Console → Sign-in experience → Sign-up and sign-in right after creating the admin account.

## Pinned images

- `postgres:17-alpine` (`sha256:266d3c257594e195b309ae9d1805e54c788f1d7b375f56bf6c367aac6c917e7b`)
- `svhd/logto:1.45.0` (`sha256:9a9aff9423ab7863f00c881c31408e0bfe4def730bac2182d0097367002f5854`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
