# Immich

Immich is an alternative to Google Photos, with a self-hosted gallery featuring local network syncing, facial recognition, and zero monthly cloud storage fees.

- **Version verified:** `3.3.5`
- **Category:** Photo Management
- **Replaces:** Amazon Photos, Flickr, Google Photos, Adobe Lightroom
- **License:** AGPL-3.0
- **Peak RAM:** 2827 MB
- **Boot time:** 4s (pull: 171s)
- **Containers:** 3
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-01T01:46:32Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/immich#install
- **Upstream repo:** https://github.com/immich-app/immich

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/immich#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `2283`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DB_DATABASE_NAME` | `immich` | PostgreSQL database name. |
| `DB_DATA_LOCATION` | `./postgres` | Folder next to compose.yml where the database files are stored. |
| `DB_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database (letters and digits only). |
| `DB_USERNAME` | `postgres` | PostgreSQL user. |
| `IMMICH_MACHINE_LEARNING_ENABLED` | `false` | Machine learning (smart search, faces) is off because its container is not included; add it back and set true on bigger servers. |
| `IMMICH_VERSION` | `v3.3.5` | Immich image tag. |
| `UPLOAD_LOCATION` | `./library` | Folder next to compose.yml where photos and videos are stored. |

## First run

1. Open http://<your-server>:2283 right after start to create the administrator account; the initial setup wizard is unauthenticated and the first visitor claims the admin account.
2. Subsequent user registration is closed by default; create additional accounts under Administration → Users, or configure OAuth/OIDC under Administration → Settings → Authentication.
3. Put Immich behind an HTTPS reverse proxy (mobile apps and web features require HTTPS for secure media transfer) and set your public URL under Administration → Settings → Server Settings → External Domain.

## Pinned images

- `docker.io/valkey/valkey:9@sha256:c123e3715db63d06d4ad6964884037aa0d5d4d703939b9929954112889708e1d` (`sha256:c123e3715db63d06d4ad6964884037aa0d5d4d703939b9929954112889708e1d`)
- `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:bcf63357191b76a916ae5eb93464d65c07511da41e3bf7a8416db519b40b1c23` (`sha256:bcf63357191b76a916ae5eb93464d65c07511da41e3bf7a8416db519b40b1c23`)
- `ghcr.io/immich-app/immich-server:v3.3.5` (`sha256:485d546a2e31d6a8b4db8423fcba5c109de8c218d93410af115fd1ccfc4352a6`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
