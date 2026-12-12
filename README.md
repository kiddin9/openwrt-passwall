# luci-app-passwall

### 个人自用版本, 请不要去原作者仓库反馈问题


面向现代 OpenWrt（`fw4/nftables` 与 `fw3/iptables` 双栈兼容）深度精简与调优的 PassWall 透明代理客户端/服务端 LuCI 应用。聚焦 **Sing-Box 1.14+** 单核优先架构，剔除历史冗余桥接与老旧外挂组件，针对国内家庭宽带（PPPoE 频繁重拨、残血双栈 IPv6、硬件流量卸载、小内存硬路由与大吞吐软路由）提供开箱即用的高性能分流体验。

## 核心特性

### 1. 精简现代核心矩阵

* **单核全协议覆盖**：默认以 `Sing-Box` 为核心引擎（可选编译 `Xray`、`Hysteria2`、`NaiveProxy` 及兼容老专线的 `SSR Client`），原生覆盖 VLESS（Reality / Vision / XHTTP）、VMess、Trojan、Shadowsocks（含 SS-2022 及内置 SIP003 `obfs-local` / `v2ray-plugin` / `shadow-tls`）、Hysteria2、TUIC、WireGuard、AnyTLS、MASQUE、Socks5 与 HTTP。

* **原生透明桥接（`redir2socks`）**：Socks 节点及独立协议客户端统一由 `Sing-Box` 或 `Xray` 原生 `redirect` / `tproxy` 入站桥接转发，支持 IPv4/IPv6 上游及单进程并发承载 TCP 与 UDP。

* **纯净 DNS 分流链路**：常规模式采用 `Dnsmasq + ChinaDNS-NG` 防污染双路并发分流；简洁分流（`Simple Shunt`）接管模式下由 `Sing-Box` / `Xray` 核心直通接管国内外 DNS 与路由决策，消除多层转发损耗。

### 2. Sing-Box 1.14+ 深度无感调优

* **乐观 DNS 缓存与跨节点隔离**：自动启用 `dns.optimistic` 与 `experimental.cache_file.store_dns` 持久化缓存（默认 5 秒查询超时保护），基于当前主节点与默认出站自动生成 `cache_id`，切换节点自动隔离旧缓存。

* **独立 `http_clients` 与本地 `.srs` 种子秒起**：远程规则集（Rule-Set）采用显式 `remote_http_client` / `direct_http_client` 分离下载通道；自动探测 `/usr/share/sing-box/*.srs` 预置文件作为 `initial_path` 本地种子，冷启动零网络阻塞。

* **物理内存自适应防 OOM**：读取 `/proc/meminfo` 按设备内存自动分级配置 TProxy `udp_nat_max` 会话上限与 Go 运行时 `memory_limit`（`<= 256 MB` 限制 `2048` / `64 MB`，`<= 512 MB` 限制 `4096` / `112 MB`，`> 512 MB` 软路由自动解除上限跑满吞吐）。

* **低延迟协议嗅探与抗指纹增强**：全透明入站嗅探超时收敛至 `100ms`，大幅降低 SSH、数据库及游戏等服务端先发包协议的握手延迟；支持 TCP TLS `spoof` 域名伪装与 Hysteria2 `disable_chrome_parrot` 抗指纹选项。

### 3. 简洁分流（Simple Shunt）与局域网按设备分流

* **规则级主备故障转移与链式前置代理**：每条分流规则均支持独立指定主节点、有序后备节点组、链式前置节点（`detour`）及规则级 `FakeDNS`。

* **局域网 MAC / IP 设备级分流**：无需开启重型多实例 ACL，直接在单实例分流规则内填写局域网设备源 `MAC` 或源 `IP/CIDR`（支持混合源条件嵌套逻辑匹配，并自动隔离局域网共享 DNS 缓存与 FakeDNS 污染）。

* **代理流量精准屏蔽 QUIC（保留国内 HTTP/3）**：接管模式下跳过防火墙一刀切端口丢弃，仅在核心透明入站命中**代理规则或代理默认出口**时精准拦截 `UDP/443`，国内直连网站与 CDN 完整保留原生 QUIC / HTTP3 加速。

### 4. 国内宽带与固件环境专项增强

* **PPPoE 重拨免重启不断流**：WAN `ifup` 重连时自动校验核心状态与运营商 DNS，免重启热刷新 `psw_wan` / `psw_wan6` 豁免集合，自动剔除失效旧公网 IP 并定点清理绑定旧 IP 的陈旧 UDP Conntrack NAT 表项，Hysteria2 / TUIC / WireGuard 秒级迁移。

* **`fw4` 流量卸载（Flow Offloading / HNAT）协同**：检测到 `inet fw4 forward` 开启软件/硬件流量卸载时，自动为透明代理标记流（`0x50005731`）注入前置豁免规则，直连流量跑满硬件加速的同时防止 TProxy 流被卸载表抢流断连。

* **冷启动快速就绪与安全默认值**：开箱默认关闭代理开关与主节点，杜绝刷机首次联网异常；启用状态下默认 `start_delay` 仅 `1` 秒，配合后台非阻塞默认路由探测，DHCP 与 PPPoE 环境均可在网关就绪瞬间拉起服务。

* **现代订阅协商与防高倍率偷跑**：默认采用现代复合订阅 User-Agent（异常或空节点自动切换 `Clash.Meta` 协议头单次重试），自动选点与自动故障转移备选池默认排除 `>= 3x` 高倍率节点（全高倍率订阅自动平滑回退）。

### 5. 现代化低门槛交互体验

* **清爽一级导航与原地保存**：顶栏菜单收拢为精简结构（`组件更新` 收拢至 `基本设置 -> 维护` 并带 `/overlay` 低空间告警保护，`服务器端` 按启用状态或常驻开关动态展示，`规则管理` 与 `规则列表` 二合一）；所有配置页“保存并应用”后均原地停留并记忆当前子标签，告别强制跳转日志页。

* **订阅与规则实时终端弹窗**：手动更新订阅与手动更新规则统一采用自适应亮/暗色实时滚动日志弹窗（订阅完成后支持倒计时跳转基本设置，规则更新直接在当前页展示本地条数、体积与修改时间）。

* **单页直觉化访问控制（ACL）与 Socks 配置**：自动聚合 DHCP 静态分配、活动租约与 ARP 表识别局域网设备主机名；ACL 简化为“直连绕过 / 跟随全局 / 指定独立节点”单页三选一（即使选用与全局相同节点也可为电视盒子或主机单独指定全局代理范围）；Socks 支持防冲突自动分配端口、勾选式 HTTP 代理扩展及对齐全局故障转移的自动全部节点切换；`运行日志` 升级为脚本、核心节点与 ChinaDNS-NG 三合一日志中心。

## 编译选项与组件说明

在 `make menuconfig` 中进入 `LuCI -> 3. Applications -> luci-app-passwall -> Configuration` 按需勾选配套组件：

| 配置宏（`CONFIG_PACKAGE_luci-app-passwall_*`） | 功能说明 | 默认值 |
| ----- | ----- | ----- |
| `Nftables_Transparent_Proxy` | `fw4 / nftables` 透明代理支持（自动选择 `kmod-nft-tproxy` / `kmod-nft-socket` / `kmod-nft-nat`） | `fw4` 下默认 `y` |
| `Iptables_Transparent_Proxy` | `fw3 / iptables + ipset` 传统透明代理支持 | 非 `fw4` 下默认 `y` |
| `INCLUDE_SingBox` | 集成 `sing-box` 核心（推荐主力核心，支持 `.srs` 规则集与完整现代协议） | `y` |
| `INCLUDE_Xray` | 集成 `xray-core` 核心（需配合 `.dat` 规则文件或 XHTTP 等专属传输特性时启用） | `n` |
| `INCLUDE_Hysteria` | 集成官方独立 `hysteria` 客户端二进制 | `n` |
| `INCLUDE_NaiveProxy` | 集成 `naiveproxy` 客户端二进制（按目标架构可用性开放） | `n` |
| `INCLUDE_ShadowsocksR_Libev_Client` | 集成 `ssr-local` / `ssr-redir` 客户端（仅用于兼容老旧 SSR 专线节点） | `n` |

## 源码编译指南

### 方式一：通过 `feeds.conf.default` 引入

在执行 `./scripts/feeds update -a` 前，将仓库源添加至 OpenWrt 源码根目录的 `feeds.conf.default`：

```
src-git passwall_packages https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git;main
src-git passwall_luci https://github.com/kiddin9/openwrt-passwall.git;main

```

随后更新并安装软件包：

```
./scripts/feeds update -a
./scripts/feeds install -a -f -p passwall_packages
./scripts/feeds install -a -f -p passwall_luci

```

### 方式二：直接放入 `package/` 目录覆盖编译

在 OpenWrt 源码根目录下拉取依赖包与本仓库：

```
rm -rf feeds/luci/applications/luci-app-passwall
git clone --depth=1 https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git package/passwall-packages
git clone --depth=1 https://github.com/kiddin9/openwrt-passwall.git package/passwall-luci

```

配置并执行单包或固件编译：

```
make menuconfig
make package/luci-app-passwall/compile V=s

```

## 平滑升级说明

内置完善的 `uci-defaults` 配置迁移脚本。从旧版 PassWall 保留配置升级时，系统会自动将已移除的历史客户端节点、旧版外挂 SIP003 插件参数、旧版 DNS 分流模式及本地规则集路径无感迁移至 `Sing-Box` / `Xray` 原生实现与 `ChinaDNS-NG` 链路，无需手动重置配置。

## 开源许可

本项目基于 [GNU General Public License v3.0](LICENSE) 许可开源。
