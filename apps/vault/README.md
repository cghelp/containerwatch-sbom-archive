# HashiCorp Vault — Historical SBOM Archive

Secrets management, encryption-as-a-service, and privileged access server.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/vault/](https://sbompulse.dev/apps/vault/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-23T20:09:36+00:00

## VEX Exclusions

Per-container VEX statements for `HashiCorp Vault` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/vault/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `e72199e73da8` | alpine 3.25.1 | 1202 | 0 | 0C / 7H | 39.3 | [official--latest__e72199e73da8.cdx.json.gz](./current/official--latest__e72199e73da8.cdx.json.gz) |
| official | `2.2.3` | `e72199e73da8` | alpine 3.25.1 | 1202 | 0 | 0C / 7H | 39.3 | [official--2.2.3__e72199e73da8.cdx.json.gz](./current/official--2.2.3__e72199e73da8.cdx.json.gz) |
| official | `2.2.2` | `18c03dcc5589` | alpine 3.24.4 | 1201 | 0 | 0C / 26H | 100.0 | [official--2.2.2__18c03dcc5589.cdx.json.gz](./current/official--2.2.2__18c03dcc5589.cdx.json.gz) |
| official | `2.2.1` | `2194d86d9ddb` | alpine 3.24.3 | 1201 | 1 | 2C / 28H | 100.0 | [official--2.2.1__2194d86d9ddb.cdx.json.gz](./current/official--2.2.1__2194d86d9ddb.cdx.json.gz) |
| official | `2.2.0` | `3c1fcfca911b` | alpine 3.24.2 | 1200 | 1 | 2C / 33H | 100.0 | [official--2.2.0__3c1fcfca911b.cdx.json.gz](./current/official--2.2.0__3c1fcfca911b.cdx.json.gz) |
| official | `2.1.2` | `1a8425c8957e` | alpine 3.24.2 | 1192 | 1 | 4C / 42H | 100.0 | [official--2.1.2__1a8425c8957e.cdx.json.gz](./current/official--2.1.2__1a8425c8957e.cdx.json.gz) |
| official | `2.1.1` | `8af37ae9d45e` | alpine 3.24.1 | 1197 | 1 | 6C / 49H | 100.0 | [official--2.1.1__8af37ae9d45e.cdx.json.gz](./current/official--2.1.1__8af37ae9d45e.cdx.json.gz) |
| official | `2.1.0` | `783103ba38c5` | alpine 3.24.1 | 1198 | 1 | 6C / 54H | 100.0 | [official--2.1.0__783103ba38c5.cdx.json.gz](./current/official--2.1.0__783103ba38c5.cdx.json.gz) |
| official | `2.0.4` | `c18c9a276717` | alpine 3.24.1 | 1197 | 1 | 7C / 65H | 100.0 | [official--2.0.4__c18c9a276717.cdx.json.gz](./current/official--2.0.4__c18c9a276717.cdx.json.gz) |
| official | `2.0.3` | `db6a5f787492` | alpine 3.24.1 | 1198 | 1 | 7C / 69H | 100.0 | [official--2.0.3__db6a5f787492.cdx.json.gz](./current/official--2.0.3__db6a5f787492.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `2.0.2` | `caaaf40018a6` | alpine 3.23.4 | 1197 | 1 | 8C / 77H | 100.0 | [official--2.0.2__caaaf40018a6.cdx.json.gz](./archive/official--2.0.2__caaaf40018a6.cdx.json.gz) |
| official | `2.0.1` | `211f9c1f5141` | alpine 3.23.4 | 1208 | 1 | 12C / 71H | 100.0 | [official--2.0.1__211f9c1f5141.cdx.json.gz](./archive/official--2.0.1__211f9c1f5141.cdx.json.gz) |
| official | `latest` | `18c03dcc5589` | alpine 3.24.4 | 1201 | 0 | 0C / 26H | 100.0 | [official--latest__18c03dcc5589.cdx.json.gz](./archive/official--latest__18c03dcc5589.cdx.json.gz) |
