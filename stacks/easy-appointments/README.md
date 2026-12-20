# Easy!Appointments

Easy!Appointments replaces Calendly and Acuity with a self-hosted scheduling hub for service bookings, staff calendars, and private client data.

- **Version verified:** `1.6.1`
- **Category:** Scheduling & Booking
- **Replaces:** Acuity Scheduling, Calendly, HubSpot Meetings, OnceHub, YouCanBook.me
- **License:** GPL-3.0
- **Peak RAM:** 1833 MB
- **Boot time:** 11s (pull: 49s)
- **Containers:** 2
- **Checks passed:** 22/22 (security findings: 0)
- **Verified on:** `2026-11-03T04:02:06Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/easy-appointments#install
- **Upstream repo:** https://github.com/alextselegidis/easyappointments

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/easy-appointments#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `BASE_URL` | `http://localhost:8080` | Public base URL of the Easy!Appointments application (e.g. http://<your-server>:8080 or https://appointments.example.com); set without a trailing slash. |
| `DB_PASSWORD` | generate (`password`) | Password for the Easy!Appointments database user. |
| `MYSQL_ROOT_PASSWORD` | generate (`password`) | Root password for the MySQL database server. |

## First run

1. Open http://<your-server>:8080 in your browser immediately after startup to complete the installation wizard; the initial setup is unauthenticated and open until completed, allowing the first visitor to create the administrator account.
2. Set BASE_URL in .env to your public URL (e.g. https://<your-server> or http://<your-server>:8080) and restart with docker compose up -d so email links, assets, and redirects resolve correctly.
3. Log into the backend at http://<your-server>:8080/index.php/login to configure your services, business hours, and calendar sync settings under Settings.

## Pinned images

- `alextselegidis/easyappointments:1.6.1` (`sha256:6d3a927dc16db11827018bcbc708e6ee7d4be7f577e5d0967e90a1b08b71e2e0`)
- `mysql:8.0.46` (`sha256:7dcddc01f13bab2f15cde676d44d01f61fc9f99fe7785e86196dfc07d358ae2b`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
