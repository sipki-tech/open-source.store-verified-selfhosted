# BTCPay Server

According to the project, BTCPay Server is a self-hosted Bitcoin payment processor that lets merchants accept Bitcoin without fees or intermediaries.

- **Version verified:** `2.4.7`
- **Category:** Payments & Billing
- **Replaces:** PayPal
- **License:** MIT
- **Peak RAM:** 807 MB
- **Boot time:** 9s (pull: 34s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-11-02T20:24:52Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/btcpay-server#install
- **Upstream repo:** https://github.com/btcpayserver/btcpayserver

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/btcpay-server#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `49392`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used by the smoke test to register the initial administrator account. |
| `POSTGRES_PASSWORD` | generate (`password`) | Password of the PostgreSQL database user. |

## First run

1. Access port 49392 at https://<your-server> through an HTTPS reverse proxy (forwarding X-Forwarded-Proto: https) or via an SSH tunnel at http://localhost:49392 to register the initial administrator account immediately after start; on mainnet BTCPay Server disables registration and login over plain HTTP from non-local hosts.
2. Go to Server Settings → Policies to disable public user registration if you want to prevent others from creating accounts on your server.
3. Create a store under Stores → Create Store, configure your wallet or lightning node, and connect your e-commerce plugin.

## Pinned images

- `postgres:16-alpine` (`sha256:0cefaabd882e42bcb2a2f3dc56d3ce4770560ba62fd7f197f1a2e008fd5731ab`)
- `btcpayserver/btcpayserver:2.4.7` (`sha256:313b6178d8566784b8ec1811b80836df9157b9ee821098785bb0853ed1ef9df0`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
