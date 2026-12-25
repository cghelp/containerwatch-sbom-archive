# Python — Historical SBOM Archive

Official CPython slim Linux runtime base images.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/python/](https://sbompulse.dev/apps/python/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-25T12:30:41+00:00

## VEX Exclusions

Per-container VEX statements for `Python` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/python/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| slim | `3.15.3-slim` | `82b100fe5a2c` | debian 13.8 | 2757 | 0 | 0C / 15H | 100.0 | [slim--3.15.3-slim__82b100fe5a2c.cdx.json.gz](./current/slim--3.15.3-slim__82b100fe5a2c.cdx.json.gz) |
| slim | `3.15.2-slim` | `3c5426211a36` | debian 13.8 | 2757 | 0 | 0C / 21H | 100.0 | [slim--3.15.2-slim__3c5426211a36.cdx.json.gz](./current/slim--3.15.2-slim__3c5426211a36.cdx.json.gz) |
| slim | `3.15.1-slim` | `b23bb42e5298` | debian 13.7 | 2757 | 0 | 1C / 23H | 100.0 | [slim--3.15.1-slim__b23bb42e5298.cdx.json.gz](./current/slim--3.15.1-slim__b23bb42e5298.cdx.json.gz) |
| slim | `3.15.0-slim` | `7bd9bc5a5ebf` | debian 13.7 | 2757 | 0 | 1C / 23H | 100.0 | [slim--3.15.0-slim__7bd9bc5a5ebf.cdx.json.gz](./current/slim--3.15.0-slim__7bd9bc5a5ebf.cdx.json.gz) |
| slim | `3.14.11-slim` | `8548aabd3961` | debian 13.8 | 2753 | 0 | 0C / 15H | 100.0 | [slim--3.14.11-slim__8548aabd3961.cdx.json.gz](./current/slim--3.14.11-slim__8548aabd3961.cdx.json.gz) |
| slim | `3.14.10-slim` | `080b4f1282ed` | debian 13.8 | 2753 | 0 | 0C / 21H | 100.0 | [slim--3.14.10-slim__080b4f1282ed.cdx.json.gz](./current/slim--3.14.10-slim__080b4f1282ed.cdx.json.gz) |
| slim | `3.14.9-slim` | `0214bda9af26` | debian 13.7 | 2753 | 0 | 1C / 23H | 100.0 | [slim--3.14.9-slim__0214bda9af26.cdx.json.gz](./current/slim--3.14.9-slim__0214bda9af26.cdx.json.gz) |
| slim | `3.14.8-slim` | `9b629e83e1a5` | debian 13.7 | 2753 | 0 | 1C / 23H | 100.0 | [slim--3.14.8-slim__9b629e83e1a5.cdx.json.gz](./current/slim--3.14.8-slim__9b629e83e1a5.cdx.json.gz) |
| slim | `3.14.7-slim` | `7bf6c3111fe0` | debian 13.7 | 2755 | 0 | 2C / 26H | 100.0 | [slim--3.14.7-slim__7bf6c3111fe0.cdx.json.gz](./current/slim--3.14.7-slim__7bf6c3111fe0.cdx.json.gz) |
| slim | `3.13-slim` | `493c6c74ffc9` | debian 13.8 | 2753 | 0 | 0C / 15H | 100.0 | [slim--3.13-slim__493c6c74ffc9.cdx.json.gz](./current/slim--3.13-slim__493c6c74ffc9.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| slim | `3.15.3-slim` | `fd698d23392d` | debian 13.8 | 2757 | 0 | 0C / 16H | 100.0 | [slim--3.15.3-slim__fd698d23392d.cdx.json.gz](./archive/slim--3.15.3-slim__fd698d23392d.cdx.json.gz) |
| slim | `3.14.11-slim` | `fdf871d39d58` | debian 13.8 | 2753 | 0 | 0C / 16H | 100.0 | [slim--3.14.11-slim__fdf871d39d58.cdx.json.gz](./archive/slim--3.14.11-slim__fdf871d39d58.cdx.json.gz) |
| slim | `3.13-slim` | `e123d49d13f6` | debian 13.8 | 2753 | 0 | 0C / 21H | 100.0 | [slim--3.13-slim__e123d49d13f6.cdx.json.gz](./archive/slim--3.13-slim__e123d49d13f6.cdx.json.gz) |
| slim | `3.12-slim` | `c0f2c86bffc7` | debian 13.8 | 2754 | 0 | 0C / 17H | 100.0 | [slim--3.12-slim__c0f2c86bffc7.cdx.json.gz](./archive/slim--3.12-slim__c0f2c86bffc7.cdx.json.gz) |
| slim | `3.12-slim` | `4a68d3169325` | debian 13.8 | 2754 | 0 | 0C / 23H | 100.0 | [slim--3.12-slim__4a68d3169325.cdx.json.gz](./archive/slim--3.12-slim__4a68d3169325.cdx.json.gz) |
