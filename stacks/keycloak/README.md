# Keycloak

Keycloak is an open-source alternative to Okta and Auth0 that runs on your own infrastructure, providing self-hosted OIDC, SAML, and user federation.

- **Version verified:** `26.8.1`
- **Category:** Authentication & Identity
- **Replaces:** Auth0, FusionAuth, Okta, WorkOS
- **License:** Apache-2.0
- **Peak RAM:** 1706 MB
- **Boot time:** 21s (pull: 52s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T20:21:14Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/keycloak#install
- **Upstream repo:** https://github.com/keycloak/keycloak

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/keycloak#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `KC_BOOTSTRAP_ADMIN_PASSWORD` | generate (`password`) | Password of the temporary bootstrap admin. |
| `KC_BOOTSTRAP_ADMIN_USERNAME` | `admin` | Username of the temporary bootstrap admin in the master realm. |
| `KC_HOSTNAME` | `http://localhost:8080` | Public URL where Keycloak is reached (e.g. http://<your-server>:8080 or https://auth.example.com); set this to your server's public URL. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Set KC_HOSTNAME in .env to your public URL (e.g. http://<your-server>:8080 or https://auth.example.com); for public access, place Keycloak behind an HTTPS reverse proxy as external administration requires TLS.
2. Open http://<your-server>:8080/admin (or https://<your-server>/admin behind your proxy) and sign in with the KC_BOOTSTRAP_ADMIN_USERNAME ('admin') and the generated KC_BOOTSTRAP_ADMIN_PASSWORD from .env.
3. Create a permanent administrator account under Users in the master realm, verify login, and remove the bootstrap credentials from .env; create separate realms for your applications instead of using master.

## Pinned images

- `postgres:18` (`sha256:3a4264520e121176619f54ff867d12774bc81e95e7b84db58d63bccdb6144b81`)
- `quay.io/keycloak/keycloak:26.8.1` (`sha256:3f3c5f8e03c614774b4bd9173b88391fefa4153bfc010d8012d59ad825377332`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
