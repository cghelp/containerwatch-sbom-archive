# Node.js — Historical SBOM Archive

Official JavaScript runtime base images (Alpine LTS and Current releases).

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/node/](https://sbompulse.dev/apps/node/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-24T12:54:28+00:00

## VEX Exclusions

Per-container VEX statements for `Node.js` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/node/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| alpine | `22-alpine` | `b68355f52e69` | alpine 3.25.1 | 499 | 0 | 1C / 37H | 100.0 | [alpine--22-alpine__b68355f52e69.cdx.json.gz](./current/alpine--22-alpine__b68355f52e69.cdx.json.gz) |
| alpine | `20-alpine` | `afdf98210b07` | alpine 3.23.4 | 509 | 1 | 7C / 84H | 100.0 | [alpine--20-alpine__afdf98210b07.cdx.json.gz](./current/alpine--20-alpine__afdf98210b07.cdx.json.gz) |
| alpine | `26.15.1-alpine` | `01355dab2998` | alpine 3.25.1 | 391 | 0 | 0C / 26H | 100.0 | [alpine--26.15.1-alpine__01355dab2998.cdx.json.gz](./current/alpine--26.15.1-alpine__01355dab2998.cdx.json.gz) |
| alpine | `26.15.0-alpine` | `25b52ad77df4` | alpine 3.25.1 | 391 | 0 | 1C / 26H | 100.0 | [alpine--26.15.0-alpine__25b52ad77df4.cdx.json.gz](./current/alpine--26.15.0-alpine__25b52ad77df4.cdx.json.gz) |
| alpine | `26.14.0-alpine` | `25872ce423ce` | alpine 3.25.0 | 391 | 0 | 1C / 30H | 100.0 | [alpine--26.14.0-alpine__25872ce423ce.cdx.json.gz](./current/alpine--26.14.0-alpine__25872ce423ce.cdx.json.gz) |
| alpine | `26.13.1-alpine` | `a90bda2938f2` | alpine 3.24.4 | 391 | 0 | 2C / 48H | 100.0 | [alpine--26.13.1-alpine__a90bda2938f2.cdx.json.gz](./current/alpine--26.13.1-alpine__a90bda2938f2.cdx.json.gz) |
| alpine | `26.13.0-alpine` | `b2646ba6d774` | alpine 3.24.4 | 391 | 0 | 2C / 55H | 100.0 | [alpine--26.13.0-alpine__b2646ba6d774.cdx.json.gz](./current/alpine--26.13.0-alpine__b2646ba6d774.cdx.json.gz) |
| alpine | `26.12.1-alpine` | `65fb44a19eb9` | alpine 3.24.3 | 391 | 0 | 2C / 55H | 100.0 | [alpine--26.12.1-alpine__65fb44a19eb9.cdx.json.gz](./current/alpine--26.12.1-alpine__65fb44a19eb9.cdx.json.gz) |
| alpine | `26.12.0-alpine` | `45eaed5f3cf2` | alpine 3.24.2 | 391 | 1 | 3C / 64H | 100.0 | [alpine--26.12.0-alpine__45eaed5f3cf2.cdx.json.gz](./current/alpine--26.12.0-alpine__45eaed5f3cf2.cdx.json.gz) |
| alpine | `26.11.1-alpine` | `7b6a85d8b6e3` | alpine 3.24.2 | 391 | 1 | 3C / 64H | 100.0 | [alpine--26.11.1-alpine__7b6a85d8b6e3.cdx.json.gz](./current/alpine--26.11.1-alpine__7b6a85d8b6e3.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| alpine | `26.10.0-alpine` | `b341ca66519d` | alpine 3.24.2 | 389 | 1 | 3C / 64H | 100.0 | [alpine--26.10.0-alpine__b341ca66519d.cdx.json.gz](./archive/alpine--26.10.0-alpine__b341ca66519d.cdx.json.gz) |
| alpine | `24.24.0-alpine` | `315dfd2667ee` | alpine 3.25.1 | 395 | 0 | 0C / 26H | 100.0 | [alpine--24.24.0-alpine__315dfd2667ee.cdx.json.gz](./archive/alpine--24.24.0-alpine__315dfd2667ee.cdx.json.gz) |
