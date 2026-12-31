# openwrt-passwall2-optimize

一个面向 AI Coding Agent（Antigravity、Claude Code、Codex、Cursor 等）的 **OpenWrt / iStoreOS Passwall2 丝滑分流优化 Skill**。

它把路由器侧 Passwall2 常见卡顿、双栈 IPv6 抢跑撞墙、Xray/sing-box 双核套娃、DNS 超时/污染、Steam/BT/QUIC/AI/Apple 分流错乱，以及同步本机 v2rayN / 企业内网直连规则的完整排查与验收 SOP 封装成标准 `SKILL.md`，让 AI 接手后可以安全备份、自动诊断、精准调优并端到端实测验证。

## 解决的核心问题

- **修复双栈 IPv6 抢跑撞墙**：在 `ipv6_tproxy='0'` 的原生双栈宽带下，将远程 DNS 策略设为 `UseIPv4`（消除海外域名返回 AAAA 导致终端优先直连撞墙卡顿），同时保留国内 `UseIP` 满速原生 IPv6。
- **消除 Xray → SOCKS5 → Sing-Box 双核套娃**：识别分流节点与落地节点内核不一致导致的双核串联开销；规避 Xray 26.x 移除 `allowInsecure` 导致自签 Hysteria2 失效的问题，统一至原生 `sing-box` 单核并开启 `geoview` + `nftables` 内核层国内放行。
- **Hysteria2 QUIC 保活调优**：配置 `idle_timeout=60s` + `keep_alive_period=15s`，消除浏览停顿 30 秒后断链重新握手导致的卡顿。
- **DNS 链路与缓存重构**：不断网清理 WAN 口海外 DNS 污染（避免 `8.8.8.8` 进直连白名单）；Hysteria2 场景优先采用持久化 DoH（避开 TCP 握手和 UDP Datagram 丢包超时）；放大 `remote_rewrite_ttl`（300s）与 `dnsmasq` 缓存。
- **分流规则重排（接近 v2rayN 体验）**：规范 `domain:` 后缀匹配；启用并前置 `DirectGame`（Steam 国内 CDN 满速直连）；新增 `DirectBT`（BT/PT 直连）与 `BlockQUIC`（拦截海外 UDP 443 QUIC 避免 PPPoE MTU 1492 下 QUIC-in-QUIC 分片）；前置 `ai`（含 `geosite:category-ai-!cn`）；为 `CN` 补充 `geosite:apple-cn`。
- **同步本机 v2rayN / 企业内网直连规则**：自动解析本机 v2rayN `SystemProxyExceptions`、`guiNDB.db` 与系统 `hosts` 中的企业域名/公网 IP，写入 Passwall2 高优先级直连规则防止绕路。

## 目录结构

```text
openwrt-passwall2-optimize/
├── SKILL.md     # 标准 Agent Skill 定义（含 YAML frontmatter）
├── README.md    # 项目与安装使用说明
└── LICENSE      # MIT License
```

## 安装与使用

### 1. 使用 `npx skills` 安装（推荐，兼容主流 Agent）

```bash
npx skills add cnsunsz/openwrt-passwall2-optimize
```

### 2. 手动安装到 Antigravity / Claude Code / Cursor / Codex

将本仓库克隆或复制到对应工具的 Skills 目录：

- **Antigravity（全局）**：`~/.gemini/config/skills/openwrt-passwall2-optimize/`
- **Claude Code（全局）**：`~/.claude/skills/openwrt-passwall2-optimize/`
- **项目级工作区**：`<your-repo>/.agents/skills/openwrt-passwall2-optimize/`

```bash
git clone https://github.com/cnsunsz/openwrt-passwall2-optimize.git ~/.gemini/config/skills/openwrt-passwall2-optimize
```

### 3. 对话示例

安装完成后，在新对话中直接说：

> 帮我优化一下 OpenWrt 上的 Passwall2，地址 192.168.1.1，目标是像 v2rayN 一样丝滑分流，并同步本机 v2rayN 的公司内网直连配置。

Agent 会自动触发本 Skill，按「备份 → SSH 体检 → 单核与 DNS/IPv6/规则优化 → 实测验证 → 清理临时文件」流程执行。

## 注意事项

- 本 Skill **不包含**任何个人路由器地址、密码、节点信息或私有域名。
- 修改路由器配置前会自动先备份 `/etc/config/{passwall2,dhcp,firewall,network}`。
- 完成后建议在客户端执行 `ipconfig /flushdns`（或重连 Wi-Fi）清除旧 DNS 缓存。

## License

[MIT](./LICENSE)
