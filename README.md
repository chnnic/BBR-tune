# BBR TCP 调优工具

> **银趴火山帮** 出品 · 从 [VPS 开荒脚本](https://github.com/chnnic/SSH-Hardening) 同步至 V3.13.20 独立提取

专注 TCP 性能调优的交互式工具，支持智能向导、场景化预设（中转/落地/线路落地）、自动 BDP 计算、手动配置、tc 限速（htb 整形 + fq pacing）、initcwnd 调整。

> **运行依赖：** 需 **bash**（使用了数组 / `[[ ]]` / here-string 等）。Alpine 需 `apk add bash`，OpenWrt 需 `opkg install bash`。脚本头部带解释器守卫，非 bash 环境会自动切换或 fail-fast 提示。

> **维护说明：** 本工具从 `SSH-Hardening` 的 BBR 模块同步提取，版本同步规则见 [SYNC_BBR.md](SYNC_BBR.md)。

---

## 快速开始

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/chnnic/BBR-tune/refs/heads/main/bbr-tune.sh)
```

或本地：

```bash
wget -O bbr-tune.sh https://raw.githubusercontent.com/chnnic/BBR-tune/refs/heads/main/bbr-tune.sh
chmod +x bbr-tune.sh
sudo ./bbr-tune.sh
```

进入脚本后可选 `10) 设置 bbr 快捷键`，之后任意终端输入 `bbr` 即可启动。

各级子菜单统一 `0` 返回上一级、`00` 退出脚本；主菜单的 `0` / `00` 均退出。自动配置逐级返回带宽 → 延迟 → 内存，手动配置从缓冲区返回用途选择，不再跳过父菜单。中文标题宽度计算不依赖 Python，普通参数输入（如合法的数值 0）不受菜单导航影响。

---

## 主菜单

```
════════════════════════════════════════
       BBR TCP 调优工具
  ··银趴火山帮··
────────────────────────────────────────
            BBR TCP 调优
════════════════════════════════════════
  网卡 eth0  CC bbr  cwnd 10（默认）  限速 未设置
  缓冲 rmem 64MB  wmem 64MB  物理内存 2048MB
  ──────────────────────────────────────
  1  智能向导（推荐）
  2  自动配置               3  手动配置
  ──────────────────────────────────────
  4  限速设置               5  initcwnd 设置
  6  备份 TCP 配置          7  还原 TCP 配置
  8  BBR 诊断 / 基础检查 / 60 秒对比
  11 TCP 增强（含空闲慢启动）  12 conntrack 调优
  9  更新脚本              10  设置 bbr 快捷键
  0  退出                  00  退出脚本
```

---

## 三类预设体系

### 通用预设（普通 VPS）

| 预设 | 估算依据 | 缓冲区（≥1GB 内存） | 适用 |
|------|----------|---------------------|------|
| `balanced` 均衡跨境 | 1Gbps / 150ms | 40 MB | 网页 / 代理 / 日常综合 |
| `latency` 低延迟交互 | 500Mbps / 100ms | 16 MB | SSH / 游戏 / 远程桌面 |
| `throughput` 高吞吐 | 2.5Gbps / 200ms | 128 MB（需 ≥2GB 内存） | 大带宽 / 跨洋 / 下载上传 |

缓冲区 = min(2 × BDP, 物理内存 / 16)，按 4MB 向上取整、下限 8MB。`tcp_rmem/wmem` 上限对每条连接分别生效，因此按内存 1/16 封顶。

只写入 BBR、缓冲区、连接质量和 UDP 相关参数。旧版写在本配置里的 `vm.swappiness` 会在下次应用时移交 `/etc/sysctl.conf`（仅当该文件未定义时追加一行），之后不再由本工具管理。

### 场景化预设（代理架构专用）

| 预设 | 估算依据 | 缓冲区（≥1GB 内存） | 额外参数 |
|------|----------|---------------------|---------|
| **中转机** `relay` | 1Gbps / 150ms | 40 MB | 代理并发；可选转发 + conntrack |
| **落地机** `landing` | 1Gbps / 250ms | 64 MB | 代理并发；可选转发 |
| **线路落地机** `line_landing` | 1Gbps / 60ms | 16 MB | 代理并发；可选转发 |

所有预设的 `tcp_notsent_lowat` 统一为 128KB：它只限制尚未发送的数据，不影响在途窗口。

**三种架构的流量模型：**

```
中转机：     客户端 ←→ [中转] ←→ 落地        双向、并发多
落地机：           中转 → [落地] → 目标网站    单向上行、大带宽
线路落地机： 客户端 → [IPLC落地] → 目标网站    低延迟优先、直连用户
```

**设计差异：**

| 维度 | 中转机 | 落地机 | 线路落地机 |
|------|--------|--------|-----------|
| 缓冲区策略 | 中等（兼顾并发） | 大（覆盖长 RTT） | 小（低延迟优先） |

场景预设只默认写入代理并发参数。脚本会单独询问是否启用内核 IPv4/IPv6 转发，默认选择“否”；只有本机实际承担路由或 NAT 时才需要启用。

---

## 功能详解

### 1. 智能向导（推荐）

```
  [通用预设]
  1) 均衡跨境    — 默认推荐，适合大多数 VPS
  2) 低延迟交互  — SSH/游戏/远程桌面
  3) 高吞吐传输  — 大带宽/下载上传优先

  [场景化预设]
  4) 中转机      — 双向转发/大并发（如 sing-box 中转）
  5) 落地机      — 跨境上行/大缓冲（落地代理出口）
  6) 线路落地机  — CN2/IPLC/直连用户/低延迟优先

  7) 自动推荐    — 根据当前内存智能选择
```

确认后自动保存当前运行参数，再应用所选预设。

自动推荐规则：小于 768MB 使用 `latency`，768MB-4GB 使用 `balanced`，4GB 及以上使用 `throughput`。

---

### 2. 自动配置（BDP 三维计算）

根据 **内存 × 延迟 × 带宽** 三维自动计算 BDP，推导最优缓冲区。

- **内存：** 512MB / 1GB / 2GB / 4GB / 8GB / 16GB+
- **延迟：** 100ms 以内 / 100-200ms / 200ms 以上
- **带宽：** 100M / 200M / 500M / 1G / 2G / 5G / 10G

**BDP 估算：** `BDP(MB) = 带宽(Mbps) × RTT(ms) ÷ 8000`，缓冲取 `2 × BDP` 按 4MB 向上取整（下限 8MB），并不超过物理内存的 1/16。所选内存高于实际物理内存时按实际值计算。

---

### 3. 手动选择缓冲区（两步式）

**第一步：选用途**
```
  1) 中转机      — 双向转发/大并发（如 sing-box 中转）
  2) 落地机      — 跨境上行/大缓冲（落地代理出口）
  3) 线路落地机  — CN2/IPLC/直连用户/低延迟优先
  4) 通用 / 单机 — 普通 VPS（网页/SSH/服务）
```

**第二步：选缓冲区（带场景化智能推荐）**

工具会根据所选场景 + 当前内存，给出推荐档位提示，例如中转机 2GB 内存会提示「推荐 6 (64MB) 或 7 (128MB)」。

| 档位 | 缓冲区 | 适用 |
|------|--------|------|
| 1 | 12 MB | 低带宽 / 低延迟 |
| 2 | 16 MB | 小内存保守 |
| 3 | 20 MB | 中低带宽 |
| 4 | 32 MB | 1G 跨境甜点区（~150ms BDP，推荐） |
| 5 | 40 MB | 中等带宽（1G） |
| 6 | 64 MB | 高带宽（1G+ 跨境） |
| 7 | 128 MB | 超高带宽（2G/高延迟） |
| 8 | 256 MB | 万兆 / 跨洋（5G/100ms） |
| 9 | 512 MB | 万兆 / 长距离（10G/100ms） |
| 10 | 1024 MB | 极限（10G+/200ms+，需 8G+ 内存） |

选定后待发送队列和并发参数按场景独立计算。内核转发仍需单独确认；中转 / 落地 / 线路落地预设都会写入按内存分档的 conntrack 参数（默认预设仅在 conntrack 已加载时写入）。

---

### 4. 限速设置（tc）

防止 BBR 大缓冲区导致重传爆炸。

| 档位 | 速率 |
|------|------|
| 1-5 | 200M / 500M / 780M / 1G / 2G |
| 6 | 自定义（Mbps） |
| 7 | 取消限速 |

**队列结构（保留 BBR pacing）：** 统一用 `htb` 做聚合整形（真正的硬上限）、叶子挂 `fq` 保留 BBR 的 pacing。旧版多队列网卡用 root `tbf` 会顶掉 `fq`、废掉 BBR pacing，反而伤害跨境高 BDP 吞吐；而单纯 `fq maxrate` 只能限「每流」、限不住聚合。`htb`(整形) + `fq`(pacing) 同时满足两者。

**burst 随速率缩放：** `burst/cburst` 按速率自动缩放（约 8ms 量级，≈ RATE KB，下限 32KB），避免固定 burst 在高速率下令牌饥饿导致跑不满设定速率。

应用前会识别 root qdisc。系统默认的 `mq`、`fq`、`fq_codel`、`noqueue`、`pfifo_fast` 可直接替换，其中无法可靠删除的 `mq/noqueue` 使用 `tc qdisc replace` 原子安装 HTB。遇到外部 `tbf`、CAKE、HTB 等 QoS 时默认拒绝覆盖，并展示现有 qdisc/class/filter；输入 `FORCE <网卡>` 后才会强制接管。取消限速时外部规则会标注为“外部”，不会误报已删除；输入 `DELETE <网卡>` 后才会删除。接管或删除前会把文本与 JSON 诊断输出保存到 `/var/lib/vps-tools/tc-backups/`。支持 systemd、OpenRC 和 SysV 持久化。

限速状态保存在 `/var/lib/vps-tools/tc-fq.state`。网卡重建导致运行规则回到 `mq/fq` 时，更新脚本、应用 BBR 配置或重新进入工具会自动恢复，并刷新旧版持久化助手。界面会区分“未设置”和“已保存、未生效”；默认网卡名称变化时只提示人工确认，不会把旧配置静默迁移到新网卡。

> **依赖：** 需内核 `sch_htb` + `sch_fq` 模块（主流发行版默认含）；缺失时自动报错并清理 root qdisc，不会留半套规则。
> **OpenVZ：** 自动检测并提示，tc 通常被宿主机限制。

---

### 5. initcwnd 设置

| 档位 | 值 | 说明 |
|------|-----|------|
| 1 | 10 | 默认保守 |
| 2 | 50 | 跨国高延迟推荐 |
| 3 | 100 | 激进 |
| 4 | 自定义 | 1-1000 |

支持 IPv4、IPv6 和 `default dev eth0` 这类无网关路由，保留默认路由的 `metric`、`src`、`proto` 等属性，并支持 systemd、OpenRC 和 SysV 持久化。

> **LXC：** 自动检测，无独立网络命名空间权限时给出宿主机命令。

---

### 6 / 7. 备份与还原

首次调优会将运行参数保存为权限 `600` 的持久基线；每次应用前保存运行快照。所有待应用参数写入失败、回读不一致或持久化失败时自动恢复本次修改前参数。转发事务额外保存 default/各接口的 forwarding、受影响的 IPv4 redirects、IPv6 force_forwarding 与 RA，恢复后整体复核。旧配置若缺少真实基线，不会把当前调优值当成原值；已消失的旧参数或接口恢复项会提示后跳过，权限失败仍会取消事务。

使用 `flock` 内核锁防止同时写入（缺少时安装 `util-linux`）；INT/TERM/HUP 中断触发回滚，回滚失败时保留快照。强制终止/断电不保证参数自动恢复，但锁会随进程退出/重启自动释放。锁文件保留是正常状态，不能删除正在使用的锁文件。从 V3.12.6 升级若遗留的是 `.lock` **目录**，请先确认旧进程已结束，再手动 `rmdir /etc/sysctl.d/99-vps-bbr.conf.lock`；脚本不会擅自清除所有者不明的旧目录锁。

运行应用和持久化文件都先设置 `accept_ra=2` 再开启 IPv6 转发，避免清理出口的 RA 默认路由；兼容 `eth0.100` 等含点号的接口名。回滚混合接口转发状态时临时保护 RA，最后恢复其原值。

### TCP 增强与诊断

**BBR 诊断与对比（菜单 `8`）**

- 进入诊断只读取状态。检查时间戳、SACK、DSACK、窗口缩放、接收缓冲自动调整（建议均为 `1`）、`tcp_no_metrics_save`（`0`）和 `tcp_reordering`（`3`）。自定义值可能有意设置，请先核对用途。
- `1` 预览差异并确认，只接管可读且偏离建议的基础项。`2` 预览并恢复这些项的首次基线，退出管理。缺少基线时拒绝猜测。切换预设保留已确认的选择。
- `3` 记录调优前 60 秒，返回调优后再进入 `8 → 4`，在相近负载下采样 60 秒并左右对照。重选 `3` 会替换前一次记录，退出脚本即清空。采样不主动发流量。
- 对比 TCP 重传段数与发出段数之比、SYN 重传、超时、接收队列丢包、轮询预算耗尽、监听溢出和丢弃、主动与被动 TFO 成功率估算、conntrack 占用和可用内存变化。缺失、计数回退或分母为零显示 `--`。TCP 与 conntrack 取自当前网络命名空间，softnet 和内存可能反映宿主机负载。重传比例不能直接当作链路丢包率。

**可选参数**

- TCP 增强 `5` 可单独开启或关闭空闲后慢启动，或恢复首次基线。默认跟随系统，`4` 一键推荐不改此项。关闭可能增大空闲后突发流量。
- 智能向导和手动配置的代理场景保留 `net.core.netdev_max_backlog=16384` 默认值。落地机可试用 `8192`，线路落地机可试用 `4096`，中转机仍用 `16384`。每次应用落地场景时选择，回车使用常规档。较小的队列可能增加突发丢包，建议对比实测。监听和 SYN 队列上限仍为 `8192`。

**增强选项**

- 主菜单 `11` 提供 TFO、ECN + fallback、MTU 黑洞探测的独立启用、关闭和恢复首次基线入口；只修改所选参数，界面显示运行值及中文开关状态、推荐值、保存值及基线，操作项标明目标值。浏览或升级脚本不会自动修改这些参数。
- TCP 增强菜单 `4` 为一键推荐：同时设置 TFO=`3`、ECN=`1` + fallback=`1`、MTU=`1`；先列出每项当前值与目标值再确认，三项在同一事务内写入，任一参数不支持或写入失败都整体回滚。
- 预设默认只管理 MTU（`1`，按需探测）；TFO 与 ECN 默认保留系统策略，需在本菜单明确启用后才写入。明确启用 ECN 时成对设置 `tcp_ecn=1` 和 `tcp_ecn_fallback=1`，不支持任一项则取消。
- 偏好与 sysctl 原子保存于 `/etc/sysctl.d/99-vps-bbr.conf`，切换预设后保持。预设读取一致的配置快照，提交前发现并发更新就取消并提示重试，不覆盖另一操作刚保存的偏好。恢复原值会退出本工具管理；没有首次基线时拒绝猜测默认值。
- 本工具手动增强建议：TFO=`3`（客户端 + 服务端），ECN 主动启用时=`1`（入站 + 出站）并配合 fallback=`1`（异常回退），MTU=`1`（检测到黑洞后按需探测，不是关闭）。TFO、ECN 默认仍保留系统策略。
- “开启”表示内核配置允许，不代表每条连接已实际使用或一定提速。TFO 需要应用配合，ECN 需对端及链路兼容；取值含义见 [Linux 内核文档](https://kernel.org/doc/html/latest/networking/ip-sysctl.html)。
- 主菜单 `8` 的状态页只读显示：实际网卡队列、参数漂移、重复配置来源/行号，以及 TCP 重传/监听队列溢出和 softnet 累计计数；累计计数不是本次调优的增量。
- 默认 qdisc 不代表现有网卡已切换。应用预设后，若默认网卡仍是 `fq_codel` / `pfifo_fast` / `mq` 默认子队列，会提示立即切换为 `fq`；限速规则与外部 QoS 不受影响。fq 提供 pacing，其他队列下现代内核可使用 TCP 内部 pacing。

---

## 写入的 sysctl 参数

### 通用预设

```ini
# ── BBR 核心 ──
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr

# ── 缓冲区 ──
net.core.rmem_max / wmem_max
net.ipv4.tcp_rmem = 4096 131072 <上限>
net.ipv4.tcp_wmem = 4096 16384 <上限>
net.ipv4.tcp_notsent_lowat = 131072

# ── 连接质量 ──
net.ipv4.tcp_mtu_probing = 1                 # TFO / ECN 仅在 TCP 增强中明确启用后写入

# ── UDP 缓冲（QUIC / Hysteria2 / TUIC 代理）──
net.ipv4.udp_rmem_min = 16384
net.ipv4.udp_wmem_min = 16384
```

### 场景化预设额外参数

**中转机 / 落地机 / 线路落地机共有的代理并发参数：**

```ini
net.core.somaxconn = 8192
net.core.netdev_max_backlog = 16384  # 落地机可选 8192，线路落地机可选 4096
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.ip_local_port_range = 10000 65535   # 扩大出站端口，防中转高并发端口耗尽
net.ipv4.tcp_max_tw_buckets = 500000         # 容纳更多 TIME_WAIT
net.ipv4.ip_local_reserved_ports = <监听端口> # 当前监听的 ≥10000 端口，避免被出站连接占用（保留已有设置）
fs.file-max = 1048576                         # 仅当原值更低时写入，不会降低 systemd 设置的极大值
```

> **fd 上限提醒：** `fs.file-max` 仅系统总上限；单个代理进程的 fd 受 systemd `LimitNOFILE` 限制。应用场景预设后，脚本会自动检测常见代理 service（xray / sing-box / hysteria / tuic / v2ray / trojan / mihomo 等）的 `LimitNOFILE`，偏低时询问是否写入 `LimitNOFILE=1048576` 的 drop-in。

**用户确认路由/NAT 用途后才写入：**

```ini
net.ipv6.conf.default.accept_ra = 2
net.ipv6.conf.<出口网卡>.accept_ra = 2       # forwarding 下继续接收 SLAAC RA
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

**场景预设与「12 conntrack 调优」写入 conntrack：**

```ini
net.netfilter.nf_conntrack_max = 131072 / 262144 / 524288 / 1048576
net.netfilter.nf_conntrack_tcp_timeout_established = 7200
net.netfilter.nf_conntrack_tcp_timeout_time_wait = 30
```

`nf_conntrack_max` 按 `<1GB`、`1-2GB`、`2-4GB`、`≥4GB` 四档物理内存选择且只升不降，超时只缩不延长（内核默认 established 长达 5 天）。新内核在 1GB 及以下内存时默认上限只有约 内存MB×8（1GB ≈ 7680），防火墙 / NAT / 转发 / Docker 连接一多就会 `nf_conntrack: table full, dropping packet`。应用时 `modprobe nf_conntrack`，并写入 `/etc/modules-load.d/vps-tools-conntrack.conf` 开机预加载（否则开机时 sysctl 早于模块加载，`net.netfilter.*` 会被跳过），同时在 `/etc/modprobe.d/vps-tools-conntrack.conf` 按 `max / 4` 设置哈希桶。菜单 `12` 可单独调整这三项（只替换 conntrack 行、记录基线、可还原）；状态栏显示 conntrack 使用率，超过 90% 或上限偏小时提示。

---

## 安全机制

| 机制 | 说明 |
|------|------|
| 内核支持检测 | 应用前检测内核 ≥ 4.9、`tcp_bbr` 模块 |
| sysctl 权限检测 | 自动识别无特权容器并拦截 |
| 物理内存校验 | 自动/智能模式按实际物理内存计算，每连接缓冲上限为内存 1/16；手动超限需二次确认 |
| 保守 TCP 默认值 | 每连接接收默认 128KB、发送默认 16KB；`tcp_mem` 等全局内存策略交还内核 |
| 事务应用 | 所有待应用参数逐项及最终回读验证，失败时回滚；内核不存在的可选参数注释跳过，明确选择的增强参数必须完整支持 |
| 基线恢复 | 场景残留和旧版激进参数恢复首次调优前值，不写危险的猜测默认值 |
| tc 所有权 | 默认不覆盖或删除第三方 qdisc；接管需 `FORCE <网卡>`，删除需 `DELETE <网卡>`，操作前保存快照 |
| 内核转发 | 场景预设默认不修改；路由/NAT 用途需用户明确启用 |
| IPv6 RA | 启用 forwarding 时同时设置 `default` 与当前出口 `accept_ra=2` |
| conntrack 模块 | 场景预设或 conntrack 调优时 modprobe 并开机预加载，容量按内存分档，只升不降 |
| 自动备份 | 每次应用保存运行快照，可一键还原 |

---

## 兼容性

| 环境 | 支持 |
|------|------|
| Debian / Ubuntu / CentOS / Rocky | ✓ 完整 |
| Alpine Linux | ✓ 需 `apk add bash`（非 bash 自动切换 / fail-fast 提示） |
| OpenWrt | △ sysctl 调优可用；tc/initcwnd 暂无 procd 持久化 |
| 服务管理 | ✓ systemd / OpenRC / SysV |
| LXC 容器 | ⚠ sysctl/initcwnd 受限，自动提示 |
| OpenVZ 容器 | ⚠ tc 限速受限，自动提示 |
| 无特权容器 | ⚠ sysctl 写入被拒，自动检测 |

---

## 实战示例

**sing-box 中转机（2GB 内存）：**
```
智能向导 → 4) 中转机
→ 选择启用内核转发，写入 40MB 缓冲 + 转发 + 按实际内存分档的 conntrack（开机预加载）
```

**跨境落地机（8GB 内存 + 10Gbps）：**
```
自动配置 → 16GB+ → 200ms 以上 → 10G
→ 按 2 × BDP 计算得到 512MB 上限（内存 1/16 封顶）；用户态代理选择不启用内核转发
```

**CN2 GIA 线路落地（1GB 内存）：**
```
智能向导 → 6) 线路落地机
→ 16MB 缓冲（1Gbps / 60ms 的 2 × BDP）；仅路由/NAT 时启用转发
配合 initcwnd 50
```

---

## 关键文件路径

| 文件 | 说明 |
|------|------|
| `/etc/sysctl.d/99-vps-bbr.conf` | sysctl 调优配置 |
| `/etc/sysctl.d/99-vps-bbr.conf.bak.*` | 历史备份 |
| `/var/lib/vps-tools/bbr-sysctl-baseline.conf` | 首次调优前 sysctl 运行基线（600） |
| `/var/lib/vps-tools/tc-fq.state` | 本工具 tc 规则所有权和速率状态（600） |
| `/var/lib/vps-tools/tc-backups/` | 接管或删除外部 qdisc 前的文本与 JSON 诊断快照（目录 700、文件 600） |
| `/etc/systemd/system/tc-fq.service` | tc 限速自启 |
| `/etc/systemd/system/initcwnd.service` | initcwnd 自启 |
| `/etc/init.d/tc-fq` / `initcwnd` | OpenRC / SysV 自启脚本 |

---

## 常用查看命令

```bash
sysctl net.ipv4.tcp_congestion_control          # 当前算法
sysctl net.ipv4.tcp_available_congestion_control # 可用算法
sysctl net.core.rmem_max net.core.wmem_max       # 缓冲区
lsmod | grep tcp_bbr                              # 模块
cat /etc/sysctl.d/99-vps-bbr.conf                 # 当前配置

# 中转机查看 conntrack
sysctl net.netfilter.nf_conntrack_max
cat /proc/sys/net/netfilter/nf_conntrack_count    # 当前连接数
```

如果 `tcp_available_congestion_control` 没有 `bbr`，需换内核：

```bash
# Debian/Ubuntu
apt install linux-image-amd64 && reboot
# Alpine
apk add linux-lts && reboot
```

---

## 上游同步与验证

BBR 核心逻辑由 `SSH-Hardening/src/modules/bbr.sh` 维护，本仓库只保留独立运行包装层。固定上游提交和模块哈希记录在 `UPSTREAM.env`。

```bash
scripts/sync-from-upstream.sh ../SSH-Hardening
bash -n bbr-tune.sh
shellcheck --severity=warning -x bbr-tune.sh scripts/sync-from-upstream.sh tests/smoke.sh
scripts/sync-from-upstream.sh --check ../SSH-Hardening
tests/smoke.sh
```

完整维护规则见 [SYNC_BBR.md](SYNC_BBR.md)。主仓 BBR 发生行为修改时，两个仓库应在同一批工作中分别提交并推送。

---

## 开源地址

```
https://github.com/chnnic/BBR-tune
```

完整 VPS 开荒脚本（含本工具及更多功能）：

```
https://github.com/chnnic/SSH-Hardening
```

---

## 版本沿革

| 版本 | 主要变更 |
|------|---------|
| **同步 V3.13.20** | BBR 诊断新增七项 TCP 基础检查、按差异修复与基线恢复、两段 60 秒采样对比。空闲慢启动可单独设置，落地和线路落地可选接收队列档位，保留原有默认值。 |
| **同步 V3.13.11** | 修复 conntrack 表满丢包：新增菜单「12 conntrack 调优」，按内存调大上限（1GB → 131072，只升不降）、established 超时 2 小时、time_wait 30 秒（只缩不延长），写入 BBR 配置并记录基线、开机预加载；落地 / 线路落地 / 未开转发的中转预设也会调整，默认预设在 conntrack 已加载时调整；状态栏显示 conntrack 使用率并在接近满载时警告。主仓同步发布 V3.13.11 离线包 |
| **同步 V3.13.5** | 审计修复：还原不含转发参数的旧备份时保留当前转发 / RA；重跑预设一路回车不再从持久化中删掉转发设置；还原需要改转发 / RA 时单独确认；内核默认为空的保留端口备份可正常还原；mq 网卡切换 fq 只替换内核默认子队列，不碰 ingress/clsact 和外部 tbf/htb；回滚期间屏蔽信号；缺少基线的旧参数标记为原值未知，不再补采调优值；旧安装写入的 fs.file-max 继续持久化；限速自动对账不强制覆盖新出现的外部队列；LimitNOFILE drop-in 原子写入独立文件。主仓同步发布 V3.13.5 离线包 |
| **同步 V3.13.2** | TCP 增强新增“一键推荐”：TFO=3、ECN=1 + fallback=1、MTU=1 同一事务写入，先显示当前值与目标值并确认，任一项不支持则整体回滚。主仓同步发布 V3.13.2 离线包 |
| **同步 V3.13.1** | 修复场景预设在监听端口含连续端口时整次失败（保留端口按内核回读格式合并区间）；`fs.file-max` 原值更大时自动恢复；“不再管理的场景参数”提示显示当前值与原值；swappiness 仅在应用成功后才移交。主仓同步发布 V3.13.1 离线包 |
| **同步 V3.13.0** | 预设内容重整：缓冲改为 min(2×BDP, 内存/16)，预设按典型带宽/RTT 估算；`tcp_notsent_lowat` 统一 128KB；TFO 默认跟随系统；不再管理 `vm.swappiness`（旧值移交 sysctl.conf）；`fs.file-max` 只升不降；场景预设保留监听中的高位端口；conntrack 开机预加载并设置哈希桶；应用后可切换默认网卡为 fq。修复：还原备份前确认转发 / RA 改动；initcwnd 支持 IPv6 RA 路由；带 maxrate 的 root fq 识别为外部限速；换默认网卡后清理旧网卡限速；强制删除沿用检测到的网卡。主仓同步发布 V3.13.0 离线包 |
| **同步 V3.12.10** | 补齐深层菜单 0/00 和 EOF 处理，修复 BBR 自动/手动向导返回层级，取消多余的返回停顿；同步不依赖 Python 的 UTF-8 宽度计算和导航回归测试；主仓同步发布同版本离线包 |
| **同步 V3.12.9** | TCP 增强显示中文开关状态、推荐值和操作目标值，明确按需探测及协商条件；仅改显示，不改现有参数；增加只读显示及菜单回归测试 |
| **同步 V3.12.7** | 修复 IPv6 RA/转发顺序、接口状态回滚、异常终止遗留锁、消失的旧参数恢复和预设并发覆盖；同步 33 组隔离回归场景，主仓另有真实 Linux 网络命名空间测试 |
| **同步 V3.12.6** | 新增 TCP 增强独立开关及跨预设偏好；全参数验证、失败与中断回滚；扩展实际队列、配置漂移/来源和网络累计计数诊断；同步主仓增强回归测试 |
| **同步 V3.12.1** | 修复 BBR 主界面将已生效的本工具 tc 限速误报为“已保存，未生效”：确认 HTB root、`class 1:10` 与 `fq 100:` 拓扑后读取实际 `rate/maxrate`，并在进入主界面时尝试恢复确实丢失的已保存规则 |
| **同步 V3.11.6** | 修复更新或网卡重建后 tc 运行规则丢失却显示“未设置”：识别已保存但未生效的状态，更新完成、应用 BBR 配置及启动工具时自动恢复并升级旧版持久化助手；默认网卡变化时拒绝静默迁移 |
| **同步 V3.11.5** | 自动/智能配置按实际物理内存计算并将缓冲上限收紧至 25%，TCP 每连接默认缓冲恢复保守值；停止覆盖 `tcp_mem`、`min_free_kbytes` 及过时/高风险全局参数；场景转发改为按需确认，IPv6 RA 覆盖默认与当前出口，conntrack 按内存分档，并对 BBR 与 `fq` 执行写后回读和失败回滚 |
| **同步 V3.11.4** | 修复默认 `mq` 不能通过 `tc qdisc del` 删除导致限速应用及重启恢复失败，改用 `replace` 原子安装 HTB；外部限速会明确标注，输入 `DELETE <网卡>` 后可保存快照并删除 |
| **同步 V3.11.3** | tc 限速支持显式强制接管外部 `tbf` / CAKE / HTB：默认拒绝覆盖并展示拓扑，输入 `FORCE <网卡>` 后保存诊断快照、替换 root qdisc，并持久化重启后的接管授权 |
| **同步 V3.9.48** | 修复旧版生成的 `htb 1:` + `fq 100:` 限速因缺少状态文件被误判为外部 QoS；完整验证 tc 拓扑与本工具持久化标记后可安全修改或立即取消，第三方规则仍拒绝覆盖 |
| **同步 V3.9.45** | 修复场景恢复危险默认值、智能向导预检和失败误报；增加事务回滚、IPv6 RA 保护、tc 规则所有权、跨 init 持久化、IPv4/IPv6 无网关 initcwnd 路由解析，并修正 BDP 与 4GB 推荐逻辑 |
| **同步 V3.6.4** | 服务管理统一使用 `systemd_available` 检测，减少 cron / 容器环境下的 systemd 误判 |
| **同步 V3.6.3** | 新增脚本更新模块；新增 `bbr` 快捷键安装/刷新功能 |
| **同步 V3.6.2** | BBR 模块增强：sysctl 权限探测不再改变 TCP 参数；tc 限速服务运行时动态识别 `tc` 路径和默认网卡；不支持的 sysctl 参数会在持久化文件中注释；Alpine 内核包安装改为确认后执行；新增 BBR 诊断入口 |
| **同步 V3.6.1** | 修复 `initcwnd` 在无网关默认路由环境下设置失败 |
| **同步 V3.5.8** | 修复独立版缺失 4 个辅助函数（`ensure_conntrack_module` / `svc_daemon_reload` / `svc_enable` / `svc_disable`），独立运行限速 / 场景预设 / initcwnd 不再中断 |
| **同步 V3.5.6** | 新增 UDP 缓冲（QUIC/Hysteria2/TUIC）；场景预设加端口范围 + tw_buckets + file-max 防端口/fd 耗尽；应用后检测代理 service LimitNOFILE 并询问写 drop-in |
| **同步 V3.5.5** | 限速改 htb 整形 + fq pacing（多队列网卡保留 BBR pacing）；burst 随速率缩放；切换预设复位残留场景键；新增 32MB 缓冲档；修 BDP 双截断；line_landing ADV_WIN 1→2；加 bash 解释器守卫 |
| V3.5.2 | 手动配置加场景选择前置层（中转/落地/线路落地各自调优） |
| V3.5.1 | 场景预设注入转发 + conntrack 参数，自动 modprobe |
| V3.5.0 | 新增 3 个场景化预设（中转/落地/线路落地） |
| V3.4.1 | sysctl 参数精简到 15 个核心，按功能分组 |
| V3.2.5 | 支持万兆 / 4G+ 内存（256/512/1024MB 缓冲） |
| V3.2.0 | sysctl 逐行写入，跳过 Alpine 不支持的参数 |
| V3.1.6 | Alpine ash 兼容 |
| V3.0.0 | 整合 BBR 智能向导 + 三通用预设 |
