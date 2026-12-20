# Hoppscotch

Hoppscotch is an open-source API client and an alternative to Postman, with a lightweight web interface, Tauri desktop app, and self-hosted Docker deployment.

- **Version verified:** `2026.10.0`
- **Category:** API Clients
- **Replaces:** Hoppscotch Pro, Insomnia, Paw, Postman, RapidAPI Client, SoapUI Pro, Talend API Tester
- **License:** MIT
- **Peak RAM:** 702 MB
- **Boot time:** 10s (pull: 43s)
- **Containers:** 3
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-01T01:36:42Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/hoppscotch#install
- **Upstream repo:** https://github.com/hoppscotch/hoppscotch

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/hoppscotch#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DATA_ENCRYPTION_KEY` | generate (`hex32`) | 32-character key that encrypts sensitive data stored in the database. |
| `ENABLE_SUBPATH_BASED_ACCESS` | `true` | Serve app, admin (/admin) and backend (/backend) on one port. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `TRUST_PROXY` | `false` | Set to true when Hoppscotch sits behind a reverse proxy. |
| `VITE_ADMIN_URL` | `http://localhost:3080/admin` | Public URL of the admin dashboard (e.g. http://<your-server>:3080/admin); set this to your server's public admin URL. |
| `VITE_APP_PRIVACY_POLICY_LINK` | `https://docs.hoppscotch.io/support/privacy` | Privacy policy link shown in the app. |
| `VITE_APP_TOS_LINK` | `https://docs.hoppscotch.io/support/terms` | Terms of service link shown in the app. |
| `VITE_BACKEND_API_URL` | `http://localhost:3080/backend/v1` | Public REST URL of the backend; set this to your server's public URL with /backend/v1. |
| `VITE_BACKEND_GQL_URL` | `http://localhost:3080/backend/graphql` | Public GraphQL URL of the backend; set this to your server's public URL with /backend/graphql. |
| `VITE_BACKEND_WS_URL` | `ws://localhost:3080/backend/graphql` | Public WebSocket URL of the backend; set this to your server's public URL with /backend/graphql. |
| `VITE_BASE_URL` | `http://localhost:3080` | Public URL where Hoppscotch is reached (e.g. http://<your-server>:3080); set this to your server's public URL. |
| `VITE_SHORTCODE_BASE_URL` | `http://localhost:3080` | Base URL for shared request links (e.g. http://<your-server>:3080); set this to your server's public URL. |
| `WHITELISTED_ORIGINS` | `http://localhost:3080,http://localhost:3170,http://localhost:3000,http://localhost:3100,app://localhost_3200,app://hoppscotch` | Origins allowed to talk to the backend; add your public URL. |

## First run

1. Configure your public server address in .env by updating the VITE_* and WHITELISTED_ORIGINS variables before starting.
2. Open http://<your-server>:3080/admin immediately after start to complete the initial onboarding wizard (configure SMTP or OAuth).
3. Right after finishing the onboarding wizard, sign in at http://<your-server>:3080/admin yourself; the first account that signs in becomes the instance admin.
4. Anyone who can reach this server can sign up; Community Edition cannot close signup. If the instance is private, restrict port 3080 with a firewall or SSH tunnel, or put a reverse proxy with authentication and HTTPS in front of it (then set TRUST_PROXY=true and https:// URLs in .env).

## Pinned images

- `hoppscotch/hoppscotch:2026.10.0` (`sha256:b4ba7d797fc84f66d55160645453d58620d79490743ae5c74016b20b2516ff9c`)
- `hoppscotch/hoppscotch:2026.10.0` (`sha256:b4ba7d797fc84f66d55160645453d58620d79490743ae5c74016b20b2516ff9c`)
- `postgres:15-alpine` (`sha256:54e0dd8e8cddcdbb9156c2486eed5a43eccb7214d7c6828097d41ce049fb3984`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
