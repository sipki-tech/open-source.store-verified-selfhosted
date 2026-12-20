# Cal.com

Cal.com is an open-source scheduling platform, an alternative to Calendar.com, with self-hosted booking pages, multi-calendar sync, and automated meeting links.

- **Version verified:** `6.2.0`
- **Category:** Calendars
- **Replaces:** —
- **License:** MIT
- **Peak RAM:** 3833 MB
- **Boot time:** 12s (pull: 213s)
- **Containers:** 3
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-10-31T22:19:18Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/cal-com#install
- **Upstream repo:** https://github.com/calcom/cal.com

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/cal-com#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CALENDSO_ENCRYPTION_KEY` | generate (`hex32`) | 32-character key for symmetric AES-256 encryption of stored credentials. |
| `CRON_API_KEY` | generate (`hex32`) | Keeps /api/cron/* closed because the recipe runs no cron caller. |
| `CRON_SECRET` | generate (`hex32`) | Keeps /api/cron/* closed because the recipe runs no cron caller. |
| `NEXTAUTH_SECRET` | generate (`hex32`) | Random secret string used to sign and encrypt session cookies. |
| `NEXT_PUBLIC_WEBAPP_URL` | `http://localhost:3000` | Public URL where Cal.com is reached (e.g. http://<your-server>:3000 or https://cal.example.com); used for links, redirects, and session cookies. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the bundled PostgreSQL database. |

## First run

1. Set NEXT_PUBLIC_WEBAPP_URL in .env to your public URL (e.g. http://<your-server>:3000 or https://cal.example.com); keep calcom/cal.com:v6.2.0-arm on arm64, use calcom/cal.com:v6.2.0 on x86_64 before starting.
2. Open http://<your-server>:3000/auth/setup immediately to create the administrator account and complete onboarding; the initial setup wizard is unauthenticated and the first visitor claims the admin role.
3. Sign in at http://<your-server>:3000/auth/login, configure event types and availability under Settings, and under Settings → Admin → Features enable 'disable-signup' to close public registration.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `redis:7-alpine` (`sha256:8da19c7399dca900c6822a1cf30f9d2285585e2c4b457ff4095b0f4500054d3f`)
- `calcom/cal.com:v6.2.0-arm` (`sha256:4b0fa72eec13bd3ddb608a6d13f05bf0ebc136e73832abfe1a8ec145db9e4651`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
