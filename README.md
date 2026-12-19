# luci-app-passwall

面向现代 OpenWrt / Kwrt（原生兼容 `fw4 / nftables` 与 `fw3 / iptables` 双防火墙栈）深度重构、精简与调优的高性能透明代理客户端及服务端 LuCI 应用（`v26.12.13-415`）。

本项目以 **Sing-Box 1.14+** 单核优先架构为底座，彻底剔除历史冗余桥接进程、老旧外挂脚本与后台死循环轮询守护，深度整合**单核 Clash API 零断流热切**、**大陆网段加速（防火墙内核直通与 HWNAT / NSS / Flowtable 软硬卸载协同）**、**AI 纯净粘性选路与真实落地防伪校验**、**双栈防海外 IPv6 / WebRTC 零信任防漏护盾**、**晚高峰 QUIC 抗运营商 QoS 假活探测**、**全局单例简洁分流**以及 **16 维协议 × 场景隔离 DNS 矩阵**，针对国内家庭与工作室宽带（双栈 IPv6-PD、PPPoE 频繁重拨、千兆/2.5G 跑流、小内存硬路由与高吞吐软路由）提供开箱即用的生产级分流体验。

## 功能导航与界面架构

顶栏导航按高频到低频的操作动线收敛为清爽的一级结构，遵循原生 LuCI 外层框架自适应多主题（默认完美契合 `luci-theme-vantage` 及主流亮/暗双色主题），所有表单执行“保存并应用”后均原地停留并自动记忆当前子标签页：

| 一级导航 | 子标签 / 分区 | 核心职责与设计亮点 |
| :--- | :--- | :--- |
| **基本设置** | 单页三组卡片 + 顶栏双行状态栏 | 国内外真实出口 IP / 国旗 / ISP 检测胶囊、主开关、境内出海 / 海外回国双运行场景、分流模式预设、常用转发端口与 16 维协议 × 场景隔离 DNS 矩阵 |
| **节点管理** | `节点列表` / `节点订阅` / `偏好与过滤` | 纯净节点列表（零虚拟分流节点混杂）、多线程批量 TCPing 与 HTTP 真实握手测速、4 档原生 `crond` 订阅自动更新与断电开机逾期补更、关键字过滤 |
| **简洁分流** | `分流规则` / `分流参数` | 全局单例分流面板（内置国内直连 / AI 纯净粘性选路 / 流媒体 / Telegram / 海外代理预设）、大陆网段加速内核直通、规则级有序多备容灾、源设备分流与折叠调优 |
| **智能优选** | 实时监控看板 + 策略与探测参数 | Sing-Box 单核 Clash API 零断流热切 + 双阶并发漏斗探测（直连 TCPing 初筛 + 端到端 HTTP 204 复核）、晚高峰 QUIC 吞吐打分、实测落地地区防伪预警、点击芯片秒切 |
| **规则管理** | `自定义规则列表` / `规则库状态与更新` | 直连 / 代理 / 屏蔽域名与 IP（支持粘贴完整 URL 自动清洗提取域名、私有网段自动旁路穿透）、单卡解耦独立更新（`单更`）、GitHub 镜像自动级联与原子热替换 |
| **其他设置** | `高级 DNS` / `转发配置` / `核心设置` / `访问控制` / `Socks 配置` / `系统与维护` / `组件更新` | 双栈防海外 IPv6 泄露与 WebRTC 防漏护盾、独立 Mixed (SOCKS5+HTTP) 代理监听与账密鉴权、IPv4/IPv6/MAC 全栈设备访问控制、备份还原与主菜单隐藏开关、组件更新 |
| **服务端** | 动态按需显隐（支持常驻固定） | 多协议入站服务端管理（启用服务端或勾选固定开关时自动出现在顶栏，未启用时收纳至“其他设置 -> 系统与维护”保持顶栏极简） |
| **运行日志** | `运行日志` / `核心日志` / `ChinaDNS-NG` / `智能优选` | 四通道实时滚动日志中心，支持通道一键切换、自动滚动锁定与日志清空 |

## 核心架构与技术亮点

### 1. 单页式基本设置、双运行场景与 16 维隔离 DNS 矩阵

* **双行紧凑实时状态栏**：
  * 第一行展示直连与代理真实出口 IP、国旗图标、地理位置与运营商 ISP 胶囊（支持一键刷新与 IP 打码保护，自动兼容仅 GFWList 模式及海外回国 `.cn` 国内出口探测），并实时反映 TCP / UDP / DNS 核心进程存活状态。
  * 第二行聚合可点击跳转的**当前活跃出站节点**、**当前分流模式胶囊**以及 **`智能优选 · XXms` 实时延迟徽章**。
* **境内出海 / 海外回国一键翻转**：内置 `境内出海（访问海外网络）` 与 `海外回国（解锁大陆影音与服务）` 双运行场景。切换场景时自动联动翻转 204 连通性探测目标、直连与代理 DNS 方向、默认分流预设（`绕过中国大陆 / 仅代理 GFW 列表 / 全局代理` vs `仅代理中国大陆 / 全局回国`）、简洁分流规则预设、`.srs` 远程规则集下载通道，并在回国模式下自动熔断出海专属防漏与旁路策略。
* **16 维协议 × 场景隔离虚拟 DNS 矩阵**：代理 DNS 与直连 DNS 原生支持 `UDP`、`TCP`、`DoT (TLS)`、`DoH (HTTPS)`、`DoH3 (HTTP/3)` 与 `DoQ (QUIC)`，按“传输协议 × 运行场景”独立隔离存储与格式校验，根据当前核心（Sing-Box / Xray）自动协商可用加密协议并在切换核心或场景时完整保留用户自定义地址；同页集成 `FakeDNS` 虚拟 IP 极速开关。
* **常用转发端口即选即用**：基本设置直接提供 TCP / UDP 转发端口预设（常用端口、全端口或原生 `disable` 不转发），底层 `nftables` 与 `iptables` 原生识别 `disable` 跳过冗余建链。

### 2. 全局单例简洁分流与「大陆网段加速」内核直通

* **全局单例分流引擎**：将分流节点收敛为全局唯一单例 `simpleshunt` 并提升至一级导航，节点列表与下拉菜单不再混杂多个 `_shunt` 虚拟节点。开箱内置 `国内直连`、`AI 服务`、`流媒体`、`Telegram`、`海外代理` 预设组，支持单条规则一键克隆与缺失预设一键恢复。
* **全流量接管与前置混合双模式**：
  * **全面接管分流（推荐，`simple_takeover=1`）**：由 `Sing-Box` 或 `Xray` 单实例统一接管透明流量与国内外 DNS 分流决策，消除多层进程串联开销。
  * **前置混合分流（`simple_takeover=0`）**：前置复用基本设置分流预设与规则管理自定义列表，命中代理流量再交由简洁分流按业务路由，同时支持 `ChinaDNS-NG` 直接读取 Protobuf `geosite.dat` 展开简洁分流中的 `geosite:` 标签。
* **大陆网段加速（`simple_kernel_bypass`，默认 `auto` 智能开启）**：
  * **破除全面接管性能瓶颈**：传统 `simple_takeover` 将国内流量一并劫持进用户态代理核心拆包匹配，导致千兆/2.5G 国内满速下载时核心 CPU 占用飙升、硬路由 HWNAT / PPE / 高通 NSS 及软路由 Flowtable 流量卸载失效，且重启核心会导致国内连接闪断。
  * **内核快路径原路转发**：启用后，防火墙层按 `屏蔽 IP -> 直连白名单 IP -> FakeDNS (198.18.0.0/16) -> 自定义代理与分流显式 IP -> 大陆网段 (@psw_chn)` 严格定序，让中国大陆直连 IP 直接在 Linux 内核 `nftables / ipset` 层 `return` 原路转发，既能让硬路由满血命中 HWNAT / NSS 硬件加速，也能在无硬件加速的 x86 / ARM 软路由上彻底消除用户态双倍拷贝，实现国内跑流核心零 CPU 占用、核心热切或重启时国内网游与下载零闪断。
  * **L7 冲突自动熔断**：在 `auto` 智能模式下，若检测到用户启用了依赖 L7 深度协议嗅探的规则（如 `bittorrent` 协议拦截/代理）或未开启 FakeDNS 的按源设备代理规则，系统自动暂停内核直通并无缝交回核心全量检测，同时在简洁分流页顶栏通过 `大陆网段加速` / `核心全量检测` 状态胶囊直观反馈当前工作态。
* **精细匹配与路由边界修复**：
  * **规则级多备容灾与链式前置**：每条规则支持独立主节点、拖拽排序的多后备节点自动容灾、链式前置代理（`detour` / 默认出站前置）、入站来源限定（`tproxy` / `Socks`）、反选匹配（`invert`）、局域网源 `IP / CIDR / MAC` 匹配及规则级 `FakeDNS`。
  * **内网旁路子网自动穿透**：将内置 `geoip:private` 与 `geoip:cn` 延后至用户显式 IP/CIDR 规则之后匹配，并在防火墙层自动将代理规则中的 RFC1918 / ULA 私有网段注入 `psw_lan_proxy` 穿透集（自动排除路由器本机所在 LAN 网段防锁死），无缝兼容 WireGuard / Tailscale / ZeroTier 异地组网子网路由。
  * **代理流量精准拦截裸 QUIC（保留国内 HTTP/3）**：内置未嗅探出域名的裸 `UDP/443` 阻断回退规则，迫使海外客户端平滑回退 TLS/TCP 确保 SNI 域名分流精准命中，同时完整保留国内网站与 CDN 的原生 HTTP/3 加速。

### 3. AI 纯净粘性选路（`_ai_sticky`）与真实落地地区防伪校验

* **自动避开港/澳/陆与高粘性防封号**：针对 OpenAI、Claude、Gemini、Copilot 等海外 AI 服务对香港/澳门/中国大陆 IP 的区域封锁，以及频繁跨地区跳 IP 触发的账号风控，`简洁分流` 中的 `AI 服务` 预设默认绑定 **`AI 纯净粘性选路（_ai_sticky）`**。
* **零跨区抖动容灾池**：自动筛选订阅中的非 `HK / MO / CN` 可用节点，在 `Sing-Box` 内构建 `tolerance = 30000ms` 且 `interrupt_exist_connections = false` 的高粘性自动容灾组（`Xray` 对应 `leastLoad` 粘性组）——只要当前锁定的美/日/新/台节点未宕机，绝不因几十毫秒延迟波动频繁换 IP；仅在节点彻底断连时秒级无感切往下一纯净节点；若用户订阅中仅有香港节点，自动优雅回退至默认出站，绝不导致断网。
* **Cloudflare `/cdn-cgi/trace` 真实落地防伪识别**：后台每 24 小时对当前活跃节点异步执行一次轻量 `/cdn-cgi/trace` 探测并缓存真实出口国家码（`node_loc.cache`），精准揪出“节点备注写美国/新加坡，实际机房或广播 IP 位于香港”的机场伪装节点，自动将其从 AI 纯净候选池剔除，并在智能优选看板对命名地区与实测落地不符的节点展示醒目预警标记。

### 4. 单核 Clash API 零断流热切与双阶并发漏斗智能优选

* **告别双核套娃的单核无感热切**：
  * 传统故障转移需额外拉起第二个代理进程监听本地 `1078` 端口，主核心再通过本地 SOCKS5 二次转发，既多吃 `25~40MB` 内存又增加双进程上下文切换损耗。
  * 当主核心为 `Sing-Box`（编译包含 Clash API 支持）时，系统自动启用**单核零断流热切架构**：直接在主核内预载最多 Top-20 同核候选出站（`psw-fo-<id>`），构建 `psw-smart` `selector` 并开启仅绑定 `127.0.0.1` 随机端口 + 随机 Bearer 密钥鉴权的 `experimental.clash_api`；后台复核直接通过内存级 `/proxies/psw-fo-<id>/delay` 接口测速，无需反复拉起/销毁临时进程。
  * **平滑优选与故障清流分离**：执行延迟更优节点切换（`outage=0`）时保持存量长连接（SSH、网游、会议、大文件下载）不断流平滑过渡，仅新连接走新节点；仅当旧节点真实断连（`outage=1`）时定点调用 `DELETE /connections/{id}` 瞬间清理挂在失效出站上的僵尸连接，迫使客户端立即重连秒级恢复。
  * **异构协议无缝兜底**：候选池若包含 `NaiveProxy`、`SSR` 或 Top-20 以外的冷门节点，自动通过预留的 `psw-smart-ext` 本地槽位按需拉起桥接实例；使用无 Clash API 的极限精简版 `sing-box-tiny` 时自动无感回退传统回环守护模式。
* **两阶段并发漏斗探测机制**：
  1. **第一阶段（内核级 `DIRECT_GID=9911` 直连并发 TCPing 初筛）**：探测进程由防火墙按内核用户组直接放行直连，不受透明代理状态干扰，百节点订阅毫秒级筛出低延迟 Top-N 候选（Hysteria2 / TUIC / WireGuard 等纯 UDP 节点按历史 RTT 保送复核名额）。
  2. **第二阶段（端到端 HTTP 204 真实握手复核）**：仅对初筛优胜节点复核端到端 HTTP 204 连通性与真实 RTT，兼顾收敛速度与极低路由器负载。
* **晚高峰（20:00–23:30）QUIC 抗运营商 UDP QoS 假活检测**：针对国内运营商晚高峰对跨境 UDP 大包严重限速丢包、但小包 HTTP 204 延迟依然只有几十毫秒的“假活卡顿”顽疾，在 `20:00–23:30` 自动对当前活跃的 `Hysteria2 / TUIC / QUIC` 节点附加 `64KB` Range 微突发吞吐校验；一旦实测吞吐跌破 `128 KB/s` 或 `32 KB/s`，动态叠加虚拟 RTT 惩罚，自动将业务平滑切往晚高峰更稳定的 TCP / Reality 节点。
* **防抖滞回与业务保护**：内置舒适延迟免扰（默认 `≤ 130ms` 跳过周期优选）、活跃大流量保护（吞吐 `> 512 KB/s` 且未断连时推迟切换防断流）、EWMA 指数移动平均双采样滞回（相对优势 `≥ 35%` 且绝对优势 `≥ 60ms` 才切换）、故障节点阶梯冷却期、自动剔除“剩余流量/到期公告”假节点与高倍率节点，并支持在看板直接点击任意候选芯片免重启立即热切。

### 5. 双栈防海外 IPv6 泄露护盾与智能 WebRTC 防漏保护

* **双栈防海外 IPv6 泄露（`ipv6_leak_guard`，默认开启）**：
  * 国内三大运营商宽带普遍默认下发公网 IPv6-PD 前缀。当用户未开启 `IPv6 透明代理` 时，局域网设备访问海外双栈网站会优先直连海外 IPv6，不仅向海外站点彻底暴露国内宽带真实公网 IPv6 地址，还会因 GFW 对海外 IPv6 的阻断与丢包造成网页转圈卡死数秒后才超时回退 IPv4。
  * 护盾在 `nftables` / `ip6tables` 转发层完整放行路由器本机 `OUTPUT`、`ICMPv6` 邻居发现与路径 MTU、链路本地 `fe80::/10`（严格对齐 RFC 4291）、局域网互通、节点服务器 `@psw_vps6`、自定义直连白名单、访问控制 `不代理` 设备以及 **`@psw_chn6` 中国大陆 IPv6 满速直连**；仅对发往非中国大陆的公网 `2000::/3` IPv6 流量立即返回 `TCP RST / ICMPv6 Unreachable`（同时自动置 `bridge-nf-call-ip6tables=0` 防止二层网桥误拦局域网流量），让浏览器 Happy Eyeballs 机制在 **1ms 内无感切回受保护的 IPv4 代理隧道**。
* **WebRTC 防真实 IP 泄露（`webrtc_leak_guard`，默认开启）**：
  * 开启 UDP 代理时，在防火墙与简洁分流规则首层优先接管公共 STUN 探测端口（`UDP 3478, 5349`）强制送入代理隧道（即使目标为国内公共 STUN 服务器也不走大陆直连旁路），同时放行 `19302-19309` 媒体端口，**既彻底杜绝海外网页通过 WebRTC 套取国内家宽真实公网 IP，又不影响国内外正常语音与视频通话**。
  * 未开启 UDP 代理（如仅开启 TCP 代理或主用 NaiveProxy）时，自动对 `UDP 3478, 5349, 19302-19309` 执行快速拒绝，封堵 UDP 旁路裸奔漏洞。

### 6. Sing-Box 1.14+ 深度调优与物理内存自适应防 OOM

* **乐观 DNS 持久化缓存与节点级隔离**：自动启用 `dns.optimistic` 与 `experimental.cache_file.store_dns`（5 秒查询超时保护），基于当前活跃节点动态派生 `cache_id`，切换节点自动隔离陈旧 DNS 缓存。
* **按物理内存自动分级防 OOM**：启动时读取 `/proc/meminfo` 自动调优 TProxy `udp_nat_max` 会话上限与 Go 运行时 `memory_limit`：
  * `≤ 256 MB` 小内存硬路由：限制 `udp_nat_max = 2048`、`memory_limit = 64 MB`，严防高并发 BT/UDP 打爆内存引发重启。
  * `256 MB ~ 512 MB` 中等内存路由：限制 `udp_nat_max = 4096`、`memory_limit = 112 MB`。
  * `> 512 MB` 大内存软路由/旗舰路由：自动解除内存封顶，跑满多核千兆/万兆吞吐。
* **100ms 极速嗅探与 `.srs` 本地种子冷启动秒起**：透明入站嗅探超时收敛至 `100ms`，大幅降低 SSH、数据库等服务端先发包协议的首包等待；远程规则集内置 `auto` 智能镜像级联并自动挂载 `/usr/share/sing-box/*.srs` 作为 `initial_path` 本地种子，开机冷启动零网络阻塞。

### 7. 现代化节点管理、高兼容订阅与单卡热更规则库

* **高并发双维测速与隐私保护**：节点列表内置 **8 并发批量 TCPing** 与 **4 并发批量 HTTP 连接测速**（同时展示握手延迟与传输延迟）；`自动 TCPing` 与 `显示服务器地址` 基于浏览器 `localStorage` 即点即生效，节点下拉框默认仅显示备注名隐藏服务器 IP 与端口。
* **多格式智能订阅与断电开机逾期补更**：
  * 原生支持 **Clash.Meta (Mihomo) YAML**、**Sing-Box JSON**、**SIP008** 与 **Base64** 订阅解析；默认采用 `Clash.Meta` UA 优先拉取完整现代协议节点（Hysteria2 / VLESS Reality / TUIC / AnyTLS 等），遇空结果自动无缝回退 `v2rayN` 重试；新增订阅严格默认 `allowInsecure=0`。
  * 支持 **4 档原生 `crond` 定时更新**（关闭 / 每天定时 / 每周定时 / 固定间隔 `3h | 6h | 12h`，内置设备级随机分钟偏移防惊群）：远端内容 MD5 未变化时零核心重启；路由器断电错峰开机后，后台在网络与 NTP 时钟就绪 60 秒后自动静默补更逾期订阅；删除订阅前若检测到活跃出站属于该订阅会主动弹窗拦截确认。
* **单卡解耦更新与原子热替换规则库**：自定义域名框支持直接粘贴带 `https://` 与路径的浏览器网址自动清洗提取纯域名；规则库面板展示各文件行数、体积与更新时间，支持**单张规则卡片独立手动更新（`单更`）**，更新完成后对 `Sing-Box` 与 `nftables` 集合执行原子热替换，全程零断流。

### 8. 独立 Mixed 代理、全栈访问控制与宽带连接韧性

* **独立 Mixed (SOCKS5 + HTTP) 代理监听**：`其他设置 -> Socks 配置` 默认提供单端口 `SOCKS5 + HTTP` 双协议自适应监听，支持账密鉴权、`跟随当前主节点` 动态联动及独立并发漏斗故障自愈，点击列表监听地址即可一键复制完整代理链接。
* **IPv4 / IPv6 / MAC 全栈访问控制（ACL）**：自动聚合 DHCP 静态租约、活动租约与 ARP 表识别设备主机名；支持按 MAC、IPv4 地址/CIDR/IP 段及 IPv6 地址/CIDR 为局域网特定设备单独配置 `不代理（直连绕过）`、`跟随全局代理` 或 `指定独立节点与分流策略`。
* **零轮询 `crond` 调度与全场景崩溃守护**：彻底移除死循环轮询脚本 `tasks.sh`，所有定时任务统一交由系统 `crond` 托管；进程守护 `monitor.sh` 同时覆盖透明代理、ACL 独立实例与纯 Socks 旁路网关模式，兼容无 `coreutils-nohup` 的精简 BusyBox 环境（`nohup -> setsid -> 后台脱离` 三级回退）。
* **PPPoE 重拨秒级自愈与 `fw4` Flow Offload 协同**：WAN 重拨 `ifup` 时免重启热刷新 `psw_wan / psw_wan6` 豁免集与运营商 DNS，并定点清理绑定旧公网 IP 的陈旧 UDP Conntrack 表项，让 Hysteria2 / TUIC / WireGuard 连接秒级迁移恢复；检测到 `fw4` 开启软件或硬件流量卸载时，自动为透明代理标记流（`0x50005731`）注入前置豁免，杜绝 TProxy 代理流被卸载表抢流断连。

## 支持协议矩阵

| 类别 | 核心引擎 | 支持协议与传输特性 |
| :--- | :--- | :--- |
| **客户端出站** | **Sing-Box（主力推荐）** | VLESS（Reality / Vision / XHTTP / WS / gRPC / HTTPUpgrade）、VMess、Trojan、Shadowsocks（含 SS-2022 及内置 SIP003 `obfs-local` / `v2ray-plugin` / `shadow-tls`）、Hysteria 2（原生 BBR）、TUIC v5、WireGuard、AnyTLS、MASQUE、SOCKS5、HTTP |
| **客户端出站** | **Xray-core（可选）** | VLESS（Reality / Vision / XHTTP / SplitHTTP / gRPC / WS / TCP）、VMess、Trojan、Shadowsocks、WireGuard、SOCKS5、HTTP（自动兼容新旧版 Xray Mux 结构） |
| **客户端出站** | **独立外挂核心（可选）** | Hysteria、NaiveProxy（Chromium 网络栈抗探测）、ShadowsocksR Libev（兼容传统 SSR 节点） |
| **服务端入站** | **Sing-Box / Xray / Hysteria2** | VLESS（含 Reality）、VMess、Trojan、Shadowsocks（含 SS-2022）、Hysteria 2、TUIC、AnyTLS、Naive、SOCKS5、HTTP 入站及分流/鉴权管理 |

## 编译选项与组件说明

在 `make menuconfig` 中进入 `LuCI -> 3. Applications -> luci-app-passwall -> Configuration` 按目标固件需求勾选配套组件：

| 配置宏（`CONFIG_PACKAGE_luci-app-passwall_*`） | 功能与自动依赖说明 | 默认值 |
| :--- | :--- | :--- |
| `Nftables_Transparent_Proxy` | `fw4 / nftables` 透明代理支持（自动选中 `nftables`、`kmod-nft-tproxy`、`kmod-nft-socket`、`kmod-nft-nat`、`kmod-nf-reject`、`kmod-nf-reject6`） | `fw4` 固件默认 `y` |
| `Iptables_Transparent_Proxy` | `fw3 / iptables + ipset` 传统透明代理支持（自动选中 `ipset`、`iptables-zz-legacy` 及 `tproxy / socket / iprange / conntrack-extra` 模块） | 非 `fw4` 固件默认 `y` |
| `INCLUDE_SingBox` | 集成 `sing-box` 主力核心（推荐开启编译 Clash API 与 `.srs` 支持以解锁单核零断流热切） | `y` |
| `INCLUDE_Xray` | 集成 `xray-core` 核心与 `unzip`（需要使用 Xray 专属传输层或 `.dat` 规则分流时勾选） | `n` |
| `INCLUDE_Hysteria` | 集成官方独立 `hysteria` 客户端二进制 | `n` |
| `INCLUDE_NaiveProxy` | 集成 `naiveproxy` 客户端二进制（按目标 CPU 架构支持情况自动显示） | `n` |
| `INCLUDE_ShadowsocksR_Libev_Client` | 集成 `ssr-local` / `ssr-redir` 客户端（仅需兼容老旧 SSR 节点时勾选） | `n` |

## 源码编译与集成指南

### 方式一：通过 `feeds.conf.default` 引入

在执行 `./scripts/feeds update -a` 前，将依赖软件包源与本仓库添加至 OpenWrt 源码根目录的 `feeds.conf.default`：

```sh
src-git passwall_packages https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git;main
src-git passwall_luci https://github.com/kiddin9/openwrt-passwall.git;main
```

更新并安装 feeds 包：

```sh
./scripts/feeds update -a
./scripts/feeds install -a -f -p passwall_packages
./scripts/feeds install -a -f -p passwall_luci
```

### 方式二：放入 `package/` 目录直接覆盖编译

在 OpenWrt / Kwrt 源码根目录下移除旧版索引并拉取源码：

```sh
rm -rf feeds/luci/applications/luci-app-passwall
git clone --depth=1 https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git package/passwall-packages
git clone --depth=1 https://github.com/kiddin9/openwrt-passwall.git package/passwall-luci
```

选择配置并执行单包或固件编译：

```sh
make menuconfig
make package/luci-app-passwall/compile V=s
```

## 快速上手与典型场景最佳实践

1. **国内主力双栈宽带出海（推荐黄金组合：简洁分流 + 大陆网段加速 + 智能优选）**：
   * 在 **节点管理 -> 节点订阅** 添加机场或自建订阅并点击“保存并立即订阅”。
   * 进入 **简洁分流**，默认已开启 `全面接管分流`、`大陆网段加速（智能开启）` 以及 `AI 服务 -> AI 纯净粘性选路`，点击右上角 **保存并启用简洁分流**。
   * 进入 **智能优选** 开启 `启用智能优选`（默认 `延迟优选 + 自动容灾`）。此时国内千兆/2.5G 流量与国内 IPv6 均走内核满速直通，海外双栈自动防漏秒切代理，AI 流量自动锁定非港纯净节点防封号，默认海外出站享受 Sing-Box 单核零断流延迟优选与晚高峰抗 QoS 自愈。
2. **海外华人 / 留学生路由器回国加速**：
   * 在 **基本设置** 将 `运行场景` 切换为 **海外回国（解锁大陆影音与服务）** 并选择回国节点或简洁分流，系统会自动将直连 DNS 切为海外公共 DNS、代理 DNS 切为国内阿里/腾讯 DNS，仅对大陆域名与网段走回国通道，并自动关闭出海专属的防漏阻断与大陆网段旁路。
3. **局域网纯 Mixed 旁路代理网关（不启用透明代理）**：
   * 保持基本设置 `主开关` 关闭，前往 **其他设置 -> Socks 配置** 开启 `启用 Socks 服务` 并新增监听实例（默认 `1081` 端口同时支持 `SOCKS5` 与 `HTTP` 协议，可选开启账号密码鉴权与并发漏斗故障自愈），点击列表监听地址一键复制代理链接填入浏览器插件或客户端即可，`monitor.sh` 会在后台全天候守护进程存活。

## 进阶机制与特殊边界排障（FAQ）

* **未开启 FakeDNS 时，为什么强制代理某个“解析出中国大陆 IP”的特殊域名（如部分港澳台番剧接口）仍走了直连？**
  常规海外域名走远程加密 DNS 解析出海外 IP，不受影响；若某条自定义代理规则匹配的域名在未开启 `FakeDNS` 时解析出了中国大陆 IP（落在 `chnroute` 内），`大陆网段加速` 会在防火墙层命中 `@psw_chn` 直接内核放行。只需开启 `FakeDNS`（`198.18.0.0/16` 在防火墙链中优先级高于 `@psw_chn`），或在简洁分流参数中将 `大陆网段加速` 设为 `关闭` 即可。
* **开启“双栈防海外 IPv6 泄露”后，无法直连某个没有任何 IPv4 地址的海外纯 IPv6 站点或海外纯 IPv6 PT Tracker？**
  未开启 `IPv6 透明代理` 时，防漏护盾会保留国内 IPv6 满速直连并对非大陆公网 `2000::/3` 返回快速拒绝以引导双栈网站 1ms 回落代理 IPv4；没有 IPv4 A 记录的海外纯 IPv6 目标因无 IPv4 可回退而无法直连。可在 **其他设置 -> 访问控制** 将 PT 下载机 / NAS 设为 `不代理`（防火墙对不代理设备自动放行全网 IPv6），或将该 Tracker 网段加入直连白名单，或开启 `IPv6 透明代理`。
* **个别国产主机联机或 P2P 异地打洞客户端提示 NAT 类型变为代理侧 NAT？**
  开启 UDP 代理时，`WebRTC 防真实 IP 泄露` 会将公共 STUN 端口（`UDP 3478, 5349`）优先送入代理隧道以防网页套取真实家宽公网 IP（Tailscale / ZeroTier 等使用非标端口的组网工具不受影响）。若某款国产联机客户端依赖公共 `3478/5349` 端口探测国内家宽 NAT，将该游戏主机在 **访问控制** 中设为 `不代理` 或在 **其他设置 -> 转发配置** 关闭 `WebRTC 防真实 IP 泄露` 即可。
* **使用自建不限制香港 IP 的 AI API 反代服务，希望走 15ms 香港专线而非美/日/新节点？**
  `AI 纯净粘性选路` 默认自动剔除港/澳/陆节点以保障直连官方 AI 平台的账号安全；若使用自建反代且追求极限首字延迟，在 **简洁分流** 中将 `AI 服务` 的出站从 `AI 纯净粘性选路` 改回 `使用默认出站节点` 即可。

## 仓库目录结构

* `luci-app-passwall/Makefile`：OpenWrt 构建定义、内核模块联动依赖与可选核心编译宏
* `luci-app-passwall/luasrc/controller/passwall.lua`：顶栏菜单路由、实时状态与出口 IP 探测 API、智能优选动作接口与配置备份还原控制器
* `luci-app-passwall/luasrc/model/cbi/passwall/client/`：客户端各一级页面与子模块 CBI 模型（`global.lua`、`node_list.lua`、`simple_shunt.lua`、`failover.lua`、`rule.lua`、`other.lua` 等）
* `luci-app-passwall/luasrc/model/cbi/passwall/server/`：多协议入站服务端 CBI 模型（Sing-Box / Xray / Hysteria2 服务端配置生成）
* `luci-app-passwall/luasrc/passwall/`：核心配置生成器与公共 API 库（`api.lua`、`util_sing-box.lua`、`util_xray.lua`、`util_simple_shunt.lua`、`util_hysteria2.lua`、`util_naiveproxy.lua` 等）
* `luci-app-passwall/luasrc/view/passwall/`：前端实时状态栏、智能优选看板、节点并发测速、订阅/规则终端弹窗与多主题亮暗色自适应视图模板
* `luci-app-passwall/root/usr/share/passwall/`：运行时编排主脚本 `app.sh`、`nftables.sh`、`iptables.sh`、智能优选与晚高峰抗 QoS 守护 `socks_auto_switch.sh`、进程自愈守护 `monitor.sh`、订阅解析器 `subscribe.lua`（含 `clash_subconverter.lua`）与规则原子热更器 `rule_update.lua`
* `luci-app-passwall/root/etc/`：服务自启脚本 `init.d/passwall`、UCI 初始化迁移脚本 `uci-defaults/luci-passwall` 与 WAN 重拨热插拔钩子 `hotplug.d/iface/98-passwall`
* `luci-app-passwall/po/zh_Hans/passwall.po`：1230+ 条零重复自包含简体中文本地化词库

## 开源许可

本项目基于 GNU General Public License v3.0 (GPL-3.0) 许可开源，完整条款详见仓库根目录 `LICENSE` 文件。
