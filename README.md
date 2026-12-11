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

- **Tracked Applications:** 40 (40 with exported SBOMs)
- **Current SBOMs (`current/`):** 382
- **Historical SBOMs (`archive/`):** 186
- **Apps with Active VEX Statements:** 0
- **Last Exported:** 2026-12-11T21:39:16+00:00

## Applications

| Application | Category | Current (`<=10`) | Archived (`>10`) | VEX | Live Tracker |
| --- | --- | ---: | ---: | --- | --- |
| [AdGuard Home](./apps/adguard-home/README.md) | Networking & DNS | 10 | 5 | [placeholder](./apps/adguard-home/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/adguard-home/) |
| [Authelia](./apps/authelia/README.md) | Security & Identity | 10 | 1 | [placeholder](./apps/authelia/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/authelia/) |
| [Authentik](./apps/authentik/README.md) | Security & Identity | 10 | 2 | [placeholder](./apps/authentik/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/authentik/) |
| [BookStack](./apps/bookstack/README.md) | Productivity & Notes | 10 | 4 | [placeholder](./apps/bookstack/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/bookstack/) |
| [Caddy](./apps/caddy/README.md) | Networking & Reverse Proxy | 10 | 1 | [placeholder](./apps/caddy/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/caddy/) |
| [Elasticsearch](./apps/elasticsearch/README.md) | Search & Analytics | 10 | 7 | [placeholder](./apps/elasticsearch/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/elasticsearch/) |
| [Frigate NVR](./apps/frigate/README.md) | Home Automation | 6 | 1 | [placeholder](./apps/frigate/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/frigate/) |
| [Garage](./apps/garage/README.md) | Storage & Backups | 10 | 1 | [placeholder](./apps/garage/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/garage/) |
| [Ghost](./apps/ghost/README.md) | Publishing & CMS | 10 | 18 | [placeholder](./apps/ghost/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/ghost/) |
| [Gitea](./apps/gitea/README.md) | Developer Tools | 10 | 1 | [placeholder](./apps/gitea/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/gitea/) |
| [Grafana](./apps/grafana/README.md) | Monitoring & Observability | 10 | 5 | [placeholder](./apps/grafana/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/grafana/) |
| [Home Assistant](./apps/home-assistant/README.md) | Home Automation | 10 | 7 | [placeholder](./apps/home-assistant/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/home-assistant/) |
| [Immich](./apps/immich/README.md) | Media & Streaming | 10 | 1 | [placeholder](./apps/immich/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/immich/) |
| [Jellyfin](./apps/jellyfin/README.md) | Media & Streaming | 10 | 4 | [placeholder](./apps/jellyfin/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/jellyfin/) |
| [MariaDB](./apps/mariadb/README.md) | Databases | 10 | 1 | [placeholder](./apps/mariadb/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/mariadb/) |
| [Mealie](./apps/mealie/README.md) | Productivity & Notes | 10 | 1 | [placeholder](./apps/mealie/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/mealie/) |
| [n8n](./apps/n8n/README.md) | Automation & Workflows | 10 | 26 | [placeholder](./apps/n8n/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/n8n/) |
| [Nextcloud](./apps/nextcloud/README.md) | File Sync & Collaboration | 10 | 20 | [placeholder](./apps/nextcloud/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/nextcloud/) |
| [NGINX](./apps/nginx/README.md) | Networking & Reverse Proxy | 10 | 5 | [placeholder](./apps/nginx/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/nginx/) |
| [Nginx Proxy Manager](./apps/nginx-proxy-manager/README.md) | Networking & Reverse Proxy | 10 | 3 | [placeholder](./apps/nginx-proxy-manager/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/nginx-proxy-manager/) |
| [Ollama](./apps/ollama/README.md) | AI & LLMs | 10 | 6 | [placeholder](./apps/ollama/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/ollama/) |
| [Open WebUI](./apps/open-webui/README.md) | AI & LLMs | 9 | 1 | [placeholder](./apps/open-webui/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/open-webui/) |
| [Overseerr](./apps/overseerr/README.md) | Media & Streaming | 1 | 0 | [placeholder](./apps/overseerr/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/overseerr/) |
| [Paperless-ngx](./apps/paperless-ngx/README.md) | Document Management | 10 | 3 | [placeholder](./apps/paperless-ngx/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/paperless-ngx/) |
| [Pi-hole](./apps/pihole/README.md) | Networking & DNS | 10 | 1 | [placeholder](./apps/pihole/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/pihole/) |
| [Plex Media Server](./apps/plex/README.md) | Media & Streaming | 10 | 4 | [placeholder](./apps/plex/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/plex/) |
| [Portainer CE](./apps/portainer/README.md) | Container Management | 10 | 5 | [placeholder](./apps/portainer/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/portainer/) |
| [PostgreSQL](./apps/postgres/README.md) | Databases | 10 | 6 | [placeholder](./apps/postgres/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/postgres/) |
| [Prometheus](./apps/prometheus/README.md) | Monitoring & Observability | 10 | 4 | [placeholder](./apps/prometheus/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/prometheus/) |
| [Prowlarr](./apps/prowlarr/README.md) | Media & Streaming | 10 | 2 | [placeholder](./apps/prowlarr/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/prowlarr/) |
| [Radarr](./apps/radarr/README.md) | Media & Streaming | 10 | 2 | [placeholder](./apps/radarr/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/radarr/) |
| [Redis](./apps/redis/README.md) | Databases | 10 | 12 | [placeholder](./apps/redis/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/redis/) |
| [Sonarr](./apps/sonarr/README.md) | Media & Streaming | 10 | 2 | [placeholder](./apps/sonarr/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/sonarr/) |
| [Stirling PDF](./apps/stirling-pdf/README.md) | Document Management | 10 | 1 | [placeholder](./apps/stirling-pdf/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/stirling-pdf/) |
| [Syncthing](./apps/syncthing/README.md) | File Sync & Collaboration | 10 | 3 | [placeholder](./apps/syncthing/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/syncthing/) |
| [Traefik Proxy](./apps/traefik/README.md) | Networking & Reverse Proxy | 10 | 13 | [placeholder](./apps/traefik/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/traefik/) |
| [Uptime Kuma](./apps/uptime-kuma/README.md) | Monitoring & Observability | 10 | 2 | [placeholder](./apps/uptime-kuma/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/uptime-kuma/) |
| [Vaultwarden](./apps/vaultwarden/README.md) | Security & Identity | 10 | 1 | [placeholder](./apps/vaultwarden/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/vaultwarden/) |
| [wg-easy (WireGuard)](./apps/wg-easy/README.md) | Networking & VPN | 10 | 1 | [placeholder](./apps/wg-easy/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/wg-easy/) |
| [WordPress](./apps/wordpress/README.md) | Publishing & CMS | 6 | 3 | [placeholder](./apps/wordpress/vex.openvex.json) | [CVE Report](https://sbompulse.dev/apps/wordpress/) |

---

### Data Accuracy Notice & Official Security Sources

SBOMs and vulnerability snapshots are generated using automated open-source tools ([Anchore Syft](https://github.com/anchore/syft), [Anchore Grype](https://github.com/anchore/grype), [OSV.dev](https://osv.dev/)) and are **not guaranteed to be 100% complete or accurate**. Always verify critical findings against upstream advisories:

[NVD](https://nvd.nist.gov/) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://www.first.org/epss/) · [GitHub Advisories](https://github.com/advisories) · [Alpine Security](https://security.alpinelinux.org/) · [Debian Security Tracker](https://security-tracker.debian.org/tracker/) · [Red Hat CVE DB](https://access.redhat.com/security/security-updates/cve)
