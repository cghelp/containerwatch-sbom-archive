# NGINX — Historical SBOM Archive

High-performance HTTP web server, reverse proxy, and load balancer.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/nginx/](https://sbompulse.dev/apps/nginx/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-25T12:30:41+00:00

## VEX Exclusions

Per-container VEX statements for `NGINX` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/nginx/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `144b24fd704d` | debian 13.8 | 3390 | 0 | 3C / 31H | 100.0 | [official--latest__144b24fd704d.cdx.json.gz](./current/official--latest__144b24fd704d.cdx.json.gz) |
| official | `alpine` | `fce2b71d8490` | alpine 3.24.4 | 1285 | 0 | 1C / 20H | 100.0 | [official--alpine__fce2b71d8490.cdx.json.gz](./current/official--alpine__fce2b71d8490.cdx.json.gz) |
| official | `1.31.11` | `144b24fd704d` | debian 13.8 | 3390 | 0 | 3C / 31H | 100.0 | [official--1.31.11__144b24fd704d.cdx.json.gz](./current/official--1.31.11__144b24fd704d.cdx.json.gz) |
| official | `1.31.11-alpine` | `fce2b71d8490` | alpine 3.24.4 | 1285 | 0 | 1C / 20H | 100.0 | [official--1.31.11-alpine__fce2b71d8490.cdx.json.gz](./current/official--1.31.11-alpine__fce2b71d8490.cdx.json.gz) |
| official | `1.31.10` | `9aa9949a8f50` | debian 13.8 | 3390 | 0 | 3C / 38H | 100.0 | [official--1.31.10__9aa9949a8f50.cdx.json.gz](./current/official--1.31.10__9aa9949a8f50.cdx.json.gz) |
| official | `1.31.10-alpine` | `54845972134f` | alpine 3.24.4 | 1285 | 0 | 1C / 31H | 100.0 | [official--1.31.10-alpine__54845972134f.cdx.json.gz](./current/official--1.31.10-alpine__54845972134f.cdx.json.gz) |
| official | `1.31.9` | `5b9ebb95001c` | debian 13.7 | 3390 | 0 | 3C / 46H | 100.0 | [official--1.31.9__5b9ebb95001c.cdx.json.gz](./current/official--1.31.9__5b9ebb95001c.cdx.json.gz) |
| official | `1.31.9-alpine` | `e68702efeaad` | alpine 3.24.4 | 1285 | 0 | 1C / 36H | 100.0 | [official--1.31.9-alpine__e68702efeaad.cdx.json.gz](./current/official--1.31.9-alpine__e68702efeaad.cdx.json.gz) |
| official | `1.31.8` | `5cb45c657131` | debian 13.7 | 3390 | 0 | 3C / 46H | 100.0 | [official--1.31.8__5cb45c657131.cdx.json.gz](./current/official--1.31.8__5cb45c657131.cdx.json.gz) |
| official | `1.31.8-alpine` | `697b0b156c70` | alpine 3.24.4 | 1285 | 1 | 1C / 39H | 100.0 | [official--1.31.8-alpine__697b0b156c70.cdx.json.gz](./current/official--1.31.8-alpine__697b0b156c70.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `1.31.11` | `54404a4fa906` | debian 13.8 | 3390 | 0 | 3C / 33H | 100.0 | [official--1.31.11__54404a4fa906.cdx.json.gz](./archive/official--1.31.11__54404a4fa906.cdx.json.gz) |
| official | `1.31.7` | `37c8e9baaff4` | debian 13.7 | 3390 | 1 | 4C / 51H | 100.0 | [official--1.31.7__37c8e9baaff4.cdx.json.gz](./archive/official--1.31.7__37c8e9baaff4.cdx.json.gz) |
| official | `1.31.7-alpine` | `138af827713b` | alpine 3.24.2 | 1288 | 2 | 9C / 62H | 100.0 | [official--1.31.7-alpine__138af827713b.cdx.json.gz](./archive/official--1.31.7-alpine__138af827713b.cdx.json.gz) |
| official | `1.31.6-alpine` | `0530961ff059` | alpine 3.24.2 | 1286 | 2 | 7C / 28H | 100.0 | [official--1.31.6-alpine__0530961ff059.cdx.json.gz](./archive/official--1.31.6-alpine__0530961ff059.cdx.json.gz) |
| official | `latest` | `9aa9949a8f50` | debian 13.8 | 3390 | 0 | 3C / 38H | 100.0 | [official--latest__9aa9949a8f50.cdx.json.gz](./archive/official--latest__9aa9949a8f50.cdx.json.gz) |
| official | `latest` | `54404a4fa906` | debian 13.8 | 3390 | 0 | 3C / 33H | 100.0 | [official--latest__54404a4fa906.cdx.json.gz](./archive/official--latest__54404a4fa906.cdx.json.gz) |
| official | `alpine` | `54845972134f` | alpine 3.24.4 | 1285 | 0 | 1C / 31H | 100.0 | [official--alpine__54845972134f.cdx.json.gz](./archive/official--alpine__54845972134f.cdx.json.gz) |
