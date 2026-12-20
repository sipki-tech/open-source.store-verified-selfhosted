# Leantime

Leantime is a self-hosted project management alternative to Asana, combining lean strategy canvases, milestones, and ADHD-friendly task tracking.

- **Version verified:** `3.13.2`
- **Category:** Project Management Suites
- **Replaces:** Asana, Basecamp, Monday.com, Teamwork, Wrike, Zoho Projects
- **License:** AGPL-3.0
- **Peak RAM:** 2026 MB
- **Boot time:** 9s (pull: 99s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-02T18:30:15Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/leantime#install
- **Upstream repo:** https://github.com/Leantime/leantime

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/leantime#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Administrator password used by verification smoke tests to secure the initial account. |
| `LEAN_APP_URL` | `http://localhost:8080` | Public URL where Leantime is hosted. Operators must set their public domain for production use. |
| `LEAN_DB_PASSWORD` | generate (`password`) | Password for the Leantime application MySQL database user. |
| `LEAN_SESSION_PASSWORD` | generate (`password`) | Secret key used to salt sessions. |
| `MYSQL_ROOT_PASSWORD` | generate (`password`) | Root administrative password for the MySQL database server. |

## First run

1. Open http://<your-server>:8080 in your browser to start the setup wizard and claim the initial administrator account.
2. Enter your admin email, name, and company, then complete the onboarding flow to set your admin password immediately.
3. Configure LEAN_APP_URL in your environment with your public domain (e.g. https://pm.example.com) to ensure password reset and invitation emails contain valid links.

## Pinned images

- `leantime/leantime:3.13.2` (`sha256:57ceab3bf418e3314195037bd3733e521b6481e6407f7af0256093c3a340b99f`)
- `mysql:8.4.3` (`sha256:106d5197fd8e4892980469ad42eb20f7a336bd81509aae4ee175d852f5cc4565`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
