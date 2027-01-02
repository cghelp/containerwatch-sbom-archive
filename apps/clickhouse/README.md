# ClickHouse — Historical SBOM Archive

High-performance columnar OLAP database for real-time analytics.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/clickhouse/](https://sbompulse.dev/apps/clickhouse/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2027-01-02T12:45:10+00:00

## VEX Exclusions

Per-container VEX statements for `ClickHouse` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/clickhouse/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

> [!WARNING]
> **Static / Minimal Binary Image Detected (`0` Packages):** `ClickHouse` ships without an OS package manager or embedded binary dependency metadata (`cargo-auditable` / Go build info). Inspect the upstream open-source repository ([https://github.com/ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse)) to generate a source-level SBOM:
>
> ```bash
> git clone --depth 1 --branch latest https://github.com/ClickHouse/ClickHouse /tmp/clickhouse-src && syft dir:/tmp/clickhouse-src -o cyclonedx-json=clickhouse-latest.cdx.json && grype sbom:clickhouse-latest.cdx.json
> ```

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `131723dc16f3` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__131723dc16f3.cdx.json.gz](./current/official--latest__131723dc16f3.cdx.json.gz) |
| official | `26.12.15` | `131723dc16f3` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.15__131723dc16f3.cdx.json.gz](./current/official--26.12.15__131723dc16f3.cdx.json.gz) |
| official | `26.12.14` | `ed4795efab6b` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.14__ed4795efab6b.cdx.json.gz](./current/official--26.12.14__ed4795efab6b.cdx.json.gz) |
| official | `26.12.13` | `02ad84ae96e7` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.13__02ad84ae96e7.cdx.json.gz](./current/official--26.12.13__02ad84ae96e7.cdx.json.gz) |
| official | `26.12.12` | `344ff14669dd` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.12__344ff14669dd.cdx.json.gz](./current/official--26.12.12__344ff14669dd.cdx.json.gz) |
| official | `26.12.11` | `14bea69ab4fb` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.11__14bea69ab4fb.cdx.json.gz](./current/official--26.12.11__14bea69ab4fb.cdx.json.gz) |
| official | `26.12.10` | `aa0cd8c2e162` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.10__aa0cd8c2e162.cdx.json.gz](./current/official--26.12.10__aa0cd8c2e162.cdx.json.gz) |
| official | `26.12.9` | `9a3803c92290` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.9__9a3803c92290.cdx.json.gz](./current/official--26.12.9__9a3803c92290.cdx.json.gz) |
| official | `26.12.8` | `82d441ee07e0` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.8__82d441ee07e0.cdx.json.gz](./current/official--26.12.8__82d441ee07e0.cdx.json.gz) |
| official | `26.12.7` | `2896fcfc2e2e` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.7__2896fcfc2e2e.cdx.json.gz](./current/official--26.12.7__2896fcfc2e2e.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `26.12.6` | `cf152fb33bdd` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.6__cf152fb33bdd.cdx.json.gz](./archive/official--26.12.6__cf152fb33bdd.cdx.json.gz) |
| official | `26.12.5` | `f38414876820` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.5__f38414876820.cdx.json.gz](./archive/official--26.12.5__f38414876820.cdx.json.gz) |
| official | `26.12.4` | `2b41f9304b90` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.4__2b41f9304b90.cdx.json.gz](./archive/official--26.12.4__2b41f9304b90.cdx.json.gz) |
| official | `26.12.3` | `31bc00a3f04b` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.3__31bc00a3f04b.cdx.json.gz](./archive/official--26.12.3__31bc00a3f04b.cdx.json.gz) |
| official | `26.12.2` | `2f32b48525df` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.2__2f32b48525df.cdx.json.gz](./archive/official--26.12.2__2f32b48525df.cdx.json.gz) |
| official | `26.12.1` | `affab2856146` | - | 0 | 0 | 0C / 0H | 0.0 | [official--26.12.1__affab2856146.cdx.json.gz](./archive/official--26.12.1__affab2856146.cdx.json.gz) |
| official | `26.11.32` | `6c191357ea97` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.32__6c191357ea97.cdx.json.gz](./archive/official--26.11.32__6c191357ea97.cdx.json.gz) |
| official | `26.11.31` | `90137d0aa8b5` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.31__90137d0aa8b5.cdx.json.gz](./archive/official--26.11.31__90137d0aa8b5.cdx.json.gz) |
| official | `26.11.30` | `34255b81454c` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.30__34255b81454c.cdx.json.gz](./archive/official--26.11.30__34255b81454c.cdx.json.gz) |
| official | `26.11.29` | `233281c93d08` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.29__233281c93d08.cdx.json.gz](./archive/official--26.11.29__233281c93d08.cdx.json.gz) |
| official | `26.11.28` | `b46e057d51f9` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.28__b46e057d51f9.cdx.json.gz](./archive/official--26.11.28__b46e057d51f9.cdx.json.gz) |
| official | `26.11.27` | `856264d452c3` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.27__856264d452c3.cdx.json.gz](./archive/official--26.11.27__856264d452c3.cdx.json.gz) |
| official | `26.11.26` | `f18a8bdb645f` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.26__f18a8bdb645f.cdx.json.gz](./archive/official--26.11.26__f18a8bdb645f.cdx.json.gz) |
| official | `26.11.25` | `be390017488c` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.25__be390017488c.cdx.json.gz](./archive/official--26.11.25__be390017488c.cdx.json.gz) |
| official | `26.11.24` | `d52f07052da2` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.24__d52f07052da2.cdx.json.gz](./archive/official--26.11.24__d52f07052da2.cdx.json.gz) |
| official | `26.11.23` | `d4a5dd3f2af9` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.23__d4a5dd3f2af9.cdx.json.gz](./archive/official--26.11.23__d4a5dd3f2af9.cdx.json.gz) |
| official | `26.11.22` | `6fa2cab8caac` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.11.22__6fa2cab8caac.cdx.json.gz](./archive/official--26.11.22__6fa2cab8caac.cdx.json.gz) |
| official | `26.11.21` | `35b34b7cfb07` | ubuntu 22.04 | 4568 | 0 | 0C / 23H | 100.0 | [official--26.11.21__35b34b7cfb07.cdx.json.gz](./archive/official--26.11.21__35b34b7cfb07.cdx.json.gz) |
| official | `26.11.20` | `77d6bb084f58` | ubuntu 22.04 | 4568 | 0 | 0C / 23H | 100.0 | [official--26.11.20__77d6bb084f58.cdx.json.gz](./archive/official--26.11.20__77d6bb084f58.cdx.json.gz) |
| official | `26.11.19` | `f22bc995069e` | ubuntu 22.04 | 4568 | 0 | 0C / 23H | 100.0 | [official--26.11.19__f22bc995069e.cdx.json.gz](./archive/official--26.11.19__f22bc995069e.cdx.json.gz) |
| official | `26.11.18` | `9814823551af` | ubuntu 22.04 | 4568 | 0 | 0C / 23H | 100.0 | [official--26.11.18__9814823551af.cdx.json.gz](./archive/official--26.11.18__9814823551af.cdx.json.gz) |
| official | `26.11.17` | `fcb96d75f45f` | ubuntu 22.04 | 4568 | 0 | 0C / 23H | 100.0 | [official--26.11.17__fcb96d75f45f.cdx.json.gz](./archive/official--26.11.17__fcb96d75f45f.cdx.json.gz) |
| official | `26.11.16` | `262e17d74660` | ubuntu 22.04 | 4568 | 0 | 0C / 23H | 100.0 | [official--26.11.16__262e17d74660.cdx.json.gz](./archive/official--26.11.16__262e17d74660.cdx.json.gz) |
| official | `26.10.35` | `d570403b2d2b` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.10.35__d570403b2d2b.cdx.json.gz](./archive/official--26.10.35__d570403b2d2b.cdx.json.gz) |
| official | `26.10.34` | `4205803a58ed` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.10.34__4205803a58ed.cdx.json.gz](./archive/official--26.10.34__4205803a58ed.cdx.json.gz) |
| official | `26.10.33` | `8b0131bb922c` | ubuntu 22.04 | 4568 | 0 | 0C / 11H | 100.0 | [official--26.10.33__8b0131bb922c.cdx.json.gz](./archive/official--26.10.33__8b0131bb922c.cdx.json.gz) |
| official | `26.10.32` | `0aa65429050c` | ubuntu 22.04 | 4568 | 0 | 0C / 23H | 100.0 | [official--26.10.32__0aa65429050c.cdx.json.gz](./archive/official--26.10.32__0aa65429050c.cdx.json.gz) |
| official | `26.10.31` | `a93815fb39ef` | ubuntu 22.04 | 4568 | 0 | 0C / 23H | 100.0 | [official--26.10.31__a93815fb39ef.cdx.json.gz](./archive/official--26.10.31__a93815fb39ef.cdx.json.gz) |
| official | `latest` | `77d6bb084f58` | ubuntu 22.04 | 4568 | 0 | 0C / 23H | 100.0 | [official--latest__77d6bb084f58.cdx.json.gz](./archive/official--latest__77d6bb084f58.cdx.json.gz) |
| official | `latest` | `f38414876820` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__f38414876820.cdx.json.gz](./archive/official--latest__f38414876820.cdx.json.gz) |
| official | `latest` | `affab2856146` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__affab2856146.cdx.json.gz](./archive/official--latest__affab2856146.cdx.json.gz) |
| official | `latest` | `31bc00a3f04b` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__31bc00a3f04b.cdx.json.gz](./archive/official--latest__31bc00a3f04b.cdx.json.gz) |
| official | `latest` | `2f32b48525df` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__2f32b48525df.cdx.json.gz](./archive/official--latest__2f32b48525df.cdx.json.gz) |
| official | `latest` | `ed4795efab6b` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__ed4795efab6b.cdx.json.gz](./archive/official--latest__ed4795efab6b.cdx.json.gz) |
| official | `latest` | `aa0cd8c2e162` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__aa0cd8c2e162.cdx.json.gz](./archive/official--latest__aa0cd8c2e162.cdx.json.gz) |
| official | `latest` | `9a3803c92290` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__9a3803c92290.cdx.json.gz](./archive/official--latest__9a3803c92290.cdx.json.gz) |
| official | `latest` | `82d441ee07e0` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__82d441ee07e0.cdx.json.gz](./archive/official--latest__82d441ee07e0.cdx.json.gz) |
| official | `latest` | `344ff14669dd` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__344ff14669dd.cdx.json.gz](./archive/official--latest__344ff14669dd.cdx.json.gz) |
| official | `latest` | `2896fcfc2e2e` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__2896fcfc2e2e.cdx.json.gz](./archive/official--latest__2896fcfc2e2e.cdx.json.gz) |
| official | `latest` | `14bea69ab4fb` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__14bea69ab4fb.cdx.json.gz](./archive/official--latest__14bea69ab4fb.cdx.json.gz) |
| official | `latest` | `02ad84ae96e7` | - | 0 | 0 | 0C / 0H | 0.0 | [official--latest__02ad84ae96e7.cdx.json.gz](./archive/official--latest__02ad84ae96e7.cdx.json.gz) |
