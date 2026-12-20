# CommaFeed

CommaFeed is a self-hosted RSS reader that replaces Feedly with Google Reader keyboard workflows, custom layouts, and Fever API sync.

- **Version verified:** `7.4.1`
- **Category:** RSS Feed Readers
- **Replaces:** Feedbin, Feeder, Feedly, Inoreader, NewsBlur, The Old Reader
- **License:** Apache-2.0
- **Peak RAM:** 1300 MB
- **Boot time:** 3s (pull: 15s)
- **Containers:** 1
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-03T06:53:07Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/commafeed#install
- **Upstream repo:** https://github.com/Athou/commafeed

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/commafeed#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8082`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial administrator password set during setup wizard smoke test. |
| `ADMIN_USERNAME` | `admin` | Initial administrator username set during setup wizard smoke test. |
| `SESSION_KEY` | generate (`hex32`) | Encryption key for user session cookies. |

## First run

1. Open http://<your-server>:8082 to access the initial setup wizard and create the administrator account.
2. Sign in with your newly created admin credentials to subscribe to RSS feeds or import an existing OPML file.
3. If running on a public server, navigate to Administration → Users to ensure public registration remains disabled if you want a private instance.

## Pinned images

- `athou/commafeed:7.4.1-h2` (`sha256:59b59cf87cc2ab4501dfbd05079db77b0e0a3454bd17974fb733431d866223ee`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
