# Outline — Historical SBOM Archive

Fast, collaborative open-source team knowledge base and wiki.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/outline/](https://sbompulse.dev/apps/outline/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-25T12:30:41+00:00

## VEX Exclusions

Per-container VEX statements for `Outline` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/outline/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `0935558fdd64` | debian 13.8 | 5898 | 0 | 0C / 46H | 100.0 | [official--latest__0935558fdd64.cdx.json.gz](./current/official--latest__0935558fdd64.cdx.json.gz) |
| official | `1.14.1` | `0935558fdd64` | debian 13.8 | 5898 | 0 | 0C / 46H | 100.0 | [official--1.14.1__0935558fdd64.cdx.json.gz](./current/official--1.14.1__0935558fdd64.cdx.json.gz) |
| official | `1.14.0` | `68d180fb6612` | debian 13.8 | 5898 | 0 | 0C / 46H | 100.0 | [official--1.14.0__68d180fb6612.cdx.json.gz](./current/official--1.14.0__68d180fb6612.cdx.json.gz) |
| official | `1.13.0` | `d3b1499bcc0d` | debian 13.7 | 5852 | 1 | 3C / 71H | 100.0 | [official--1.13.0__d3b1499bcc0d.cdx.json.gz](./current/official--1.13.0__d3b1499bcc0d.cdx.json.gz) |
| official | `1.12.0` | `5d506854fed4` | debian 13.7 | 5878 | 1 | 3C / 85H | 100.0 | [official--1.12.0__5d506854fed4.cdx.json.gz](./current/official--1.12.0__5d506854fed4.cdx.json.gz) |
| official | `1.11.0` | `898e4e94aeeb` | debian 13.5 | 6181 | 2 | 11C / 112H | 100.0 | [official--1.11.0__898e4e94aeeb.cdx.json.gz](./current/official--1.11.0__898e4e94aeeb.cdx.json.gz) |
| official | `1.10.1` | `a13179ccfdcf` | debian 13.5 | 6249 | 2 | 11C / 130H | 100.0 | [official--1.10.1__a13179ccfdcf.cdx.json.gz](./current/official--1.10.1__a13179ccfdcf.cdx.json.gz) |
| official | `1.10.0` | `aade2a3fcf47` | debian 13.5 | 6253 | 2 | 11C / 141H | 100.0 | [official--1.10.0__aade2a3fcf47.cdx.json.gz](./current/official--1.10.0__aade2a3fcf47.cdx.json.gz) |
| official | `1.9.2` | `4c38f483df96` | debian 13.5 | 6219 | 2 | 11C / 152H | 100.0 | [official--1.9.2__4c38f483df96.cdx.json.gz](./current/official--1.9.2__4c38f483df96.cdx.json.gz) |
| official | `1.9.1` | `6c87b66dfc69` | debian 13.5 | 6215 | 2 | 11C / 152H | 100.0 | [official--1.9.1__6c87b66dfc69.cdx.json.gz](./current/official--1.9.1__6c87b66dfc69.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `1.9.0` | `d68bb89448ca` | debian 13.5 | 6217 | 2 | 11C / 153H | 100.0 | [official--1.9.0__d68bb89448ca.cdx.json.gz](./archive/official--1.9.0__d68bb89448ca.cdx.json.gz) |
| official | `1.8.1` | `b85e8bf3640f` | debian 12.14 | 6782 | 1 | 12C / 157H | 100.0 | [official--1.8.1__b85e8bf3640f.cdx.json.gz](./archive/official--1.8.1__b85e8bf3640f.cdx.json.gz) |
| official | `1.8.0` | `69c0e8c1128f` | debian 12.14 | 6782 | 1 | 12C / 157H | 100.0 | [official--1.8.0__69c0e8c1128f.cdx.json.gz](./archive/official--1.8.0__69c0e8c1128f.cdx.json.gz) |
| official | `latest` | `d3b1499bcc0d` | debian 13.7 | 5852 | 1 | 3C / 71H | 100.0 | [official--latest__d3b1499bcc0d.cdx.json.gz](./archive/official--latest__d3b1499bcc0d.cdx.json.gz) |
