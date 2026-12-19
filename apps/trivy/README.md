# Aqua Trivy — Historical SBOM Archive

Open-source vulnerability, misconfiguration, and SBOM security scanner.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/trivy/](https://sbompulse.dev/apps/trivy/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-19T11:22:46+00:00

## VEX Exclusions

Per-container VEX statements for `Aqua Trivy` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/trivy/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `2549d88efbca` | alpine 3.24.4 | 683 | 0 | 0C / 11H | 75.1 | [official--latest__2549d88efbca.cdx.json.gz](./current/official--latest__2549d88efbca.cdx.json.gz) |
| official | `0.77.0` | `2549d88efbca` | alpine 3.24.4 | 683 | 0 | 0C / 11H | 75.1 | [official--0.77.0__2549d88efbca.cdx.json.gz](./current/official--0.77.0__2549d88efbca.cdx.json.gz) |
| official | `0.76.2` | `6fa071ef8daa` | alpine 3.24.3 | 685 | 0 | 1C / 21H | 100.0 | [official--0.76.2__6fa071ef8daa.cdx.json.gz](./current/official--0.76.2__6fa071ef8daa.cdx.json.gz) |
| official | `0.76.1` | `2e6c00d711ab` | alpine 3.24.2 | 680 | 1 | 9C / 50H | 100.0 | [official--0.76.1__2e6c00d711ab.cdx.json.gz](./current/official--0.76.1__2e6c00d711ab.cdx.json.gz) |
| official | `0.76.0` | `166061a4a15c` | alpine 3.24.2 | 683 | 1 | 9C / 52H | 100.0 | [official--0.76.0__166061a4a15c.cdx.json.gz](./current/official--0.76.0__166061a4a15c.cdx.json.gz) |
| official | `0.75.0` | `9db099105405` | alpine 3.24.2 | 685 | 1 | 11C / 62H | 100.0 | [official--0.75.0__9db099105405.cdx.json.gz](./current/official--0.75.0__9db099105405.cdx.json.gz) |
| official | `0.74.0` | `ee940acbf1f5` | alpine 3.24.1 | 681 | 1 | 14C / 84H | 100.0 | [official--0.74.0__ee940acbf1f5.cdx.json.gz](./current/official--0.74.0__ee940acbf1f5.cdx.json.gz) |
| official | `0.73.0` | `4bbf3824d974` | alpine 3.24.1 | 681 | 1 | 14C / 92H | 100.0 | [official--0.73.0__4bbf3824d974.cdx.json.gz](./current/official--0.73.0__4bbf3824d974.cdx.json.gz) |
| official | `0.72.0` | `c6e969c5662a` | alpine 3.24.1 | 703 | 1 | 21C / 109H | 100.0 | [official--0.72.0__c6e969c5662a.cdx.json.gz](./current/official--0.72.0__c6e969c5662a.cdx.json.gz) |
| official | `0.71.2` | `db2ae74f8771` | alpine 3.24.1 | 702 | 1 | 21C / 112H | 100.0 | [official--0.71.2__db2ae74f8771.cdx.json.gz](./current/official--0.71.2__db2ae74f8771.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `0.71.1` | `b5d1b07e61c3` | alpine 3.23.4 | 728 | 1 | 22C / 124H | 100.0 | [official--0.71.1__b5d1b07e61c3.cdx.json.gz](./archive/official--0.71.1__b5d1b07e61c3.cdx.json.gz) |
