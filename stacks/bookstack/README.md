# BookStack

BookStack is a self-hosted wiki, an alternative to Confluence, with a shelf-and-book hierarchy and native LDAP and SAML SSO.

- **Version verified:** `26.09.2`
- **Category:** Team Wikis & Knowledge
- **Replaces:** Archbee, Confluence, Document360, GitBook, Guru, Kipwise, Notion, Slite
- **License:** MIT
- **Peak RAM:** 1404 MB
- **Boot time:** 19s (pull: 90s)
- **Containers:** 2
- **Checks passed:** 19/19 (security findings: 0)
- **Verified on:** `2026-10-24T09:54:05Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/bookstack#install
- **Upstream repo:** https://github.com/BookStackApp/BookStack

## Quick start

Create a `.env` file next to `compose.yml` using the variables below (or copy the generated `.env` from the [interactive install guide](https://open-source.store/tools/bookstack#install)), then start the stack:

```bash
docker compose up -d
```

Default HTTP port: `6875`.

## Environment variables

| Variable | Default / Generation | Description |
|---|---|---|
| `ADMIN_PASSWORD` | generate (`password`) | Password used by smoke tests to configure the administrator account. |
| `APP_KEY` | generate (`base64-32`) | Random 32-byte key that encrypts sessions and stored secrets. |
| `APP_URL` | `http://localhost:6875` | Public URL where BookStack is accessible; set to your public URL (e.g. http://<your-server>:6875 or https://wiki.example.com) for links, images, and redirects. |
| `DB_PASSWORD` | generate (`password`) | Password BookStack uses for its MariaDB database. |
| `DB_ROOT_PASSWORD` | generate (`password`) | Root password of the bundled MariaDB database. |

## First run

1. Set APP_URL in .env to your public URL (e.g. http://<your-server>:6875 or https://wiki.example.com), then run docker compose up -d to apply it; if content already exists, also run: docker compose exec bookstack php /app/www/artisan bookstack:update-url <old-url> <new-url>
2. Open that URL and sign in as admin@admin.com / password.
3. Change the email and password immediately under Edit Profile.

## Pinned images

- `lscr.io/linuxserver/mariadb:11.8.8-r0-ls234` (`sha256:7f993451c80a8984dabda504bce9660f4809f6aa1dc9ae4d534462af7058fd4b`)
- `lscr.io/linuxserver/bookstack:v26.09.2-ls292` (`sha256:f9de4213499f892570a93368aded13836c421b0f166f9d85be4d7b223071f7fd`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
