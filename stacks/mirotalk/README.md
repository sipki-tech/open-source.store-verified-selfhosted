# MiroTalk

A self-hosted alternative to Whereby and Zoom, MiroTalk provides browser video rooms, whiteboards, and screen sharing without accounts or time limits.

- **Version verified:** `sha-a6d33e4`
- **Category:** Video Conferencing
- **Replaces:** BlueJeans, Google Meet, GoToMeeting, Skype, Cisco Webex, Whereby, Zoom
- **License:** AGPL-3.0
- **Peak RAM:** 1534 MB
- **Boot time:** 3s (pull: 154s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-03T03:11:18Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/mirotalk#install
- **Upstream repo:** https://github.com/miroslavpejic85/mirotalk

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/mirotalk#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `3000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `API_KEY_SECRET` | generate (`hex32`) | Secret key used to authenticate requests to the MiroTalk REST API. |
| `HOST` | `http://localhost:3000` | Public URL of the MiroTalk server used for invite links and room URLs. |
| `JWT_KEY` | generate (`hex64`) | 64-character secret key used to sign and verify JSON Web Tokens. |

## First run

1. Open http://<your-server>:3000 to access MiroTalk P2P. Enter a room name to start or join a peer-to-peer video conference immediately.
2. In production, place MiroTalk behind a reverse proxy with HTTPS (e.g. Traefik, Caddy, or Nginx) and update HOST in your environment to your public domain, because modern browsers require a secure HTTPS context for camera, microphone, and screen sharing permissions.
3. To restrict room access or require passwords, configure HOST_PROTECTED=true and define users in HOST_USERS, or connect an OpenID Connect provider via OIDC_ENABLED.

## Pinned images

- `mirotalk/p2p@sha256:23036bbd62075385a6f0cbf3815f0dc1530b6c25bc5739474de421bd7ebd9541` (`sha256:23036bbd62075385a6f0cbf3815f0dc1530b6c25bc5739474de421bd7ebd9541`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
