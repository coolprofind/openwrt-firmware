# OpenWrt / LEDE Cloud Firmware Builder (`x86_64` & `FastRhino R68S`)

Automated GitHub Actions build pipeline for self-customized `coolsnowwolf/lede` firmware images with fast direct downloads from GitHub Releases.

## Included Features
- **x86_64** (`configs/x86_64.config`): Default **4 GB (`4096 MB`)** RootFS, `luci-app-passwall` + latest `xray-core` + `sing-box` + `hysteria` + `zerotier` + `cymfrpc` (latest `fatedier/frp`).
- **FastRhino R68S** (`configs/r68s.config`): Default **1 GB (`1024 MB`)** RootFS, default LAN IP `192.168.1.180`, PassWall + ZeroTier + full `coolprofind/findnr-feeds` (`cymfrpc`/`cymfrps`, `simple2fa`, `vpnrss`, `cymonline`).

## How to Build a Fresh Release
1. Open the **Actions** tab → **Build OpenWrt Firmware (x86_64 & R68S)**.
2. Click **Run workflow**.
3. Choose `target` (`both`, `x86_64`, or `r68s`) and RootFS sizes, then run.
4. Once finished, download the `.img.gz` images directly from the [Releases](https://github.com/coolprofind/openwrt-firmware/releases) page.
