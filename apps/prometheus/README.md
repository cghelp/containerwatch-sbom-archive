# Prometheus — Historical SBOM Archive

Time-series metrics collection, alerting toolkit, and monitoring system.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/prometheus/](https://sbompulse.dev/apps/prometheus/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-30T13:00:06+00:00

## VEX Exclusions

Per-container VEX statements for `Prometheus` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/prometheus/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `d186bac2228c` | busybox 1.38.0 | 449 | 0 | 0C / 8H | 54.0 | [official--latest__d186bac2228c.cdx.json.gz](./current/official--latest__d186bac2228c.cdx.json.gz) |
| official | `v3.17.0` | `d186bac2228c` | busybox 1.38.0 | 449 | 0 | 0C / 8H | 54.0 | [official--v3.17.0__d186bac2228c.cdx.json.gz](./current/official--v3.17.0__d186bac2228c.cdx.json.gz) |
| official | `v3.16.0` | `89c1a644817e` | busybox 1.38.0 | 445 | 0 | 0C / 9H | 63.4 | [official--v3.16.0__89c1a644817e.cdx.json.gz](./current/official--v3.16.0__89c1a644817e.cdx.json.gz) |
| official | `v3.15.1` | `d445d1806b38` | busybox 1.38.0 | 443 | 0 | 0C / 10H | 71.3 | [official--v3.15.1__d445d1806b38.cdx.json.gz](./current/official--v3.15.1__d445d1806b38.cdx.json.gz) |
| official | `v3.15.0` | `86b17a25c2db` | busybox 1.38.0 | 443 | 0 | 2C / 19H | 100.0 | [official--v3.15.0__86b17a25c2db.cdx.json.gz](./current/official--v3.15.0__86b17a25c2db.cdx.json.gz) |
| official | `v3.14.0` | `e906cef99831` | busybox 1.38.0 | 443 | 0 | 2C / 25H | 100.0 | [official--v3.14.0__e906cef99831.cdx.json.gz](./current/official--v3.14.0__e906cef99831.cdx.json.gz) |
| official | `v3.13.7` | `488a1fc66cd8` | busybox 1.38.0 | 435 | 0 | 0C / 8H | 54.5 | [official--v3.13.7__488a1fc66cd8.cdx.json.gz](./current/official--v3.13.7__488a1fc66cd8.cdx.json.gz) |
| official | `v3.13.5` | `dc30314819e0` | busybox 1.38.0 | 435 | 0 | 0C / 11H | 76.3 | [official--v3.13.5__dc30314819e0.cdx.json.gz](./current/official--v3.13.5__dc30314819e0.cdx.json.gz) |
| official | `v3.13.4` | `2b23972d85f7` | busybox 1.38.0 | 435 | 0 | 2C / 22H | 100.0 | [official--v3.13.4__2b23972d85f7.cdx.json.gz](./current/official--v3.13.4__2b23972d85f7.cdx.json.gz) |
| official | `v3.13.3` | `595c90799595` | busybox 1.38.0 | 435 | 0 | 2C / 23H | 100.0 | [official--v3.13.3__595c90799595.cdx.json.gz](./current/official--v3.13.3__595c90799595.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `v3.13.2` | `1147c9284172` | busybox 1.38.0 | 435 | 0 | 2C / 32H | 100.0 | [official--v3.13.2__1147c9284172.cdx.json.gz](./archive/official--v3.13.2__1147c9284172.cdx.json.gz) |
| official | `v3.13.1` | `bd2dcadfb0d1` | busybox 1.38.0 | 435 | 0 | 2C / 31H | 100.0 | [official--v3.13.1__bd2dcadfb0d1.cdx.json.gz](./archive/official--v3.13.1__bd2dcadfb0d1.cdx.json.gz) |
| official | `v3.13.0` | `0e698e35e50d` | busybox 1.38.0 | 435 | 0 | 2C / 32H | 100.0 | [official--v3.13.0__0e698e35e50d.cdx.json.gz](./archive/official--v3.13.0__0e698e35e50d.cdx.json.gz) |
| official | `latest` | `89c1a644817e` | busybox 1.38.0 | 445 | 0 | 0C / 9H | 63.4 | [official--latest__89c1a644817e.cdx.json.gz](./archive/official--latest__89c1a644817e.cdx.json.gz) |
