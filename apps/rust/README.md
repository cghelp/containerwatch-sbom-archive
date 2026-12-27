# Rust — Historical SBOM Archive

Official Rust compiler and Cargo Debian Slim builder images.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/rust/](https://sbompulse.dev/apps/rust/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-27T12:13:03+00:00

## VEX Exclusions

Per-container VEX statements for `Rust` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/rust/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| slim | `latest` | `8bece81029a5` | debian 13.8 | 21400 | 1 | 13C / 102H | 100.0 | [slim--latest__8bece81029a5.cdx.json.gz](./current/slim--latest__8bece81029a5.cdx.json.gz) |
| slim | `1.100.1-slim` | `997d77b94b73` | debian 13.8 | 5236 | 0 | 0C / 17H | 100.0 | [slim--1.100.1-slim__997d77b94b73.cdx.json.gz](./current/slim--1.100.1-slim__997d77b94b73.cdx.json.gz) |
| slim | `1.100.0-slim` | `6014030547c3` | debian 13.8 | 5236 | 0 | 0C / 26H | 100.0 | [slim--1.100.0-slim__6014030547c3.cdx.json.gz](./current/slim--1.100.0-slim__6014030547c3.cdx.json.gz) |
| slim | `1.99.1-slim` | `e97df055c54a` | debian 13.7 | 5236 | 0 | 0C / 27H | 100.0 | [slim--1.99.1-slim__e97df055c54a.cdx.json.gz](./current/slim--1.99.1-slim__e97df055c54a.cdx.json.gz) |
| slim | `1.99.0-slim` | `458b145eb240` | debian 13.7 | 5238 | 0 | 0C / 28H | 100.0 | [slim--1.99.0-slim__458b145eb240.cdx.json.gz](./current/slim--1.99.0-slim__458b145eb240.cdx.json.gz) |
| slim | `1.98.1-slim` | `fce83543909c` | debian 13.7 | 5238 | 0 | 0C / 30H | 100.0 | [slim--1.98.1-slim__fce83543909c.cdx.json.gz](./current/slim--1.98.1-slim__fce83543909c.cdx.json.gz) |
| slim | `1.98.0-slim` | `90fd7674d9f6` | debian 13.6 | 5228 | 0 | 5C / 38H | 100.0 | [slim--1.98.0-slim__90fd7674d9f6.cdx.json.gz](./current/slim--1.98.0-slim__90fd7674d9f6.cdx.json.gz) |
| slim | `1.97.1-slim` | `fc0648ac2962` | debian 13.6 | 5230 | 0 | 5C / 42H | 100.0 | [slim--1.97.1-slim__fc0648ac2962.cdx.json.gz](./current/slim--1.97.1-slim__fc0648ac2962.cdx.json.gz) |
| slim | `1.97.0-slim` | `1ac626cf2baa` | debian 13.6 | 5230 | 0 | 5C / 42H | 100.0 | [slim--1.97.0-slim__1ac626cf2baa.cdx.json.gz](./current/slim--1.97.0-slim__1ac626cf2baa.cdx.json.gz) |
| slim | `1.96.1-slim` | `d8f0d5c09580` | debian 13.5 | 5230 | 0 | 5C / 42H | 100.0 | [slim--1.96.1-slim__d8f0d5c09580.cdx.json.gz](./current/slim--1.96.1-slim__d8f0d5c09580.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| slim | `1.100.1-slim` | `6a8589f74775` | debian 13.8 | 5236 | 0 | 0C / 26H | 100.0 | [slim--1.100.1-slim__6a8589f74775.cdx.json.gz](./archive/slim--1.100.1-slim__6a8589f74775.cdx.json.gz) |
| slim | `slim` | `997d77b94b73` | debian 13.8 | 5236 | 0 | 0C / 17H | 100.0 | [slim--slim__997d77b94b73.cdx.json.gz](./archive/slim--slim__997d77b94b73.cdx.json.gz) |
| slim | `slim` | `6a8589f74775` | debian 13.8 | 5236 | 0 | 0C / 26H | 100.0 | [slim--slim__6a8589f74775.cdx.json.gz](./archive/slim--slim__6a8589f74775.cdx.json.gz) |
| slim | `latest` | `0571742fdbe2` | debian 13.8 | 21376 | 1 | 7C / 69H | 100.0 | [slim--latest__0571742fdbe2.cdx.json.gz](./archive/slim--latest__0571742fdbe2.cdx.json.gz) |
