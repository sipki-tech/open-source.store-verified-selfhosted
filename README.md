# Verified Self-Hosted Docker Compose Stacks (195 apps)

Pinned, clean-VM tested Docker Compose recipes with measured peak RAM, cold boot time, functional smoke checks, and automated security probes — exported from [open-source.store](https://open-source.store/verified) under **CC0-1.0**.

## Summary stats

| Metric | Value |
|---|---|
| Verified stacks | **195** |
| Median peak RAM | **1512 MB** (min 237 MB, max 3937 MB) |
| Median boot time | **9s** (min 0s, max 601s) |
| Fits in <= 256 MB / <= 512 MB / <= 1 GB | 6 / 22 / 31 |
| Latest verification | `2026-11-03T13:20:31Z` |

## Links & machine-readable data

- Interactive benchmark table: https://open-source.store/verified
- Multi-app Docker Stack & RAM Calculator: https://open-source.store/stack
- Verification methodology: https://open-source.store/about
- MCP server (search & install guides for AI agents): `https://api.open-source.store/mcp`
- Public repository: https://github.com/sipki-tech/open-source.store-verified-selfhosted
- Raw benchmark datasets: [`data/benchmarks.json`](data/benchmarks.json) · [`data/benchmarks.csv`](data/benchmarks.csv)
- License: [`LICENSE`](LICENSE) (`CC0-1.0`)

## Verified stacks by category

### Accounting & Invoicing (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Firefly III](stacks/firefly-iii/README.md) | — | AGPL-3.0 | 1375 MB | 12s | [compose.yml](stacks/firefly-iii/compose.yml) | [Install](https://open-source.store/tools/firefly-iii#install) |

### AI Agents & Assistants (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Rivet](stacks/rivet/README.md) | Cloudflare Workers | Apache-2.0 | 1252 MB | 0s | [compose.yml](stacks/rivet/compose.yml) | [Install](https://open-source.store/tools/rivet#install) |
| [Langflow](stacks/langflow/README.md) | OpenAI Assistants API | MIT | 2612 MB | 16s | [compose.yml](stacks/langflow/compose.yml) | [Install](https://open-source.store/tools/langflow#install) |
| [Multica](stacks/multica/README.md) | Humanloop | LicenseRef-Multica | 3937 MB | 15s | [compose.yml](stacks/multica/compose.yml) | [Install](https://open-source.store/tools/multica#install) |

### AI Coding Assistants (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [LocalAI](stacks/localai/README.md) | Blackbox AI, Codeium, Cody by Sourcegraph, GitHub Copilot | MIT | 1420 MB | 0s | [compose.yml](stacks/localai/compose.yml) | [Install](https://open-source.store/tools/localai#install) |
| [OpenHands](stacks/openhands/README.md) | Claude Code, CodeGPT, Codex, Devin | MIT | 2002 MB | 7s | [compose.yml](stacks/openhands/compose.yml) | [Install](https://open-source.store/tools/openhands#install) |

### API Clients (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Hoppscotch](stacks/hoppscotch/README.md) | Hoppscotch Pro, Insomnia, Paw, Postman | MIT | 702 MB | 10s | [compose.yml](stacks/hoppscotch/compose.yml) | [Install](https://open-source.store/tools/hoppscotch#install) |
| [Yaade](stacks/yaade/README.md) | Hoppscotch Pro, Insomnia | MIT | 1504 MB | 3s | [compose.yml](stacks/yaade/compose.yml) | [Install](https://open-source.store/tools/yaade#install) |

### Applicant Tracking (ATS) (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Resume Matcher](stacks/resume-matcher/README.md) | — | Apache-2.0 | 544 MB | 4s | [compose.yml](stacks/resume-matcher/compose.yml) | [Install](https://open-source.store/tools/resume-matcher#install) |

### Application Performance Monitoring (6)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [OpenTelemetry Collector](stacks/opentelemetry-oss/README.md) | AppDynamics, AppOptics, Dynatrace APM, Instana | Apache-2.0 | 237 MB | 0s | [compose.yml](stacks/opentelemetry-oss/compose.yml) | [Install](https://open-source.store/tools/opentelemetry-oss#install) |
| [Bugsink](stacks/bugsink/README.md) | BugHerd, Bugsnag, Datadog, LogRocket | LicenseRef-PolyForm-Shield-1.0.0 | 1496 MB | 9s | [compose.yml](stacks/bugsink/compose.yml) | [Install](https://open-source.store/tools/bugsink#install) |
| [Checkmate](stacks/checkmate/README.md) | BetterStack, Checkly, Incident.io, Instatus | AGPL-3.0 | 1589 MB | 9s | [compose.yml](stacks/checkmate/compose.yml) | [Install](https://open-source.store/tools/checkmate#install) |
| [Grafana](stacks/grafana/README.md) | Coralogix, Databox, Looker, New Relic | AGPL-3.0 | 1737 MB | 3s | [compose.yml](stacks/grafana/compose.yml) | [Install](https://open-source.store/tools/grafana#install) |
| [HyperDX](stacks/hyperdx/README.md) | Datadog APM, Honeybadger, New Relic | MIT | 1924 MB | 4s | [compose.yml](stacks/hyperdx/compose.yml) | [Install](https://open-source.store/tools/hyperdx#install) |
| [Apache SkyWalking](stacks/skywalking/README.md) | AppDynamics, AppOptics, Dynatrace APM, Dynatrace Tracing | Apache-2.0 | 2174 MB | 59s | [compose.yml](stacks/skywalking/compose.yml) | [Install](https://open-source.store/tools/skywalking#install) |

### Audiobooks & Podcasts (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Audiobookshelf](stacks/audiobookshelf/README.md) | Apple Books, Audible, Audiobooks.com, Google Play Books | GPL-3.0 | 1446 MB | 4s | [compose.yml](stacks/audiobookshelf/compose.yml) | [Install](https://open-source.store/tools/audiobookshelf#install) |

### Authentication & Identity (6)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Ory Kratos](stacks/ory-kratos/README.md) | Clerk, Firebase Auth, Kinde, Stytch | Apache-2.0 | 1339 MB | 10s | [compose.yml](stacks/ory-kratos/compose.yml) | [Install](https://open-source.store/tools/ory-kratos#install) |
| [SuperTokens](stacks/supertokens/README.md) | Auth0, Clerk, Firebase Auth, FusionAuth | Apache-2.0 | 1608 MB | 9s | [compose.yml](stacks/supertokens/compose.yml) | [Install](https://open-source.store/tools/supertokens#install) |
| [Zitadel](stacks/zitadel/README.md) | Auth0, Clerk, Firebase Auth, FusionAuth | AGPL-3.0 | 1666 MB | 601s | [compose.yml](stacks/zitadel/compose.yml) | [Install](https://open-source.store/tools/zitadel#install) |
| [Keycloak](stacks/keycloak/README.md) | Auth0, FusionAuth, Okta, WorkOS | Apache-2.0 | 1706 MB | 21s | [compose.yml](stacks/keycloak/compose.yml) | [Install](https://open-source.store/tools/keycloak#install) |
| [Logto](stacks/logto/README.md) | Auth0, AWS Cognito, Clerk, Okta | MPL-2.0 | 1789 MB | 10s | [compose.yml](stacks/logto/compose.yml) | [Install](https://open-source.store/tools/logto#install) |
| [Authentik](stacks/authentik/README.md) | Okta | GPL-3.0 | 3784 MB | 42s | [compose.yml](stacks/authentik/compose.yml) | [Install](https://open-source.store/tools/authentik#install) |

### Backend-as-a-Service (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Convex](stacks/convex/README.md) | AppWrite, Fauna, Firebase, MongoDB | FSL-1.1-ALv2 | 1488 MB | 6s | [compose.yml](stacks/convex/compose.yml) | [Install](https://open-source.store/tools/convex#install) |
| [Parse Server](stacks/parse-server/README.md) | Backendless, Kinvey, Parse Cloud | Apache-2.0 | 1554 MB | 9s | [compose.yml](stacks/parse-server/compose.yml) | [Install](https://open-source.store/tools/parse-server#install) |

### Backup Solutions (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Duplicati](stacks/duplicati/README.md) | Acronis Cyber Protect Home Office, Backblaze, Carbonite, CrashPlan | LGPL-2.1 | 1360 MB | 3s | [compose.yml](stacks/duplicati/compose.yml) | [Install](https://open-source.store/tools/duplicati#install) |

### Blogging Platforms (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [WriteFreely](stacks/writefreely/README.md) | Blogger, Medium, Substack, Typepad | AGPL-3.0 | 1383 MB | 9s | [compose.yml](stacks/writefreely/compose.yml) | [Install](https://open-source.store/tools/writefreely#install) |
| [Ghost](stacks/ghost/README.md) | Blogger, Medium, Squarespace Blogging, Substack | MIT | 1954 MB | 17s | [compose.yml](stacks/ghost/compose.yml) | [Install](https://open-source.store/tools/ghost#install) |

### Bookmarks & Read-it-Later (5)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Shaarli](stacks/shaarli/README.md) | Diigo, Instapaper, Pinboard, Pocket | Zlib | 1268 MB | 0s | [compose.yml](stacks/shaarli/compose.yml) | [Install](https://open-source.store/tools/shaarli#install) |
| [Shiori](stacks/shiori/README.md) | Diigo, Instapaper, Pinboard, Pocket | MIT | 1277 MB | 0s | [compose.yml](stacks/shiori/compose.yml) | [Install](https://open-source.store/tools/shiori#install) |
| [Wallabag](stacks/wallabag/README.md) | Diigo, Instapaper, Pinboard, Pocket | MIT | 1293 MB | 12s | [compose.yml](stacks/wallabag/compose.yml) | [Install](https://open-source.store/tools/wallabag#install) |
| [Linkding](stacks/linkding/README.md) | Instapaper, Pinboard, Pocket, Raindrop.io | MIT | 1531 MB | 4s | [compose.yml](stacks/linkding/compose.yml) | [Install](https://open-source.store/tools/linkding#install) |
| [Hoarder](stacks/hoarder/README.md) | Diigo, Dropmark, Instapaper, Papaly | AGPL-3.0 | 2249 MB | 10s | [compose.yml](stacks/hoarder/compose.yml) | [Install](https://open-source.store/tools/hoarder#install) |

### Business Intelligence & BI (4)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Apache Superset](stacks/superset/README.md) | Domo, Looker, MicroStrategy, Mode | Apache-2.0 | 1246 MB | 27s | [compose.yml](stacks/superset/compose.yml) | [Install](https://open-source.store/tools/superset#install) |
| [Cube](stacks/cube/README.md) | — | Apache-2.0 | 1419 MB | 10s | [compose.yml](stacks/cube/compose.yml) | [Install](https://open-source.store/tools/cube#install) |
| [Redash](stacks/redash/README.md) | Domo, Looker, MicroStrategy, Mode | BSD-2-Clause | 2275 MB | 13s | [compose.yml](stacks/redash/compose.yml) | [Install](https://open-source.store/tools/redash#install) |
| [Metabase](stacks/metabase/README.md) | Domo, Looker, MicroStrategy, Mode | AGPL-3.0 | 3085 MB | 24s | [compose.yml](stacks/metabase/compose.yml) | [Install](https://open-source.store/tools/metabase#install) |

### Caching & In-Memory (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Dragonfly](stacks/dragonfly-cache/README.md) | Couchbase Capella | LicenseRef-Dragonfly-Source-Available-License-1.0 | 254 MB | 0s | [compose.yml](stacks/dragonfly-cache/compose.yml) | [Install](https://open-source.store/tools/dragonfly-cache#install) |

### Calendars (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Radicale](stacks/radicale/README.md) | Apple Calendar, Fastmail Calendar, Google Calendar, Outlook Calendar | GPL-3.0 | 1187 MB | 3s | [compose.yml](stacks/radicale/compose.yml) | [Install](https://open-source.store/tools/radicale#install) |
| [Cal.com](stacks/cal-com/README.md) | — | MIT | 3833 MB | 12s | [compose.yml](stacks/cal-com/compose.yml) | [Install](https://open-source.store/tools/cal-com#install) |

### CI/CD Platforms (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [GoCD](stacks/gocd/README.md) | AppVeyor, TeamCity | Apache-2.0 | 1274 MB | 15s | [compose.yml](stacks/gocd/compose.yml) | [Install](https://open-source.store/tools/gocd#install) |
| [Jenkins](stacks/jenkins/README.md) | AppVeyor, Buddy CI, CircleCI, Codepipes | MIT | 2218 MB | 27s | [compose.yml](stacks/jenkins/compose.yml) | [Install](https://open-source.store/tools/jenkins#install) |

### Cloud Storage & Sync (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Syncthing](stacks/syncthing/README.md) | Box, Dropbox, Google Drive, Apple iCloud Drive | MPL-2.0 | 987 MB | 0s | [compose.yml](stacks/syncthing/compose.yml) | [Install](https://open-source.store/tools/syncthing#install) |
| [Nextcloud](stacks/nextcloud/README.md) | Box, Dropbox, Google Drive, Apple iCloud Drive | AGPL-3.0 | 1662 MB | 22s | [compose.yml](stacks/nextcloud/compose.yml) | [Install](https://open-source.store/tools/nextcloud#install) |
| [Seafile](stacks/seafile/README.md) | Box, Dropbox, Google Drive, Apple iCloud Drive | GPL-2.0 | 2110 MB | 12s | [compose.yml](stacks/seafile/compose.yml) | [Install](https://open-source.store/tools/seafile#install) |

### CMS Core (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [WordPress](stacks/wordpress/README.md) | Adobe Experience Manager, Blogger, HubSpot CMS Hub, Kentico Xperience | GPL-2.0-or-later | 1232 MB | 10s | [compose.yml](stacks/wordpress/compose.yml) | [Install](https://open-source.store/tools/wordpress#install) |
| [Joomla](stacks/joomla/README.md) | Adobe Experience Manager, HubSpot CMS Hub, Kentico Xperience, Optimizely Content Cloud | GPL-2.0 | 1577 MB | 9s | [compose.yml](stacks/joomla/compose.yml) | [Install](https://open-source.store/tools/joomla#install) |
| [Drupal](stacks/drupal/README.md) | Adobe Experience Manager, HubSpot CMS Hub, Kentico Xperience, Optimizely Content Cloud | GPL-2.0-or-later | 2017 MB | 10s | [compose.yml](stacks/drupal/compose.yml) | [Install](https://open-source.store/tools/drupal#install) |

### Collaborative Documents (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [CodiMD](stacks/codimd/README.md) | Bit.ai, Box Notes, Dropbox Paper, Google Docs | AGPL-3.0 | 1429 MB | 9s | [compose.yml](stacks/codimd/compose.yml) | [Install](https://open-source.store/tools/codimd#install) |
| [HedgeDoc](stacks/hedgedoc/README.md) | Bit.ai, Box Notes, Dropbox Paper, Fellow | AGPL-3.0 | 1576 MB | 12s | [compose.yml](stacks/hedgedoc/compose.yml) | [Install](https://open-source.store/tools/hedgedoc#install) |
| [Etherpad](stacks/etherpad/README.md) | Apple iWork, Bit.ai, Box Notes, Dropbox Paper | Apache-2.0 | 1611 MB | 9s | [compose.yml](stacks/etherpad/compose.yml) | [Install](https://open-source.store/tools/etherpad#install) |

### CRM Core & Sales (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [EspoCRM](stacks/espocrm/README.md) | Close, Copper, Freshsales, HubSpot | AGPL-3.0 | 1597 MB | 12s | [compose.yml](stacks/espocrm/compose.yml) | [Install](https://open-source.store/tools/espocrm#install) |
| [Twenty](stacks/twenty/README.md) | Close, Copper, Freshsales, HubSpot | AGPL-3.0 | 3334 MB | 37s | [compose.yml](stacks/twenty/compose.yml) | [Install](https://open-source.store/tools/twenty#install) |

### Dashboards & Startpages (4)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Heimdall](stacks/heimdall/README.md) | Protopage, start.me | MIT | 1229 MB | 5s | [compose.yml](stacks/heimdall/compose.yml) | [Install](https://open-source.store/tools/heimdall#install) |
| [Homer](stacks/homer/README.md) | Protopage, start.me | Apache-2.0 | 1233 MB | 0s | [compose.yml](stacks/homer/compose.yml) | [Install](https://open-source.store/tools/homer#install) |
| [Flame](stacks/flame/README.md) | Protopage, start.me | MIT | 1331 MB | 4s | [compose.yml](stacks/flame/compose.yml) | [Install](https://open-source.store/tools/flame#install) |
| [Dashy](stacks/dashy/README.md) | Netvibes Dashboard, Protopage, start.me | MIT | 1336 MB | 3s | [compose.yml](stacks/dashy/compose.yml) | [Install](https://open-source.store/tools/dashy#install) |

### Data Orchestration (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Prefect](stacks/prefect/README.md) | Activeeon, Astronomer Cloud, AWS Step Functions, Control-M | Apache-2.0 | 1515 MB | 6s | [compose.yml](stacks/prefect/compose.yml) | [Install](https://open-source.store/tools/prefect#install) |
| [Kestra](stacks/kestra/README.md) | Activeeon, Astronomer Cloud, AWS Step Functions, Control-M | Apache-2.0 | 2064 MB | 12s | [compose.yml](stacks/kestra/compose.yml) | [Install](https://open-source.store/tools/kestra#install) |
| [Apache Airflow](stacks/apache-airflow/README.md) | Activeeon, Astronomer Cloud, AWS Step Functions, Control-M | Apache-2.0 | 2855 MB | 45s | [compose.yml](stacks/apache-airflow/compose.yml) | [Install](https://open-source.store/tools/apache-airflow#install) |

### Database Clients (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [DbGate](stacks/dbgate/README.md) | DataGrip, DBVisualizer, Sequel Ace Pro, TablePlus | GPL-3.0 | 1398 MB | 3s | [compose.yml](stacks/dbgate/compose.yml) | [Install](https://open-source.store/tools/dbgate#install) |

### Diagramming & Flowcharts (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [PlantUML](stacks/plantuml/README.md) | Cacoo, Creately, Gliffy, Lucidchart | LGPL-3.0 | 1583 MB | 3s | [compose.yml](stacks/plantuml/compose.yml) | [Install](https://open-source.store/tools/plantuml#install) |
| [Draw.io](stacks/draw-io/README.md) | Cacoo, Creately, Gliffy, Lucidchart | Apache-2.0 | 1595 MB | 3s | [compose.yml](stacks/draw-io/compose.yml) | [Install](https://open-source.store/tools/draw-io#install) |

### Digital Downloads & Sales (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Spree Commerce](stacks/spree/README.md) | — | BSD-3-Clause | 2261 MB | 15s | [compose.yml](stacks/spree/compose.yml) | [Install](https://open-source.store/tools/spree#install) |

### Distributed Tracing (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Jaeger](stacks/jaeger/README.md) | AWS X-Ray, Google Cloud Trace, Datadog Tracing, Dynatrace Tracing | Apache-2.0 | 274 MB | 0s | [compose.yml](stacks/jaeger/compose.yml) | [Install](https://open-source.store/tools/jaeger#install) |
| [Grafana Tempo](stacks/tempo/README.md) | AWS X-Ray, Google Cloud Trace, Datadog Tracing, Honeycomb | AGPL-3.0 | 277 MB | 0s | [compose.yml](stacks/tempo/compose.yml) | [Install](https://open-source.store/tools/tempo#install) |
| [Zipkin](stacks/zipkin/README.md) | AWS X-Ray, Google Cloud Trace, Dynatrace Tracing, Logz.io Distributed Tracing | Apache-2.0 | 538 MB | 3s | [compose.yml](stacks/zipkin/compose.yml) | [Install](https://open-source.store/tools/zipkin#install) |

### DNS & Ad-blocking (4)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Blocky](stacks/blocky/README.md) | AdGuard DNS, CleanBrowsing, Control D, DNSFilter | Apache-2.0 | 249 MB | 2s | [compose.yml](stacks/blocky/compose.yml) | [Install](https://open-source.store/tools/blocky#install) |
| [Pi-hole](stacks/pi-hole/README.md) | AdGuard DNS, Cisco Umbrella, CleanBrowsing, Cloudflare Gateway | EUPL-1.2 | 1234 MB | 3s | [compose.yml](stacks/pi-hole/compose.yml) | [Install](https://open-source.store/tools/pi-hole#install) |
| [AdGuard Home](stacks/adguard-home/README.md) | AdGuard DNS, Cisco Umbrella, CleanBrowsing, Cloudflare Gateway | GPL-3.0 | 1292 MB | 1s | [compose.yml](stacks/adguard-home/compose.yml) | [Install](https://open-source.store/tools/adguard-home#install) |
| [Technitium DNS Server](stacks/technitium-dns/README.md) | AdGuard DNS, Control D, NextDNS, Quad9 | GPL-3.0 | 1386 MB | 3s | [compose.yml](stacks/technitium-dns/compose.yml) | [Install](https://open-source.store/tools/technitium-dns#install) |

### Docs & Wikis (4)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Gollum](stacks/gollum/README.md) | Almanac, Nuclino, Slab, YouNeedAWiki | MIT | 374 MB | 3s | [compose.yml](stacks/gollum/compose.yml) | [Install](https://open-source.store/tools/gollum#install) |
| [Scalar](stacks/scalar/README.md) | Mintlify, Postman, Testfully | MIT | 1262 MB | 0s | [compose.yml](stacks/scalar/compose.yml) | [Install](https://open-source.store/tools/scalar#install) |
| [Raneto](stacks/raneto/README.md) | Almanac, KnowledgeOwl, Nuclino | MIT | 1328 MB | 4s | [compose.yml](stacks/raneto/compose.yml) | [Install](https://open-source.store/tools/raneto#install) |
| [MediaWiki](stacks/mediawiki/README.md) | Almanac, Coda, Flowlu, KnowledgeOwl | GPL-2.0 | 1978 MB | 9s | [compose.yml](stacks/mediawiki/compose.yml) | [Install](https://open-source.store/tools/mediawiki#install) |

### E-commerce Platforms (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Bagisto](stacks/bagisto/README.md) | Ecwid, Volusion, Wix eCommerce | MIT | 2257 MB | 4s | [compose.yml](stacks/bagisto/compose.yml) | [Install](https://open-source.store/tools/bagisto#install) |
| [Saleor](stacks/saleor/README.md) | BigCommerce, Magento Commerce, Salesforce Commerce Cloud, SAP Commerce Cloud | BSD-3-Clause | 2368 MB | 66s | [compose.yml](stacks/saleor/compose.yml) | [Install](https://open-source.store/tools/saleor#install) |

### Email Clients & Productivity (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Roundcube](stacks/roundcube/README.md) | Apple Mail, Canary Mail, eM Client, Mailbird | GPL-3.0 | 1353 MB | 3s | [compose.yml](stacks/roundcube/compose.yml) | [Install](https://open-source.store/tools/roundcube#install) |

### Email Marketing & Campaigns (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Notifuse](stacks/notifuse/README.md) | ActiveCampaign, AutoSend, Beehiiv, Bento | BUSL-1.1 | 1324 MB | 6s | [compose.yml](stacks/notifuse/compose.yml) | [Install](https://open-source.store/tools/notifuse#install) |
| [Mautic](stacks/mautic/README.md) | ActiveCampaign, AWeber, Brevo, Constant Contact | GPL-3.0 | 3644 MB | 12s | [compose.yml](stacks/mautic/compose.yml) | [Install](https://open-source.store/tools/mautic#install) |

### ERP Systems (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Odoo Community](stacks/odoo-community/README.md) | Acumatica, Clover, Epicor ERP, Epos Now | LGPL-3.0 | 1312 MB | 10s | [compose.yml](stacks/odoo-community/compose.yml) | [Install](https://open-source.store/tools/odoo-community#install) |
| [Dolibarr](stacks/dolibarr/README.md) | Acumatica, Microsoft Dynamics 365, Oracle NetSuite, Odoo Enterprise | GPL-3.0 | 1666 MB | 27s | [compose.yml](stacks/dolibarr/compose.yml) | [Install](https://open-source.store/tools/dolibarr#install) |
| [ERPNext](stacks/erpnext/README.md) | Acumatica, Clover, Epicor ERP, Epos Now | GPL-3.0 | 2037 MB | 37s | [compose.yml](stacks/erpnext/compose.yml) | [Install](https://open-source.store/tools/erpnext#install) |

### eSignature (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [DocuSeal](stacks/docuseal/README.md) | Adobe Acrobat Sign, DocuSign, Eversign, Dropbox Sign | AGPL-3.0 | 1508 MB | 9s | [compose.yml](stacks/docuseal/compose.yml) | [Install](https://open-source.store/tools/docuseal#install) |
| [OpenSign](stacks/opensign/README.md) | Adobe Acrobat Sign, DocuSign, Eversign, Dropbox Sign | AGPL-3.0 | 1712 MB | 13s | [compose.yml](stacks/opensign/compose.yml) | [Install](https://open-source.store/tools/opensign#install) |

### Forms & Surveys (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Formbricks](stacks/formbricks/README.md) | Alchemer, Formstack, Google Forms, Jotform | AGPL-3.0 | 2494 MB | 20s | [compose.yml](stacks/formbricks/compose.yml) | [Install](https://open-source.store/tools/formbricks#install) |

### Forums & Communities (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Lemmy](stacks/lemmy/README.md) | Discourse Cloud, Reddit Communities | AGPL-3.0 | 1330 MB | 18s | [compose.yml](stacks/lemmy/compose.yml) | [Install](https://open-source.store/tools/lemmy#install) |
| [NodeBB](stacks/nodebb/README.md) | Circle, Discourse Cloud, Invision Community Forum, Mighty Networks | GPL-3.0 | 1627 MB | 23s | [compose.yml](stacks/nodebb/compose.yml) | [Install](https://open-source.store/tools/nodebb#install) |

### Forums & Discussions (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Apache Answer](stacks/apache-answer/README.md) | Circle, Kajabi Communities, Mighty Networks, Skool | Apache-2.0 | 1472 MB | 3s | [compose.yml](stacks/apache-answer/compose.yml) | [Install](https://open-source.store/tools/apache-answer#install) |

### Git Platforms (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Gogs](stacks/gogs/README.md) | Assembla Git, AWS CodeCommit, Azure DevOps, Bitbucket | MIT | 1317 MB | 6s | [compose.yml](stacks/gogs/compose.yml) | [Install](https://open-source.store/tools/gogs#install) |
| [GitBucket](stacks/gitbucket/README.md) | Assembla Git, Bitbucket | Apache-2.0 | 1734 MB | 3s | [compose.yml](stacks/gitbucket/compose.yml) | [Install](https://open-source.store/tools/gitbucket#install) |
| [OneDev](stacks/onedev/README.md) | AWS CodeCommit, Azure DevOps | MIT | 3709 MB | 10s | [compose.yml](stacks/onedev/compose.yml) | [Install](https://open-source.store/tools/onedev#install) |

### Headless CMS (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Directus](stacks/directus/README.md) | Agility CMS, ButterCMS, Contentful, DatoCMS | LicenseRef-MSCL-1.0-GPL | 1570 MB | 18s | [compose.yml](stacks/directus/compose.yml) | [Install](https://open-source.store/tools/directus#install) |

### Helpdesk & Support (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [FreeScout](stacks/freescout/README.md) | Freshdesk, Front, Gorgias, HappyFox | AGPL-3.0 | 533 MB | 21s | [compose.yml](stacks/freescout/compose.yml) | [Install](https://open-source.store/tools/freescout#install) |
| [Chatwoot](stacks/chatwoot/README.md) | Freshdesk, Front, Gorgias, HappyFox | MIT | 2143 MB | 22s | [compose.yml](stacks/chatwoot/compose.yml) | [Install](https://open-source.store/tools/chatwoot#install) |

### Internal Tool Builders (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [NocoBase](stacks/nocobase/README.md) | Airplane, Airtable, AppSheet, OutSystems | LicenseRef-NocoBase-License-Agreement | 1784 MB | 16s | [compose.yml](stacks/nocobase/compose.yml) | [Install](https://open-source.store/tools/nocobase#install) |
| [Appsmith](stacks/appsmith/README.md) | AppSheet, Glide, Mendix, OutSystems | Apache-2.0 | 2330 MB | 58s | [compose.yml](stacks/appsmith/compose.yml) | [Install](https://open-source.store/tools/appsmith#install) |

### Issue & Bug Tracking (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Gitea](stacks/gitea/README.md) | Assembla, Axosoft, Backlog, DevTrack | MIT | 1483 MB | 9s | [compose.yml](stacks/gitea/compose.yml) | [Install](https://open-source.store/tools/gitea#install) |
| [Redmine](stacks/redmine/README.md) | Assembla, Axosoft, Backlog, DevTrack | GPL-2.0 | 1528 MB | 9s | [compose.yml](stacks/redmine/compose.yml) | [Install](https://open-source.store/tools/redmine#install) |
| [OpenProject](stacks/openproject/README.md) | Assembla, Axosoft, Backlog, DevTrack | GPL-3.0 | 3753 MB | 40s | [compose.yml](stacks/openproject/compose.yml) | [Install](https://open-source.store/tools/openproject#install) |

### Kanban Boards (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Kanboard](stacks/kanboard/README.md) | ClickUp, KanbanFlow, Kanban Tool, Planview LeanKit | MIT | 1265 MB | 0s | [compose.yml](stacks/kanboard/compose.yml) | [Install](https://open-source.store/tools/kanboard#install) |
| [Planka](stacks/planka/README.md) | ClickUp, KanbanFlow, Kanban Tool, Planview LeanKit | LicenseRef-Planka-Community-License-1.1 | 1461 MB | 6s | [compose.yml](stacks/planka/compose.yml) | [Install](https://open-source.store/tools/planka#install) |
| [Wekan](stacks/wekan/README.md) | ClickUp, KanbanFlow, Kanban Tool, Planview LeanKit | MIT | 1902 MB | 30s | [compose.yml](stacks/wekan/compose.yml) | [Install](https://open-source.store/tools/wekan#install) |

### Link-in-Bio Builders (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [LinkStack](stacks/linkstack/README.md) | Beacons, Biolinky, Campsite.bio, ContactInBio | AGPL-3.0 | 2474 MB | 1s | [compose.yml](stacks/linkstack/compose.yml) | [Install](https://open-source.store/tools/linkstack#install) |

### LLMOps & Evaluation (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Laminar](stacks/laminar/README.md) | LangChain, Pinecone | Apache-2.0 | 724 MB | 35s | [compose.yml](stacks/laminar/compose.yml) | [Install](https://open-source.store/tools/laminar#install) |
| [Langfuse](stacks/langfuse/README.md) | Arize AI, Braintrust, DeepEval Pro, Helicone Pro | MIT | 3333 MB | 17s | [compose.yml](stacks/langfuse/compose.yml) | [Install](https://open-source.store/tools/langfuse#install) |

### Local & Cloud LLM Interfaces (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [LibreChat](stacks/librechat/README.md) | ChatGPT, Claude, Copy.ai Chat, Jasper Chat | MIT | 1934 MB | 10s | [compose.yml](stacks/librechat/compose.yml) | [Install](https://open-source.store/tools/librechat#install) |
| [Open WebUI](stacks/open-webui/README.md) | Character.ai, ChatGPT, Claude, Perplexity AI | Open WebUI License | 2030 MB | 292s | [compose.yml](stacks/open-webui/compose.yml) | [Install](https://open-source.store/tools/open-webui#install) |

### Log Management (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Grafana Loki](stacks/loki/README.md) | AWS CloudWatch Logs, Coralogix, Loggly, Logz.io | AGPL-3.0 | 289 MB | 18s | [compose.yml](stacks/loki/compose.yml) | [Install](https://open-source.store/tools/loki#install) |
| [Fluentd](stacks/fluentd/README.md) | Logz.io, Papertrail | Apache-2.0 | 372 MB | 3s | [compose.yml](stacks/fluentd/compose.yml) | [Install](https://open-source.store/tools/fluentd#install) |
| [OpenObserve](stacks/openobserve/README.md) | Coralogix, Mezmo, Splunk, Sumo Logic | AGPL-3.0 | 1514 MB | 3s | [compose.yml](stacks/openobserve/compose.yml) | [Install](https://open-source.store/tools/openobserve#install) |

### Managed Databases (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [FerretDB](stacks/ferretdb/README.md) | MongoDB Atlas | Apache-2.0 | 478 MB | 7s | [compose.yml](stacks/ferretdb/compose.yml) | [Install](https://open-source.store/tools/ferretdb#install) |
| [Databend](stacks/databend/README.md) | BigQuery, RedShift, Snowflake | Apache-2.0 | 1356 MB | 6s | [compose.yml](stacks/databend/compose.yml) | [Install](https://open-source.store/tools/databend#install) |
| [ClickHouse](stacks/clickhouse/README.md) | — | Apache-2.0 | 1430 MB | 6s | [compose.yml](stacks/clickhouse/compose.yml) | [Install](https://open-source.store/tools/clickhouse#install) |

### Media Automation (5)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Bazarr](stacks/bazarr/README.md) | — | GPL-3.0 | 419 MB | 20s | [compose.yml](stacks/bazarr/compose.yml) | [Install](https://open-source.store/tools/bazarr#install) |
| [Lidarr](stacks/lidarr/README.md) | — | GPL-3.0 | 1320 MB | 3s | [compose.yml](stacks/lidarr/compose.yml) | [Install](https://open-source.store/tools/lidarr#install) |
| [Sonarr](stacks/sonarr/README.md) | Channels DVR, PlayOn, Plex DVR, TiVo Service | GPL-3.0 | 1328 MB | 3s | [compose.yml](stacks/sonarr/compose.yml) | [Install](https://open-source.store/tools/sonarr#install) |
| [Radarr](stacks/radarr/README.md) | — | GPL-3.0 | 1409 MB | 3s | [compose.yml](stacks/radarr/compose.yml) | [Install](https://open-source.store/tools/radarr#install) |
| [Prowlarr](stacks/prowlarr/README.md) | — | GPL-3.0 | 1428 MB | 3s | [compose.yml](stacks/prowlarr/compose.yml) | [Install](https://open-source.store/tools/prowlarr#install) |

### ML Experiment Tracking (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [MLflow](stacks/mlflow/README.md) | ClearML Pro, Comet ML, DataRobot, Domino Data Lab | Apache-2.0 | 2577 MB | 13s | [compose.yml](stacks/mlflow/compose.yml) | [Install](https://open-source.store/tools/mlflow#install) |

### Monitoring & Observability (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Prometheus](stacks/prometheus/README.md) | Datadog | Apache-2.0 | 288 MB | 0s | [compose.yml](stacks/prometheus/compose.yml) | [Install](https://open-source.store/tools/prometheus#install) |

### Music Self-Hosted (4)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Ampache](stacks/ampache/README.md) | Amazon Music, Apple Music, Deezer, Pandora | AGPL-3.0-or-later | 839 MB | 27s | [compose.yml](stacks/ampache/compose.yml) | [Install](https://open-source.store/tools/ampache#install) |
| [Navidrome](stacks/navidrome/README.md) | Amazon Music, Apple Music, Deezer, Qobuz | GPL-3.0 | 1291 MB | 3s | [compose.yml](stacks/navidrome/compose.yml) | [Install](https://open-source.store/tools/navidrome#install) |
| [Black Candy](stacks/blackcandy/README.md) | — | MIT | 1530 MB | 3s | [compose.yml](stacks/blackcandy/compose.yml) | [Install](https://open-source.store/tools/blackcandy#install) |
| [Koel](stacks/koel/README.md) | Amazon Music, Apple Music, Deezer, Pandora | MIT | 1598 MB | 12s | [compose.yml](stacks/koel/compose.yml) | [Install](https://open-source.store/tools/koel#install) |

### No-Code Databases (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Grist](stacks/grist/README.md) | Airtable, Coda Tables, Quickbase, Smartsheet | Apache-2.0 | 1572 MB | 3s | [compose.yml](stacks/grist/compose.yml) | [Install](https://open-source.store/tools/grist#install) |
| [Teable](stacks/teable/README.md) | Airtable, Microsoft Excel, Google Sheets, Hex | AGPL-3.0-only + additional brand terms | 2595 MB | 31s | [compose.yml](stacks/teable/compose.yml) | [Install](https://open-source.store/tools/teable#install) |
| [NocoDB](stacks/nocodb/README.md) | Airtable, AppSheet, Coda Tables, Glide | SUL-1.0 | 2982 MB | 27s | [compose.yml](stacks/nocodb/compose.yml) | [Install](https://open-source.store/tools/nocodb#install) |

### Object Storage (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [SeaweedFS](stacks/seaweedfs/README.md) | AWS S3, Azure Blob Storage, Backblaze B2, Cloudflare R2 | Apache-2.0 | 1532 MB | 17s | [compose.yml](stacks/seaweedfs/compose.yml) | [Install](https://open-source.store/tools/seaweedfs#install) |

### Office Suites (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [IronCalc](stacks/ironcalc/README.md) | Microsoft Excel, Google Sheets | MIT OR Apache-2.0 | 294 MB | 0s | [compose.yml](stacks/ironcalc/compose.yml) | [Install](https://open-source.store/tools/ironcalc#install) |
| [Collabora Online](stacks/collabora-online/README.md) | Apple iWork, Bit.ai, Box Notes, Dropbox Paper | MPL-2.0 | 676 MB | 4s | [compose.yml](stacks/collabora-online/compose.yml) | [Install](https://open-source.store/tools/collabora-online#install) |
| [CryptPad](stacks/cryptpad/README.md) | Apple iWork, Bit.ai, Box Notes, Dropbox Paper | AGPL-3.0 | 1722 MB | 4s | [compose.yml](stacks/cryptpad/compose.yml) | [Install](https://open-source.store/tools/cryptpad#install) |

### PaaS & Hosting (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Windmill](stacks/windmill/README.md) | Airplane, IFTTT, Make, Pipedream | AGPL-3.0-only | 1596 MB | 16s | [compose.yml](stacks/windmill/compose.yml) | [Install](https://open-source.store/tools/windmill#install) |

### Password Managers (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Vaultwarden](stacks/vaultwarden/README.md) | 1Password, Dashlane, LastPass, RoboForm | AGPL-3.0 | 259 MB | 0s | [compose.yml](stacks/vaultwarden/compose.yml) | [Install](https://open-source.store/tools/vaultwarden#install) |
| [Passbolt](stacks/passbolt/README.md) | CyberArk Conjur, Keeper, Keeper Secrets Manager | AGPL-3.0 | 1451 MB | 9s | [compose.yml](stacks/passbolt/compose.yml) | [Install](https://open-source.store/tools/passbolt#install) |
| [Bitwarden](stacks/bitwarden/README.md) | 1Password, Dashlane, Enpass, Keeper | AGPL-3.0 | 1693 MB | 18s | [compose.yml](stacks/bitwarden/compose.yml) | [Install](https://open-source.store/tools/bitwarden#install) |

### Payments & Billing (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [BTCPay Server](stacks/btcpay-server/README.md) | PayPal | MIT | 807 MB | 9s | [compose.yml](stacks/btcpay-server/compose.yml) | [Install](https://open-source.store/tools/btcpay-server#install) |
| [Invoice Ninja](stacks/invoice-ninja/README.md) | PayPal | Elastic-2.0 | 1909 MB | 17s | [compose.yml](stacks/invoice-ninja/compose.yml) | [Install](https://open-source.store/tools/invoice-ninja#install) |
| [Kill Bill](stacks/kill-bill/README.md) | Adyen, Authorize.Net, Braintree, Checkout.com | Apache-2.0 | 2227 MB | 11s | [compose.yml](stacks/kill-bill/compose.yml) | [Install](https://open-source.store/tools/kill-bill#install) |

### PDF Editors & Tools (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Stirling PDF](stacks/stirling-pdf/README.md) | Adobe Acrobat, Foxit PDF Editor, iLovePDF, Nitro PDF Pro | LGPL-3.0 | 1977 MB | 16s | [compose.yml](stacks/stirling-pdf/compose.yml) | [Install](https://open-source.store/tools/stirling-pdf#install) |

### Personal Knowledge Management (PKM) (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [SilverBullet](stacks/silverbullet/README.md) | Amplenote, Dynalist, Mem, Obsidian | MIT | 1230 MB | 0s | [compose.yml](stacks/silverbullet/compose.yml) | [Install](https://open-source.store/tools/silverbullet#install) |
| [Athens Research](stacks/athens/README.md) | Dynalist, Reflect, RemNote, Roam Research | MIT | 2901 MB | 12s | [compose.yml](stacks/athens/compose.yml) | [Install](https://open-source.store/tools/athens#install) |

### Personal Notes (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Trilium Notes](stacks/trilium-notes/README.md) | Apple Notes, Bear App, Craft, Evernote | AGPL-3.0 | 1513 MB | 3s | [compose.yml](stacks/trilium-notes/compose.yml) | [Install](https://open-source.store/tools/trilium-notes#install) |

### Photo Backup (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Piwigo](stacks/piwigo/README.md) | Amazon Photos Backup, Dropbox Photos, Google Photos App, iCloud Photos | GPL-2.0 | 1379 MB | 9s | [compose.yml](stacks/piwigo/compose.yml) | [Install](https://open-source.store/tools/piwigo#install) |
| [piGallery2](stacks/pigallery2/README.md) | Amazon Photos Backup, Dropbox Photos, Google Photos App, iCloud Photos | MIT | 1456 MB | 4s | [compose.yml](stacks/pigallery2/compose.yml) | [Install](https://open-source.store/tools/pigallery2#install) |

### Photo Management (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [PhotoPrism](stacks/photoprism/README.md) | Amazon Photos, Flickr, Google Photos, Adobe Lightroom | AGPL-3.0 | 1631 MB | 12s | [compose.yml](stacks/photoprism/compose.yml) | [Install](https://open-source.store/tools/photoprism#install) |
| [Lychee](stacks/lychee/README.md) | Amazon Photos, Flickr, Google Photos, SmugMug | MIT | 1823 MB | 17s | [compose.yml](stacks/lychee/compose.yml) | [Install](https://open-source.store/tools/lychee#install) |
| [Immich](stacks/immich/README.md) | Amazon Photos, Flickr, Google Photos, Adobe Lightroom | AGPL-3.0 | 2827 MB | 4s | [compose.yml](stacks/immich/compose.yml) | [Install](https://open-source.store/tools/immich#install) |

### Private Email & Alias Services (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [AnonAddy OSS](stacks/anonaddy-oss/README.md) | AnonAddy Premium, SimpleLogin Premium | AGPL-3.0 | 1214 MB | 12s | [compose.yml](stacks/anonaddy-oss/compose.yml) | [Install](https://open-source.store/tools/anonaddy-oss#install) |

### Project Management Suites (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Vikunja](stacks/vikunja/README.md) | Asana, Basecamp, Monday.com, Teamwork | AGPL-3.0 | 1209 MB | 9s | [compose.yml](stacks/vikunja/compose.yml) | [Install](https://open-source.store/tools/vikunja#install) |
| [Leantime](stacks/leantime/README.md) | Asana, Basecamp, Monday.com, Teamwork | AGPL-3.0 | 2026 MB | 9s | [compose.yml](stacks/leantime/compose.yml) | [Install](https://open-source.store/tools/leantime#install) |
| [Plane](stacks/plane/README.md) | Asana, Basecamp, Monday.com, Teamwork | AGPL-3.0 | 2338 MB | 99s | [compose.yml](stacks/plane/compose.yml) | [Install](https://open-source.store/tools/plane#install) |

### Prototyping & Wireframing (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Excalidraw](stacks/excalidraw/README.md) | Balsamiq Wireframes | MIT | 1284 MB | 0s | [compose.yml](stacks/excalidraw/compose.yml) | [Install](https://open-source.store/tools/excalidraw#install) |

### RSS Feed Readers (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [FreshRSS](stacks/freshrss/README.md) | Feedbin, Feeder, Feedly, Inoreader | AGPL-3.0 | 1219 MB | 0s | [compose.yml](stacks/freshrss/compose.yml) | [Install](https://open-source.store/tools/freshrss#install) |
| [CommaFeed](stacks/commafeed/README.md) | Feedbin, Feeder, Feedly, Inoreader | Apache-2.0 | 1300 MB | 3s | [compose.yml](stacks/commafeed/compose.yml) | [Install](https://open-source.store/tools/commafeed#install) |
| [Miniflux](stacks/miniflux/README.md) | Feedbin, Feeder, Feedly, Inoreader | Apache-2.0 | 1302 MB | 9s | [compose.yml](stacks/miniflux/compose.yml) | [Install](https://open-source.store/tools/miniflux#install) |

### Scheduling & Booking (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Easy!Appointments](stacks/easy-appointments/README.md) | Acuity Scheduling, Calendly, HubSpot Meetings, OnceHub | GPL-3.0 | 1833 MB | 11s | [compose.yml](stacks/easy-appointments/compose.yml) | [Install](https://open-source.store/tools/easy-appointments#install) |

### Search Engines (5)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Quickwit](stacks/quickwit/README.md) | Elasticsearch Service | Apache-2.0 | 250 MB | 6s | [compose.yml](stacks/quickwit/compose.yml) | [Install](https://open-source.store/tools/quickwit#install) |
| [ZincSearch](stacks/zincsearch/README.md) | Elasticsearch Service | Apache-2.0 | 268 MB | 0s | [compose.yml](stacks/zincsearch/compose.yml) | [Install](https://open-source.store/tools/zincsearch#install) |
| [Typesense](stacks/typesense/README.md) | Algolia, Cludo, Constructor.io, Coveo | GPL-3.0 | 287 MB | 3s | [compose.yml](stacks/typesense/compose.yml) | [Install](https://open-source.store/tools/typesense#install) |
| [Meilisearch](stacks/meilisearch/README.md) | Algolia, Cludo, Constructor.io, Sajari | MIT | 293 MB | 3s | [compose.yml](stacks/meilisearch/compose.yml) | [Install](https://open-source.store/tools/meilisearch#install) |
| [OpenSearch](stacks/opensearch/README.md) | Algolia, Cludo, Constructor.io, Coveo | Apache-2.0 | 1623 MB | 12s | [compose.yml](stacks/opensearch/compose.yml) | [Install](https://open-source.store/tools/opensearch#install) |

### Secrets Management (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Infisical](stacks/infisical/README.md) | Akeyless, AWS Secrets Manager, Azure Key Vault, CyberArk Conjur | MIT | 2202 MB | 18s | [compose.yml](stacks/infisical/compose.yml) | [Install](https://open-source.store/tools/infisical#install) |

### Smart Home & IoT (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Domoticz](stacks/domoticz/README.md) | Amazon Alexa, Apple Home, Aqara Home, Google Home | GPL-3.0 | 1349 MB | 3s | [compose.yml](stacks/domoticz/compose.yml) | [Install](https://open-source.store/tools/domoticz#install) |
| [Home Assistant](stacks/home-assistant/README.md) | Amazon Alexa, Apple Home, Aqara Home, Google Home | Apache-2.0 | 1606 MB | 4s | [compose.yml](stacks/home-assistant/compose.yml) | [Install](https://open-source.store/tools/home-assistant#install) |
| [Gladys Assistant](stacks/gladys-assistant/README.md) | Apple Home, Google Home, Samsung SmartThings | Apache-2.0 | 1820 MB | 6s | [compose.yml](stacks/gladys-assistant/compose.yml) | [Install](https://open-source.store/tools/gladys-assistant#install) |

### Team Chat & Collaboration (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Campfire](stacks/campfire/README.md) | Campsite, Chanty, Microsoft Teams, Pumble | MIT | 1691 MB | 4s | [compose.yml](stacks/campfire/compose.yml) | [Install](https://open-source.store/tools/campfire#install) |
| [Rocket.Chat](stacks/rocket-chat/README.md) | Chanty, Discord, Flock, Google Chat | MIT | 2436 MB | 16s | [compose.yml](stacks/rocket-chat/compose.yml) | [Install](https://open-source.store/tools/rocket-chat#install) |

### Team Wikis & Knowledge (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [BookStack](stacks/bookstack/README.md) | Archbee, Confluence, Document360, GitBook | MIT | 1404 MB | 19s | [compose.yml](stacks/bookstack/compose.yml) | [Install](https://open-source.store/tools/bookstack#install) |
| [DokuWiki](stacks/dokuwiki/README.md) | Archbee, Confluence, Document360, GitBook | GPL-2.0 | 1545 MB | 1s | [compose.yml](stacks/dokuwiki/compose.yml) | [Install](https://open-source.store/tools/dokuwiki#install) |
| [Wiki.js](stacks/wiki-js/README.md) | Archbee, Confluence, Document360, GitBook | AGPL-3.0 | 1621 MB | 9s | [compose.yml](stacks/wiki-js/compose.yml) | [Install](https://open-source.store/tools/wiki-js#install) |

### Time Tracking & Timesheet (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Kimai](stacks/kimai/README.md) | Clockify, Everhour, Harvest, Hubstaff | AGPL-3.0 | 1547 MB | 20s | [compose.yml](stacks/kimai/compose.yml) | [Install](https://open-source.store/tools/kimai#install) |

### Tunneling & Zero Trust (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [OpenZiti](stacks/openziti/README.md) | Cloudflare Zero Trust, Twingate, Zscaler Private Access | Apache-2.0 | 1387 MB | 12s | [compose.yml](stacks/openziti/compose.yml) | [Install](https://open-source.store/tools/openziti#install) |

### UI/UX Design (1)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Penpot](stacks/penpot/README.md) | Adobe XD, Axure RP, Figma, Framer | MPL-2.0 | 3098 MB | 6s | [compose.yml](stacks/penpot/compose.yml) | [Install](https://open-source.store/tools/penpot#install) |

### Uptime & Status Pages (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Gatus](stacks/gatus/README.md) | Better Uptime, HetrixTools, Oh Dear, Pingdom | Apache-2.0 | 1045 MB | 0s | [compose.yml](stacks/gatus/compose.yml) | [Install](https://open-source.store/tools/gatus#install) |
| [Uptime Kuma](stacks/uptime-kuma/README.md) | Better Uptime, HetrixTools, Oh Dear, Pingdom | MIT | 1430 MB | 4s | [compose.yml](stacks/uptime-kuma/compose.yml) | [Install](https://open-source.store/tools/uptime-kuma#install) |
| [Kener](stacks/kener/README.md) | BetterStack, Checkly, Datadog, FireHydrant | MIT | 1678 MB | 17s | [compose.yml](stacks/kener/compose.yml) | [Install](https://open-source.store/tools/kener#install) |

### URL Shorteners (3)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [YOURLS](stacks/yourls/README.md) | Bitly, BL.INK, Ow.ly, Rebrandly | MIT | 1289 MB | 6s | [compose.yml](stacks/yourls/compose.yml) | [Install](https://open-source.store/tools/yourls#install) |
| [Shlink](stacks/shlink/README.md) | Bitly, BL.INK, Ow.ly, Rebrandly | MIT | 1416 MB | 9s | [compose.yml](stacks/shlink/compose.yml) | [Install](https://open-source.store/tools/shlink#install) |
| [Kutt](stacks/kutt/README.md) | Bitly, BL.INK, Ow.ly, Rebrandly | MIT | 1512 MB | 4s | [compose.yml](stacks/kutt/compose.yml) | [Install](https://open-source.store/tools/kutt#install) |

### Vector Databases (4)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Qdrant](stacks/qdrant/README.md) | Elasticsearch Vector, Pinecone, Qdrant Cloud, Vespa Cloud | Apache-2.0 | 245 MB | 0s | [compose.yml](stacks/qdrant/compose.yml) | [Install](https://open-source.store/tools/qdrant#install) |
| [Chroma](stacks/chroma-db/README.md) | Weaviate Cloud, Milvus Zilliz | Apache-2.0 | 251 MB | 0s | [compose.yml](stacks/chroma-db/compose.yml) | [Install](https://open-source.store/tools/chroma-db#install) |
| [Weaviate](stacks/weaviate/README.md) | Elasticsearch Vector, Pinecone, Vespa Cloud, Weaviate Cloud | BSD-3-Clause | 280 MB | 3s | [compose.yml](stacks/weaviate/compose.yml) | [Install](https://open-source.store/tools/weaviate#install) |
| [Milvus](stacks/milvus/README.md) | Elasticsearch Vector, Kdb+, Pinecone, Qdrant Cloud | Apache-2.0 | 463 MB | 7s | [compose.yml](stacks/milvus/compose.yml) | [Install](https://open-source.store/tools/milvus#install) |

### Video Conferencing (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [MiroTalk](stacks/mirotalk/README.md) | BlueJeans, Google Meet, GoToMeeting, Skype | AGPL-3.0 | 1534 MB | 3s | [compose.yml](stacks/mirotalk/compose.yml) | [Install](https://open-source.store/tools/mirotalk#install) |
| [Jitsi Meet](stacks/jitsi-meet/README.md) | BlueJeans, Google Meet, GoToMeeting, Skype | Apache-2.0 | 1686 MB | 1s | [compose.yml](stacks/jitsi-meet/compose.yml) | [Install](https://open-source.store/tools/jitsi-meet#install) |

### VPN & Mesh Networks (2)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Headscale](stacks/headscale/README.md) | Perimeter 81, Tailscale Corporate, Twingate VPN | BSD-3-Clause | 1305 MB | 3s | [compose.yml](stacks/headscale/compose.yml) | [Install](https://open-source.store/tools/headscale#install) |
| [Netbird](stacks/netbird/README.md) | Appgate, Cisco Secure Access, Cloudflare Tunnel, Twingate | AGPL-3.0-only | 1375 MB | 16s | [compose.yml](stacks/netbird/compose.yml) | [Install](https://open-source.store/tools/netbird#install) |

### Web Analytics (4)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Shynet](stacks/shynet/README.md) | Clicky, Fathom Analytics, Google Analytics, Simple Analytics | Apache-2.0 | 1152 MB | 10s | [compose.yml](stacks/shynet/compose.yml) | [Install](https://open-source.store/tools/shynet#install) |
| [Umami](stacks/umami/README.md) | Clicky, Fathom Analytics, Google Analytics, GoSquared | MIT | 1651 MB | 18s | [compose.yml](stacks/umami/compose.yml) | [Install](https://open-source.store/tools/umami#install) |
| [Ackee](stacks/ackee/README.md) | Clicky, Fathom Analytics, Google Analytics, GoSquared | MIT | 1701 MB | 9s | [compose.yml](stacks/ackee/compose.yml) | [Install](https://open-source.store/tools/ackee#install) |
| [Plausible Analytics (Community Edition)](stacks/plausible-analytics/README.md) | Clicky, Fathom Analytics, Google Analytics, GoSquared | AGPL-3.0 | 1958 MB | 12s | [compose.yml](stacks/plausible-analytics/compose.yml) | [Install](https://open-source.store/tools/plausible-analytics#install) |

### Workflow Automation (4)

| App | Replaces | License | Peak RAM | Boot | Compose | Install Guide |
|---|---|---|---|---|---|---|
| [Node-RED](stacks/node-red/README.md) | IFTTT, Make, Workato, Zapier | Apache-2.0 | 354 MB | 4s | [compose.yml](stacks/node-red/compose.yml) | [Install](https://open-source.store/tools/node-red#install) |
| [Automatisch](stacks/automatisch/README.md) | IFTTT, Make, Zapier | AGPL-3.0 | 1610 MB | 12s | [compose.yml](stacks/automatisch/compose.yml) | [Install](https://open-source.store/tools/automatisch#install) |
| [Huginn](stacks/huginn/README.md) | IFTTT, Make, Workato, Zapier | MIT | 2359 MB | 17s | [compose.yml](stacks/huginn/compose.yml) | [Install](https://open-source.store/tools/huginn#install) |
| [Activepieces](stacks/activepieces/README.md) | Boomi, Celigo, IFTTT, Make | MIT | 3226 MB | 12s | [compose.yml](stacks/activepieces/compose.yml) | [Install](https://open-source.store/tools/activepieces#install) |
