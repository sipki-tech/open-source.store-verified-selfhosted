# Koel

Koel is an open-source, self-hosted music server with a web player and a mobile app; according to the project, multi-user libraries need the paid Koel Plus.

- **Version verified:** `9.15.0`
- **Category:** Music Self-Hosted
- **Replaces:** Amazon Music, Apple Music, Deezer, Pandora, Qobuz, Spotify, Tidal, YouTube Music
- **License:** MIT
- **Peak RAM:** 1598 MB
- **Boot time:** 12s (pull: 51s)
- **Containers:** 2
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-11-01T02:26:36Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/koel#install
- **Upstream repo:** https://github.com/koel/koel

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/koel#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `80`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `APP_KEY` | generate (`base64-32`) | Random 32-byte key used for Laravel encryption and session security. |
| `APP_URL` | `http://localhost` | Public URL where Koel is accessible; set to your domain or reverse proxy address for streaming, media links, and redirects. |
| `DB_PASSWORD` | generate (`password`) | Password used by Koel to connect to the MariaDB database. |
| `DB_ROOT_PASSWORD` | generate (`password`) | Root administrative password for the MariaDB database. |

## First run

1. Open http://<your-server> right after start and log in with default credentials admin@koel.dev / KoelIsCool, then change the administrator password immediately under Profile or via php artisan koel:admin:change-password in the container.
2. Set APP_URL in .env to your public URL (e.g. http://<your-server> or https://music.example.com); put Koel behind an HTTPS reverse proxy for secure media streaming.
3. Place audio tracks in the music volume (/music) and scan your library under Settings or by running php artisan koel:sync in the container.

## Pinned images

- `mariadb:10.11` (`sha256:d769e37960821dfdcf096954f6e7ac89f747e116c1bba98e48edd265dfc7deae`)
- `phanan/koel:9.15.0` (`sha256:af1ec7daf06d22f6781d9e79716e52048108c21b05adfebccec2e474a29f6fde`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
