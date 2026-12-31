# wakjenal/openwrt-ax6000

OpenWrt untuk **Xiaomi AX6000 (IPQ5018)** — dua build berasingan:
build NSS (hardware offload) dan build standalone biasa (tanpa NSS, LuCI penuh).

README OpenWrt asal disimpan sebagai [`README.openwrt.md`](README.openwrt.md).

## Branch

| Branch | Commit | Isi |
|---|---|---|
| `main` (default) | `1a0bec5` | OpenWrt `main` asas — build standalone tanpa NSS, LuCI penuh (335 pakej) |
| `standalone` | `1a0bec5` | Sama dengan `main`, branch kerja untuk build standalone |
| `ax6000-2026-10` | `d7db097` | kuncy7/openwrt-nss-edma `c3po-tag-8021q` @ `49e4a70650` + OpenWrt main (kini 6.18.68) — build NSS untuk AX6000, dengan nota & tools di `ax6000/` |

## Release

| Tag | Build | Commit |
|---|---|---|
| [`ax6000-2026-10-r0-d7db097`](https://github.com/wakjenal/openwrt-ax6000/releases/tag/ax6000-2026-10-r0-d7db097) | NSS (`ax6000-2026-10`) | `d7db097` |
| [`ax6000-standalone-r0-1a0bec5`](https://github.com/wakjenal/openwrt-ax6000/releases/tag/ax6000-standalone-r0-1a0bec5) | Standalone tanpa NSS, LuCI penuh | `1a0bec5` |

Setiap release ada: sysupgrade, factory.ubi, initramfs, manifest, profiles.json,
config.buildinfo, feeds.buildinfo, version.buildinfo, sha256sums.

## Source

- NSS tree: [kuncy7/openwrt-nss-edma](https://github.com/kuncy7/openwrt-nss-edma), branch `c3po-tag-8021q`
- Feed NSS: [kuncy7/nss-packages](https://github.com/kuncy7/nss-packages), branch `ipq50xx-rebase`
- Fork asal AX6000: [AugustoAmaral/openwrt](https://github.com/AugustoAmaral/openwrt), branch `ax6000-2026-10`
- OpenWrt: [openwrt/openwrt](https://github.com/openwrt/openwrt)

## Nota penting

Unit Xiaomi AX6000 ini menggunakan ESMT F50D1G41LB SPI-NAND (64-byte OOB) dengan
4-bit ECC. Jangan flash image OpenWrt `main` biasa dari tempoh 2026-09-27 hingga
2026-12-09 (8-bit ECC forcing). Lihat `ax6000/README.md` untuk butiran penuh.
