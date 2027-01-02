# PHP — Historical SBOM Archive

Official PHP-FPM Alpine runtime images for web applications.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/php/](https://sbompulse.dev/apps/php/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2027-01-02T12:45:10+00:00

## VEX Exclusions

Per-container VEX statements for `PHP` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/php/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| fpm-alpine | `8.6.1-fpm-alpine` | `69e290bfc372` | alpine 3.25.1 | 324 | 0 | 0C / 8H | 89.2 | [fpm-alpine--8.6.1-fpm-alpine__69e290bfc372.cdx.json.gz](./current/fpm-alpine--8.6.1-fpm-alpine__69e290bfc372.cdx.json.gz) |
| fpm-alpine | `8.6.0-fpm-alpine` | `176d9aa76256` | alpine 3.25.1 | 324 | 0 | 5C / 12H | 100.0 | [fpm-alpine--8.6.0-fpm-alpine__176d9aa76256.cdx.json.gz](./current/fpm-alpine--8.6.0-fpm-alpine__176d9aa76256.cdx.json.gz) |
| fpm-alpine | `8.5.14-fpm-alpine` | `7c34d49a8345` | alpine 3.25.1 | 336 | 0 | 0C / 8H | 89.2 | [fpm-alpine--8.5.14-fpm-alpine__7c34d49a8345.cdx.json.gz](./current/fpm-alpine--8.5.14-fpm-alpine__7c34d49a8345.cdx.json.gz) |
| fpm-alpine | `8.5.13-fpm-alpine` | `ebb8e8201fcc` | alpine 3.25.1 | 336 | 0 | 5C / 12H | 100.0 | [fpm-alpine--8.5.13-fpm-alpine__ebb8e8201fcc.cdx.json.gz](./current/fpm-alpine--8.5.13-fpm-alpine__ebb8e8201fcc.cdx.json.gz) |
| fpm-alpine | `8.4.29-fpm-alpine` | `6b8d1369e975` | alpine 3.25.1 | 338 | 0 | 0C / 8H | 89.2 | [fpm-alpine--8.4.29-fpm-alpine__6b8d1369e975.cdx.json.gz](./current/fpm-alpine--8.4.29-fpm-alpine__6b8d1369e975.cdx.json.gz) |
| fpm-alpine | `8.4.28-fpm-alpine` | `8a40d770a956` | alpine 3.25.1 | 338 | 0 | 5C / 12H | 100.0 | [fpm-alpine--8.4.28-fpm-alpine__8a40d770a956.cdx.json.gz](./current/fpm-alpine--8.4.28-fpm-alpine__8a40d770a956.cdx.json.gz) |
| fpm-alpine | `8.4-fpm-alpine` | `6b8d1369e975` | alpine 3.25.1 | 338 | 0 | 0C / 8H | 89.2 | [fpm-alpine--8.4-fpm-alpine__6b8d1369e975.cdx.json.gz](./current/fpm-alpine--8.4-fpm-alpine__6b8d1369e975.cdx.json.gz) |
| fpm-alpine | `8.3.38-fpm-alpine` | `1061d28805c2` | alpine 3.25.1 | 338 | 0 | 0C / 8H | 89.2 | [fpm-alpine--8.3.38-fpm-alpine__1061d28805c2.cdx.json.gz](./current/fpm-alpine--8.3.38-fpm-alpine__1061d28805c2.cdx.json.gz) |
| fpm-alpine | `8.3.37-fpm-alpine` | `3c9d9bd197c3` | alpine 3.25.1 | 338 | 0 | 5C / 12H | 100.0 | [fpm-alpine--8.3.37-fpm-alpine__3c9d9bd197c3.cdx.json.gz](./current/fpm-alpine--8.3.37-fpm-alpine__3c9d9bd197c3.cdx.json.gz) |
| fpm-alpine | `8.3-fpm-alpine` | `1061d28805c2` | alpine 3.25.1 | 338 | 0 | 0C / 8H | 89.2 | [fpm-alpine--8.3-fpm-alpine__1061d28805c2.cdx.json.gz](./current/fpm-alpine--8.3-fpm-alpine__1061d28805c2.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| fpm-alpine | `8.4-fpm-alpine` | `8a40d770a956` | alpine 3.25.1 | 338 | 0 | 5C / 12H | 100.0 | [fpm-alpine--8.4-fpm-alpine__8a40d770a956.cdx.json.gz](./archive/fpm-alpine--8.4-fpm-alpine__8a40d770a956.cdx.json.gz) |
| fpm-alpine | `8.3-fpm-alpine` | `3c9d9bd197c3` | alpine 3.25.1 | 338 | 0 | 5C / 12H | 100.0 | [fpm-alpine--8.3-fpm-alpine__3c9d9bd197c3.cdx.json.gz](./archive/fpm-alpine--8.3-fpm-alpine__3c9d9bd197c3.cdx.json.gz) |
| fpm-alpine | `8.2.37-fpm-alpine` | `51ce01115e86` | alpine 3.25.1 | 338 | 0 | 0C / 8H | 89.2 | [fpm-alpine--8.2.37-fpm-alpine__51ce01115e86.cdx.json.gz](./archive/fpm-alpine--8.2.37-fpm-alpine__51ce01115e86.cdx.json.gz) |
| fpm-alpine | `8.2.36-fpm-alpine` | `5775edd82ead` | alpine 3.25.1 | 338 | 0 | 5C / 10H | 100.0 | [fpm-alpine--8.2.36-fpm-alpine__5775edd82ead.cdx.json.gz](./archive/fpm-alpine--8.2.36-fpm-alpine__5775edd82ead.cdx.json.gz) |
