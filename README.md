# SBOM Pulse — Public SBOM Archive & Community Requests

Public historical CycloneDX SBOM repository for **[SBOM Pulse](https://sbompulse.dev/)**.

- **`current/`** holds the latest **10** tracked releases per application.
- **`archive/`** permanently preserves releases older than the latest **10** plus superseded mutable tag digests (e.g., earlier `latest` builds).
- **`vex.openvex.json`** lives in each `apps/<slug>/` folder alongside its SBOMs (empty placeholders are ignored by CI until populated).

## Quick Actions

- **Browse Interactive CVE & KEV Dashboard:** [https://sbompulse.dev/](https://sbompulse.dev/)
- **Submit a Per-Container VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Alerts Early Access:** [New Early Access Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request a Platform / Container Image:** [Suggest a Container / Platform](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)

## Archive Totals

- **Tracked Applications:** 102 (102 with exported SBOMs)
- **Current SBOMs (`current/`):** 971
- **Historical SBOMs (`archive/`):** 529
- **Apps with Active VEX Statements:** 0
- **Last Exported:** 2026-12-29T13:58:33+00:00

## Applications

| Application | Category | Current (`<=10`) | Archived (`>10`) | VEX | Live Tracker |
| --- | --- | ---: | ---: | --- | --- |
| [Activepieces](./apps/activepieces/README.md) | Automation & Workflows | 10 | 1 | [placeholder](./apps/activepieces/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/activepieces/) |
| [AdGuard Home](./apps/adguard-home/README.md) | Networking & DNS | 10 | 7 | [placeholder](./apps/adguard-home/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/adguard-home/) |
| [Prometheus Alertmanager](./apps/alertmanager/README.md) | Monitoring & Observability | 10 | 1 | [placeholder](./apps/alertmanager/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/alertmanager/) |
| [Alpine Linux](./apps/alpine/README.md) | Base Images & Runtimes | 10 | 1 | [placeholder](./apps/alpine/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/alpine/) |
| [Audiobookshelf](./apps/audiobookshelf/README.md) | Media & Streaming | 10 | 5 | [placeholder](./apps/audiobookshelf/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/audiobookshelf/) |
| [Authelia](./apps/authelia/README.md) | Security & Identity | 10 | 1 | [placeholder](./apps/authelia/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/authelia/) |
| [Authentik](./apps/authentik/README.md) | Security & Identity | 10 | 3 | [placeholder](./apps/authentik/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/authentik/) |
| [Beszel](./apps/beszel/README.md) | Monitoring & Observability | 10 | 1 | [placeholder](./apps/beszel/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/beszel/) |
| [BookStack](./apps/bookstack/README.md) | Productivity & Notes | 10 | 7 | [placeholder](./apps/bookstack/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/bookstack/) |
| [BusyBox](./apps/busybox/README.md) | Base Images & Runtimes | 10 | 1 | [placeholder](./apps/busybox/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/busybox/) |
| [Caddy](./apps/caddy/README.md) | Networking & Reverse Proxy | 10 | 1 | [placeholder](./apps/caddy/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/caddy/) |
| [ClickHouse](./apps/clickhouse/README.md) | Databases | 10 | 33 | [placeholder](./apps/clickhouse/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/clickhouse/) |
| [Cloudflare Tunnel (cloudflared)](./apps/cloudflared/README.md) | Networking & VPN | 10 | 3 | [placeholder](./apps/cloudflared/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/cloudflared/) |
| [code-server (VS Code)](./apps/code-server/README.md) | Developer Tools | 10 | 7 | [placeholder](./apps/code-server/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/code-server/) |
| [CoreDNS](./apps/coredns/README.md) | Networking & DNS | 10 | 1 | [placeholder](./apps/coredns/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/coredns/) |
| [Apache CouchDB](./apps/couchdb/README.md) | Databases | 10 | 3 | [placeholder](./apps/couchdb/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/couchdb/) |
| [CrowdSec](./apps/crowdsec/README.md) | Security & Identity | 10 | 1 | [placeholder](./apps/crowdsec/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/crowdsec/) |
| [Debian Slim](./apps/debian/README.md) | Base Images & Runtimes | 10 | 4 | [placeholder](./apps/debian/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/debian/) |
| [Dockge](./apps/dockge/README.md) | Container Management | 10 | 1 | [placeholder](./apps/dockge/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/dockge/) |
| [Dozzle](./apps/dozzle/README.md) | Container Management | 10 | 7 | [placeholder](./apps/dozzle/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/dozzle/) |
| [Eclipse Temurin (Java)](./apps/eclipse-temurin/README.md) | Base Images & Runtimes | 4 | 0 | [placeholder](./apps/eclipse-temurin/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/eclipse-temurin/) |
| [Elasticsearch](./apps/elasticsearch/README.md) | Search & Analytics | 10 | 14 | [placeholder](./apps/elasticsearch/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/elasticsearch/) |
| [Envoy Proxy](./apps/envoy/README.md) | Networking & Reverse Proxy | 4 | 0 | [placeholder](./apps/envoy/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/envoy/) |
| [File Browser](./apps/filebrowser/README.md) | File Sync & Collaboration | 10 | 1 | [placeholder](./apps/filebrowser/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/filebrowser/) |
| [Frigate NVR](./apps/frigate/README.md) | Home Automation | 6 | 1 | [placeholder](./apps/frigate/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/frigate/) |
| [Garage](./apps/garage/README.md) | Storage & Backups | 10 | 1 | [placeholder](./apps/garage/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/garage/) |
| [Ghost](./apps/ghost/README.md) | Publishing & CMS | 10 | 35 | [placeholder](./apps/ghost/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/ghost/) |
| [Gitea](./apps/gitea/README.md) | Developer Tools | 10 | 5 | [placeholder](./apps/gitea/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/gitea/) |
| [GitLab CE](./apps/gitlab-ce/README.md) | Developer Tools | 10 | 3 | [placeholder](./apps/gitlab-ce/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/gitlab-ce/) |
| [Go (Golang)](./apps/golang/README.md) | Base Images & Runtimes | 10 | 2 | [placeholder](./apps/golang/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/golang/) |
| [Grafana](./apps/grafana/README.md) | Monitoring & Observability | 10 | 9 | [placeholder](./apps/grafana/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/grafana/) |
| [HAProxy](./apps/haproxy/README.md) | Networking & Reverse Proxy | 10 | 11 | [placeholder](./apps/haproxy/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/haproxy/) |
| [Home Assistant](./apps/home-assistant/README.md) | Home Automation | 10 | 11 | [placeholder](./apps/home-assistant/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/home-assistant/) |
| [Homepage](./apps/homepage/README.md) | Container Management | 10 | 3 | [placeholder](./apps/homepage/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/homepage/) |
| [Apache HTTP Server](./apps/httpd/README.md) | Networking & Reverse Proxy | 10 | 2 | [placeholder](./apps/httpd/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/httpd/) |
| [Immich](./apps/immich/README.md) | Media & Streaming | 10 | 4 | [placeholder](./apps/immich/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/immich/) |
| [Infisical](./apps/infisical/README.md) | Security & Identity | 10 | 8 | [placeholder](./apps/infisical/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/infisical/) |
| [InfluxDB](./apps/influxdb/README.md) | Databases | 10 | 2 | [placeholder](./apps/influxdb/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/influxdb/) |
| [Jaeger](./apps/jaeger/README.md) | Monitoring & Observability | 10 | 1 | [placeholder](./apps/jaeger/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/jaeger/) |
| [Jellyfin](./apps/jellyfin/README.md) | Media & Streaming | 10 | 7 | [placeholder](./apps/jellyfin/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/jellyfin/) |
| [Jellyseerr](./apps/jellyseerr/README.md) | Media & Streaming | 10 | 1 | [placeholder](./apps/jellyseerr/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/jellyseerr/) |
| [Jenkins](./apps/jenkins/README.md) | Developer Tools | 5 | 0 | [placeholder](./apps/jenkins/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/jenkins/) |
| [Apache Kafka](./apps/kafka/README.md) | Messaging & Streaming | 10 | 2 | [placeholder](./apps/kafka/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/kafka/) |
| [Keycloak](./apps/keycloak/README.md) | Security & Identity | 10 | 5 | [placeholder](./apps/keycloak/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/keycloak/) |
| [Komodo](./apps/komodo/README.md) | Container Management | 10 | 1 | [placeholder](./apps/komodo/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/komodo/) |
| [Grafana Loki](./apps/loki/README.md) | Monitoring & Observability | 5 | 0 | [placeholder](./apps/loki/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/loki/) |
| [MariaDB](./apps/mariadb/README.md) | Databases | 10 | 4 | [placeholder](./apps/mariadb/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/mariadb/) |
| [Mealie](./apps/mealie/README.md) | Productivity & Notes | 10 | 3 | [placeholder](./apps/mealie/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/mealie/) |
| [Meilisearch](./apps/meilisearch/README.md) | Search & Analytics | 10 | 3 | [placeholder](./apps/meilisearch/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/meilisearch/) |
| [Memcached](./apps/memcached/README.md) | Databases | 10 | 2 | [placeholder](./apps/memcached/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/memcached/) |
| [MongoDB](./apps/mongo/README.md) | Databases | 10 | 1 | [placeholder](./apps/mongo/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/mongo/) |
| [Eclipse Mosquitto](./apps/mosquitto/README.md) | Messaging & Streaming | 10 | 1 | [placeholder](./apps/mosquitto/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/mosquitto/) |
| [MySQL](./apps/mysql/README.md) | Databases | 10 | 5 | [placeholder](./apps/mysql/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/mysql/) |
| [n8n](./apps/n8n/README.md) | Automation & Workflows | 10 | 50 | [placeholder](./apps/n8n/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/n8n/) |
| [NATS](./apps/nats/README.md) | Messaging & Streaming | 10 | 1 | [placeholder](./apps/nats/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/nats/) |
| [Navidrome](./apps/navidrome/README.md) | Media & Streaming | 9 | 1 | [placeholder](./apps/navidrome/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/navidrome/) |
| [Neo4j](./apps/neo4j/README.md) | Databases | 10 | 4 | [placeholder](./apps/neo4j/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/neo4j/) |
| [Nextcloud](./apps/nextcloud/README.md) | File Sync & Collaboration | 10 | 36 | [placeholder](./apps/nextcloud/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/nextcloud/) |
| [NGINX](./apps/nginx/README.md) | Networking & Reverse Proxy | 10 | 7 | [placeholder](./apps/nginx/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/nginx/) |
| [Nginx Proxy Manager](./apps/nginx-proxy-manager/README.md) | Networking & Reverse Proxy | 10 | 3 | [placeholder](./apps/nginx-proxy-manager/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/nginx-proxy-manager/) |
| [Node.js](./apps/node/README.md) | Base Images & Runtimes | 10 | 2 | [placeholder](./apps/node/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/node/) |
| [Prometheus Node Exporter](./apps/node-exporter/README.md) | Monitoring & Observability | 10 | 1 | [placeholder](./apps/node-exporter/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/node-exporter/) |
| [Node-RED](./apps/nodered/README.md) | Automation & Workflows | 10 | 3 | [placeholder](./apps/nodered/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/nodered/) |
| [Ollama](./apps/ollama/README.md) | AI & LLMs | 10 | 14 | [placeholder](./apps/ollama/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/ollama/) |
| [Open WebUI](./apps/open-webui/README.md) | AI & LLMs | 9 | 4 | [placeholder](./apps/open-webui/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/open-webui/) |
| [OpenSearch](./apps/opensearch/README.md) | Search & Analytics | 10 | 1 | [placeholder](./apps/opensearch/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/opensearch/) |
| [Outline](./apps/outline/README.md) | Productivity & Notes | 10 | 4 | [placeholder](./apps/outline/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/outline/) |
| [Overseerr](./apps/overseerr/README.md) | Media & Streaming | 1 | 0 | [placeholder](./apps/overseerr/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/overseerr/) |
| [Paperless-ngx](./apps/paperless-ngx/README.md) | Document Management | 10 | 8 | [placeholder](./apps/paperless-ngx/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/paperless-ngx/) |
| [PHP](./apps/php/README.md) | Base Images & Runtimes | 10 | 4 | [placeholder](./apps/php/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/php/) |
| [Pi-hole](./apps/pihole/README.md) | Networking & DNS | 10 | 3 | [placeholder](./apps/pihole/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/pihole/) |
| [Plex Media Server](./apps/plex/README.md) | Media & Streaming | 10 | 13 | [placeholder](./apps/plex/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/plex/) |
| [Portainer CE](./apps/portainer/README.md) | Container Management | 10 | 9 | [placeholder](./apps/portainer/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/portainer/) |
| [PostgreSQL](./apps/postgres/README.md) | Databases | 10 | 11 | [placeholder](./apps/postgres/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/postgres/) |
| [Prometheus](./apps/prometheus/README.md) | Monitoring & Observability | 10 | 4 | [placeholder](./apps/prometheus/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/prometheus/) |
| [Prowlarr](./apps/prowlarr/README.md) | Media & Streaming | 10 | 4 | [placeholder](./apps/prowlarr/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/prowlarr/) |
| [Python](./apps/python/README.md) | Base Images & Runtimes | 10 | 5 | [placeholder](./apps/python/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/python/) |
| [Qdrant](./apps/qdrant/README.md) | Databases | 10 | 3 | [placeholder](./apps/qdrant/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/qdrant/) |
| [RabbitMQ](./apps/rabbitmq/README.md) | Messaging & Streaming | 10 | 1 | [placeholder](./apps/rabbitmq/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/rabbitmq/) |
| [Radarr](./apps/radarr/README.md) | Media & Streaming | 10 | 5 | [placeholder](./apps/radarr/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/radarr/) |
| [Redis](./apps/redis/README.md) | Databases | 10 | 15 | [placeholder](./apps/redis/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/redis/) |
| [Docker Registry (Distribution)](./apps/registry/README.md) | Container Management | 10 | 3 | [placeholder](./apps/registry/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/registry/) |
| [Rust](./apps/rust/README.md) | Base Images & Runtimes | 10 | 4 | [placeholder](./apps/rust/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/rust/) |
| [RustFS](./apps/rustfs/README.md) | Storage & Backups | 10 | 1 | [placeholder](./apps/rustfs/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/rustfs/) |
| [SonarQube](./apps/sonarqube/README.md) | Developer Tools | 8 | 0 | [placeholder](./apps/sonarqube/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/sonarqube/) |
| [Sonarr](./apps/sonarr/README.md) | Media & Streaming | 10 | 5 | [placeholder](./apps/sonarr/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/sonarr/) |
| [Stirling PDF](./apps/stirling-pdf/README.md) | Document Management | 10 | 7 | [placeholder](./apps/stirling-pdf/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/stirling-pdf/) |
| [Syncthing](./apps/syncthing/README.md) | File Sync & Collaboration | 10 | 3 | [placeholder](./apps/syncthing/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/syncthing/) |
| [TimescaleDB](./apps/timescaledb/README.md) | Databases | 10 | 1 | [placeholder](./apps/timescaledb/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/timescaledb/) |
| [Traefik Proxy](./apps/traefik/README.md) | Networking & Reverse Proxy | 10 | 19 | [placeholder](./apps/traefik/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/traefik/) |
| [Aqua Trivy](./apps/trivy/README.md) | Security & Identity | 10 | 1 | [placeholder](./apps/trivy/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/trivy/) |
| [Ubuntu](./apps/ubuntu/README.md) | Base Images & Runtimes | 10 | 0 | [placeholder](./apps/ubuntu/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/ubuntu/) |
| [Uptime Kuma](./apps/uptime-kuma/README.md) | Monitoring & Observability | 10 | 2 | [placeholder](./apps/uptime-kuma/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/uptime-kuma/) |
| [Valkey](./apps/valkey/README.md) | Databases | 10 | 5 | [placeholder](./apps/valkey/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/valkey/) |
| [HashiCorp Vault](./apps/vault/README.md) | Security & Identity | 10 | 3 | [placeholder](./apps/vault/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/vault/) |
| [Vaultwarden](./apps/vaultwarden/README.md) | Security & Identity | 10 | 5 | [placeholder](./apps/vaultwarden/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/vaultwarden/) |
| [VictoriaMetrics](./apps/victoria-metrics/README.md) | Monitoring & Observability | 10 | 3 | [placeholder](./apps/victoria-metrics/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/victoria-metrics/) |
| [wg-easy (WireGuard)](./apps/wg-easy/README.md) | Networking & VPN | 10 | 1 | [placeholder](./apps/wg-easy/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/wg-easy/) |
| [Wiki.js](./apps/wikijs/README.md) | Productivity & Notes | 10 | 4 | [placeholder](./apps/wikijs/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/wikijs/) |
| [Woodpecker CI](./apps/woodpecker/README.md) | Developer Tools | 4 | 0 | [placeholder](./apps/woodpecker/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/woodpecker/) |
| [WordPress](./apps/wordpress/README.md) | Publishing & CMS | 6 | 6 | [placeholder](./apps/wordpress/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/wordpress/) |
| [ZITADEL](./apps/zitadel/README.md) | Security & Identity | 10 | 3 | [placeholder](./apps/zitadel/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/zitadel/) |

---

### Data Accuracy Notice & Official Security Sources

SBOMs and vulnerability snapshots are generated using automated open-source tools ([Anchore Syft](https://github.com/anchore/syft), [Anchore Grype](https://github.com/anchore/grype), [OSV.dev](https://osv.dev/)) and are **not guaranteed to be 100% complete or accurate**. Always verify critical findings against upstream advisories:

[NVD](https://nvd.nist.gov/) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://www.first.org/epss/) · [GitHub Advisories](https://github.com/advisories) · [Alpine Security](https://security.alpinelinux.org/) · [Debian Security Tracker](https://security-tracker.debian.org/tracker/) · [Red Hat CVE DB](https://access.redhat.com/security/security-updates/cve)
