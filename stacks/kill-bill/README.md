# Kill Bill

Kill Bill is an open-source billing platform and an alternative to Stripe Billing, with self-hosted subscription lifecycles and multi-gateway payment routing.

- **Version verified:** `0.24.22`
- **Category:** Payments & Billing
- **Replaces:** Adyen, Authorize.Net, Braintree, Checkout.com, Paddle, PayPal, Stripe, 2Checkout
- **License:** Apache-2.0
- **Peak RAM:** 2227 MB
- **Boot time:** 11s (pull: 107s)
- **Containers:** 2
- **Checks passed:** 21/21 (security findings: 0)
- **Verified on:** `2026-11-03T01:42:28Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/kill-bill#install
- **Upstream repo:** https://github.com/killbill/killbill

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/kill-bill#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `KB_ADMIN_PASSWORD` | generate (`password`) | Password for the Kill Bill admin user. |
| `KILLBILL_API_KEY` | generate (`hex32`) | API key used by smoke tests to create the initial billing tenant. |
| `KILLBILL_API_SECRET` | generate (`password`) | API secret used by smoke tests to create the initial billing tenant. |
| `MARIADB_ROOT_PASSWORD` | generate (`password`) | Root password for the bundled MariaDB database. |

## First run

1. Open http://<your-server>:8080/api.html to explore the Kill Bill interactive Swagger API documentation and verify the server is running.
2. Authenticate as username admin with KB_ADMIN_PASSWORD from .env via HTTP Basic Authentication to access administrative endpoints.
3. Run POST /1.0/kb/tenants (authenticated as admin with KB_ADMIN_PASSWORD from .env) using KILLBILL_API_KEY and KILLBILL_API_SECRET from .env to create the initial tenant before connecting your application.

## Pinned images

- `killbill/killbill:0.24.22` (`sha256:e135615bd14f8ff52d258a4b6a936b4cd0276e30a874a7e2c4690f7a1e28f7f1`)
- `killbill/mariadb:0.24` (`sha256:8fddf7d564befcea3e3d762c01b3e65fb4b45fb8db077297998ad935468372fa`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
