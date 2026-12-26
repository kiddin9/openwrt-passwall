# KWall (`openwrt-kwall`)

面向现代 OpenWrt 22.03+ / Kwrt（纯 `fw4 / nftables` 单一原子防火墙栈 + 纯 `Sing-Box 1.14+ / sing-box-extended` 单核全协议架构）深度重构与轻量化演进的高性能透明代理客户端及服务端套件。

本仓库由两部分组成并协同维护：

* **`luci-app-kwall`**：按需懒加载 LuCI 客户端与服务端控制面板、多协议订阅/配置转换引擎、`fw4 / nftables` 原子透明转发数据面与二阶智能选路守护脚本。

* **`sing-box-extend`**：针对路由器闪存与内存深度精简定制的 `shtorm-7/sing-box-extended` 核心软件包（含 4 个无损依赖裁剪补丁与 `kwall_slim` 编译标签双向协同）。

> **项目渊源与独立维护声明**：本项目基于 [Openwrt-Passwall/openwrt-passwall](https://github.com/Openwrt-Passwall/openwrt-passwall "null")（`GPL-3.0`）与 [shtorm-7/sing-box-extended](https://github.com/shtorm-7/sing-box-extended "null")（`GPL-3.0-or-later`）深度重构与二次开发，由 **kiddin9（Kwrt / [openwrt.ai](https://openwrt.ai "null")）** 独立维护，与上游项目无隶属关系；相关问题与建议请在本仓库或 Kwrt 社区反馈。

## 一、 100% 独立命名空间与隔离边界

为彻底消除衍生包与传统代理插件之间的文件覆盖、UCI 配置污染及内核网络栈冲突，KWall 从软件包层到 Linux 内核数据面均采用 **100% 独立命名空间**，不包含任何读取、修改或迁移 `passwall` 配置的逻辑，可在同一固件内互不干扰地并存：

| 隔离维度 | KWall 独立命名空间 | 说明 | 
| ----- | ----- | ----- | 
| **软件包与语言包** | `luci-app-kwall` / `luci-i18n-kwall-zh-cn` / `sing-box-extended` | 独立软件包名、菜单路由（`admin/services/kwall`）与 `rpcd` 权限控制（`PROVIDES:=sing-box`） | 
| **UCI 与数据目录** | `/etc/config/kwall`、`kwall_server`、`/etc/kwall/*`、`/usr/share/kwall/*` | 独立配置文件、`.srs` 规则缓存、自动快照与内存运行目录（`/tmp/etc/kwall`、`/tmp/etc/kwall_tmp`） | 
| **LuCI 模块与静态资源** | `luci.kwall.*`、`/luci-static/resources/view/kwall/*`、`/luci-static/kwall/*` | 1 个轻量路由入口 + 6 个懒加载业务子模块，配合带版本指纹的浏览器强缓存静态 JS/CSS | 
| **防火墙表 / 集合 / 链** | `nftables` `inet kwall` 表、`kwl_*` 集合、`KWL_*` 链、`/var/etc/kwall.include` | 纯 `fw4` 原生原子事务加载，零 `iptables / ipset` 历史包袱 | 
| **内核路由表 / 标记 / 组** | TProxy `table 998`、TUN `kwl-tun` (`table 106`)、`0x4b005731` / `0x4b005732`、`DIRECT_GID=9922` | 独立 `fwmark`（`KWL1` / `KWL2`）、策略路由优先级与核心/测速进程内核直连豁免组 | 
| **本地默认协同端口** | 外置 DNS 协同 `1253`、透明重定向起点 `2041`、本地监听 / API 起点 `2070` / `2078` / `2090` / `29090` | 全部错开常见代理默认端口，支持运行时端口占用自动顺延探测 | 

## 二、 六大核心架构演进

1. **纯 `fw4 / nftables` 单一原子数据面与硬件加速协同** 彻底移除 `fw3 / iptables / ipset` 双栈历史代码，依托单一 `inet kwall` 表与动态 `nftset` 实现大陆与局域网网段内核直通、双向 `ct mark` 精准旁路 `fw4` Flowtable 硬件/软件卸载（国内直连流量跑满硬件加速，代理流量稳走内核栈不丢包），并内置 IPv6 与 WebRTC 防泄漏护栏。

2. **`O(1)` 内核级设备访问控制 + 单核简洁分流双向联动** 移除拉起多个核心实例、消耗大量内存的传统多实例设备 ACL，统一收敛至 `nftables` 集合级 **设备访问控制**（支持「全屋默认接管 · 黑名单内核直通」、「白名单代理模式」、游戏主机高端口直通豁免保 NAT1），`<30ms` 零重启热生效，并与简洁分流按局域网设备绑定独立出口双向打通。

3. **双架构最优 DNS 分治引擎（简洁分流 vs 单节点）**

   * **简洁分流模式**：全面采用 Sing-Box 1.14+ 原生 `evaluate + match_response (race: true) + route (speculative: true)` 并发竞速与响应级国内 IP 兜底架构，未命中已知规则的未知域名直接在单核内部零拷贝完成国内/远程并发探测与响应 IP 二次判定，零外置 DNS 进程转发损耗。

   * **单节点模式**：采用 `chinadns-ng` 双上游并发防污染，在将 DNS 响应返回给客户端**之前**完成内核 `nftset` 原子写入，彻底根除异步写集合导致的首包走错路由问题。

4. **二阶零等待智能选点与香港节点严格优先闭环** 无需增加任何多余开关，首次「一键导入并启用」或无活动节点订阅启动时自动触发二阶闭环选路：

   * **一阶亚秒级并发预选**：单节点导入 `0ms` 直通；多节点列表自动过滤剩余流量/到期公告节点并降权 `>=2x` 高倍率节点。在非回国模式下精准识别全系香港命名（`香港` / `🇭🇰` / `Hong Kong` / `HK` / `HKG` / `HKT` / `HKBN` / `HGC` / `深港` / `广港` / `粤港` / `沪港` / `京港` 等，自动排除 `连云港` 等误匹配）设为 **Tier-0 最高优先级**，通过并行去重 DNS 解析与单进程 `DIRECT_GID (9922)` `nixio.socket + nixio.poll` 500ms 非阻塞并发 TCP 握手探测，在所有可达香港节点（含 Hysteria2 / TUIC 等纯 UDP 节点）中严格优选最低延迟接入；仅当香港节点全部超时不可达时才自动回退最快非香港节点（回国模式则自动优先中国大陆节点）。

   * **跨重启 RTT 种子预热与二阶真实 HTTP 204 校准**：一阶测得的真实 RTT 自动跨重启持久化注入 Clash API 预加载池（首页 `t=0s` 即时展示节点延迟，启动过渡期平滑显示防红闪提示），随后由后台守护进程免打扰执行一次端到端 HTTP 204 真实校准——当当前香港节点健康时严格锁定在香港节点池内择优无感热切（需同时快 `>=25ms` 且 `>=20%`），彻底攻克国内中转入口「TCP 假活」与跨地区误跳。

5. **深度定制 `sing-box-extended` 路由器精简引擎**

   * **前沿传输与游戏优化**：原生支持 **XHTTP（SplitHTTP / XMUX / 上下行 CDN 分离）** 与 **mKCP**（客户端/服务端流控与字段严格对齐）、**VLESS Encryption（后量子加密）**、**REALITY `X25519MLKEM768`**、**Rmux**，以及 TUN / TProxy 下的 **`endpoint_independent` Full-Cone NAT1** 映射。

   * **局域网设备实时感知与 `.srs` 二进制编译**：启用内核 Netlink 邻居表发现（`find_neighbor`）与 OpenWrt `/tmp/dhcp.leases` 实时热监听，实时连接与分流规则自动关联设备 MAC 与主机名；支持将远程 AdGuard DNS 过滤规则与 Clash YAML/List 规则集自动编译为高性能二进制 `.srs` 加载。

   * **无损体积裁剪与 `kwall_slim` 标签协同**：`sing-box-extend` 内置 4 个零副作用编译标签隔离补丁，默认斩断上游漏加标签的商业集群面板 `grpc / protobuf`、`certmagic / acmez / zap`、`dbus`、`yaml.v3`、`tor` 与 78 个桌面调试 CLI 文件，未压缩二进制体积缩减约 **25%～30%**（减少约 8～10.5 MB，空载内存降低约 3～5 MB），并通过 `kwall_slim` 标签让 LuCI 前端与订阅转换器自动隐藏未编译的冷门协议（同时 100% 向下兼容上游原版二进制）。

6. **100% 原生 Xray / Clash / Sing-Box 订阅与配置全兼容** 万能导入与订阅解析引擎完整兼容订阅 URL、客户端一键协议（`clash://`、`sing-box://`、`mihomo://`、`v2rayng://`、`xray://`、`hiddify://`、`sub://`）、分享链接、Base64、含 `proxy-providers` 的 Clash YAML、Sing-Box JSON 以及 **原生 Xray JSON**（支持单对象与多节点 `[...]` JSON 数组、Xray v25+/v26 扁平化 `settings` / `streamSettings`、`dialerProxy` 链式前置代理、Xray `dns.servers`、RFC-3986 `vmess://uuid@host:port`、无 TLS 纯裸 VLESS Encryption + Vision、`xtls-rprx-vision-udp443`、43 位 Base64URL `spki` 公钥指纹补齐、uTLS 指纹归一化以及 SS + `streamSettings` 自动转换 `v2ray-plugin / obfs-local`）。

## 三、 工作区导航与交互设计

顶栏收敛为 **5 大核心工作区**（加按需动态显隐的 **服务端**），全站严格保持 **「顶栏工作区 + 单排子标签」两级扁平导航**，外层 100% 采用原生 LuCI 容器结构自适应 `vantage`、`bootstrap`、`argon`、`material` 等亮 / 暗色主题：

| 顶栏工作区 | 单层子标签 | 核心能力与交互亮点 | 
| ----- | ----- | ----- | 
| **总览与基本设置** | `基本设置` / `智能优选` | 双行运行状态看板（核心实时物理内存 **`VmRSS` 徽章**、启动过渡期防红闪平滑状态、国内 / 海外懒加载连通测速、按需 **七平台流媒体与 AI 解锁及延迟探测**、真实落地 IP / 国旗 / ASN 识别、`KW-*` 结构化故障自愈提示、一键启停与 **⚡ 节点快捷切换** 抽屉）；无节点时自动展开 **万能导入**（支持粘贴与文件拖拽，导入后弹出智能优选节点与延迟回执）；境内出海 / 海外回国双场景一键切换；智能优选监控看板 | 
| **节点与订阅** | `订阅与概览` / `节点列表` / `偏好与过滤` | **订阅概览与管理二合一卡片**（解析 `Subscription-Userinfo` 响应头字节级色阶流量进度条、到期预警、**`Clash.Meta -> v2rayN -> KWall` 多级 UA 自动降级协商**、订阅专属私有 DNS 隔离与跳过节点回执）；36 地区多关键字检索、连接指纹 **安全去重（自动重绑分流与主节点引用）**、表头三态排序、浮动批处理条与 **侧滑快速编辑抽屉（内置免重启单节点 / 链式代理隔离实测）** | 
| **分流与设备** | `分流规则` / `设备访问控制` / `分流参数` / `自定义规则列表` / `规则库与更新` | `nftables` `O(1)` **设备访问控制**（黑名单内核直通 / 白名单代理 / 游戏高端口直通保 NAT1 / 绑定简洁分流出口，`<30ms` 热生效）；顶部 **「试一试」零发包 `<3ms` 双层（内核层 → 分流层）静态推演高亮**；侧滑规则编辑抽屉（规则集检索多选、在线设备一键点选与内核直通冲突自动联动）；远程 **AdGuard / Clash Rule-Set（`.yaml` / `.list` / `.txt`）** 自动转译编译 `.srs`；异地组网（ZeroTier / Tailscale / WireGuard）网段未豁免检测与一键直连 | 
| **系统与高级** | `DNS 高级` / `转发配置` / `核心设置` / `Socks 配置` / `系统与维护` / `组件更新` | 打开即达 `DNS 高级`；顶部动态推导 **当前 DNS 实际查询路径**（点击步骤直接滚动定位高亮对应配置项）、Clash API 免重启 **DNS 缓存热刷**、按域名 DNS 复写（第三方解锁 DNS / 内网 Split-DNS / 静态 Hosts / RCODE）、AdGuardHome / MosDNS 零劫持协同端口；TProxy / Redirect 与混合 / 全局 TUN（Full-Cone NAT1）引擎；**四大模块勾选备份与局部合并/替换还原**、**5 份本地防呆自动快照**、**两遍语义级脱敏诊断包导出** 与 `opkg / apk` 在线组件更新 | 
| **连接与诊断** | `实时连接` / `分流诊断` / 四通道实时日志 | 分流通道实时流量占比条 + **`全部 / 代理 / 直连` 三态胶囊过滤** 的全流量活跃连接列表（简洁分流下直连流量同样可查设备、域名与命中规则，支持一键加入内核直通、**主域名及子域名 / 仅精确域名** 双粒度钉选加规则及一键撤销）；单域名全链路诊断 + **六维并发一键故障定责（含 `SFE / NSS-ECM` 第三方内核加速冲突检测）**；四通道实时日志支持鼠标框选自动冻结刷新、`全部 / WARN+ / ERROR` 过滤与一键复制 | 
| **服务端** | 按需动态显隐 | 多协议入站服务端（含 Reality / VLESS Decryption / XHTTP / mKCP / Hysteria2 / TUIC / AnyTLS 等）与多用户独立分流管理；启用服务端或勾选“在顶栏常驻显示服务端”时显示于顶栏，默认收纳于 `系统与高级 -> 系统与维护` | 

## 四、 国内宽带专项护栏与智能调度

* **拓扑指纹比对零断流热切**：当主核心为启用 Clash API 的 `Sing-Box 1.14+` 时，除顶栏 **⚡ 快捷切换** 外，常规点击 **`[保存并应用]`** 也会自动比对底层拓扑指纹（端口、DNS 模式、内核集合与规则集哈希）。仅变更主节点、默认出站或分流规则指向时，自动通过本地 Clash API 毫秒级热切 Selector、按需热刷核心 DNS 缓存并仅清理旧代理连接，**不杀核心、不刷防火墙、不重启 Dnsmasq，国内游戏、会议与下载零断流**。

* **五大零配置静默护栏（无冗余开关，随网络拓扑自动生效）**：

  1. **国产 App 私有 HTTPDNS 防绕过**：跟随 `DNS 重定向` 在防火墙层对阿里、腾讯、百度、字节等商业私有 HTTPDNS 专用 IP 的 `80/443` 快速返回 `TCP RST / ICMP Unreachable`（置于 `direct_ip` 白名单之后，绝不误伤 `223.5.5.5` / `1.12.12.12` 等公共 DoH），并在核心 DNS 层拦截 `httpdns.*` 调度域名，促使客户端 `<5ms` 回退标准 DNS 与 FakeIP 管线。

  2. **工业级 `FakeIP Filter` 免污染白名单**：开启 FakeIP 时自动前置各主流操作系统联网探针、主机游戏 STUN / NAT 域名、局域网本地域名、NTP 域名及国内本地回环认证域名，并自动融合用户 `direct_host` 与 `domains_excluded`。

  3. **无 RTC 电池硬路由冷启动裸 IP NTP 抢救**：`UDP 123` 与主流 NTP 域名全程强制直连；开机检测到系统时间未同步时，先通过公共 NTP **裸 IP**（零 DNS 依赖）执行 3 秒硬超时极速校时再拉起核心，根除断电重启后因时间错误导致的 TLS / REALITY / DoH 握手死锁。

  4. **国内双栈宽带海外 `AAAA` 精细剥离**：直连与 FakeIP 白名单域名完整保留原生 `A + AAAA` 双栈解析，跑满国内 IPv6 CDN 与教育网/PT 带宽；同时基于 Sing-Box 1.14+ 原生 `query_type: ["AAAA"]` 规则精准剥离代理域名 IPv6 解析，消除海外失效 IPv6 造成的 Happy Eyeballs 首屏等待卡顿。

  5. **直连加密 DNS 动态公网 `/24` 隐私 ECS**：启动及 PPPoE 重拨时自动提取 WAN 合法公网 IPv4（严格排除 `100.64.0.0/10` CGNAT 与私网地址）并掩码截断为 `x.x.x.0/24`，仅注入直连 DoH 通道以保障国内外混合 CDN 命中省内就近节点。

* **AI 边缘可达性粘性优选与晚高峰抗 QoS**：`AI 服务 (_ai_sticky)` 优选池独立采用 `chat.openai.com/cdn-cgi/trace` 边缘探针配合 `30000ms` 粘性容差防止频繁跳 IP 触发风控；`Hysteria2` 多端口链接缺失跳跃间隔时自动补齐 `30s` 端口跳跃并默认启用 **BBR** 拥塞控制；全模式底层内置 `bittorrent` 协议嗅探与公共 Tracker 直连护栏，防止 P2P 误走机场触发封禁。

## 五、 支持协议与特性矩阵

| 类别 | 核心引擎 | 支持协议与传输层特性 | 
| ----- | ----- | ----- | 
| **客户端主力出站（默认内置）** | **`sing-box-extended`（`>= 1.14.10`）** | **VLESS**（REALITY `X25519MLKEM768` / Post-Quantum `Encryption` / Vision / **XHTTP (SplitHTTP + XMUX + 上下行分离)** / **mKCP** / WS / gRPC-lite / HTTPUpgrade / QUIC）、**VMess**、**Trojan**、**Shadowsocks**（含 SS-2022、SIP003 / `v2ray-plugin` / `obfs-local` / **ShadowTLS v3**）、**Hysteria 2**（端口跳跃 / BBR / Brutal / Realms）、**TUIC v5**、**AnyTLS**、**Snell v4–v6**、**WireGuard / AmneziaWG**、**Cloudflare WARP / MASQUE**、**SOCKS5**、**HTTP**（全系支持 `smux / yamux / h2mux / rmux`、uTLS 指纹伪装、TLS 分片与 SNI 伪造） | 
| **客户端扩展出站（按需编译）** | **`sing-box-extended`（Kconfig 可选）** | **Mieru**（`BUILD_MIERU`，TCP/UDP 端口跳跃抗封锁）、**SSH**（`BUILD_SSH`，免服务端 SSH 隧道跳板）、**Sudoku**（`BUILD_SUDOKU`，ASCII 熵伪装 + HTTP Mask）、**AdGuard TrustTunnel**（`BUILD_TRUSTTUNNEL`，HTTP/2 & HTTP/3 伪装）；LuCI 与订阅引擎根据核心编译标签自动感知显隐 | 
| **客户端独立核心（可选外置）** | **NaiveProxy / Hysteria 2 官方核** | **NaiveProxy**（原生 Chromium C++ 网络栈抗深度指纹探测，大闪存推荐）、**Hysteria 2 官方客户端**（支持证书指纹固定 `pinSHA256` / Realms / Gecko） | 
| **服务端多协议入站** | **`sing-box-extended` / Hysteria 2** | **VLESS**（含 REALITY / Decryption / XHTTP / mKCP）、**VMess**、**Trojan**、**Shadowsocks**（含 SS-2022）、**Hysteria 2**、**TUIC v5**、**AnyTLS**、**Naive**、**SOCKS5**、**HTTP**（及可选编译的 **Mieru / Sudoku / TrustTunnel**、ACME / Cloudflare Origin CA 自动证书签发续期）与多用户独立分流管理 | 

## 六、 编译选项与固件定制指南

### 1. `luci-app-kwall` 编译选项（`LuCI -> 3. Applications -> luci-app-kwall`）

`luci-app-kwall` 默认直接依赖 `sing-box-extended`（由本仓库 `sing-box-extend/` 提供），外围组件可按目标机型闪存容量自由勾选：

| 配置项（`CONFIG_PACKAGE_luci-app-kwall_*`） | 功能说明与自动关联依赖 | 默认值 | 
| ----- | ----- | ----- | 
| `Nftables_Transparent_Proxy` | `fw4 / nftables` 透明代理支持（自动选中 `firewall4`、`nftables`、`kmod-nft-tproxy`、`kmod-nft-socket`、`kmod-nft-nat`、`kmod-nf-reject`、`kmod-nf-reject6`） | `y` | 
| `INCLUDE_ChinaDNS_NG` | 集成 `chinadns-ng`（单节点模式与混合防污染 DNS 原子写 `nftset` 支持） | `y` | 
| `INCLUDE_Hysteria` | 集成独立 `hysteria` 官方客户端二进制 | `n` | 
| `INCLUDE_NaiveProxy` | 集成独立 `naiveproxy` Chromium 网络栈客户端二进制（自动过滤不支持的 CPU 架构） | `n` | 

### 2. `sing-box-extend` 核心编译选项（`Network -> Web Servers/Proxies -> sing-box-extended`）

`sing-box-extend` 默认已启用 `-s -w -buildid=` 符号剥离与 4 个无损精简补丁，仅保留 KWall 路由器运行所需的 6 项黄金基线（`BUILD_CLASH_API=y`、`BUILD_QUIC=y`、`BUILD_UTLS=y`、`BUILD_GVISOR=y`、`BUILD_WIREGUARD=y`、`BUILD_MASQUE=y`），适用于 32MB～128MB 常规路由器直接编译。

针对 **大闪存设备（x86_64 软路由、ARM64 eMMC / TF 卡或 256MB+ 大分区机型）**，推荐在 `.config` 中追加以下增量配置解锁全协议大满贯：

```
# 大闪存满血协议扩展（SquashFS 固件压缩后合计仅增加约 1.2MB）
CONFIG_SING_BOX_EXTENDED_BUILD_SUDOKU=y
CONFIG_SING_BOX_EXTENDED_BUILD_TRUSTTUNNEL=y
CONFIG_SING_BOX_EXTENDED_BUILD_SSH=y
CONFIG_SING_BOX_EXTENDED_BUILD_MIERU=y
# 软路由兼做公网/DDNS 回家服务端（自动签发续期 TLS 证书）时开启：
CONFIG_SING_BOX_EXTENDED_BUILD_ACME=y
# x86_64 / arm64 大闪存补齐原生 Chromium 栈 NaiveProxy 客户端出站：
CONFIG_PACKAGE_luci-app-kwall_INCLUDE_NaiveProxy=y

```

> **编译避坑提示**：
>
> 1. **切勿开启 `CONFIG_SING_BOX_EXTENDED_BUILD_GRPC=y`**：关闭该项时核心默认走内置高性能零反射 `grpc-lite`（兼容 99.9% Xray/V2Ray gRPC 节点）；开启后反而会强制退化至高内存、低吞吐的官方 `google.golang.org/grpc` 库。
>
> 2. **切勿盲目关闭 `CONFIG_SING_BOX_EXTENDED_BUILD_GVISOR`**：KWall 的 `mixed` TUN 栈以及订阅导入的纯用户态 WireGuard / WARP / MASQUE 隧道均依赖 `gvisor` 用户态网络栈。
>
> 3. **打入 SquashFS 固件底包时切勿使用 UPX 压缩**：SquashFS 本身已具备全局 XZ/ZSTD 高倍率块压缩，二次套用 UPX 会恶化固件整体压缩率并在每次启动时额外多占 25～35 MB 物理内存。

### 3. 源码引入与编译命令

**方式一：克隆至 OpenWrt / Kwrt `package/` 目录直接编译（推荐）**

```
# 若编译树尚未包含 chinadns-ng / tcping / naiveproxy 等基础依赖包，可按需引入依赖源
git clone --depth=1 https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git package/kwall-packages

# 克隆本仓库（同时包含 luci-app-kwall 与精简定制版 sing-box-extend）
git clone --depth=1 https://github.com/kiddin9/openwrt-kwall.git package/openwrt-kwall

make menuconfig
make package/sing-box-extend/compile V=s
make package/luci-app-kwall/compile V=s

```

**方式二：通过 `feeds.conf.default` 引入**

```
echo "src-git kwall_packages https://github.com/Openwrt-Passwall/openwrt-passwall-packages.git;main" >> feeds.conf.default
echo "src-git kwall https://github.com/kiddin9/openwrt-kwall.git;main" >> feeds.conf.default

./scripts/feeds update -a
./scripts/feeds install -a -f -p kwall_packages
./scripts/feeds install -a -f -p kwall

```

## 七、 快速上手

1. **一键导入与智能优选香港低延迟节点**：首次打开 **总览与基本设置**，直接在自动展开的 **万能导入** 框内粘贴机场订阅地址、分享链接或拖拽 Clash YAML / Sing-Box JSON / 原生 Xray JSON 文件，点击 **导入并启用**——系统将在亚秒级并发探测并优先接入最快香港节点（无香港节点时自动优选其他低延迟节点），启动后自动完成后台 HTTP 204 真实校准；也可随时进入 **分流与设备 -> 分流规则** 启用单核 **简洁分流**。

2. **管理全屋设备直通与主机游戏 NAT1**：进入 **分流与设备 -> 设备访问控制**，可为 NAS / PT 下载机一键设置黑名单内核零穿透直通、为 PS5 / Switch / Xbox / PC 游戏机开启高端口豁免或配合 TUN/TProxy Full-Cone 获取开放型 NAT1，或将特定设备直接绑定到独立分流出口（`<30ms` 即时生效）。

3. **与 AdGuardHome / MosDNS 零劫持协同**：在 **系统与高级 -> DNS 高级** 开启 **外置 DNS 协同模式**，将 KWall 暴露的纯净分流 DNS 端口（默认 `127.0.0.1:1253`）设为 AdGuardHome / MosDNS 的唯一上游，即可同时保留局域网客户端真实 IP 统计与 KWall 无污染分流能力。

4. **静态推演、实时连接钉选与脱敏反馈**：通过 **分流与设备** 顶部的 **「试一试」** 可 `<3ms` 零发包静态推演任意局域网设备访问任意域名/IP 的双层命中路径；在 **连接与诊断 -> 实时连接** 中切换 `全部 / 代理 / 直连` 查看全屋活跃连接并一键钉选分流规则；遇到异常可运行 **六维并发故障定责**，或在 **系统与高级 -> 系统与维护** 导出两遍语义脱敏诊断包提交 Issue。

## 八、 开源许可与版权声明

本项目基于 [GNU General Public License v3.0 (GPL-3.0)](https://github.com/kiddin9/openwrt-kwall/blob/main/luci-app-kwall/LICENSE) 开源发布：

* Original work Copyright (C) 2018-2020 L-WRT Team

* Original work Copyright (C) 2021-2025 xiaorouji

* Original work Copyright (C) 2026 Openwrt-Passwall Organization

* Sing-box-extended upstream Copyright (C) SagerNet / shtorm-7

* Modified & independent derivative work Copyright (C) 2026 kiddin9 ([openwrt.ai](https://openwrt.ai))