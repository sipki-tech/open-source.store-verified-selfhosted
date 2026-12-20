# Directus

Directus is an alternative to SaaS headless CMSs like Contentful, with a self-hosted API layer and studio that connects directly to your existing SQL database.

- **Version verified:** `12.6.0`
- **Category:** Headless CMS
- **Replaces:** Agility CMS, ButterCMS, Contentful, DatoCMS, Hygraph, Prismic, Sanity, Storyblok
- **License:** LicenseRef-MSCL-1.0-GPL
- **Peak RAM:** 1570 MB
- **Boot time:** 18s (pull: 47s)
- **Containers:** 3
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-10-31T22:49:02Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/directus#install
- **Upstream repo:** https://github.com/directus/directus

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/directus#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8055`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_EMAIL` | `admin@example.com` | Email of the initial administrator created on the first start. |
| `ADMIN_PASSWORD` | generate (`password`) | Password of the initial administrator created on the first start. |
| `DB_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |
| `PUBLIC_URL` | `http://localhost:8055` | Public URL where Directus is reached (e.g. https://directus.example.com); set this to your server's public URL. |
| `SECRET` | generate (`hex64`) | Random string that signs access tokens. |

## First run

1. Set PUBLIC_URL to your server's public URL (e.g. http://<your-server>:8055) and configure ADMIN_EMAIL and ADMIN_PASSWORD in .env before the first start.
2. Open http://<your-server>:8055 and sign in with the ADMIN_EMAIL and ADMIN_PASSWORD from .env, then change the password under your user profile.
3. Create your first collection in Settings → Data Model and configure role permissions in Settings → Access Control. Custom permission rules and SSO need a licence key (directus.com/oig).

## Pinned images

- `postgres:17.10` (`sha256:7958605b474b3d264a969cb3a123d6aa00ad1e1fe9da8a69984dabb704d93317`)
- `redis:7.4.11` (`sha256:44960b3100c48159a66d28c18b0588c193492e25f7551d60e51dd464fc3eca5b`)
- `directus/directus:12.6.0` (`sha256:5a475c31cf547da604b3ef1bd85097145825ca6aab8841dc784bb08eaa21681b`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
