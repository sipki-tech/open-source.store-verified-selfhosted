# Jitsi Meet

Jitsi Meet is a self-hosted alternative to Zoom with WebRTC in-browser video calls, end-to-end encryption, and infrastructure control over where data is stored.

- **Version verified:** `stable-11248-2`
- **Category:** Video Conferencing
- **Replaces:** BlueJeans, Google Meet, GoToMeeting, Skype, Cisco Webex, Whereby, Zoom
- **License:** Apache-2.0
- **Peak RAM:** 1686 MB
- **Boot time:** 1s (pull: 52s)
- **Containers:** 4
- **Checks passed:** 14/14 (security findings: 0)
- **Verified on:** `2026-11-01T02:36:47Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/jitsi-meet#install
- **Upstream repo:** https://github.com/jitsi/jitsi-meet

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/jitsi-meet#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8000`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `JICOFO_AUTH_PASSWORD` | generate (`hex32`) | Internal XMPP password for the Jicofo conference focus component. |
| `JVB_ADVERTISE_IPS` | `127.0.0.1` | Public or LAN IP address advertised by Jitsi Videobridge (JVB) for WebRTC media streams. |
| `JVB_AUTH_PASSWORD` | generate (`hex32`) | Internal XMPP password for the Jitsi Videobridge (JVB). |
| `PUBLIC_URL` | `http://localhost:8000` | Public URL where clients access Jitsi Meet (e.g. https://<host>:8443 or https://meet.example.com behind a reverse proxy); set this to your public domain and port. |

## First run

1. Open https://<your-server>:8443 in your browser (or http://<your-server>:8000 for plain HTTP testing) to start or join a video meeting; modern browsers require HTTPS to allow camera and microphone access.
2. Set PUBLIC_URL in .env to https://<your-server>:8443 when using port 8443 directly (or https://meet.example.com behind a reverse proxy), set JVB_ADVERTISE_IPS to your server's public IP address so WebRTC peer media connections establish, and run `docker compose up -d` after editing .env.
3. Ensure UDP port 10000 is open in your firewall and forwarded to the server for audio/video streaming; in production use a trusted-certificate reverse proxy forwarding to port 8000 with WebSocket upgrade.

## Pinned images

- `ghcr.io/jitsi/jicofo:stable-11248-2` (`sha256:cedbfcc5efd987b10a027c941929581ee2a18a846ad11830d83efe8c646b47bd`)
- `ghcr.io/jitsi/jvb:stable-11248-2` (`sha256:fbee39d421aad572f7050bce15a89c07f524ae01e590c62939b2d6235fdb15ef`)
- `ghcr.io/jitsi/web:stable-11248-2` (`sha256:212b46259b7e27625b30d93fa3571deb6b4cae92068d2d1fd820e2fe0bc0b556`)
- `ghcr.io/jitsi/prosody:stable-11248-2` (`sha256:47a2ac616f9f9daef0513be7561fce75beee7e1ec02c5980fe01cb13cdd4a0a8`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
