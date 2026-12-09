# Portainer CE — Historical SBOM Archive

Lightweight container management UI for Docker, Swarm, and Kubernetes.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/portainer/](https://sbompulse.dev/apps/portainer/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-09T18:42:53+00:00

## VEX Exclusions

Per-container VEX statements for `Portainer CE` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/portainer/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `0896b627101b` | - | 313 | 0 | 0C / 11H | 82.9 | [official--latest__0896b627101b.cdx.json.gz](./current/official--latest__0896b627101b.cdx.json.gz) |
| official | `alpine` | `a57b485e781e` | alpine 3.24.4 | 408 | 0 | 1C / 20H | 100.0 | [official--alpine__a57b485e781e.cdx.json.gz](./current/official--alpine__a57b485e781e.cdx.json.gz) |
| official | `2.45.4-alpine` | `a57b485e781e` | alpine 3.24.4 | 408 | 0 | 1C / 20H | 100.0 | [official--2.45.4-alpine__a57b485e781e.cdx.json.gz](./current/official--2.45.4-alpine__a57b485e781e.cdx.json.gz) |
| official | `2.45.4` | `0896b627101b` | - | 313 | 0 | 0C / 11H | 82.9 | [official--2.45.4__0896b627101b.cdx.json.gz](./current/official--2.45.4__0896b627101b.cdx.json.gz) |
| official | `2.45.3-alpine` | `4b491964e663` | alpine 3.24.3 | 408 | 0 | 1C / 20H | 100.0 | [official--2.45.3-alpine__4b491964e663.cdx.json.gz](./current/official--2.45.3-alpine__4b491964e663.cdx.json.gz) |
| official | `2.45.3` | `1c9fd7e7a199` | - | 313 | 0 | 0C / 11H | 82.9 | [official--2.45.3__1c9fd7e7a199.cdx.json.gz](./current/official--2.45.3__1c9fd7e7a199.cdx.json.gz) |
| official | `2.45.2-alpine` | `631a1b0cfa90` | alpine 3.24.2 | 408 | 0 | 3C / 34H | 100.0 | [official--2.45.2-alpine__631a1b0cfa90.cdx.json.gz](./current/official--2.45.2-alpine__631a1b0cfa90.cdx.json.gz) |
| official | `2.45.2` | `0dff57819c64` | - | 313 | 0 | 2C / 20H | 100.0 | [official--2.45.2__0dff57819c64.cdx.json.gz](./current/official--2.45.2__0dff57819c64.cdx.json.gz) |
| official | `2.45.1-alpine` | `90e250a68377` | alpine 3.24.1 | 408 | 0 | 5C / 41H | 100.0 | [official--2.45.1-alpine__90e250a68377.cdx.json.gz](./current/official--2.45.1-alpine__90e250a68377.cdx.json.gz) |
| official | `2.45.1` | `93f35e85d013` | - | 313 | 0 | 2C / 20H | 100.0 | [official--2.45.1__93f35e85d013.cdx.json.gz](./current/official--2.45.1__93f35e85d013.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `2.45.0-alpine` | `27eca3596301` | alpine 3.24.1 | 408 | 0 | 5C / 50H | 100.0 | [official--2.45.0-alpine__27eca3596301.cdx.json.gz](./archive/official--2.45.0-alpine__27eca3596301.cdx.json.gz) |
