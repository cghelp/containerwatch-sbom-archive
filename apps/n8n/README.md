# n8n — Historical SBOM Archive

Fair-code workflow automation tool for technical teams and self-hosters.

- **Interactive CVE & KEV View:** [https://sbompulse.dev/apps/n8n/](https://sbompulse.dev/apps/n8n/)
- **VEX Exclusions File:** [vex.openvex.json](./vex.openvex.json) (placeholder (ignored by CI until populated))
- **Submit a VEX Exclusion:** [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml)
- **Request Pro Watchlist Early Access:** [Open Request](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=early-access.yml)
- **Request Another Platform / Container:** [Suggest Container](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=request-platform.yml)
- **Last Updated:** 2027-01-01T13:54:10+00:00

## VEX Exclusions

Per-container VEX statements for `n8n` live alongside these SBOMs in [`vex.openvex.json`](./vex.openvex.json). While `statements` is empty, CI ignores this placeholder file. To submit an exclusion, open a Pull Request updating `apps/n8n/vex.openvex.json` or use the [Submit VEX Form](https://github.com/cghelp/containerwatch-sbom-archive/issues/new?template=submit-vex.yml).

## Current Releases (Latest 10)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `latest` | `9e52759817b0` | alpine 3.25.0 | 4520 | 0 | 0C / 10H | 76.5 | [official--latest__9e52759817b0.cdx.json.gz](./current/official--latest__9e52759817b0.cdx.json.gz) |
| official | `3.8.6` | `b448d69b38bb` | alpine 3.25.0 | 4166 | 0 | 0C / 10H | 75.3 | [official--3.8.6__b448d69b38bb.cdx.json.gz](./current/official--3.8.6__b448d69b38bb.cdx.json.gz) |
| official | `3.8.5` | `33130a591027` | alpine 3.25.0 | 4166 | 0 | 0C / 10H | 75.3 | [official--3.8.5__33130a591027.cdx.json.gz](./current/official--3.8.5__33130a591027.cdx.json.gz) |
| official | `3.8.4` | `27ea38c4f8bc` | alpine 3.25.0 | 4166 | 0 | 0C / 10H | 75.3 | [official--3.8.4__27ea38c4f8bc.cdx.json.gz](./current/official--3.8.4__27ea38c4f8bc.cdx.json.gz) |
| official | `3.8.3` | `aa46b6471b10` | alpine 3.25.0 | 4166 | 0 | 0C / 10H | 75.3 | [official--3.8.3__aa46b6471b10.cdx.json.gz](./current/official--3.8.3__aa46b6471b10.cdx.json.gz) |
| official | `3.8.2` | `1d40ed22e240` | alpine 3.25.0 | 4166 | 0 | 0C / 13H | 91.7 | [official--3.8.2__1d40ed22e240.cdx.json.gz](./current/official--3.8.2__1d40ed22e240.cdx.json.gz) |
| official | `3.8.1` | `6b10fe20f53c` | alpine 3.25.0 | 4166 | 0 | 0C / 13H | 91.7 | [official--3.8.1__6b10fe20f53c.cdx.json.gz](./current/official--3.8.1__6b10fe20f53c.cdx.json.gz) |
| official | `3.8.0` | `5b2a8373ce70` | alpine 3.25.0 | 4166 | 0 | 0C / 13H | 91.7 | [official--3.8.0__5b2a8373ce70.cdx.json.gz](./current/official--3.8.0__5b2a8373ce70.cdx.json.gz) |
| official | `3.7.9` | `9e52759817b0` | alpine 3.25.0 | 4520 | 0 | 0C / 10H | 76.5 | [official--3.7.9__9e52759817b0.cdx.json.gz](./current/official--3.7.9__9e52759817b0.cdx.json.gz) |
| official | `3.7.8` | `6d30e2f7d361` | alpine 3.25.0 | 4520 | 0 | 0C / 10H | 76.5 | [official--3.7.8__6d30e2f7d361.cdx.json.gz](./current/official--3.7.8__6d30e2f7d361.cdx.json.gz) |

## Archived Releases (Historical — Older than 10 Releases)

| Variant | Tag | Digest | Base OS | Pkgs | KEV | Crit / High | Risk | SBOM File |
| --- | --- | --- | --- | ---: | ---: | --- | ---: | --- |
| official | `3.7.7` | `0d8663188006` | alpine 3.25.0 | 4520 | 0 | 0C / 10H | 76.5 | [official--3.7.7__0d8663188006.cdx.json.gz](./archive/official--3.7.7__0d8663188006.cdx.json.gz) |
| official | `3.7.6` | `ff18419c60e4` | alpine 3.25.0 | 4520 | 0 | 0C / 12H | 89.1 | [official--3.7.6__ff18419c60e4.cdx.json.gz](./archive/official--3.7.6__ff18419c60e4.cdx.json.gz) |
| official | `3.7.5` | `382e1f697a24` | alpine 3.25.0 | 4520 | 0 | 0C / 12H | 89.1 | [official--3.7.5__382e1f697a24.cdx.json.gz](./archive/official--3.7.5__382e1f697a24.cdx.json.gz) |
| official | `3.7.4` | `ede5a597669d` | alpine 3.25.0 | 4520 | 0 | 0C / 12H | 89.1 | [official--3.7.4__ede5a597669d.cdx.json.gz](./archive/official--3.7.4__ede5a597669d.cdx.json.gz) |
| official | `3.7.3` | `5369a96f8164` | dhi 3.24 | 4512 | 0 | 1C / 36H | 100.0 | [official--3.7.3__5369a96f8164.cdx.json.gz](./archive/official--3.7.3__5369a96f8164.cdx.json.gz) |
| official | `3.7.2` | `8d11244eb848` | dhi 3.24 | 4514 | 0 | 1C / 37H | 100.0 | [official--3.7.2__8d11244eb848.cdx.json.gz](./archive/official--3.7.2__8d11244eb848.cdx.json.gz) |
| official | `3.7.1` | `bd9870578bb7` | dhi 3.24 | 4514 | 0 | 1C / 37H | 100.0 | [official--3.7.1__bd9870578bb7.cdx.json.gz](./archive/official--3.7.1__bd9870578bb7.cdx.json.gz) |
| official | `3.7.0` | `3d451b25ef33` | dhi 3.24 | 4514 | 0 | 1C / 37H | 100.0 | [official--3.7.0__3d451b25ef33.cdx.json.gz](./archive/official--3.7.0__3d451b25ef33.cdx.json.gz) |
| official | `3.6.8` | `eb6b846a761f` | alpine 3.25.0 | 4862 | 0 | 1C / 41H | 100.0 | [official--3.6.8__eb6b846a761f.cdx.json.gz](./archive/official--3.6.8__eb6b846a761f.cdx.json.gz) |
| official | `3.6.7` | `e2837dd382da` | dhi 3.24 | 6543 | 0 | 2C / 51H | 100.0 | [official--3.6.7__e2837dd382da.cdx.json.gz](./archive/official--3.6.7__e2837dd382da.cdx.json.gz) |
| official | `3.6.6` | `94a60f099e72` | dhi 3.24 | 6543 | 0 | 2C / 51H | 100.0 | [official--3.6.6__94a60f099e72.cdx.json.gz](./archive/official--3.6.6__94a60f099e72.cdx.json.gz) |
| official | `3.6.5` | `ce84e20f6626` | dhi 3.24 | 6543 | 0 | 2C / 51H | 100.0 | [official--3.6.5__ce84e20f6626.cdx.json.gz](./archive/official--3.6.5__ce84e20f6626.cdx.json.gz) |
| official | `3.6.4` | `d871dfbe9a6f` | dhi 3.24 | 6543 | 0 | 2C / 51H | 100.0 | [official--3.6.4__d871dfbe9a6f.cdx.json.gz](./archive/official--3.6.4__d871dfbe9a6f.cdx.json.gz) |
| official | `3.6.3` | `3bea9375525e` | dhi 3.24 | 6543 | 0 | 2C / 51H | 100.0 | [official--3.6.3__3bea9375525e.cdx.json.gz](./archive/official--3.6.3__3bea9375525e.cdx.json.gz) |
| official | `3.6.2` | `92a46d6a6974` | dhi 3.24 | 6543 | 0 | 2C / 51H | 100.0 | [official--3.6.2__92a46d6a6974.cdx.json.gz](./archive/official--3.6.2__92a46d6a6974.cdx.json.gz) |
| official | `3.6.1` | `3bba34dd39a9` | dhi 3.24 | 6545 | 0 | 2C / 60H | 100.0 | [official--3.6.1__3bba34dd39a9.cdx.json.gz](./archive/official--3.6.1__3bba34dd39a9.cdx.json.gz) |
| official | `3.6.0` | `4bd299d6bad5` | dhi 3.24 | 6545 | 0 | 2C / 61H | 100.0 | [official--3.6.0__4bd299d6bad5.cdx.json.gz](./archive/official--3.6.0__4bd299d6bad5.cdx.json.gz) |
| official | `3.5.8` | `7de93be2f605` | dhi 3.24 | 6549 | 0 | 2C / 52H | 100.0 | [official--3.5.8__7de93be2f605.cdx.json.gz](./archive/official--3.5.8__7de93be2f605.cdx.json.gz) |
| official | `3.5.7` | `5755ec9dde67` | dhi 3.24 | 6549 | 0 | 2C / 52H | 100.0 | [official--3.5.7__5755ec9dde67.cdx.json.gz](./archive/official--3.5.7__5755ec9dde67.cdx.json.gz) |
| official | `3.5.7` | `8ddd0e7dd91e` | dhi 3.24 | 6549 | 0 | 2C / 40H | 100.0 | [official--3.5.7__8ddd0e7dd91e.cdx.json.gz](./archive/official--3.5.7__8ddd0e7dd91e.cdx.json.gz) |
| official | `3.5.6` | `e0ecd0ca1c41` | dhi 3.24 | 6553 | 0 | 2C / 61H | 100.0 | [official--3.5.6__e0ecd0ca1c41.cdx.json.gz](./archive/official--3.5.6__e0ecd0ca1c41.cdx.json.gz) |
| official | `3.5.5` | `63fe03f37837` | dhi 3.24 | 6553 | 0 | 2C / 62H | 100.0 | [official--3.5.5__63fe03f37837.cdx.json.gz](./archive/official--3.5.5__63fe03f37837.cdx.json.gz) |
| official | `3.5.4` | `2d478fc87a2b` | dhi 3.24 | 6553 | 0 | 2C / 62H | 100.0 | [official--3.5.4__2d478fc87a2b.cdx.json.gz](./archive/official--3.5.4__2d478fc87a2b.cdx.json.gz) |
| official | `3.5.3` | `4ee76a2760b8` | alpine 3.24 | 6849 | 0 | 3C / 70H | 100.0 | [official--3.5.3__4ee76a2760b8.cdx.json.gz](./archive/official--3.5.3__4ee76a2760b8.cdx.json.gz) |
| official | `3.5.2` | `8d2f5bff3b14` | alpine 3.24 | 6849 | 0 | 4C / 72H | 100.0 | [official--3.5.2__8d2f5bff3b14.cdx.json.gz](./archive/official--3.5.2__8d2f5bff3b14.cdx.json.gz) |
| official | `3.5.1` | `6e39bcda022e` | alpine 3.24 | 6849 | 0 | 4C / 72H | 100.0 | [official--3.5.1__6e39bcda022e.cdx.json.gz](./archive/official--3.5.1__6e39bcda022e.cdx.json.gz) |
| official | `3.5.0` | `3b031c2fe64a` | alpine 3.24 | 6849 | 0 | 4C / 72H | 100.0 | [official--3.5.0__3b031c2fe64a.cdx.json.gz](./archive/official--3.5.0__3b031c2fe64a.cdx.json.gz) |
| official | `3.4.5` | `203c769e5a75` | alpine 3.24 | 6835 | 0 | 3C / 71H | 100.0 | [official--3.4.5__203c769e5a75.cdx.json.gz](./archive/official--3.4.5__203c769e5a75.cdx.json.gz) |
| official | `3.4.4` | `7281f487a2a3` | alpine 3.24 | 6835 | 0 | 3C / 71H | 100.0 | [official--3.4.4__7281f487a2a3.cdx.json.gz](./archive/official--3.4.4__7281f487a2a3.cdx.json.gz) |
| official | `3.4.3` | `9159b232bf8c` | alpine 3.24 | 6835 | 0 | 4C / 73H | 100.0 | [official--3.4.3__9159b232bf8c.cdx.json.gz](./archive/official--3.4.3__9159b232bf8c.cdx.json.gz) |
| official | `3.4.2` | `fd276acacc09` | alpine 3.24 | 6835 | 0 | 4C / 73H | 100.0 | [official--3.4.2__fd276acacc09.cdx.json.gz](./archive/official--3.4.2__fd276acacc09.cdx.json.gz) |
| official | `3.4.1` | `393d29f84eb1` | alpine 3.24 | 6835 | 0 | 4C / 73H | 100.0 | [official--3.4.1__393d29f84eb1.cdx.json.gz](./archive/official--3.4.1__393d29f84eb1.cdx.json.gz) |
| official | `2.50.7` | `fb6a63fa8af9` | alpine 3.24 | 6815 | 0 | 4C / 73H | 100.0 | [official--2.50.7__fb6a63fa8af9.cdx.json.gz](./archive/official--2.50.7__fb6a63fa8af9.cdx.json.gz) |
| official | `2.50.6` | `424a36549b7c` | alpine 3.24 | 6815 | 0 | 4C / 73H | 100.0 | [official--2.50.6__424a36549b7c.cdx.json.gz](./archive/official--2.50.6__424a36549b7c.cdx.json.gz) |
| official | `2.50.5` | `c901e2deda67` | alpine 3.24 | 6815 | 0 | 4C / 73H | 100.0 | [official--2.50.5__c901e2deda67.cdx.json.gz](./archive/official--2.50.5__c901e2deda67.cdx.json.gz) |
| official | `2.50.4` | `033c6e19e391` | alpine 3.24 | 6815 | 0 | 4C / 73H | 100.0 | [official--2.50.4__033c6e19e391.cdx.json.gz](./archive/official--2.50.4__033c6e19e391.cdx.json.gz) |
| official | `2.50.3` | `ef5931e3e9d6` | alpine 3.24 | 6815 | 0 | 4C / 73H | 100.0 | [official--2.50.3__ef5931e3e9d6.cdx.json.gz](./archive/official--2.50.3__ef5931e3e9d6.cdx.json.gz) |
| official | `2.50.2` | `1657caf413fa` | alpine 3.24 | 6815 | 0 | 4C / 73H | 100.0 | [official--2.50.2__1657caf413fa.cdx.json.gz](./archive/official--2.50.2__1657caf413fa.cdx.json.gz) |
| official | `2.50.1` | `352af39b1645` | alpine 3.24 | 6815 | 0 | 4C / 73H | 100.0 | [official--2.50.1__352af39b1645.cdx.json.gz](./archive/official--2.50.1__352af39b1645.cdx.json.gz) |
| official | `2.50.0` | `b85fdf5ddf40` | alpine 3.24 | 6815 | 0 | 4C / 73H | 100.0 | [official--2.50.0__b85fdf5ddf40.cdx.json.gz](./archive/official--2.50.0__b85fdf5ddf40.cdx.json.gz) |
| official | `2.49.9` | `928aece38434` | alpine 3.24 | 6811 | 0 | 4C / 73H | 100.0 | [official--2.49.9__928aece38434.cdx.json.gz](./archive/official--2.49.9__928aece38434.cdx.json.gz) |
| official | `2.49.8` | `9e236035f3ef` | alpine 3.24 | 6811 | 0 | 4C / 73H | 100.0 | [official--2.49.8__9e236035f3ef.cdx.json.gz](./archive/official--2.49.8__9e236035f3ef.cdx.json.gz) |
| official | `2.49.7` | `97b941e279be` | alpine 3.24 | 6811 | 0 | 4C / 73H | 100.0 | [official--2.49.7__97b941e279be.cdx.json.gz](./archive/official--2.49.7__97b941e279be.cdx.json.gz) |
| official | `latest` | `eb6b846a761f` | alpine 3.25.0 | 4862 | 0 | 1C / 41H | 100.0 | [official--latest__eb6b846a761f.cdx.json.gz](./archive/official--latest__eb6b846a761f.cdx.json.gz) |
| official | `latest` | `e0ecd0ca1c41` | dhi 3.24 | 6553 | 0 | 2C / 61H | 100.0 | [official--latest__e0ecd0ca1c41.cdx.json.gz](./archive/official--latest__e0ecd0ca1c41.cdx.json.gz) |
| official | `latest` | `94a60f099e72` | dhi 3.24 | 6543 | 0 | 2C / 51H | 100.0 | [official--latest__94a60f099e72.cdx.json.gz](./archive/official--latest__94a60f099e72.cdx.json.gz) |
| official | `latest` | `7de93be2f605` | dhi 3.24 | 6549 | 0 | 2C / 52H | 100.0 | [official--latest__7de93be2f605.cdx.json.gz](./archive/official--latest__7de93be2f605.cdx.json.gz) |
| official | `latest` | `63fe03f37837` | dhi 3.24 | 6553 | 0 | 2C / 62H | 100.0 | [official--latest__63fe03f37837.cdx.json.gz](./archive/official--latest__63fe03f37837.cdx.json.gz) |
| official | `latest` | `2d478fc87a2b` | dhi 3.24 | 6553 | 0 | 2C / 62H | 100.0 | [official--latest__2d478fc87a2b.cdx.json.gz](./archive/official--latest__2d478fc87a2b.cdx.json.gz) |
| official | `latest` | `928aece38434` | alpine 3.24 | 6811 | 0 | 4C / 73H | 100.0 | [official--latest__928aece38434.cdx.json.gz](./archive/official--latest__928aece38434.cdx.json.gz) |
| official | `latest` | `393d29f84eb1` | alpine 3.24 | 6835 | 0 | 4C / 73H | 100.0 | [official--latest__393d29f84eb1.cdx.json.gz](./archive/official--latest__393d29f84eb1.cdx.json.gz) |
| official | `latest` | `fd276acacc09` | alpine 3.24 | 6835 | 0 | 4C / 73H | 100.0 | [official--latest__fd276acacc09.cdx.json.gz](./archive/official--latest__fd276acacc09.cdx.json.gz) |
| official | `latest` | `9159b232bf8c` | alpine 3.24 | 6835 | 0 | 4C / 73H | 100.0 | [official--latest__9159b232bf8c.cdx.json.gz](./archive/official--latest__9159b232bf8c.cdx.json.gz) |
| official | `latest` | `7281f487a2a3` | alpine 3.24 | 6835 | 0 | 3C / 71H | 100.0 | [official--latest__7281f487a2a3.cdx.json.gz](./archive/official--latest__7281f487a2a3.cdx.json.gz) |
| official | `latest` | `203c769e5a75` | alpine 3.24 | 6835 | 0 | 3C / 71H | 100.0 | [official--latest__203c769e5a75.cdx.json.gz](./archive/official--latest__203c769e5a75.cdx.json.gz) |
| official | `latest` | `ff18419c60e4` | alpine 3.25.0 | 4520 | 0 | 0C / 12H | 89.1 | [official--latest__ff18419c60e4.cdx.json.gz](./archive/official--latest__ff18419c60e4.cdx.json.gz) |
| official | `latest` | `ede5a597669d` | alpine 3.25.0 | 4520 | 0 | 0C / 12H | 89.1 | [official--latest__ede5a597669d.cdx.json.gz](./archive/official--latest__ede5a597669d.cdx.json.gz) |
| official | `latest` | `382e1f697a24` | alpine 3.25.0 | 4520 | 0 | 0C / 12H | 89.1 | [official--latest__382e1f697a24.cdx.json.gz](./archive/official--latest__382e1f697a24.cdx.json.gz) |
| official | `latest` | `0d8663188006` | alpine 3.25.0 | 4520 | 0 | 0C / 10H | 76.5 | [official--latest__0d8663188006.cdx.json.gz](./archive/official--latest__0d8663188006.cdx.json.gz) |
