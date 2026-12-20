# Ory Kratos

Ory Kratos is an open-source, headless identity system that is an alternative to Firebase Auth, with self-hosted SQL storage and custom JSON Schema traits.

- **Version verified:** `26.2.0`
- **Category:** Authentication & Identity
- **Replaces:** Clerk, Firebase Auth, Kinde, Stytch, WorkOS
- **License:** Apache-2.0
- **Peak RAM:** 1339 MB
- **Boot time:** 10s (pull: 24s)
- **Containers:** 3
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-01T22:40:58Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/ory-kratos#install
- **Upstream repo:** https://github.com/ory/kratos

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/ory-kratos#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `4433`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CIPHER_SECRET` | generate (`hex32`) | 32-character secret key used to encrypt sensitive data at rest. |
| `COOKIE_SECRET` | generate (`hex32`) | Secret key used to encrypt and authenticate session cookies. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password for the bundled PostgreSQL database user. |
| `PUBLIC_URL` | `http://localhost:4433` | Public URL for Ory Kratos, used for redirects, links, and browser flows; set this to your public domain for production. |

## First run

1. Open http://<your-server>:4433 (health endpoint at /health/ready) to access the Ory Kratos Public API for registration, login, and session management. Set PUBLIC_URL in .env to your public domain (e.g. https://auth.example.com) before exposing the service so redirects, browser return URLs, and cookies function properly; browser flows require HTTPS (https:// in PUBLIC_URL behind a TLS reverse proxy) because Secure cookies are enabled when running without --dev.
2. Port 4434 (Admin API) is bound to 127.0.0.1 because it exposes unauthenticated identity management endpoints: reach it over an SSH tunnel (`ssh -L 4434:127.0.0.1:4434 user@<your-server>`) or place an authenticating reverse proxy in front of it.
3. No accounts exist initially. By default, self-service registration is enabled on the Public API; set SELFSERVICE_FLOWS_REGISTRATION_ENABLED: "false" on kratos in compose.yml to disable open signup. Connect your frontend or custom self-service UI to the public endpoints (/self-service/registration, /self-service/login), and use the Admin API or the Kratos CLI to manage identities and schemas.

## Pinned images

- `oryd/kratos:v26.2.0` (`sha256:2a13bb8d362c7a7ae33bd7c0f5168aee46921f15c916a06346db91c06dc76643`)
- `oryd/kratos:v26.2.0` (`sha256:2a13bb8d362c7a7ae33bd7c0f5168aee46921f15c916a06346db91c06dc76643`)
- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
