# Jenkins

Jenkins is an open-source self-hosted automation server, an alternative to GitHub Actions Cloud, with control over build pipelines, agents, and secrets.

- **Version verified:** `2.580.1`
- **Category:** CI/CD Platforms
- **Replaces:** AppVeyor, Buddy CI, CircleCI, Codepipes, GitHub Actions Cloud, Semaphore CI, TeamCity, Travis CI
- **License:** MIT
- **Peak RAM:** 2218 MB
- **Boot time:** 27s (pull: 30s)
- **Containers:** 1
- **Checks passed:** 18/18 (security findings: 0)
- **Verified on:** `2026-10-23T16:44:37Z` (`arm64`)
- **Install guide:** https://open-source.store/tools/jenkins#install
- **Upstream repo:** https://github.com/jenkinsci/jenkins

## Quick start

```bash
docker compose up -d
```

Default HTTP port: `8080`.

## First run

1. Open http://<your-server>:8080 in your browser to begin the Jenkins setup wizard.
2. Retrieve the initial administrator password from the container logs or run: docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
3. Paste the password into the Unlock Jenkins setup wizard, install plugins, and set up your admin user. In the wizard's Instance Configuration step set Jenkins URL to your public URL.
4. Jenkins is served over plain HTTP on 8080, so the admin login travels unencrypted: put an HTTPS reverse proxy in front (or use an SSH tunnel) and firewall 8080 until then.

## Pinned images

- `jenkins/jenkins:2.580.1-lts-jdk21` (`sha256:a660310e39ade10631f774bacd5219de767dfd08947ea5c32a739b5e5bb382c1`)

---
Part of [sipki-tech/open-source.store-verified-selfhosted](https://github.com/sipki-tech/open-source.store-verified-selfhosted) · [All verified benchmarks](https://open-source.store/verified) · [Stack builder](https://open-source.store/stack)
