# luci-app-passwall

面向现代 OpenWrt / Kwrt（`fw4 / nftables` 与 `fw3 / iptables` 双栈兼容）深度重构、精简与调优的 PassWall 透明代理客户端及服务端 LuCI 应用（`26.12.13`）。

本项目以 **Sing-Box 1.14+** 单核优先架构为底座，剔除历史冗余桥接、老旧外挂组件与后台常驻轮询脚本，整合**单页式基本设置**、**全局单例简洁分流**、**双阶并发漏斗智能优选**、**境内出海 / 海外回国双场景自适应**以及 **16 维协议 × 场景隔离 DNS 矩阵**，针对家庭宽带（PPPoE 频繁重拨、双栈 IPv6、硬件流量卸载 HNAT、小内存硬路由与高吞吐软路由）提供开箱即用的高性能分流体验。

## 功能导航与界面架构

顶栏导航按高频到低频的使用动线收敛为清爽的一级结构，所有表单“保存并应用”后均原地停留并自动记忆当前子标签页：

| 一级导航 | 子标签 / 分区 | 核心职责与设计亮点 |
| :--- | :--- | :--- |
| **基本设置** | 单页三组卡片 + 顶栏双行状态卡 | 真实出口 IP / 国旗 / ISP 检测胶囊、主开关、境内出海/海外回国运行场景、分流模式预设、常用转发端口与 16 维协议 × 场景隔离 DNS 矩阵 |
| **节点管理** | `节点列表` / `节点订阅` / `偏好与过滤` | 纯净节点列表（零虚拟分流节点混杂）、多线程批量 TCPing 与 HTTP 连接测速、4 档原生 `crond` 订阅自动更新与逾期补更、全局关键字过滤与核心偏好 |
| **简洁分流** | `分流规则` / `分流参数` | 全局单例分流面板（内置国内直连 / AI 服务 / 流媒体 / Telegram / 海外代理预设）、规则级有序多备容灾、局域网源 IP/MAC 设备分流与可折叠引擎调优 |
| **智能优选** | 实时监控看板 + 策略与探测参数 | 双阶并发漏斗探测（直连 TCPing 初筛 + HTTP 204 复核）、延迟优选与主备容灾合一、候选池延迟芯片点击免重启热切换、防抖滞回与大流量保护 |
| **规则管理** | `自定义规则列表` / `规则库状态与更新` | 直连/代理/屏蔽域名与 IP（支持粘贴完整 URL 自动提取纯域名、私有网段自动旁路穿透）、单卡解耦独立更新、零配置 GitHub 镜像加速与原子热重载 |
| **其他设置** | `高级 DNS` / `转发配置` / `核心设置` / `访问控制` / `Socks 配置` / `系统与维护` / `组件更新` | 低频底层参数集中收纳；独立 Mixed (SOCKS5+HTTP) 代理监听与账密鉴权、IPv4/IPv6/MAC 全栈设备访问控制、备份还原与主菜单隐藏开关、组件在线更新 |
| **服务端** | 动态按需显隐（支持常驻固定） | 多协议入站服务端管理（启用服务端或勾选固定开关时自动出现在顶栏，未启用时收纳至“其他设置 -> 系统与维护”保持顶栏极简） |
| **运行日志** | `运行日志` / `核心日志` / `ChinaDNS-NG` / `智能优选` | 多通道实时滚动日志中心，支持通道快速切换、自动滚动开关与一键清空 |

## 核心架构与技术亮点

### 1. 单页式基本设置与双运行场景自适应

* **双行紧凑实时状态栏**：第一行展示直连/代理出口 IP、国旗图标、地理位置与运营商 ISP 胶囊（支持点击一键刷新与 IP 显隐保护，自动兼容仅 GFWList 模式及海外回国 `.cn` 真实国内出口探测），以及 TCP / UDP / DNS 核心存活状态；第二行展示可点击跳转的**当前活跃出站**、**当前分流模式胶囊**与 **`智能优选 · XXms` 实时延迟徽章**。
* **境内出海 / 海外回国一键切换**：内置 `境内出海（访问海外网络）` 与 `海外回国（解锁大陆影音与服务）` 双运行场景。切换场景时，全插件自动联动翻转内置 204 连通性探测地址、直连与远程代理 DNS 方向、默认分流预设（`绕过中国大陆 / 仅代理 GFW 列表 / 全局代理` vs `仅代理中国大陆 / 全局回国`）、简洁分流规则预设以及 `.srs` 远程规则集下载通道。
* **16 维协议 × 场景隔离虚拟 DNS 矩阵**：代理 DNS 与直连 DNS 原生支持 `UDP`、`TCP`、`DoT (TLS)`、`DoH (HTTPS)`、`DoH3 (HTTP/3)` 与 `DoQ (QUIC)`，按“传输协议 × 运行场景”隔离存储与校验，自动根据当前所选核心（Sing-Box / Xray）协商可用加密协议并在切换场景或核心时完整保留用户自定义地址；同页集成 `FakeDNS` 加速开关。
* **常用转发端口即选即用**：在基本设置直接提供 TCP / UDP 转发端口预设（常用端口、全端口或原生 `disable` 不转发），底层 `nftables` 与 `iptables` 原生识别 `disable` 零冗余建链。

### 2. 全局单例简洁分流（Simple Shunt）

* **告别多虚拟节点混乱**：将分流引擎收敛为全局唯一单例 `simpleshunt` 并提升至一级导航，节点列表与下拉框不再混杂多个 `_shunt` 虚拟节点。开箱内置 `国内直连`、`AI 服务`、`流媒体`、`Telegram`、`海外代理` 规则组，支持单条规则一键克隆（快速派生特定设备或子域名覆盖规则）与缺失预设一键恢复。
* **中央全接管与前置混合分流双模式**：
  * **全流量与 DNS 接管（推荐，`simple_takeover=1`）**：由 `Sing-Box` 或 `Xray` 单实例统一接管透明流量与国内外 DNS 分流决策，消除多层进程转发损耗。
  * **前置混合分流（`simple_takeover=0`）**：前置复用基本设置分流预设与规则管理自定义列表，命中代理流量再交由简洁分流按业务精细路由，且 `ChinaDNS-NG` 支持直接读取 Protobuf `geosite.dat` 原生展开简洁分流中的 `geosite:` 域名标签。
* **规则级有序容灾与精细匹配条件**：每条规则均支持独立主节点、**拖拽排序的多后备节点自动容灾**、链式前置节点（`detour` / 默认出站前置 `default_proxy_tag`）、入站来源限定（`透明代理 tproxy` / `Socks 代理`）、反选匹配（`invert`）、局域网源设备 `IP / CIDR / MAC` 匹配及规则级 `FakeDNS`。
* **路由边界深度修复**：
  * **内网旁路子网穿透**：自动将内置 `geoip:private` 与 `geoip:cn` 延后至用户显式 IP/CIDR 规则之后匹配，确保 WireGuard / Tailscale / ZeroTier 异地组网私有网段规则精准命中代理出站。
  * **代理流量精准拦截裸 QUIC（保留国内 HTTP/3）**：不仅对嗅探出域名的代理流量按策略处理 QUIC，还内置 Sing-Box 未嗅探出域名的裸 `UDP/443`（`quic` 协议或目标 443 端口无域名）逻辑阻断回退规则，强制客户端平滑回退 TLS/TCP 以确保域名分流精准命中，同时完整保留国内直连网站与 CDN 的原生 HTTP/3 加速。
  * **URL 智能清洗与折叠式引擎参数**：在自定义域名框直接粘贴带 `https://`、端口或路径的完整浏览器网址时自动提取纯域名并去重；探测周期、回切容忍度、`.srs` 规则集源与 Xray 域名策略统一收纳至按所选核心动态过滤的折叠高级区。

### 3. 双阶并发漏斗智能优选（Smart Optimal）

* **延迟优选与故障自愈二合一**：独立一级面板统一承载**延迟优选 + 自动容灾（推荐）**与**主备故障转移（主节点优先）**两种调度策略，可同时托管全局普通主节点或简洁分流的默认代理出站，切换过程通过本地受管回环端口热切，**零防火墙重载、零 DNS 重启**。
* **两阶段并发漏斗探测机制**：
  1. **第一阶段（内核级直连并发 TCPing 初筛）**：探测进程以 `DIRECT_GID=9911` 内核用户组运行，防火墙层自动放行直连而不受当前透明代理状态干扰，高并发筛选出延迟最低的 Top-N 候选节点（纯 UDP 协议如 Hysteria2 / TUIC / WireGuard 按历史 RTT 自动保送复核名额）。
  2. **第二阶段（端到端 HTTP 204 真实握手复核）**：仅对初筛优胜节点拉起轻量临时回环实例，测算端到端 HTTP 204 真实可用性与往返延迟，兼顾百节点订阅极速收敛与极低路由器 CPU/内存占用。
* **无感切换防抖与业务保护**：
  * **舒适延迟免扰**：当前活跃节点延迟处于舒适阈值内（默认 `≤ 130ms`）且连通正常时，跳过周期优选探测，避免无意义后台发包。
  * **活跃大流量保护**：实时采样网卡/代理吞吐，当处于 `> 512 KB/s` 下载、视频或大文件传输中且当前节点未断连时，自动推迟优选切换，杜绝下载中途断流。
  * **EWMA 双采样滞回与防乒乓惩罚**：采用指数移动平均平滑单次网络抖动，新候选节点需同时满足相对优势 `≥ 35%` 且绝对延迟低 `≥ 60ms` 并经双采样确认才触发切换；内置最短驻留期与故障节点阶梯式冷却期。
  * **智能排雷与手动热切**：默认自动跳过“剩余流量 / 套餐到期 / 官网公告”等假节点以及 `2x / 3x / IPLC 高倍率` 节点（全高倍率池自动兜底回退）；运行状态下自动展开按实测延迟排序的候选节点芯片，点击任意芯片即可免重启立即热切至该节点。

### 4. Sing-Box 1.14+ 深度调优与全协议兼容

* **单核全现代协议矩阵**：主力 `Sing-Box` 原生支持 VLESS（Reality / Vision / XHTTP）、VMess、Trojan、Shadowsocks（含 SS-2022 及原生内置 SIP003 `obfs-local` / `v2ray-plugin` / `shadow-tls`）、Hysteria 2（默认启用原生 BBR 拥塞控制，不设硬编码带宽上限）、TUIC、WireGuard、AnyTLS、MASQUE、Socks5 与 HTTP；可选搭配 `Xray`（自动兼容新旧版本 Xray Mux 参数结构）、`Hysteria`、`NaiveProxy` 与 `SSR Client`。
* **乐观 DNS 持久化缓存与节点级隔离**：自动启用 `dns.optimistic` 与 `experimental.cache_file.store_dns`（5 秒查询超时保护），基于当前活跃节点动态生成 `cache_id`，切换节点自动隔离陈旧解析记录。
* **物理内存自适应防 OOM**：读取 `/proc/meminfo` 按路由器物理内存自动分级调优 TProxy `udp_nat_max` 会话上限与 Go 运行时 `memory_limit`：
  * `<= 256 MB` 小内存硬路由：限制 `udp_nat_max = 2048`、`memory_limit = 64 MB`，严防高并发 BT/UDP 打爆内存重启。
  * `256 MB ~ 512 MB` 中等内存设备：限制 `udp_nat_max = 4096`、`memory_limit = 112 MB`。
  * `> 512 MB` 大内存软路由：自动解除内存封顶，跑满多核千兆/万兆吞吐。
* **100ms 低延迟协议嗅探与 `.srs` 本地种子秒起**：透明入站嗅探超时收敛至 `100ms`，显著改善 SSH、数据库与游戏等服务端先发包协议的首次连接响应；远程规则集采用独立 `remote_http_client` / `direct_http_client` 通道，内置 `auto` 智能镜像级联并自动挂载 `/usr/share/sing-box/*.srs` 预置文件作为 `initial_path` 本地种子，冷启动零网络等待。

### 5. 现代化节点管理、高兼容订阅与原子热更规则库

* **高并发双维测速与隐私保护**：节点列表内置 **8 并发批量 TCPing** 与 **4 并发批量 HTTP 连接测速**（同时展示 TLS/连接握手耗时与首包传输耗时）；`自动 TCPing` 与 `显示服务器地址` 开关基于浏览器 `localStorage` 即点即生效，无需写盘重启服务；所有节点选择下拉框默认仅显示备注名，隐藏节点真实 IP 与端口。
* **智能订阅引擎与开机逾期补更**：
  * 原生解析 **Clash.Meta (Mihomo) YAML**、**Sing-Box JSON**、**SIP008** 与 **Base64** 订阅格式。
  * 精简为 4 档现代 `User-Agent` 预设，默认采用 `Clash.Meta` 优先拉取（完整获取 Hysteria2 / VLESS Reality / TUIC / AnyTLS 等现代协议节点），遇空结果或失败自动无缝回退 `v2rayN` 重试；新订阅严格默认 `allowInsecure=0` 校验服务端证书。
  * 支持 **4 档原生 `crond` 自动更新**（关闭 / 每天定时默认 `04:30` / 每周定时 / 固定间隔 `3h | 6h | 12h`，内置基于设备 ID 的反惊群随机分钟偏移）：远端订阅内容 MD5 未变化时仅刷新检查时间戳，**零核心重启、零连接中断**；路由器断电错峰开机后，后台在网络与 NTP 时钟就绪 60 秒后自动检测并静默补更逾期订阅；列表与编辑页直观显示上次更新时间与状态胶囊，删除订阅节点前若检测到当前活跃出站属于该订阅还会主动弹窗预警。
* **单卡解耦更新与不断流规则库**：
  * 自定义直连/代理/屏蔽域名列表同样支持粘贴完整网址自动清洗为纯域名；在 `代理 IP/CIDR` 或简洁分流规则中填入私有网段（如 `10.0.0.0/8`、`192.168.x.0/24`）时，防火墙自动将其注入 `psw_lan_proxy` 穿透豁免集，无需手动修改 RFC 保留网段表，且绝不误伤路由器自身所在局域网段。
  * 规则库面板展示各规则文件本地行数、体积与最后更新时间，支持**单张规则卡片解耦独立手动更新（`单更`）**而无需全量拉取；内置 GitHub 直连与多 CDN 镜像三态自动测速级联，更新完成后对 `Sing-Box` 与 `fw4 nftables` 集合执行原子热替换，全程不断流。

### 6. 模块化其他设置、零轮询守护与国内宽带专项韧性

* **独立 Mixed 代理端口与一键复制**：彻底退役主节点强制捆绑的本地 Socks 端口；`其他设置 -> Socks 配置` 默认开启 **`Mixed (SOCKS5 + HTTP)` 单端口双协议自适应监听**，支持可选用户名/密码鉴权（同时兼容 Sing-Box 与 Xray 入站鉴权）、`跟随当前主节点` 动态联动、与智能优选同源的 `所有可用节点 / 按分组关键字` 并发漏斗故障自愈，点击列表中的监听地址即可一键复制完整 `socks5://` 或 `http://` 代理链接（含鉴权参数自动拼接）。
* **IPv4 / IPv6 / MAC 全栈访问控制（ACL）**：自动聚合 DHCP 静态分配、活动租约与 ARP 表识别局域网设备名称；单页三选一策略（`直连绕过` / `跟随全局代理` / `指定独立节点与分流范围`），完整支持 MAC 地址、IPv4 地址/CIDR/IP 段以及 **IPv6 地址/CIDR** 源设备匹配，防火墙层自动按协议族精准隔离生成 IPv4 / IPv6 规则。
* **零轮询定时架构与全模式进程守护**：彻底移除最后一个后台死循环轮询脚本 `tasks.sh`，将**服务自动重启**、**规则自动更新**与**订阅自动更新**全面统一至系统原生 `crond` 4 档调度；进程守护 `monitor.sh` 同时覆盖透明代理、ACL 与**纯 Socks 旁路网关模式**，自动兼容未编译 `coreutils-nohup` 的精简 BusyBox 环境（`nohup -> setsid -> 后台脱离` 三级回退）并将异常崩溃自愈记录写入运行日志。
* **PPPoE 重拨不断流与 `fw4` 硬件流量卸载（HNAT）协同**：
  * WAN 重拨 `ifup` 时免重启热刷新 `psw_wan` / `psw_wan6` 豁免集合与运营商本地 DNS，自动剔除失效旧公网 IP 并定点清理绑定旧 IP 的陈旧 UDP Conntrack 表项，Hysteria2 / TUIC / WireGuard 连接秒级迁移恢复。
  * 检测到 `inet fw4 forward` 开启软件或硬件流量卸载（Flow Offloading / HNAT）时，自动为透明代理标记流（`0x50005731`）注入前置豁免规则，让直连流量跑满硬件转发加速的同时防止 TProxy 代理流被卸载表抢流断连。
* **原生暗色模式与 100% 自包含简体中文词库**：全量视图模板、折叠抽屉、状态徽章、实时终端弹窗及带遮罩层的备份还原模态框均严格适配 `html[data-darkmode="true"]` 亮/暗双主题（备份页同时整合单行式“主菜单入口隐藏/恢复”状态切换与防锁死直达恢复链接提示）；内置 1200+ 条零重复自包含简体中文词条，不依赖外部 LuCI 基础词库即可在不同分支固件上完整汉化。

## 编译选项与组件说明

在 `make menuconfig` 中进入 `LuCI -> 3. Applications -> luci-app-passwall -> Configuration` 按需勾选配套组件：

| 配置宏（`CONFIG_PACKAGE_luci-app-passwall_*`） | 功能与自动依赖说明 | 默认值 |
| :--- | :--- | :--- |
| `Nftables_Transparent_Proxy` | `fw4 / nftables` 透明代理支持（自动联动选中 `nftables`、`kmod-nft-tproxy`、`kmod-nft-socket`、`kmod-nft-nat`、`kmod-nf-reject` / `reject6`） | `fw4` 固件默认 `y` |
| `Iptables_Transparent_Proxy` | `fw3 / iptables + ipset` 传统透明代理支持（自动联动选中 `ipset`、`iptables-zz-legacy` 及 `tproxy / socket / iprange / conntrack-extra` 模块） | 非 `fw4` 固件默认 `y` |
| `INCLUDE_SingBox` | 集成 `sing-box` 核心（推荐主力核心，支持 `.srs` 规则集与全现代协议） | `y` |
| `INCLUDE_Xray` | 集成 `xray-core` 核心与 `unzip`（需使用 Xray 专属传输特性或 `.dat` 规则分流时勾选） | `n` |
| `INCLUDE_Hysteria` | 集成官方独立 `hysteria` 客户端二进制 | `n` |
| `INCLUDE_NaiveProxy` | 集成 `naiveproxy` 客户端二进制（按目标 CPU 架构可用性自动开放） | `n` |
| `INCLUDE_ShadowsocksR_Libev_Client` | 集成 `ssr-local` / `ssr-redir` 客户端（仅用于兼容老旧 SSR 专线节点） | `n` |

## 源码编译指南

### 方式一：通过 `feeds.conf.default` 引入

在执行 `./scripts/feeds update -a` 前，将依赖包仓库与本仓库添加至 OpenWrt 源码根目录的 `feeds.conf.default`：

```sh
src-git passwall_packages https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git;main
src-git passwall_luci https://github.com/kiddin9/openwrt-passwall.git;main
```

更新并安装 feeds 软件包：

```sh
./scripts/feeds update -a
./scripts/feeds install -a -f -p passwall_packages
./scripts/feeds install -a -f -p passwall_luci
```

### 方式二：放入 `package/` 目录直接覆盖编译

在 OpenWrt 源码根目录下移除旧版索引并拉取最新源码：

```sh
rm -rf feeds/luci/applications/luci-app-passwall
git clone --depth=1 https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git package/passwall-packages
git clone --depth=1 https://github.com/kiddin9/openwrt-passwall.git package/passwall-luci
```

配置组件并执行单包或完整固件编译：

```sh
make menuconfig
make package/luci-app-passwall/compile V=s
```

## 快速上手与典型场景推荐

1. **家庭主力宽带（推荐“简洁分流 + 智能优选”组合）**：
   * 在 **节点管理 -> 节点订阅** 添加订阅并点击“保存并立即订阅”；
   * 进入 **简洁分流**，按需微调 `AI 服务`、`流媒体`、`Telegram` 等规则的目标节点（保持 `_default` 即跟随默认出站），点击右上角 **保存并启用简洁分流**；
   * 在 **智能优选** 开启 `启用智能优选`（默认 `延迟优选 + 自动容灾`），系统即会自动在后台挑选低延迟健康节点托管默认出站并在故障时秒级无感自愈。
2. **海外华人 / 留学生路由器回国加速**：
   * 在 **基本设置** 将 `运行场景` 切换为 **海外回国（解锁大陆影音与服务）** 并选择国内节点或简洁分流，插件会自动将直连 DNS 切为海外公共 DNS、代理 DNS 切为国内阿里/腾讯 DNS，并仅对大陆域名与 IP 段走回国通道。
3. **局域网浏览器 / 旁路代理网关（不开启透明代理）**：
   * 保持基本设置 `主开关` 关闭，前往 **其他设置 -> Socks 配置** 开启 `启用 Socks 服务` 并新增监听实例（默认 `1081` 端口同时支持 `SOCKS5` 与 `HTTP` 协议，可按需开启账号密码认证与故障自动切换），点击列表中的端口地址即可一键复制代理链接填入浏览器 SwitchyOmega / ZeroOmega 或客户端软件；`monitor.sh` 同样会在后台守护该纯 Socks 实例。

## 平滑升级与配置迁移

内置完整的幂等迁移脚本（`/etc/uci-defaults/luci-app-passwall`）。从旧版或官方上游 PassWall 保留配置升级时，系统会自动完成以下无感迁移，无需手动重置配置：

* **核心与节点参数迁移**：旧版 `tcp_node / udp_node` 自动合并迁移至统一 `node`；历史 `SS-Rust` 与外挂 SIP003 插件参数自动转换至 `Sing-Box` / `Xray` 原生 Shadowsocks 实现；历史订阅写入的 `Hy/Hy2 100 Mbps` 硬编码限速与冗余字段自动清理还原原生 BBR。
* **分流与 DNS 平滑收敛**：旧版多 `_shunt` 节点与 `shunt_rules` 自动收敛迁移至全局单例 `simpleshunt`；旧版 `dns2socks` / `smartdns` 残留配置与失效公共 DoH 地址自动归一化至现代核心 DNS 链路。
* **本地 Socks 与定时任务迁移**：若旧版曾开启对外开放的主节点本地 Socks 监听，升级时自动创建等效的 `跟随当前主节点` 独立 Mixed 监听实例；旧版多星期定时与 `tasks.sh` 循环轮询配置自动归一化至 4 档系统原生 `crond` 并清理遗留 `tasks.sh` 文件。

若在运行中的路由器上直接通过文件覆盖方式调试验证，执行以下命令即可触发迁移并刷新 LuCI 缓存：

```sh
sh /etc/uci-defaults/luci-app-passwall
rm -rf /tmp/luci-*
/etc/init.d/rpcd restart
/etc/init.d/passwall restart
```

## 目录结构说明

* `luci-app-passwall/luasrc/controller/passwall.lua`：顶栏路由注册、实时状态/IP 检测 API、智能优选动作接口与备份还原控制器
* `luci-app-passwall/luasrc/model/cbi/passwall/client/`：客户端各一级页面与子配置 CBI 模型（`global.lua`、`node_list.lua`、`simple_shunt.lua`、`failover.lua`、`rule.lua`、`other.lua` 等）
* `luci-app-passwall/luasrc/passwall/`：核心配置生成器与公共 API 库（`api.lua`、`util_sing-box.lua`、`util_xray.lua`、`util_simple_shunt.lua`、`util_hysteria2.lua` 等）
* `luci-app-passwall/luasrc/view/passwall/`：前端状态栏、智能优选看板、节点列表批量测速、实时订阅/规则终端弹窗与亮暗色主题模板
* `luci-app-passwall/root/usr/share/passwall/`：运行时编排主脚本 `app.sh`、`nftables.sh`、`iptables.sh`、智能优选守护 `socks_auto_switch.sh`、进程崩溃守护 `monitor.sh`、订阅解析器 `subscribe.lua`（含 `clash_subconverter.lua`）与规则热更新器 `rule_update.lua`
* `luci-app-passwall/po/zh_Hans/passwall.po`：自包含简体中文本地化词库

## 开源许可

本项目基于 GNU General Public License v3.0 (GPL-3.0) 许可开源，详见仓库根目录 `LICENSE` 文件。
