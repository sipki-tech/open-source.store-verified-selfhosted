# ClickHouse

ClickHouse is an open-source columnar database for real-time analytics, running sub-second SQL queries across billions of rows on self-hosted hardware.

- **Version verified:** `26.8.34.13`
- **Category:** Managed Databases
- **Replaces:** —
- **License:** Apache-2.0
- **Peak RAM:** 1430 MB
- **Boot time:** 6s (pull: 34s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 2)
- **Verified on:** `2026-10-31T22:18:30Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/clickhouse#install
- **Upstream repo:** https://github.com/ClickHouse/ClickHouse

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/clickhouse#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8123`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `CLICKHOUSE_PASSWORD` | generate (`password`) | Password for the ClickHouse default user. |

## First run

1. Open http://<your-server>:8123/play in your browser to access the ClickHouse Play web query client, or connect over HTTP using username 'default' and the generated CLICKHOUSE_PASSWORD from .env.
2. The generated CLICKHOUSE_PASSWORD in .env is the default user's login; create application users with restricted permissions via SQL using CREATE USER instead (e.g. CREATE USER app IDENTIFIED WITH sha256_password BY '...').
3. For production use, place an authenticating reverse proxy with TLS in front of port 8123 or firewall the port, and mount custom configuration files into /etc/clickhouse-server/config.d/.

## Pinned images

- `clickhouse/clickhouse-server:26.8.34.13` (`sha256:8b28eb09479c36c4533eec7a6268917d04ba3a6fd90e3f4205f70e761b6d7779`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
