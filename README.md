# SBOM Pulse — Public SBOM Archive & Community Requests

Public historical CycloneDX SBOM repository for **[SBOM Pulse](https://sbompulse.dev/)**.

- **`current/`** holds the latest **10** tracked releases per application.
- **`archive/`** permanently preserves releases older than the latest **10** plus superseded mutable tag digests (e.g., earlier `latest` builds).

## Quick Actions

- **Browse Interactive CVE & KEV Dashboard:** [https://sbompulse.dev/](https://sbompulse.dev/)
- **Request Pro Watchlist Alerts Early Access:** [New Early Access Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request a Platform / Container Image:** [Suggest a Container / Platform](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)

## Archive Totals

- **Tracked Applications:** 40 (40 with exported SBOMs)
- **Current SBOMs (`current/`):** 381
- **Historical SBOMs (`archive/`):** 122
- **Last Exported:** 2026-12-08T16:18:34+00:00

## Applications

| Application | Category | Current (`<=10`) | Archived (`>10`) | Live Tracker |
| --- | --- | ---: | ---: | --- |
| [AdGuard Home](./apps/adguard-home/README.md) | Networking & DNS | 10 | 5 | [CVE Report](https://sbompulse.dev/apps/adguard-home/) |
| [Authelia](./apps/authelia/README.md) | Security & Identity | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/authelia/) |
| [Authentik](./apps/authentik/README.md) | Security & Identity | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/authentik/) |
| [BookStack](./apps/bookstack/README.md) | Productivity & Notes | 10 | 3 | [CVE Report](https://sbompulse.dev/apps/bookstack/) |
| [Caddy](./apps/caddy/README.md) | Networking & Reverse Proxy | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/caddy/) |
| [Elasticsearch](./apps/elasticsearch/README.md) | Search & Analytics | 10 | 3 | [CVE Report](https://sbompulse.dev/apps/elasticsearch/) |
| [Frigate NVR](./apps/frigate/README.md) | Home Automation | 6 | 1 | [CVE Report](https://sbompulse.dev/apps/frigate/) |
| [Garage](./apps/garage/README.md) | Storage & Backups | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/garage/) |
| [Ghost](./apps/ghost/README.md) | Publishing & CMS | 10 | 9 | [CVE Report](https://sbompulse.dev/apps/ghost/) |
| [Gitea](./apps/gitea/README.md) | Developer Tools | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/gitea/) |
| [Grafana](./apps/grafana/README.md) | Monitoring & Observability | 10 | 5 | [CVE Report](https://sbompulse.dev/apps/grafana/) |
| [Home Assistant](./apps/home-assistant/README.md) | Home Automation | 10 | 5 | [CVE Report](https://sbompulse.dev/apps/home-assistant/) |
| [Immich](./apps/immich/README.md) | Media & Streaming | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/immich/) |
| [Jellyfin](./apps/jellyfin/README.md) | Media & Streaming | 10 | 3 | [CVE Report](https://sbompulse.dev/apps/jellyfin/) |
| [MariaDB](./apps/mariadb/README.md) | Databases | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/mariadb/) |
| [Mealie](./apps/mealie/README.md) | Productivity & Notes | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/mealie/) |
| [n8n](./apps/n8n/README.md) | Automation & Workflows | 10 | 19 | [CVE Report](https://sbompulse.dev/apps/n8n/) |
| [Nextcloud](./apps/nextcloud/README.md) | File Sync & Collaboration | 10 | 12 | [CVE Report](https://sbompulse.dev/apps/nextcloud/) |
| [NGINX](./apps/nginx/README.md) | Networking & Reverse Proxy | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/nginx/) |
| [Nginx Proxy Manager](./apps/nginx-proxy-manager/README.md) | Networking & Reverse Proxy | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/nginx-proxy-manager/) |
| [Ollama](./apps/ollama/README.md) | AI & LLMs | 10 | 4 | [CVE Report](https://sbompulse.dev/apps/ollama/) |
| [Open WebUI](./apps/open-webui/README.md) | AI & LLMs | 9 | 1 | [CVE Report](https://sbompulse.dev/apps/open-webui/) |
| [Overseerr](./apps/overseerr/README.md) | Media & Streaming | 1 | 0 | [CVE Report](https://sbompulse.dev/apps/overseerr/) |
| [Paperless-ngx](./apps/paperless-ngx/README.md) | Document Management | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/paperless-ngx/) |
| [Pi-hole](./apps/pihole/README.md) | Networking & DNS | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/pihole/) |
| [Plex Media Server](./apps/plex/README.md) | Media & Streaming | 10 | 4 | [CVE Report](https://sbompulse.dev/apps/plex/) |
| [Portainer CE](./apps/portainer/README.md) | Container Management | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/portainer/) |
| [PostgreSQL](./apps/postgres/README.md) | Databases | 10 | 6 | [CVE Report](https://sbompulse.dev/apps/postgres/) |
| [Prometheus](./apps/prometheus/README.md) | Monitoring & Observability | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/prometheus/) |
| [Prowlarr](./apps/prowlarr/README.md) | Media & Streaming | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/prowlarr/) |
| [Radarr](./apps/radarr/README.md) | Media & Streaming | 10 | 2 | [CVE Report](https://sbompulse.dev/apps/radarr/) |
| [Redis](./apps/redis/README.md) | Databases | 10 | 7 | [CVE Report](https://sbompulse.dev/apps/redis/) |
| [Sonarr](./apps/sonarr/README.md) | Media & Streaming | 10 | 2 | [CVE Report](https://sbompulse.dev/apps/sonarr/) |
| [Stirling PDF](./apps/stirling-pdf/README.md) | Document Management | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/stirling-pdf/) |
| [Syncthing](./apps/syncthing/README.md) | File Sync & Collaboration | 10 | 3 | [CVE Report](https://sbompulse.dev/apps/syncthing/) |
| [Traefik Proxy](./apps/traefik/README.md) | Networking & Reverse Proxy | 10 | 7 | [CVE Report](https://sbompulse.dev/apps/traefik/) |
| [Uptime Kuma](./apps/uptime-kuma/README.md) | Monitoring & Observability | 10 | 2 | [CVE Report](https://sbompulse.dev/apps/uptime-kuma/) |
| [Vaultwarden](./apps/vaultwarden/README.md) | Security & Identity | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/vaultwarden/) |
| [wg-easy (WireGuard)](./apps/wg-easy/README.md) | Networking & VPN | 10 | 1 | [CVE Report](https://sbompulse.dev/apps/wg-easy/) |
| [WordPress](./apps/wordpress/README.md) | Publishing & CMS | 5 | 1 | [CVE Report](https://sbompulse.dev/apps/wordpress/) |

---

### Data Accuracy Notice & Official Security Sources

SBOMs and vulnerability snapshots are generated using automated open-source tools ([Anchore Syft](https://github.com/anchore/syft), [Anchore Grype](https://github.com/anchore/grype), [OSV.dev](https://osv.dev/)) and are **not guaranteed to be 100% complete or accurate**. Always verify critical findings against upstream advisories:

[NVD](https://nvd.nist.gov/) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://www.first.org/epss/) · [GitHub Advisories](https://github.com/advisories) · [Alpine Security](https://security.alpinelinux.org/) · [Debian Security Tracker](https://security-tracker.debian.org/tracker/) · [Red Hat CVE DB](https://access.redhat.com/security/security-updates/cve)
