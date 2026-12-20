# Syncthing

Syncthing is an alternative to commercial cloud sync tools like Dropbox, with private, decentralized peer-to-peer file synchronization across your own devices.

- **Version verified:** `2.1.7`
- **Category:** Cloud Storage & Sync
- **Replaces:** Box, Dropbox, Google Drive, Apple iCloud Drive, Mega, Microsoft OneDrive, pCloud, Sync.com
- **License:** MPL-2.0
- **Peak RAM:** 987 MB
- **Boot time:** 0s (pull: 31s)
- **Containers:** 1
- **Checks passed:** 17/17 (security findings: 0)
- **Verified on:** `2026-11-01T11:10:06Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/syncthing#install
- **Upstream repo:** https://github.com/syncthing/syncthing

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/syncthing#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8384`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `STGUIAPIKEY` | generate (`hex32`) | API key for the Syncthing REST API and Web GUI. |

## First run

1. Port 8384 is bound to 127.0.0.1 because Syncthing starts without GUI authentication by default. Access the web interface from outside <your-server> through an SSH tunnel (ssh -NL 8384:127.0.0.1:8384 user@<your-server>) or configure a reverse proxy with authentication and TLS.
2. Open http://localhost:8384 in your browser and set a GUI username and password right away under Actions → Settings → GUI to secure the web interface.
3. Obtain your Device ID under Actions → Show ID to pair with other devices and start synchronizing folders; sync traffic connects over port 22000 (TCP/UDP) and local discovery uses port 21027 (UDP).

## Pinned images

- `syncthing/syncthing:2.1.7` (`sha256:2b71da7c0d0a91a6ae5285ad079226fecc0a365d08b27720e1f7037b018f7546`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
