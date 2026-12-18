# TimescaleDB — Historical SBOM Archive

Time-series SQL database extension packaged on PostgreSQL.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/timescaledb/](https://sbompulse.dev/apps/timescaledb/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-18T11:45:20+00:00

## VEX Exclusions

Per-container VEX statements for `TimescaleDB` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/timescaledb/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| pg16 | `2.32.3-pg16` | `03fafdc4f61c` | alpine 3.24.4 | 2319 | 0 | 3C / 45H | 100.0 | [pg16--2.32.3-pg16__03fafdc4f61c.cdx.json.gz](./current/pg16--2.32.3-pg16__03fafdc4f61c.cdx.json.gz) |
| pg16 | `2.32.2-pg16` | `177aa65c01ff` | alpine 3.24.4 | 2319 | 0 | 3C / 56H | 100.0 | [pg16--2.32.2-pg16__177aa65c01ff.cdx.json.gz](./current/pg16--2.32.2-pg16__177aa65c01ff.cdx.json.gz) |
| pg16 | `2.32.1-pg16` | `2f190aac33a7` | alpine 3.24.4 | 2292 | 0 | 3C / 61H | 100.0 | [pg16--2.32.1-pg16__2f190aac33a7.cdx.json.gz](./current/pg16--2.32.1-pg16__2f190aac33a7.cdx.json.gz) |
| pg16 | `2.32.0-pg16` | `62a5323a3c2e` | alpine 3.24.4 | 2292 | 1 | 3C / 117H | 100.0 | [pg16--2.32.0-pg16__62a5323a3c2e.cdx.json.gz](./current/pg16--2.32.0-pg16__62a5323a3c2e.cdx.json.gz) |
| pg16 | `2.31.2-pg16` | `ec232500fbef` | alpine 3.24.4 | 2292 | 0 | 3C / 61H | 100.0 | [pg16--2.31.2-pg16__ec232500fbef.cdx.json.gz](./current/pg16--2.31.2-pg16__ec232500fbef.cdx.json.gz) |
| pg16 | `2.31.0-pg16` | `7213df2b45cc` | alpine 3.23.6 | 2356 | 1 | 13C / 133H | 100.0 | [pg16--2.31.0-pg16__7213df2b45cc.cdx.json.gz](./current/pg16--2.31.0-pg16__7213df2b45cc.cdx.json.gz) |
| pg16 | `2.30.3-pg16` | `5466c5012869` | alpine 3.24.4 | 2292 | 0 | 3C / 61H | 100.0 | [pg16--2.30.3-pg16__5466c5012869.cdx.json.gz](./current/pg16--2.30.3-pg16__5466c5012869.cdx.json.gz) |
| pg16 | `2.30.2-pg16` | `8fc0911ce6c8` | alpine 3.23.6 | 2356 | 1 | 13C / 141H | 100.0 | [pg16--2.30.2-pg16__8fc0911ce6c8.cdx.json.gz](./current/pg16--2.30.2-pg16__8fc0911ce6c8.cdx.json.gz) |
| pg16 | `2.30.1-pg16` | `44e04f223dbc` | alpine 3.23.5 | 2356 | 1 | 13C / 141H | 100.0 | [pg16--2.30.1-pg16__44e04f223dbc.cdx.json.gz](./current/pg16--2.30.1-pg16__44e04f223dbc.cdx.json.gz) |
| pg16 | `2.30.0-pg16` | `0cd7d07a74ae` | alpine 3.23.5 | 2356 | 1 | 13C / 141H | 100.0 | [pg16--2.30.0-pg16__0cd7d07a74ae.cdx.json.gz](./current/pg16--2.30.0-pg16__0cd7d07a74ae.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| pg16 | `latest-pg16` | `03fafdc4f61c` | alpine 3.24.4 | 2319 | 0 | 3C / 45H | 100.0 | [pg16--latest-pg16__03fafdc4f61c.cdx.json.gz](./archive/pg16--latest-pg16__03fafdc4f61c.cdx.json.gz) |
