# Woodpecker CI — Historical SBOM Archive

Lightweight community-driven container-native CI/CD engine.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/woodpecker/](https://sbompulse.dev/apps/woodpecker/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-23T20:09:36+00:00

## VEX Exclusions

Per-container VEX statements for `Woodpecker CI` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/woodpecker/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `2fb8bc6b689f` | alpine 3.24.0_alpha20260127 | 95 | 0 | 5C / 41H | 100.0 | [official--latest__2fb8bc6b689f.cdx.json.gz](./current/official--latest__2fb8bc6b689f.cdx.json.gz) |
| official | `v3.21.0` | `3725c528b890` | - | 120 | 0 | 0C / 4H | 25.7 | [official--v3.21.0__3725c528b890.cdx.json.gz](./current/official--v3.21.0__3725c528b890.cdx.json.gz) |
| official | `v3.20.1` | `68ba31bd069e` | - | 124 | 0 | 0C / 4H | 27.9 | [official--v3.20.1__68ba31bd069e.cdx.json.gz](./current/official--v3.20.1__68ba31bd069e.cdx.json.gz) |
| official | `v3.20.0` | `1ceacbdd5300` | - | 124 | 0 | 0C / 4H | 27.9 | [official--v3.20.0__1ceacbdd5300.cdx.json.gz](./current/official--v3.20.0__1ceacbdd5300.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

_No historical releases archived yet. Once more than 10 releases or superseded mutable tags accumulate, older SBOMs are automatically preserved here forever._
