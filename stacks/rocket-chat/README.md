# Rocket.Chat

Rocket.Chat is an open-source Slack alternative providing self-hosted team messaging and custom TypeScript apps.

- **Version verified:** `8.9.0`
- **Category:** Team Chat & Collaboration
- **Replaces:** Chanty, Discord, Flock, Google Chat, Microsoft Teams, Ryver, Slack, Twist
- **License:** MIT
- **Peak RAM:** 2436 MB
- **Boot time:** 16s (pull: 78s)
- **Containers:** 2
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T09:01:14Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/rocket-chat#install
- **Upstream repo:** https://github.com/RocketChat/Rocket.Chat

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/rocket-chat#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Initial workspace administrator password. |
| `ROOT_URL` | `http://localhost:3000` | Public base URL where Rocket.Chat is reached (e.g. http://<your-server>:3000 or https://chat.example.com); set this to your server's public URL. |

## First run

1. Set ROOT_URL in .env to your public URL (e.g. http://<your-server>:3000 or https://chat.example.com) before opening Rocket.Chat.
2. Open http://<your-server>:3000 and sign in with username admin and the generated ADMIN_PASSWORD from .env, then change the administrator password right away under Administration → Workspace → Users.
3. Under Administration → Workspace → Settings → Accounts, set Registration Form to Disabled or Secret URL / Pre-approved to close public registration.

## Pinned images

- `mongo:8.0` (`sha256:b9924c330a8bbc5800fe9c69f04a84e221eca7b28fd049a0354147d9908fa142`)
- `rocketchat/rocket.chat:8.9.0` (`sha256:295f7b2c38fc3542024dc404f887eb2e13276b66e5854d31d86bcd069f6ce6dc`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
