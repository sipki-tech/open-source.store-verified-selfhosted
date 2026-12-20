# Plane

Plane is an open-source project management suite and an alternative to Asana and Monday.com, with cycles and docs that you can self-host.

- **Version verified:** `1.4.3`
- **Category:** Project Management Suites
- **Replaces:** Asana, Basecamp, Monday.com, Teamwork, Wrike, Zoho Projects
- **License:** AGPL-3.0
- **Peak RAM:** 2338 MB
- **Boot time:** 99s (pull: 589s)
- **Containers:** 13
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-02T00:25:18Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/plane#install
- **Upstream repo:** https://github.com/makeplane/plane

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/plane#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_DOMAIN` | `localhost` | Domain name or IP address of the Plane server; set to your public domain or IP in production. |
| `AWS_ACCESS_KEY_ID` | generate (`hex32`) | Access key for the bundled S3-compatible object storage (Silo). |
| `AWS_REGION` | `us-east-1` | AWS region name for S3-compatible object storage. |
| `AWS_SECRET_ACCESS_KEY` | generate (`hex64`) | Secret key for the bundled S3-compatible object storage (Silo). |
| `CORS_ALLOWED_ORIGINS` | `http://localhost` | Allowed origins for CORS requests; set to your public domain in production. |
| `LIVE_SERVER_SECRET_KEY` | generate (`hex64`) | Secret key for the live collaboration WebSocket server. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `RABBITMQ_PASSWORD` | generate (`password`) | Password of the bundled RabbitMQ message broker. |
| `SECRET_KEY` | generate (`hex64`) | Secret key that signs Django sessions and tokens. |
| `WEB_URL` | `http://localhost` | Public base URL where Plane is reached; set to your server's public URL in production. |

## First run

1. Open http://<your-server> and complete the initial setup screen ('God Mode') to create the Instance Administrator account.
2. Log in as the instance administrator at http://<your-server>/god-mode/ to configure workspace settings, authentication, and SMTP.
3. Set WEB_URL, APP_DOMAIN, and CORS_ALLOWED_ORIGINS in .env to your public domain or server IP before production use.

## Pinned images

- `rabbitmq:3.13.6-management-alpine` (`sha256:611107e29cce05c2acd968325d5dcbde7e2fee404970f1ead75fdb22be2821b3`)
- `makeplane/plane-admin:v1.4.3` (`sha256:45c95253282508a6c8fc633926231d7c0da003275f09c492bc60ed3cdab83208`)
- `postgres:15.7-alpine` (`sha256:468d34fefd6338031787c7b8e94078975b3aaf4d66c7ead25c39cd3ba46a15c6`)
- `valkey/valkey:7.2.11-alpine` (`sha256:10328d00120dc14fbc87b2ed61b7677ddbb0d011e705361b4788329a0ec69a93`)
- `makeplane/plane-backend:v1.4.3` (`sha256:9b75bf46cf4ffa94272a337450ab96a4577f2b81ceff00def11f5c71eb8dd743`)
- `makeplane/plane-live:v1.4.3` (`sha256:30741b6d6552533ba3fa80c43a0282e2d6be7769f2840ce9792c1fdacdbce91e`)
- `makeplane/plane-frontend:v1.4.3` (`sha256:95ce1418b7b92ba5ce64e6f6d8a1c8bf7ad664018786bd79fc40a2e5094cf0c5`)
- `makeplane/plane-backend:v1.4.3` (`sha256:9b75bf46cf4ffa94272a337450ab96a4577f2b81ceff00def11f5c71eb8dd743`)
- `makeplane/plane-backend:v1.4.3` (`sha256:9b75bf46cf4ffa94272a337450ab96a4577f2b81ceff00def11f5c71eb8dd743`)
- `makeplane/plane-proxy:v1.4.3` (`sha256:8c25e877ad58035eb8d8d2697b007495fb725abd0ce804f5ed5a36e7c58a37b0`)
- `makeplane/plane-backend:v1.4.3` (`sha256:9b75bf46cf4ffa94272a337450ab96a4577f2b81ceff00def11f5c71eb8dd743`)
- `makeplane/plane-space:v1.4.3` (`sha256:af9b955874a2ea44f5121bc669200074428081301f950a8e4eeaf1a140e98a88`)
- `docker.io/pgsty/silo:RELEASE.2026-09-16T00-00-00Z` (`sha256:635197cb9f36d01bee221d34d1c7d7960f6a95c48b0b6c01d99cd13bdae51a46`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
