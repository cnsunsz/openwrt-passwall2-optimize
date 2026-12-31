---
name: openwrt-passwall2-optimize
description: >-
  Diagnoses, optimizes, and verifies OpenWrt / iStoreOS Passwall2 setups for silky-smooth v2rayN-grade split routing. Use this skill when the user asks to optimize Passwall2 latency, fix dual-stack IPv6 leaks/stutters, eliminate Xray/sing-box double-core chaining, tune DNS/DoH/nftables/Hysteria2 QUIC keepalive, reorder shunt rules (Steam/BT/QUIC/AI/Apple/CN), or sync local PC v2rayN bypass/corporate intranet rules into Passwall2.
---

# OpenWrt / iStoreOS Passwall2 丝滑分流优化与排障指南

本 skill 沉淀了将 OpenWrt / iStoreOS 上的 Passwall2（`fw4` / `nftables` + `sing-box` / `xray` + `geoview`）优化到接近本机 v2rayN 丝滑体验的标准诊断、配置、同步与端到端验证流程。

## 安全与前置红线

1. **先备份再修改**：任何改动前，先通过 SSH/SFTP 将路由器上的 `/etc/config/passwall2`、`/etc/config/dhcp`、`/etc/config/firewall`、`/etc/config/network`（以及存在时的 `smartdns`/`mosdns`/`adguardhome`）完整备份至本地备份目录（例如 `./backups/openwrt-passwall2-<timestamp>/` 或用户指定的备份路径）。
2. **绝不泄露凭据**：严禁将路由器密码、节点密码、UUID、订阅 Token 写入文档或日志；在回复中也不要原样回显节点密码。
3. **不断网修改 WAN DNS**：修改 `/etc/config/network` 的 `wan.dns` 时，仅提交 UCI 并原地更新 `/tmp/resolv.conf.d/resolv.conf.auto`，不要随意重启 `network` / PPPoE 导致断网。
4. **先核对当前版本的 UCI Schema**：Passwall2 各版本选项名有差异，写配置前先读取路由器上的 `/usr/lib/lua/luci/model/cbi/passwall2/client/` 与 `/usr/lib/lua/luci/passwall2/util_sing-box.lua`（或 `util_xray.lua`）确认精确字段名。
5. **用完即清理临时脚本**：排查脚本任务结束后及时删除，避免残留。

---

## 标准执行流程

### 1. SSH 体检与现状采集

在 Windows 下优先使用 Python `paramiko` 经 SSH 连接路由器（避免 PowerShell 5.1 对引号和 `$var` 的转义坑），一次性采集以下诊断信息：

- **硬件与内核**：`uname -a`、`/etc/openwrt_release`、CPU/内存（`free -m`）、磁盘（`df -h`）、`sysctl`（重点检查 `net.core.rmem_max` / `wmem_max` 是否 ≥ 7.5MB 以满足 QUIC/Hysteria2 缓冲区需求）。
- **核心与包版本**：`xray version`、`sing-box version`、`dnsmasq -v`、`geoview`、`firewall4`、`luci-app-passwall2`、`/usr/share/v2ray/{geoip,geosite}.dat` 大小与日期。
- **运行态与日志**：
  - `ps w`：重点排查是否同时运行了 `xray` 和 `sing-box`（双核套娃）。
  - `/tmp/etc/passwall2/acl/acl_default.json`、`acl_default_dnsmasq.conf`、`dns_acl_default_direct.conf`、`acl_default.log`、`/tmp/log/passwall2.log`。
  - `nft list table inet passwall2`：检查 `psw2_direct` 是否混入了海外 DNS（如 `8.8.8.8`）、`psw2_rulenode_CN` 与 `psw2_rulenode_white` 是否正常填充。
  - `ip -4 addr` & `ip -6 addr`：确认是否为 IPv4/IPv6 双栈环境以及 WAN MTU（PPPoE 通常为 `1492`）。
- **节点健康探测**：使用 `/usr/share/passwall2/test.sh url_test_node <node_id>` 检查全部节点，找出缺字段（如漏掉 `option protocol 'hysteria2'`）或不可用的节点。

---

### 2. 核心瓶颈排查与优化清单

#### A. 修复双栈 IPv6 抢跑撞墙（最常见卡顿元凶）
- **症状**：宽带有原生 IPv6、`ipv6_tproxy='0'`，但 `remote_dns_query_strategy='UseIP'`。此时代理域名（Google/YouTube/GitHub 等）同时返回 AAAA 记录，终端优先直连海外 IPv6 撞墙超时后再回退 IPv4。
- **优化**：
  - `remote_dns_query_strategy='UseIPv4'`（代理域名只返回 IPv4，AAAA 由内核立即返回空 `NOERROR`）。
  - `direct_dns_query_strategy='UseIP'`（国内站点、B 站、NAS、IPv6 测试保留完整原生 IPv6）。

#### B. 消除双核套娃 & 修复/保活 Hysteria2 节点
- **症状**：分流总节点 `rulenode` 为 `Xray`，落地节点为 `sing-box`（如 Hysteria2），导致 `xray → 127.0.0.1:2004 (SOCKS5) → sing-box` 双核串联，多占一份 Go 运行时内存与一次本地回环转发。
- **重要版本坑**：**Xray `26.x+` 已移除 `allowInsecure`**（迁移为 `pinnedPeerCertSha256` / `verifyPeerCertByName`）。若用户节点是自签证书 Hysteria2（`tls_allowInsecure='1'`），**必须统一到 `sing-box` 单核**（切勿把自签节点强切 Xray）。
- **优化**：
  - 将 `rulenode` 改为 `type 'sing-box'`、`protocol '_shunt'`，保留 `write_ipset_direct '1'` 与 `enable_geoview_ip '1'`（`geoview` 自动将 `geosite/geoip.dat` 编译为二进制 `.srs` 规则集，并将中国 IP 预加载到 nftables 内核集合）。
  - 核查所有 Hysteria2 节点是否完整包含 `type 'sing-box'` 与 `protocol 'hysteria2'`。
  - 在 `sing-box >= 1.14` 上为 Hysteria2 节点开启 QUIC 保活，防止闲置 30 秒断链后下次点击重新握手卡顿：
    - `option hysteria2_idle_timeout '60'`
    - `option hysteria2_keep_alive_period '15'`

#### C. 重构 DNS 链路与缓存
1. **清理 WAN DNS 污染**：检查 `/etc/config/network` 中 `wan.dns`。绝不能把 `8.8.8.8` / `1.1.1.1` 留在 WAN DNS 中，否则 Passwall2 会将其加入 `psw2_direct` 直连白名单且系统解析回退时撞墙。改为纯国内 DNS（如 `223.5.5.5` + `119.29.29.29`）。
2. **显式指定直连 DNS**：`direct_dns_protocol='udp'`、`direct_dns='223.5.5.5'`。
3. **远程 DNS 协议选型（关键避坑）**：
   - 避免 `tcp://8.8.8.8`（每次冷查询额外一次 TCP 握手）。
   - **当落地节点为 Hysteria2 时，避免纯 `udp://1.1.1.1`**：Hysteria2 以不可靠 QUIC Datagram 承载 UDP，国际链路偶发丢包会触发 `dns: exchange failed ... context deadline exceeded`。
   - **推荐 `remote_dns_protocol='doh'` + `remote_dns_doh='https://1.1.1.1/dns-query'`**（走 Hysteria2 可靠 QUIC 流 + HTTP/2 持久复用，既有 1 RTT 冷解析速度，又无丢包超时）。
   - 保留默认 `dns_hosts`（`cloudflare-dns.com 1.1.1.1`、`dns.google.com 8.8.8.8`）。
4. **放大缓存与 TTL**：
   - `passwall2.@global[0].remote_rewrite_ttl='300'`（默认仅 30 秒，极易频繁回源重查）。
   - 内存充裕（如 ≥ 512MB）时，将 `/etc/config/dhcp` 中 `dnsmasq` 的 `cachesize` 提升至 `10000` 并 `reload dnsmasq`。

#### D. 重排与完善分流规则（核心原则）
Passwall2 严格按照 `/etc/config/passwall2` 中 `config shunt_rules` 的**书写顺序**生成匹配规则，必须注意：
- **显式使用 `domain:` 前缀**：在 `sing-box` 生成逻辑中，无前缀域名会被编译为较慢且过宽的 `domain_keyword`；加 `domain:` 才会编译为精准高效的 `domain_suffix`。
- **清理直连规则上的无效 `*_fakedns '1'` 开关**。
- **注意 `geosite:cn` 覆盖盲区**：Loyalsoldier `v2ray-rules-dat` 中 `geosite:cn` **不包含 `apple-cn`**（可用 `geoview -type geosite -action lookup` 核验），需显式补充 `geosite:apple-cn` 让 App Store / 系统更新走国内 CDN。
- **推荐规则优先级（分组 `CN`）**：
  1. `DirectFront`（`_direct`）：`geosite:private` + 用户前置直连域名
  2. 用户自定义直连 / 企业工作规则（如 `work`，`_direct`）：置顶避免被后续游戏/代理规则截胡；若包含 `test-ipv6.com`，用整域 `domain:test-ipv6.com` 而非仅 `www.`
  3. `DirectBT`（`_direct`）：`protocol 'bittorrent'`，防止 NAS/PC BT/PT 走代理流量
  4. `DirectGame`（`_direct`）：**务必启用且排在 `ProxyGame` 之前**，包含 Steam 国内 CDN 域名、`geosite:category-games@cn`、`geosite:category-game-platforms-download@cn` 及 Steam 直连 IP
  5. `BlockQUIC`（`_blackhole`）：`protocol 'quic'`、`network 'udp'`、`port '443'`。拦截进入代理内核的海外 HTTP/3 QUIC，避免 PPPoE MTU 1492 下 QUIC-in-QUIC 分片丢包，迫使浏览器秒切 TCP HTTP/2 走 Hysteria2（国内流量已在 nftables 层直连放行，不受影响）
  6. `ProxyFront`（`_default`）：`www.gstatic.com` 等前置代理域名
  7. `ai`（`_default`）：用户自定义 AI 域名 + `geosite:category-ai-!cn`（**务必排在 `CN` 之前**）
  8. `ProxyGame`（`_default`）：Steam 商店/社区/聊天/云同步 + `geosite:category-games`
  9. `CN`（`_direct`）：`geosite:cn`、`geosite:apple-cn`、`geoip:cn`
  10. `default_node`：主力代理节点

---

### 3. 同步本机 v2rayN / 企业内网直连配置（按需）

当用户提出“防止本机 v2rayN / 某运营商 / 公司内网配置走到 Passwall2 节点”时：

1. **定位本机 v2rayN 配置**：
   - 检索 `guiNConfig.json` 与 `guiNDB.db`（SQLite）。
   - 提取 `guiNConfig.json` 中的 `SystemProxyItem.SystemProxyExceptions`（排除 `localhost`、`<local>`、RFC1918 网段后，将 `*.example.com` 规范化为 `domain:example.com`）。
   - 检查 `guiNDB.db` 的 `RoutingItem`（用户自定义直连/代理规则）与 `ProfileItem`（自建中转或需要直连的入口域名/IP）。
2. **交叉核对系统 `hosts`**：
   - 读取系统 `hosts`（Windows 为 `C:\Windows\System32\drivers\etc\hosts`），提取所有非私有（非 `10/8`、`172.16/12`、`192.168/16`、`127/8`、`0.0.0.0`）的企业公网 IP 及其对应根域。
3. **合并写入 Passwall2 高优先级直连规则（如 `work`）**：
   - 域名写入 `work.domain_list`（统一 `domain:` 前缀），公网工作 IP 写入 `work.ip_list`（由 `enable_geoview_ip` 自动加载到 nftables `psw2_rulenode_work` 内核直连集）。

---

### 4. 应用配置与端到端实测验证

写入配置后执行：
```sh
uci show passwall2 >/dev/null && uci set passwall2.@global[0].flush_set='1' && uci commit passwall2 && /etc/init.d/passwall2 restart
```

重启完成后**必须**逐项验证并全部通过：

1. **进程与日志**：确认仅存在单个 `sing-box` 核心进程，且 `/tmp/etc/passwall2/acl/acl_default.log` **0 报错**。
2. **nftables 集合**：
   - `nft list set inet passwall2 psw2_direct` 中不再包含 `8.8.8.8` / `1.1.1.1`。
   - `psw2_rulenode_CN`、`psw2_rulenode_white`（以及 `psw2_rulenode_work`）非空且准确。
3. **DNS A/AAAA 双栈分流实测**：
   - 国内域名（`www.baidu.com`、`www.bilibili.com`、`st.dl.eccdnx.com`、`www.apple.com`、`ipv6.test-ipv6.com`、企业直连域）：返回国内 IP 且双栈域名正常返回 IPv6。
   - 连续冷解析 10+ 海外域名（`www.google.com`、`www.youtube.com`、`github.com`、`openai.com`、`claude.ai`、`grok.com`、`x.com`、`store.steampowered.com` 等）：**全部只返回 IPv4（0 AAAA 泄漏）且 0 超时**。
4. **真实出口与延迟验证**：
   - `curl -4 https://myip.ipip.net` → 确认显示宽带直连 IP；`curl -6 https://www.baidu.com` → 确认原生 IPv6 直连 `HTTP 200`。
   - `curl -4 https://api.ip.sb/ip` → 确认显示落地节点 IP。
   - 实测 Google/YouTube/GitHub/Grok/ChatGPT/Steam Store 均返回 `HTTP 200/204`，并确认缓存命中后二次请求 DNS 耗时 `< 3ms`。
5. **收尾**：清理临时脚本，提醒用户在客户端执行 `ipconfig /flushdns`（或重连 Wi-Fi）清除旧 IPv6 DNS 缓存。
