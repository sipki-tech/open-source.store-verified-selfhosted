# OpenZiti

OpenZiti replaces Cloudflare Zero Trust and VPNs with an open-source, programmable zero-trust overlay featuring app-embedded SDKs and dark services.

- **Version verified:** `2.0.8`
- **Category:** Tunneling & Zero Trust
- **Replaces:** Cloudflare Zero Trust, Twingate, Zscaler Private Access
- **License:** Apache-2.0
- **Peak RAM:** 1387 MB
- **Boot time:** 12s (pull: 35s)
- **Containers:** 3
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-03T04:42:51Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/openziti#install
- **Upstream repo:** https://github.com/openziti/ziti

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/openziti#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ZITI_CTRL_ADVERTISED_ADDRESS` | `localhost` | Public hostname or IP where the Ziti controller is advertised; set to your server's public hostname before first start. |
| `ZITI_PWD` | generate (`password`) | Password for the OpenZiti default admin user. |
| `ZITI_ROUTER_ADVERTISED_ADDRESS` | `localhost` | Public hostname or IP where the Ziti edge router is advertised; set to your server's public hostname before first start. |

## First run

1. Before first start, set ZITI_CTRL_ADVERTISED_ADDRESS and ZITI_ROUTER_ADVERTISED_ADDRESS in .env to your server's public hostname (if changed later, run docker compose down -v && docker compose up -d to regenerate PKI certificates).
2. Open https://<your-server>:1280/zac/ in your browser (or tunnel http://127.0.0.1:8080/zac/ via SSH) to access the Ziti Admin Console, and sign in with username admin and the password generated in ZITI_PWD.
3. Keep TCP ports 1280 (controller API/PKI) and 3022 (edge router overlay) open on your firewall for Ziti client enrollment and mTLS connections.

## Pinned images

- `caddy:2.11.7-alpine` (`sha256:e70b164da81ef698b3ad19af799ea6086ce6d9e48ed4079eb9fe26f6fbf14ee5`)
- `openziti/ziti-controller:2.0.8` (`sha256:834cb8a784b55716a56c0aab15d8809bc553834a534dbb8986d0711cb5c34dfc`)
- `busybox:1.37.0` (`sha256:a7dbc319b1438115a207e11930dc4bb3e643dcb3ec0bdd694bb36cd8fad289ec`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
