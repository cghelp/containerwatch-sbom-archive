# SonarQube — Historical SBOM Archive

Continuous code quality and static application security analysis server.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/sonarqube/](https://sbompulse.dev/apps/sonarqube/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-22T13:00:55+00:00

## VEX Exclusions

Per-container VEX statements for `SonarQube` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/sonarqube/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| community | `10.7.0-community` | `ceee7008d2ae` | ubuntu 22.04 | 5895 | 2 | 26C / 176H | 100.0 | [community--10.7.0-community__ceee7008d2ae.cdx.json.gz](./current/community--10.7.0-community__ceee7008d2ae.cdx.json.gz) |
| community | `10.6.0-community` | `f289dacdf7b3` | ubuntu 22.04 | 5867 | 2 | 26C / 176H | 100.0 | [community--10.6.0-community__f289dacdf7b3.cdx.json.gz](./current/community--10.6.0-community__f289dacdf7b3.cdx.json.gz) |
| community | `10.5.1-community` | `b8bc9b81ee7d` | ubuntu 22.04 | 5833 | 2 | 28C / 177H | 100.0 | [community--10.5.1-community__b8bc9b81ee7d.cdx.json.gz](./current/community--10.5.1-community__b8bc9b81ee7d.cdx.json.gz) |
| community | `9.9.8-community` | `a6f6e13d2805` | ubuntu 22.04 | 5513 | 1 | 24C / 160H | 100.0 | [community--9.9.8-community__a6f6e13d2805.cdx.json.gz](./current/community--9.9.8-community__a6f6e13d2805.cdx.json.gz) |
| community | `9.9.7-community` | `2bdc6320f1e5` | ubuntu 22.04 | 5512 | 2 | 24C / 175H | 100.0 | [community--9.9.7-community__2bdc6320f1e5.cdx.json.gz](./current/community--9.9.7-community__2bdc6320f1e5.cdx.json.gz) |
| community | `9.9.6-community` | `8a82a74c2acf` | ubuntu 22.04 | 5504 | 2 | 24C / 175H | 100.0 | [community--9.9.6-community__8a82a74c2acf.cdx.json.gz](./current/community--9.9.6-community__8a82a74c2acf.cdx.json.gz) |
| community | `9.9.5-community` | `98d2323dbda7` | ubuntu 22.04 | 5503 | 2 | 27C / 183H | 100.0 | [community--9.9.5-community__98d2323dbda7.cdx.json.gz](./current/community--9.9.5-community__98d2323dbda7.cdx.json.gz) |
| community | `lts-community` | `a6f6e13d2805` | ubuntu 22.04 | 5513 | 1 | 24C / 160H | 100.0 | [community--lts-community__a6f6e13d2805.cdx.json.gz](./current/community--lts-community__a6f6e13d2805.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

_No historical releases archived yet. Once more than 10 releases or superseded mutable tags accumulate, older SBOMs are automatically preserved here forever._
