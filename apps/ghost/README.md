# Ghost — Historical SBOM Archive

Modern open-source publishing platform and newsletter CMS.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/ghost/](https://sbompulse.dev/apps/ghost/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2027-01-02T12:45:10+00:00

## VEX Exclusions

Per-container VEX statements for `Ghost` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/ghost/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `2dbef323bae4` | debian 12.15 | 5737 | 0 | 7C / 95H | 100.0 | [official--latest__2dbef323bae4.cdx.json.gz](./current/official--latest__2dbef323bae4.cdx.json.gz) |
| official | `5-alpine` | `2341e27e1f3f` | alpine 3.23.3 | 5228 | 1 | 18C / 261H | 100.0 | [official--5-alpine__2341e27e1f3f.cdx.json.gz](./current/official--5-alpine__2341e27e1f3f.cdx.json.gz) |
| official | `6.85.2-alpine` | `01627e08bc4d` | alpine 3.24.4 | 2852 | 0 | 5C / 95H | 100.0 | [official--6.85.2-alpine__01627e08bc4d.cdx.json.gz](./current/official--6.85.2-alpine__01627e08bc4d.cdx.json.gz) |
| official | `6.85.2` | `2dbef323bae4` | debian 12.15 | 5737 | 0 | 7C / 95H | 100.0 | [official--6.85.2__2dbef323bae4.cdx.json.gz](./current/official--6.85.2__2dbef323bae4.cdx.json.gz) |
| official | `6.85.1-alpine` | `2a552013de23` | alpine 3.24.4 | 2852 | 0 | 5C / 95H | 100.0 | [official--6.85.1-alpine__2a552013de23.cdx.json.gz](./current/official--6.85.1-alpine__2a552013de23.cdx.json.gz) |
| official | `6.85.1` | `1778c5748b43` | debian 12.15 | 5737 | 0 | 7C / 95H | 100.0 | [official--6.85.1__1778c5748b43.cdx.json.gz](./current/official--6.85.1__1778c5748b43.cdx.json.gz) |
| official | `6.85.0-alpine` | `a50106003d1c` | alpine 3.24.4 | 2856 | 0 | 5C / 95H | 100.0 | [official--6.85.0-alpine__a50106003d1c.cdx.json.gz](./current/official--6.85.0-alpine__a50106003d1c.cdx.json.gz) |
| official | `6.85.0` | `ba3d451c0fbd` | debian 12.15 | 5741 | 0 | 7C / 95H | 100.0 | [official--6.85.0__ba3d451c0fbd.cdx.json.gz](./current/official--6.85.0__ba3d451c0fbd.cdx.json.gz) |
| official | `6.84.2-alpine` | `237d8860a4e4` | alpine 3.24.4 | 2856 | 0 | 5C / 95H | 100.0 | [official--6.84.2-alpine__237d8860a4e4.cdx.json.gz](./current/official--6.84.2-alpine__237d8860a4e4.cdx.json.gz) |
| official | `6.84.2` | `c55073f8648a` | debian 12.15 | 5741 | 0 | 7C / 100H | 100.0 | [official--6.84.2__c55073f8648a.cdx.json.gz](./current/official--6.84.2__c55073f8648a.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `6.84.1` | `a836c1447399` | debian 12.15 | 5741 | 0 | 4C / 92H | 100.0 | [official--6.84.1__a836c1447399.cdx.json.gz](./archive/official--6.84.1__a836c1447399.cdx.json.gz) |
| official | `6.84.1-alpine` | `3dc9f6453d79` | alpine 3.24.4 | 2856 | 0 | 5C / 95H | 100.0 | [official--6.84.1-alpine__3dc9f6453d79.cdx.json.gz](./archive/official--6.84.1-alpine__3dc9f6453d79.cdx.json.gz) |
| official | `6.84.0` | `45548a57f6f5` | debian 12.15 | 5739 | 0 | 4C / 92H | 100.0 | [official--6.84.0__45548a57f6f5.cdx.json.gz](./archive/official--6.84.0__45548a57f6f5.cdx.json.gz) |
| official | `6.84.0-alpine` | `72b4f0e90d4d` | alpine 3.24.4 | 2854 | 0 | 5C / 91H | 100.0 | [official--6.84.0-alpine__72b4f0e90d4d.cdx.json.gz](./archive/official--6.84.0-alpine__72b4f0e90d4d.cdx.json.gz) |
| official | `6.83.0-alpine` | `c2c258ae4be3` | alpine 3.24.4 | 2852 | 0 | 5C / 92H | 100.0 | [official--6.83.0-alpine__c2c258ae4be3.cdx.json.gz](./archive/official--6.83.0-alpine__c2c258ae4be3.cdx.json.gz) |
| official | `6.83.0` | `504880b038fd` | debian 12.15 | 5737 | 0 | 4C / 93H | 100.0 | [official--6.83.0__504880b038fd.cdx.json.gz](./archive/official--6.83.0__504880b038fd.cdx.json.gz) |
| official | `6.82.0-alpine` | `887fc55e2366` | alpine 3.24.4 | 2942 | 0 | 5C / 93H | 100.0 | [official--6.82.0-alpine__887fc55e2366.cdx.json.gz](./archive/official--6.82.0-alpine__887fc55e2366.cdx.json.gz) |
| official | `6.82.0` | `fd2239324aa0` | debian 12.15 | 5827 | 0 | 4C / 94H | 100.0 | [official--6.82.0__fd2239324aa0.cdx.json.gz](./archive/official--6.82.0__fd2239324aa0.cdx.json.gz) |
| official | `6.82.0-alpine` | `456b944fd29e` | alpine 3.24.4 | 2942 | 0 | 5C / 95H | 100.0 | [official--6.82.0-alpine__456b944fd29e.cdx.json.gz](./archive/official--6.82.0-alpine__456b944fd29e.cdx.json.gz) |
| official | `6.82.0` | `b7bb2e3240aa` | debian 12.15 | 5827 | 0 | 6C / 99H | 100.0 | [official--6.82.0__b7bb2e3240aa.cdx.json.gz](./archive/official--6.82.0__b7bb2e3240aa.cdx.json.gz) |
| official | `6.81.2` | `81aec973713a` | debian 12.15 | 6115 | 1 | 5C / 103H | 100.0 | [official--6.81.2__81aec973713a.cdx.json.gz](./archive/official--6.81.2__81aec973713a.cdx.json.gz) |
| official | `6.81.2-alpine` | `6ee8b8a65693` | alpine 3.24.4 | 3230 | 1 | 6C / 101H | 100.0 | [official--6.81.2-alpine__6ee8b8a65693.cdx.json.gz](./archive/official--6.81.2-alpine__6ee8b8a65693.cdx.json.gz) |
| official | `6.81.1-alpine` | `265110fe1a5a` | alpine 3.24.4 | 3230 | 1 | 6C / 101H | 100.0 | [official--6.81.1-alpine__265110fe1a5a.cdx.json.gz](./archive/official--6.81.1-alpine__265110fe1a5a.cdx.json.gz) |
| official | `6.81.1` | `5ddcd4036b51` | debian 12.15 | 6115 | 1 | 5C / 103H | 100.0 | [official--6.81.1__5ddcd4036b51.cdx.json.gz](./archive/official--6.81.1__5ddcd4036b51.cdx.json.gz) |
| official | `6.81.0` | `c44688147a25` | debian 12.15 | 6115 | 1 | 5C / 103H | 100.0 | [official--6.81.0__c44688147a25.cdx.json.gz](./archive/official--6.81.0__c44688147a25.cdx.json.gz) |
| official | `6.81.0-alpine` | `006190a8397f` | alpine 3.24.4 | 3230 | 1 | 6C / 101H | 100.0 | [official--6.81.0-alpine__006190a8397f.cdx.json.gz](./archive/official--6.81.0-alpine__006190a8397f.cdx.json.gz) |
| official | `6.80.0-alpine` | `d9620e63d76e` | alpine 3.23.8 | 3232 | 1 | 6C / 103H | 100.0 | [official--6.80.0-alpine__d9620e63d76e.cdx.json.gz](./archive/official--6.80.0-alpine__d9620e63d76e.cdx.json.gz) |
| official | `6.80.0` | `5bcb412a699e` | debian 12.15 | 6117 | 1 | 5C / 105H | 100.0 | [official--6.80.0__5bcb412a699e.cdx.json.gz](./archive/official--6.80.0__5bcb412a699e.cdx.json.gz) |
| official | `6.79.0` | `0a0327b1b245` | debian 12.15 | 6111 | 1 | 5C / 105H | 100.0 | [official--6.79.0__0a0327b1b245.cdx.json.gz](./archive/official--6.79.0__0a0327b1b245.cdx.json.gz) |
| official | `6.79.0-alpine` | `fe638cd95b61` | alpine 3.23.8 | 3226 | 1 | 6C / 103H | 100.0 | [official--6.79.0-alpine__fe638cd95b61.cdx.json.gz](./archive/official--6.79.0-alpine__fe638cd95b61.cdx.json.gz) |
| official | `6.78.0-alpine` | `2fcbb1406f39` | alpine 3.23.8 | 3222 | 1 | 6C / 103H | 100.0 | [official--6.78.0-alpine__2fcbb1406f39.cdx.json.gz](./archive/official--6.78.0-alpine__2fcbb1406f39.cdx.json.gz) |
| official | `6.78.0` | `777321033467` | debian 12.15 | 6107 | 1 | 5C / 105H | 100.0 | [official--6.78.0__777321033467.cdx.json.gz](./archive/official--6.78.0__777321033467.cdx.json.gz) |
| official | `6.77.0-alpine` | `3c111909ca38` | alpine 3.23.8 | 3222 | 1 | 6C / 103H | 100.0 | [official--6.77.0-alpine__3c111909ca38.cdx.json.gz](./archive/official--6.77.0-alpine__3c111909ca38.cdx.json.gz) |
| official | `6.77.0` | `3bf9c34dc760` | debian 12.15 | 6107 | 1 | 5C / 105H | 100.0 | [official--6.77.0__3bf9c34dc760.cdx.json.gz](./archive/official--6.77.0__3bf9c34dc760.cdx.json.gz) |
| official | `6.76.0-alpine` | `219b3c91a5f1` | alpine 3.23.8 | 3246 | 1 | 6C / 103H | 100.0 | [official--6.76.0-alpine__219b3c91a5f1.cdx.json.gz](./archive/official--6.76.0-alpine__219b3c91a5f1.cdx.json.gz) |
| official | `latest` | `c44688147a25` | debian 12.15 | 6115 | 1 | 5C / 103H | 100.0 | [official--latest__c44688147a25.cdx.json.gz](./archive/official--latest__c44688147a25.cdx.json.gz) |
| official | `latest` | `81aec973713a` | debian 12.15 | 6115 | 1 | 5C / 103H | 100.0 | [official--latest__81aec973713a.cdx.json.gz](./archive/official--latest__81aec973713a.cdx.json.gz) |
| official | `latest` | `5bcb412a699e` | debian 12.15 | 6117 | 1 | 5C / 105H | 100.0 | [official--latest__5bcb412a699e.cdx.json.gz](./archive/official--latest__5bcb412a699e.cdx.json.gz) |
| official | `latest` | `fd2239324aa0` | debian 12.15 | 5827 | 0 | 4C / 94H | 100.0 | [official--latest__fd2239324aa0.cdx.json.gz](./archive/official--latest__fd2239324aa0.cdx.json.gz) |
| official | `latest` | `504880b038fd` | debian 12.15 | 5737 | 0 | 4C / 93H | 100.0 | [official--latest__504880b038fd.cdx.json.gz](./archive/official--latest__504880b038fd.cdx.json.gz) |
| official | `latest` | `a836c1447399` | debian 12.15 | 5741 | 0 | 4C / 92H | 100.0 | [official--latest__a836c1447399.cdx.json.gz](./archive/official--latest__a836c1447399.cdx.json.gz) |
| official | `latest` | `c55073f8648a` | debian 12.15 | 5741 | 0 | 7C / 100H | 100.0 | [official--latest__c55073f8648a.cdx.json.gz](./archive/official--latest__c55073f8648a.cdx.json.gz) |
| official | `latest` | `ba3d451c0fbd` | debian 12.15 | 5741 | 0 | 7C / 95H | 100.0 | [official--latest__ba3d451c0fbd.cdx.json.gz](./archive/official--latest__ba3d451c0fbd.cdx.json.gz) |
| official | `latest` | `1778c5748b43` | debian 12.15 | 5737 | 0 | 7C / 95H | 100.0 | [official--latest__1778c5748b43.cdx.json.gz](./archive/official--latest__1778c5748b43.cdx.json.gz) |
| official | `latest` | `b7bb2e3240aa` | debian 12.15 | 5827 | 0 | 6C / 99H | 100.0 | [official--latest__b7bb2e3240aa.cdx.json.gz](./archive/official--latest__b7bb2e3240aa.cdx.json.gz) |
