# Radicale

Radicale is a lightweight self-hosted CalDAV and CardDAV server that is an alternative to proprietary cloud calendars, with simple file-based storage.

- **Version verified:** `3.9.0`
- **Category:** Calendars
- **Replaces:** Apple Calendar, Fastmail Calendar, Google Calendar, Outlook Calendar
- **License:** GPL-3.0
- **Peak RAM:** 1187 MB
- **Boot time:** 3s (pull: 7s)
- **Containers:** 1
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-03T02:28:46Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/radicale#install
- **Upstream repo:** https://github.com/Kozea/Radicale

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/radicale#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `5232`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `RADICALE_PASSWORD` | generate (`password`) | Password for the initial CalDAV and CardDAV user. |
| `RADICALE_USER` | `radicale` | Initial username for CalDAV and CardDAV authentication. |

## First run

1. Open http://<your-server>:5232/.web/ in your browser or point your CalDAV/CardDAV client to http://<your-server>:5232/.
2. Log in using the username radicale and the generated password from your .env file.
3. To add or update users, run: docker compose exec radicale htpasswd -b -B /var/lib/radicale/users <username> <password>.

## Pinned images

- `kozea/radicale:3.9.0` (`sha256:f68a99907f44b09dc12d81c3a1cdf221e3c55f08ceccfa17dc012991be9fb397`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
