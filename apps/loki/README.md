# Grafana Loki — Historical SBOM Archive

Horizontally scalable, Prometheus-inspired log aggregation system.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/loki/](https://sbompulse.dev/apps/loki/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-25T12:30:41+00:00

## VEX Exclusions

Per-container VEX statements for `Grafana Loki` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/loki/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `a553c31d41eb` | debian 13.8 | 1316 | 0 | 0C / 3H | 23.6 | [official--latest__a553c31d41eb.cdx.json.gz](./current/official--latest__a553c31d41eb.cdx.json.gz) |
| official | `3.7.11` | `a553c31d41eb` | debian 13.8 | 1316 | 0 | 0C / 3H | 23.6 | [official--3.7.11__a553c31d41eb.cdx.json.gz](./current/official--3.7.11__a553c31d41eb.cdx.json.gz) |
| official | `3.6.24` | `19f3260915dd` | debian 13.8 | 1318 | 0 | 0C / 3H | 22.6 | [official--3.6.24__19f3260915dd.cdx.json.gz](./current/official--3.6.24__19f3260915dd.cdx.json.gz) |
| official | `3.6.23` | `06ba0a867cb6` | debian 13.8 | 1318 | 0 | 0C / 4H | 29.1 | [official--3.6.23__06ba0a867cb6.cdx.json.gz](./current/official--3.6.23__06ba0a867cb6.cdx.json.gz) |
| official | `3.6.22` | `e0ad37e08174` | debian 13.7 | 1318 | 0 | 0C / 4H | 29.1 | [official--3.6.22__e0ad37e08174.cdx.json.gz](./current/official--3.6.22__e0ad37e08174.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

_No historical releases archived yet. Once more than 10 releases or superseded mutable tags accumulate, older SBOMs are automatically preserved here forever._
