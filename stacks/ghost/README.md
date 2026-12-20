# Ghost

Ghost is an open-source publishing platform and Substack alternative with native newsletters and membership tiers, storing data in MySQL.

- **Version verified:** `6.73.0`
- **Category:** Blogging Platforms
- **Replaces:** Blogger, Medium, Squarespace Blogging, Substack, Typepad, Wix Blog
- **License:** MIT
- **Peak RAM:** 1954 MB
- **Boot time:** 17s (pull: 96s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 3)
- **Verified on:** `2026-11-01T20:00:18Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/ghost#install
- **Upstream repo:** https://github.com/TryGhost/Ghost

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/ghost#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `2368`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used only by verification smoke steps to complete the initial setup wizard; it is not read by Ghost or compose.yml and is not the login credentials, which the operator chooses directly in the web setup wizard. |
| `DATABASE_PASSWORD` | generate (`password`) | Password Ghost uses for its MySQL database. |
| `DATABASE_ROOT_PASSWORD` | generate (`password`) | Root password of the bundled MySQL database. |
| `GHOST_URL` | `http://localhost:2368` | Public URL where Ghost is accessed (e.g. https://<your-server> or http://<your-server>:2368); change this to your public domain so links, emails, and assets resolve correctly. |
| `STAFF_DEVICE_VERIFICATION` | `false` | Email verification codes for staff logins from new devices; set to true once SMTP (mail__* variables) is configured. |

## First run

1. Open http://<your-server>:2368/ghost in your browser immediately after startup to complete the initial setup wizard and create the site owner account; the setup screen is unauthenticated and open until completed, allowing the first visitor to claim administrative ownership.
2. Set GHOST_URL in .env to your public URL (e.g. https://<your-server> or http://<your-server>:2368) and restart with docker compose up -d so canonical links, redirects, and assets use the correct public domain.
3. Configure SMTP mail delivery (mail__transport, mail__options__host, mail__options__auth__user, mail__options__auth__pass) in .env for staff invitations and member signups, then set STAFF_DEVICE_VERIFICATION=true to enable device verification codes.

## Pinned images

- `mysql:8.0.44` (`sha256:9c3380eac945af0736031b200027f581925927c81e010056214a4bd6b6693714`)
- `ghost:6.73.0-alpine` (`sha256:4195f6c405e40230cd10c0770425cf500c1f542a96e9f6584c11649c150e5a89`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
