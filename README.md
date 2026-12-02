# Docker and SBOM CVE Tracker — Public SBOM Archive & Community Requests

Public historical CycloneDX SBOM repository for **[Docker and SBOM CVE Tracker](https://containerwatch-sbom.pages.dev/)**.

- **`current/`** holds the latest **10** tracked releases per application.
- **`archive/`** permanently preserves releases older than the latest **10** plus superseded mutable tag digests (e.g., earlier `latest` builds).

## Quick Actions

- **Browse Interactive CVE & KEV Dashboard:** [https://containerwatch-sbom.pages.dev/](https://containerwatch-sbom.pages.dev/)
- **Request Pro Watchlist Alerts Early Access:** [New Early Access Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request a Platform / Container Image:** [Suggest a Container / Platform](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)

## Archive Totals

- **Tracked Applications:** 40 (22 with exported SBOMs)
- **Current SBOMs (`current/`):** 203
- **Historical SBOMs (`archive/`):** 31
- **Last Exported:** 2026-12-02T03:21:18+00:00

## Applications

| Application | Category | Current (`<=10`) | Archived (`>10`) | Live Tracker |
| --- | --- | ---: | ---: | --- |
| [AdGuard Home](./apps/adguard-home/README.md) | Networking & DNS | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/adguard-home/) |
| [Authelia](./apps/authelia/README.md) | Security & Identity | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/authelia/) |
| [Authentik](./apps/authentik/README.md) | Security & Identity | 10 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/authentik/) |
| [BookStack](./apps/bookstack/README.md) | Productivity & Notes | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/bookstack/) |
| [Caddy](./apps/caddy/README.md) | Networking & Reverse Proxy | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/caddy/) |
| [Elasticsearch](./apps/elasticsearch/README.md) | Search & Analytics | 9 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/elasticsearch/) |
| [Frigate NVR](./apps/frigate/README.md) | Home Automation | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/frigate/) |
| [Ghost](./apps/ghost/README.md) | Publishing & CMS | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/ghost/) |
| [Gitea](./apps/gitea/README.md) | Developer Tools | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/gitea/) |
| [Grafana](./apps/grafana/README.md) | Monitoring & Observability | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/grafana/) |
| [Home Assistant](./apps/home-assistant/README.md) | Home Automation | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/home-assistant/) |
| [Immich](./apps/immich/README.md) | Media & Streaming | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/immich/) |
| [Jellyfin](./apps/jellyfin/README.md) | Media & Streaming | 10 | 2 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/jellyfin/) |
| [MariaDB](./apps/mariadb/README.md) | Databases | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/mariadb/) |
| [Mealie](./apps/mealie/README.md) | Productivity & Notes | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/mealie/) |
| [MinIO](./apps/minio/README.md) | Storage & Backups | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/minio/) |
| [n8n](./apps/n8n/README.md) | Automation & Workflows | 10 | 3 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/n8n/) |
| [Nextcloud](./apps/nextcloud/README.md) | File Sync & Collaboration | 10 | 12 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/nextcloud/) |
| [NGINX](./apps/nginx/README.md) | Networking & Reverse Proxy | 5 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/nginx/) |
| [Nginx Proxy Manager](./apps/nginx-proxy-manager/README.md) | Networking & Reverse Proxy | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/nginx-proxy-manager/) |
| [Ollama](./apps/ollama/README.md) | AI & LLMs | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/ollama/) |
| [Open WebUI](./apps/open-webui/README.md) | AI & LLMs | 9 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/open-webui/) |
| [Overseerr](./apps/overseerr/README.md) | Media & Streaming | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/overseerr/) |
| [Paperless-ngx](./apps/paperless-ngx/README.md) | Document Management | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/paperless-ngx/) |
| [Pi-hole](./apps/pihole/README.md) | Networking & DNS | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/pihole/) |
| [Plex Media Server](./apps/plex/README.md) | Media & Streaming | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/plex/) |
| [Portainer CE](./apps/portainer/README.md) | Container Management | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/portainer/) |
| [PostgreSQL](./apps/postgres/README.md) | Databases | 5 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/postgres/) |
| [Prometheus](./apps/prometheus/README.md) | Monitoring & Observability | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/prometheus/) |
| [Prowlarr](./apps/prowlarr/README.md) | Media & Streaming | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/prowlarr/) |
| [Radarr](./apps/radarr/README.md) | Media & Streaming | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/radarr/) |
| [Redis](./apps/redis/README.md) | Databases | 5 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/redis/) |
| [Sonarr](./apps/sonarr/README.md) | Media & Streaming | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/sonarr/) |
| [Stirling PDF](./apps/stirling-pdf/README.md) | Document Management | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/stirling-pdf/) |
| [Syncthing](./apps/syncthing/README.md) | File Sync & Collaboration | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/syncthing/) |
| [Traefik Proxy](./apps/traefik/README.md) | Networking & Reverse Proxy | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/traefik/) |
| [Uptime Kuma](./apps/uptime-kuma/README.md) | Monitoring & Observability | 10 | 2 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/uptime-kuma/) |
| [Vaultwarden](./apps/vaultwarden/README.md) | Security & Identity | 10 | 1 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/vaultwarden/) |
| [wg-easy (WireGuard)](./apps/wg-easy/README.md) | Networking & VPN | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/wg-easy/) |
| [WordPress](./apps/wordpress/README.md) | Publishing & CMS | 0 | 0 | [CVE Report](https://containerwatch-sbom.pages.dev/apps/wordpress/) |

---

### Data Accuracy Notice & Official Security Sources

SBOMs and vulnerability snapshots are generated using automated open-source tools ([Anchore Syft](https://github.com/anchore/syft), [Anchore Grype](https://github.com/anchore/grype), [OSV.dev](https://osv.dev/)) and are **not guaranteed to be 100% complete or accurate**. Always verify critical findings against upstream advisories:

[NVD](https://nvd.nist.gov/) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://www.first.org/epss/) · [GitHub Advisories](https://github.com/advisories) · [Alpine Security](https://security.alpinelinux.org/) · [Debian Security Tracker](https://security-tracker.debian.org/tracker/) · [Red Hat CVE DB](https://access.redhat.com/security/security-updates/cve)
