# Technitium DNS Server

Technitium DNS Server is an alternative to cloud resolvers like NextDNS: a self-hosted server with local ad blocking and DNSSEC.

- **Version verified:** `15.6.2`
- **Category:** DNS & Ad-blocking
- **Replaces:** AdGuard DNS, Control D, NextDNS, Quad9
- **License:** GPL-3.0
- **Peak RAM:** 1386 MB
- **Boot time:** 3s (pull: 17s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 2)
- **Verified on:** `2026-11-02T06:28:21Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/technitium-dns#install
- **Upstream repo:** https://github.com/TechnitiumSoftware/DnsServer

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/technitium-dns#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `5380`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `DNS_ADMIN_PASSWORD` | generate (`password`) | Administrator password for the web console and management API. |
| `DNS_SERVER_WEB_SERVICE_URL` | `http://localhost:5380` | Public URL of the DNS web console; change to your domain or server URL (e.g. http://<your-server>:5380) in production. |

## First run

1. Open http://<your-server>:5380 and sign in as admin using the password generated in DNS_ADMIN_PASSWORD.
2. Change your administrator password or set up Two-Factor Authentication under Administration → Users.
3. Configure upstream DNS forwarders and block lists under Settings. Port 53 (UDP/TCP) is open for network name resolution; firewall it from public access if hosted on the internet.

## Pinned images

- `technitium/dns-server:15.6.2` (`sha256:eb48ac5c135f4ab936b536f74f853d53e15ab39ef37fdbc9598a089b90d9f245`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
