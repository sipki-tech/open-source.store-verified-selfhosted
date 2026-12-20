# Blocky

Blocky is a self-hosted DNS proxy, an alternative to cloud resolvers like NextDNS, with local ad-blocking and YAML-based configuration.

- **Version verified:** `0.35.0`
- **Category:** DNS & Ad-blocking
- **Replaces:** AdGuard DNS, CleanBrowsing, Control D, DNSFilter, NextDNS, Quad9
- **License:** Apache-2.0
- **Peak RAM:** 249 MB
- **Boot time:** 2s (pull: 165s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-02T22:25:12Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/blocky#install
- **Upstream repo:** https://github.com/0xERR0R/blocky

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/blocky#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `4000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `TZ` | `UTC` | Timezone for Blocky log timestamps and statistics. |

## First run

1. Blocky has no built-in HTTP authentication. Port 4000 is bound to 127.0.0.1: access the web documentation and REST API locally, via an SSH tunnel (ssh -NL 4000:127.0.0.1:4000 user@<your-server>), or place an authenticating TLS reverse proxy in front of it.
2. Point your router or local devices to <your-server>'s IP address as their primary DNS server (port 53). Port 53 (UDP) is published: firewall port 53 to trusted client networks or configure client IP blocking in config.yml to prevent open DNS resolver abuse and amplification attacks.
3. If docker compose up fails to bind port 53 due to systemd-resolved (127.0.0.53:53) on Linux VPS hosts, set DNSStubListener=no in /etc/systemd/resolved.conf and restart systemd-resolved before starting the container.

## Pinned images

- `ghcr.io/0xerr0r/blocky:v0.35.0` (`sha256:4f165b63db0d76c96ecc47c7a8f57caeedc003a912bdce29abb0e283ce02e16b`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
