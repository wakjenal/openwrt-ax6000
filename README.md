# wakjenal/openwrt-ax6000

OpenWrt for the **Xiaomi AX6000 (IPQ5018)** — two separate builds:
an NSS (hardware offload) build and a plain standalone build (no NSS, full LuCI).

The original OpenWrt README is kept as [`README.openwrt.md`](README.openwrt.md).

## Branches

| Branch | Commit | Contents |
|---|---|---|
| `main` (default) | branch head | OpenWrt `main` base — standalone build without NSS, full LuCI (335 packages) |
| `standalone` | branch head | Same as `main`, working branch for the standalone build |
| `ax6000-2026-10` | `eb3f8a4` | kuncy7/openwrt-nss-edma `c3po-tag-8021q` @ `49e4a70650` + OpenWrt main (now 6.18.68) — NSS build for the AX6000, with notes and tools in `ax6000/` |

## Releases

| Tag | Build | Build commit |
|---|---|---|
| [`ax6000-2026-10-r0-d7db097`](https://github.com/wakjenal/openwrt-ax6000/releases/tag/ax6000-2026-10-r0-d7db097) | NSS (`ax6000-2026-10`) | `d7db097` |
| [`ax6000-standalone-r0-1a0bec5`](https://github.com/wakjenal/openwrt-ax6000/releases/tag/ax6000-standalone-r0-1a0bec5) | Standalone, no NSS, full LuCI | `1a0bec5` |

Each release includes: sysupgrade, factory.ubi, initramfs, manifest, profiles.json,
config.buildinfo, feeds.buildinfo, version.buildinfo, sha256sums.

## Sources

- NSS tree: [kuncy7/openwrt-nss-edma](https://github.com/kuncy7/openwrt-nss-edma), branch `c3po-tag-8021q`
- NSS feed: [kuncy7/nss-packages](https://github.com/kuncy7/nss-packages), branch `ipq50xx-rebase`
- Original AX6000 fork: [AugustoAmaral/openwrt](https://github.com/AugustoAmaral/openwrt), branch `ax6000-2026-10`
- OpenWrt: [openwrt/openwrt](https://github.com/openwrt/openwrt)

## Important note

This Xiaomi AX6000 unit uses ESMT F50D1G41LB SPI-NAND (64-byte OOB) with
4-bit ECC. Do not flash a plain OpenWrt `main` image from between 2026-09-27
and 2026-12-09 (8-bit ECC forcing). See `ax6000/README.md` (on branch `ax6000-2026-10`) for full details.
