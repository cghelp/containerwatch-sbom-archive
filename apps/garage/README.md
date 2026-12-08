# Garage — Historical SBOM Archive

Lightweight S3-compatible distributed object storage server built in Rust.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/garage/](https://sbompulse.dev/apps/garage/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-08T19:16:33+00:00

## VEX Exclusions

Per-container VEX statements for `Garage` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/garage/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

> [!WARNING]
> **Static / Minimal Binary Image Detected (`0` Packages):** `Garage` ships without an OS package manager or embedded binary dependency metadata (`cargo-auditable` / Go build info). Inspect the upstream open-source repository ([https://git.deuxfleurs.fr/Deuxfleurs/garage](https://git.deuxfleurs.fr/Deuxfleurs/garage)) to generate a source-level SBOM:
>
> ```bash
> git clone --depth 1 --branch v2.6.0 https://git.deuxfleurs.fr/Deuxfleurs/garage /tmp/garage-src && syft dir:/tmp/garage-src -o cyclonedx-json=garage-v2.6.0.cdx.json && grype sbom:garage-v2.6.0.cdx.json
> ```

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `v2.6.0` | `353a3f292914` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v2.6.0__353a3f292914.cdx.json.gz](./current/official--v2.6.0__353a3f292914.cdx.json.gz) |
| official | `v2.5.0` | `23b16d34e034` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v2.5.0__23b16d34e034.cdx.json.gz](./current/official--v2.5.0__23b16d34e034.cdx.json.gz) |
| official | `v2.4.1` | `0d7c74fc8ca6` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v2.4.1__0d7c74fc8ca6.cdx.json.gz](./current/official--v2.4.1__0d7c74fc8ca6.cdx.json.gz) |
| official | `v2.4.0` | `3885b1b81dc5` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v2.4.0__3885b1b81dc5.cdx.json.gz](./current/official--v2.4.0__3885b1b81dc5.cdx.json.gz) |
| official | `v2.3.0` | `dac0c92add4f` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v2.3.0__dac0c92add4f.cdx.json.gz](./current/official--v2.3.0__dac0c92add4f.cdx.json.gz) |
| official | `v2.2.0` | `b149311208a2` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v2.2.0__b149311208a2.cdx.json.gz](./current/official--v2.2.0__b149311208a2.cdx.json.gz) |
| official | `v2.1.0` | `850490b7aef2` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v2.1.0__850490b7aef2.cdx.json.gz](./current/official--v2.1.0__850490b7aef2.cdx.json.gz) |
| official | `v2.0.0` | `df71920098b2` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v2.0.0__df71920098b2.cdx.json.gz](./current/official--v2.0.0__df71920098b2.cdx.json.gz) |
| official | `v1.3.1` | `eab4d10e73d1` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v1.3.1__eab4d10e73d1.cdx.json.gz](./current/official--v1.3.1__eab4d10e73d1.cdx.json.gz) |
| official | `v1.3.0` | `3b7ea8062d58` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v1.3.0__3b7ea8062d58.cdx.json.gz](./current/official--v1.3.0__3b7ea8062d58.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `v1.2.0` | `35686dd3dc1b` | - | 0 | 0 | 0C / 0H | 0.0 | [official--v1.2.0__35686dd3dc1b.cdx.json.gz](./archive/official--v1.2.0__35686dd3dc1b.cdx.json.gz) |
