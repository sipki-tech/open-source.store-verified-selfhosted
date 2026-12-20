# WordPress

WordPress is a self-hosted CMS and an alternative to hosted builders like Wix, with block editing and an extensible plugin engine.

- **Version verified:** `7.1.4`
- **Category:** CMS Core
- **Replaces:** Adobe Experience Manager, Blogger, HubSpot CMS Hub, Kentico Xperience, Medium, Optimizely Content Cloud, Sitecore Experience Platform, Squarespace Blogging, Squarespace CMS, Substack, Typepad, Wix Blog, Wix CMS
- **License:** GPL-2.0-or-later
- **Peak RAM:** 1232 MB
- **Boot time:** 10s (pull: 52s)
- **Containers:** 2
- **Checks passed:** 20/20 (security findings: 0)
- **Verified on:** `2026-11-01T16:51:09Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/wordpress#install
- **Upstream repo:** https://github.com/WordPress/WordPress

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/wordpress#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `MARIADB_ROOT_PASSWORD` | generate (`password`) | Root administrative password for the MariaDB database server. |
| `WORDPRESS_DB_PASSWORD` | generate (`password`) | Password for the WordPress database user. |
| `WORDPRESS_SITE_URL` | `http://localhost:8080` | Public URL of the WordPress site (e.g. http://<your-server>:8080); set this to your server's public URL. |

## First run

1. Open http://<your-server>:8080/wp-admin/install.php in your browser immediately after startup to complete the installation wizard and create the administrator account; the installer is open and unauthenticated until completed.
2. Sign in to the WordPress admin dashboard at http://<your-server>:8080/wp-login.php with the administrator username and password created during setup.
3. Set WORDPRESS_SITE_URL in .env to your public URL (e.g. http://<your-server>:8080) instead of editing WordPress Address / Site Address in Settings → General.

## Pinned images

- `mariadb:11.4.13` (`sha256:d1891ede5a559f1086f55053bb8cc1569b0298338c4d72d71725a7f74f6ba620`)
- `wordpress:7.1.4-apache` (`sha256:12ec50e21cb81a5ea964669d434578b7da4a101a45aef83f5f1c2227bcd1b058`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
