# Komodo — Historical SBOM Archive

Web platform to build, deploy, and monitor Docker servers and Compose stacks.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/komodo/](https://sbompulse.dev/apps/komodo/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2026-12-17T03:54:54+00:00

## VEX Exclusions

Per-container VEX statements for `Komodo` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/komodo/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `a471706a65ca` | debian 11.11 | 5855 | 1 | 19C / 79H | 100.0 | [official--latest__a471706a65ca.cdx.json.gz](./current/official--latest__a471706a65ca.cdx.json.gz) |
| official | `2.4.0` | `5e66afab09d8` | debian 13.8 | 5618 | 1 | 10C / 64H | 100.0 | [official--2.4.0__5e66afab09d8.cdx.json.gz](./current/official--2.4.0__5e66afab09d8.cdx.json.gz) |
| official | `2.3.4` | `2cbfe2825199` | debian 13.7 | 5618 | 2 | 11C / 83H | 100.0 | [official--2.3.4__2cbfe2825199.cdx.json.gz](./current/official--2.3.4__2cbfe2825199.cdx.json.gz) |
| official | `2.3.3` | `79622eea5170` | debian 13.6 | 5611 | 2 | 18C / 113H | 100.0 | [official--2.3.3__79622eea5170.cdx.json.gz](./current/official--2.3.3__79622eea5170.cdx.json.gz) |
| official | `2.3.2` | `e4116fc6ef73` | debian 13.6 | 5611 | 2 | 20C / 123H | 100.0 | [official--2.3.2__e4116fc6ef73.cdx.json.gz](./current/official--2.3.2__e4116fc6ef73.cdx.json.gz) |
| official | `2.3.1` | `90243f9a1312` | debian 13.6 | 5611 | 2 | 20C / 123H | 100.0 | [official--2.3.1__90243f9a1312.cdx.json.gz](./current/official--2.3.1__90243f9a1312.cdx.json.gz) |
| official | `2.3.0` | `8942232967fd` | debian 13.6 | 5611 | 2 | 20C / 127H | 100.0 | [official--2.3.0__8942232967fd.cdx.json.gz](./current/official--2.3.0__8942232967fd.cdx.json.gz) |
| official | `2.2.0` | `74af88fff97e` | debian 13.4 | 5611 | 2 | 24C / 157H | 100.0 | [official--2.2.0__74af88fff97e.cdx.json.gz](./current/official--2.2.0__74af88fff97e.cdx.json.gz) |
| official | `2.1.2` | `0b16994d3a39` | debian 13.4 | 5611 | 2 | 24C / 159H | 100.0 | [official--2.1.2__0b16994d3a39.cdx.json.gz](./current/official--2.1.2__0b16994d3a39.cdx.json.gz) |
| official | `2.1.1` | `13fcb1f33d4b` | debian 13.4 | 5611 | 2 | 25C / 165H | 100.0 | [official--2.1.1__13fcb1f33d4b.cdx.json.gz](./current/official--2.1.1__13fcb1f33d4b.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `2.1.0` | `5c294b803e89` | debian 13.4 | 5611 | 2 | 25C / 165H | 100.0 | [official--2.1.0__5c294b803e89.cdx.json.gz](./archive/official--2.1.0__5c294b803e89.cdx.json.gz) |
