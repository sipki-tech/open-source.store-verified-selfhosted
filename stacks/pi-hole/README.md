# Pi-hole

Pi-hole is an alternative to cloud DNS blockers like NextDNS: a self-hosted sinkhole for Linux and Docker that filters network ads.

- **Version verified:** `2026.10.1`
- **Category:** DNS & Ad-blocking
- **Replaces:** AdGuard DNS, Cisco Umbrella, CleanBrowsing, Cloudflare Gateway, Control D, DNSFilter, NextDNS
- **License:** EUPL-1.2
- **Peak RAM:** 1234 MB
- **Boot time:** 3s (pull: 39s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T07:50:36Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/pi-hole#install
- **Upstream repo:** https://github.com/pi-hole/pi-hole

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/pi-hole#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `PIHOLE_PASSWORD` | generate (`password`) | Password for the Pi-hole web interface and admin API. |
| `TZ` | `UTC` | Time zone for Pi-hole logs and statistics. |

## First run

1. Open http://<your-server>/admin/ in your browser and sign in using the generated PIHOLE_PASSWORD from .env.
2. Point your router or local devices to <your-server>'s IP address as their primary DNS server (port 53). Port 53 (TCP/UDP) is published: firewall port 53 to trusted client networks or configure allowed clients under Settings → DNS to prevent open resolver abuse and DNS amplification attacks, and restrict port 80 to trusted management IPs.
3. If docker compose up fails to bind port 53 due to systemd-resolved (127.0.0.53:53) on Linux VPS hosts, set DNSStubListener=no in /etc/systemd/resolved.conf and restart systemd-resolved before starting the container.

## Pinned images

- `pihole/pihole:2026.10.1` (`sha256:30f803ad5dd60ff96cc0a63008a2e9271af481c1b0399a182192b2e91152c1f9`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
