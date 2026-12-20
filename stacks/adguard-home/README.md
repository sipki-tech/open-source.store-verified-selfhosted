# AdGuard Home

AdGuard Home is an alternative to cloud DNS resolvers like NextDNS: a self-hosted sinkhole that keeps query logs and domain filtering on local hardware.

- **Version verified:** `0.107.79`
- **Category:** DNS & Ad-blocking
- **Replaces:** AdGuard DNS, Cisco Umbrella, CleanBrowsing, Cloudflare Gateway, Control D, DNSFilter, NextDNS
- **License:** GPL-3.0
- **Peak RAM:** 1292 MB
- **Boot time:** 1s (pull: 18s)
- **Containers:** 1
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-10-23T20:13:04Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/adguard-home#install
- **Upstream repo:** https://github.com/AdguardTeam/AdGuardHome

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/adguard-home#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADGUARD_PASSWORD` | generate (`password`) | Admin password used only by the verification smoke steps to complete the initial setup wizard; it is not read by AdGuard Home or compose.yml and is not the login credentials, which the user chooses directly in the web wizard. |

## First run

1. Open http://<your-server>:3000 in your browser and complete the initial setup wizard immediately: the wizard is unauthenticated and open until completed, allowing the first visitor to create the administrator account.
2. In the wizard interface settings step, keep the admin web interface port set to 3000 (the wizard defaults to port 80, which is not published) and set a strong administrator username and password.
3. Point your router or local devices to <your-server>'s IP address as their primary DNS server (port 53). In Settings > DNS settings > Access settings set Allowed clients to your own networks/IPs, or firewall 53/tcp+udp to trusted addresses to prevent open DNS resolver abuse and amplification attacks, and firewall port 3000 to trusted management IPs.
4. If docker compose up fails to bind port 53 due to systemd-resolved (127.0.0.53:53) on Ubuntu/Debian VPS hosts, create /etc/systemd/resolved.conf.d/adguardhome.conf with DNSStubListener=no and DNS=127.0.0.1, relink /etc/resolv.conf to /run/systemd/resolve/resolv.conf, run systemctl reload-or-restart systemd-resolved, then docker compose up -d again (per Docker Hub adguard/adguardhome 'resolved' section).

## Pinned images

- `adguard/adguardhome:v0.107.79` (`sha256:aba9e3bf0613be3ba3755e1fc311b126e2c24bec25e18b6483894a88283074f0`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
