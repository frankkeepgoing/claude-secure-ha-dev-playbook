# Claude 高可用安全开发环境部署手册（AI 可直接执行版）

> 本手册目标：在 Windows 宿主机上，用 **本地 Ubuntu 虚拟机 + 机场订阅自动故障转移（第一跳） + 美国原生独享静态 ISP 代理（第二跳）**，部署一套 **稳定、不泄漏真实 IP、物理隔离** 的个人 Claude（Web / Desktop / Claude Code）环境。按 `第三章 Step 1 → Step 6` 顺序执行，部署末尾跑 `第四章` 的一键验收脚本确认全绿即可投入使用。文末 `第五章` 是事故复盘，记录这套防护为什么长这样、堵了哪些坑，有兴趣再看。

> [!IMPORTANT]
> **给执行者（含 AI 代理）的硬性约束**：以下任意一项都不可删除，删一项就开一个泄漏面——
> `NETWORK,udp,REJECT`（封 QUIC/WebRTC 直连）、`systemd-networkd` 路由保护、`Netplan + ip6tables` 禁 IPv6、私网 `53` DNS 封锁、`8001` 直连回落封锁、`iptables OUTPUT 默认 DROP` 铁门、mihomo 最小权限沙箱。

---

## 一、整体架构与设计目标

```mermaid
flowchart LR
    subgraph Host["Windows 宿主机 (日常网络自由切换 / 物理隔离)"]
        VSC["VS Code (Remote-SSH :22)"]
        RDP["远程桌面 mstsc (:3389)"]
    end

    subgraph VM["Ubuntu LTS 虚拟机 (192.168.86.x NAT 安全隔离舱)"]
        Apps["Claude Code / Claude Desktop / Chrome"]
        TUN["mihomo 虚拟网卡 (Meta TUN + Fake-IP)"]
        FW["五重防漏锁 (禁IPv6 + 禁UDP直连 + OUTPUT默认DROP铁门 + 最小权限沙箱)"]
    end

    subgraph Chain["链式代理链路 (Proxy Chain)"]
        Hop1["第一跳: JMS-Auto\n(VLESS/Reality 自动订阅测速组)"]
        Hop2["第二跳: Oxylabs Dedicated ISP\n(美国弗吉尼亚 Cox AS22773 固定出口)"]
    end

    Target["Anthropic / claude.ai\n(唯一可见恒定美东原生 IP)"]

    VSC -->|"局域网直连"| Apps
    RDP -->|"局域网直连"| Apps
    Apps --> TUN
    TUN --> FW
    FW -->|"加密过墙 + 自动切活节点"| Hop1
    Hop1 -->|"海外高速转发 (SOCKS5)"| Hop2
    Hop2 -->|"TCP 443 唯一出口"| Target
```

### 核心解决的 4 大目标
1. **本机资产物理隔离**：`Claude Code` 具备读写文件与执行 Shell 的权限。将其关进独立 Ubuntu 虚拟机（不挂载宿主机 C/D 盘，仅通过 VS Code 拖拽单项目文件），宿主机个人隐私与核心资产 100% 物理隔绝。
2. **宿主机网络彻底解耦**：虚拟机内部独立运行 `mihomo` 系统服务，24 小时死锁美国静态 ISP 出口；Windows 宿主机关梯子、切节点、用国内软件完全互不干扰。
3. **前置被墙自动无感切换**：通过 `proxy-providers` + `url-test` 自动拉取机场订阅并剔除被封节点，第一跳随便换，第二跳美国静态 IP 纹丝不动。
4. **物理级 Fail-Closed（断网不漏 IP）**：任何节点全挂、`mihomo` 重启、规则被误清，或浏览器发起非常规协议（QUIC/IPv6/WebRTC）时，**默认策略 DROP 让系统宁可连接报错，绝不向国内物理网卡漏出 1 个字节**。

---

## 二、网络与支付选型规范（前置避坑）

### 1. 两跳分工原则（缺一不可）
| 层级 | 选型方案 | 核心作用 | 常见坑点与规避 |
| :--- | :--- | :--- | :--- |
| **第一跳（前置）** | **JustMySocks**（VLESS + Reality 订阅） | 提供抗封锁加密隧道与中美低延迟传输（CN2 GIA / 软银） | 属于万人共享机房 IP（`IT7 Networks`），**严禁直连 Claude**；单节点偶发被封，必须用订阅自动测速组而非写死单 IP。 |
| **第二跳（落地）** | **Oxylabs**（`专用 ISP 代理 / Dedicated ISP`） | 提供 1 人独享、固定不变的美国本土宽带运营商出口 IP | 必须选 **按专用 IP 付费（Dedicated）**，严禁选动态住宅或半专用共享；协议为明文 SOCKS5，国内不可直连，必须挂在第一跳之后。 |

### 2. 美国静态 ISP 选型与验货硬指标
* **地区与 ASN 优选**：选 **美国（US）** 本土居民宽带商，优先 **`Cox (AS22773)`**、`Comcast (AS7922)`、`Charter (AS20115)`、`Frontier (AS5650)`。
  * **避坑**：避开 `GTT (AS3257)`、`Lumen (AS3356/AS10753)` 等骨干传输商；避开日本区常见的"美国 ARIN 段广播 IP"。
* **到手 4 步验货标准**：
  1. `https://ipinfo.io`：国家为 `US`，ASN 为目标本土宽带商，无 `vpn/proxy/hosting` 标记。
  2. `https://scamalytics.com/ip`：`Fraud Score` 欺诈分接近 **`0`**（无外部黑名单）。
  3. `https://ping0.cc`：绿标 **「原生 IP」**，共享人数 `1 - 10 (极好)`。
  4. `https://browserleaks.com/webrtc` 与 `/dns`：无本机真实 IP 泄漏、无国内运营商 DNS。
* **计费与续费提醒**：
  * Oxylabs 免费版含 **\$5 欢迎赠金（无过期时间）**，开 1 个专用 ISP 每天固定扣 **\$0.11**（无限流量，不按 GB 计费），可免费使用约 45 天；**务必在余额耗尽前 3–4 天**升级至入门版（\$15/月保底消费池，当月未用完额度月底清零）或平滑切换至其他美东原生独享 ISP，防止停机导致原 IP 被回收。

### 3. 支付订阅避坑（绕开 Oxylabs 金融网关屏蔽）
* **现象**：Oxylabs 等欧美合规代理商默认在服务端屏蔽 `stripe.com`、PayPal 及银行域名，网页端升级 Claude Pro 会报 `Failed to load the payment form`。
* **标准解法**：**严禁为了加载 Stripe 临时切回机场机房 IP 绑虚拟卡**。正确路径是在 **iPhone** 上用 Shadowrocket 配置完全相同的链式代理（`Socks5` 填 Oxylabs，`代理通过` 选 JMS 活节点，注意小火箭中 Oxylabs 用户名通常需加 `user-` 前缀），确认 `ipinfo.io` 一致后，通过 **干净美区 Apple ID + 正规美区 Apple Gift Card 余额** 在 iOS Claude App 内完成 **App Store 内购（IAP）**，全平台（Web / Desktop / Claude Code）即时同步 Pro 权益。

---

## 三、Ubuntu 虚拟机全套标准配置（SOP）

### Step 1：创建虚拟机（VMware Workstation）
* **镜像**：`Ubuntu 24.04 / 26.04 LTS Server (amd64)`
* **硬件规格**：`4 vCPU` / `8 GB RAM` / `60–80 GB 动态磁盘`
* **网络模式**：`NAT 模式`（例如获取内网地址 `192.168.86.149`）
* **安装必勾**：在 `SSH Setup` 步骤勾选 **`[X] Install OpenSSH server`**。

---

### Step 2：系统时区、禁用 IPv6 与修复 `systemd-networkd` 删路由 Bug

> [!CAUTION]
> **关键底层坑**：Ubuntu Server 默认使用 `systemd-networkd`，其默认配置 `ManageForeignRoutingPolicyRules=yes` 会在每次重启或 DHCP 续租时**自动清空 `mihomo` 创建的全局 TUN 策略路由（`ip rule`）**，导致浏览器直接走物理网卡漏出国内真实 IP！必须先写配置禁用该行为。

```bash
# 1. 时区对齐美东（与弗吉尼亚美东 IP 一致，降低风控画像异常分）
sudo timedatectl set-timezone America/New_York

# 2. 从 Ubuntu Server 的 Netplan 源头永久关闭 ens33 的一切 IPv6，并禁用 VMware 网关 DNS、强制系统解析走 TUN Fake-IP
sudo tee /etc/netplan/99-no-ipv6.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
      dhcp4-overrides:
        use-dns: false
      nameservers:
        addresses: [1.1.1.1]
      dhcp6: false
      accept-ra: false
      link-local: []
EOF
sudo chmod 600 /etc/netplan/99-no-ipv6.yaml

# 3. 禁止 systemd-networkd 删除 mihomo 的 TUN 策略路由与路由表
sudo mkdir -p /etc/systemd/networkd.conf.d
sudo tee /etc/systemd/networkd.conf.d/mihomo-tun.conf > /dev/null <<'EOF'
[Network]
ManageForeignRoutingPolicyRules=no
ManageForeignRoutes=no
ManageForeignNextHops=no
EOF
sudo netplan apply
sudo systemctl restart systemd-networkd
sudo systemctl restart systemd-resolved
```

---

### Step 3：安装 `mihomo` 并写入防漏链式自动订阅配置

```bash
sudo apt update && sudo apt install -y curl jq gzip nano
TAG=$(curl -s https://api.github.com/repos/MetaCubeX/mihomo/releases/latest | jq -r .tag_name)
curl -L -o mihomo.gz "https://github.com/MetaCubeX/mihomo/releases/download/${TAG}/mihomo-linux-amd64-compatible-${TAG}.gz"
gunzip -f mihomo.gz
chmod +x mihomo
sudo mv mihomo /usr/local/bin/mihomo
mihomo -v
```

创建配置文件 `/etc/mihomo/config.yaml`（替换 `<JMS_SUBSCRIPTION_URL>`、`<OXYLABS_USERNAME>`、`<OXYLABS_PASSWORD>`）：

```bash
sudo mkdir -p /etc/mihomo
sudo tee /etc/mihomo/config.yaml > /dev/null <<'EOF'
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false

dns:
  enable: true
  ipv6: false
  listen: 0.0.0.0:1053
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  direct-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  proxy-server-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver:
    - https://1.1.1.1/dns-query
    - https://8.8.8.8/dns-query

tun:
  enable: true
  device: Meta
  stack: system
  dns-hijack:
    - any:53
    - tcp://any:53
  auto-route: true
  auto-detect-interface: true
  route-exclude-address:
    - 192.168.0.0/16
    - 10.0.0.0/8
    - 172.16.0.0/12

proxy-providers:
  jms:
    type: http
    url: "<JMS_SUBSCRIPTION_URL>"
    path: ./providers/jms.yaml
    interval: 1800
    proxy: DIRECT
    health-check:
      enable: true
      url: https://www.gstatic.com/generate_204
      interval: 120
      lazy: false

proxy-groups:
  - name: "JMS-Auto"
    type: url-test
    use:
      - jms
    url: https://www.gstatic.com/generate_204
    interval: 120
    tolerance: 50

proxies:
  - name: "Oxylabs-US-Cox"
    type: socks5
    server: "disp.oxylabs.io"
    port: 8001
    username: "<OXYLABS_USERNAME>"
    password: "<OXYLABS_PASSWORD>"
    udp: false
    dialer-proxy: "JMS-Auto"

rules:
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  # 致命防漏关键行：Oxylabs 为 udp: false，必须在此显式 REJECT 所有公网 UDP（含 Chrome QUIC 443），否则会穿透 MATCH 回退为 DIRECT！
  - NETWORK,udp,REJECT
  - MATCH,Oxylabs-US-Cox
EOF
```

> [!NOTE]
> **Oxylabs 用户名格式说明**：在部分客户端（如 cURL / Shadowrocket）中用户名需写为 `user-disp_xxxxxx`，而在 `mihomo` SOCKS5 中请以重启后 `curl -s https://ipinfo.io` 能否正常返回目标美国 IP 为准（若报 407 鉴权错误则加上 `user-` 前缀）。端口 `8001` 对应列表第 1 个固定静态 IP（`8000` 为轮换端口，勿用）。
>
> **冷启动可达性**：`proxy-providers.jms.proxy: DIRECT` 表示订阅从国内直连拉取。请确认 `<JMS_SUBSCRIPTION_URL>` 用的是**国内可达、未被墙**的订阅域名（JMS 一般提供），否则首次无缓存时拉不到节点、整链起不来（此时为 fail-closed，不泄漏但不可用）。首次成功后依赖 `./providers/jms.yaml` 缓存续航。

---

### Step 4：配置最小权限 `systemd` 沙箱 + 内核 `iptables` 默认 DROP 断网铁门（Kill Switch）

通过专属系统组 `proxy_out`（确认普通登录用户不在该组内）标记 `mihomo` 进程，在内核 `OUTPUT`/`FORWARD` 链拦截一切非 `mihomo`、非 `Meta` 隧道发出的公网包，并把默认策略锁为 `DROP`——即便 `mihomo` 被停止、崩溃、网卡改名、订阅全空触发 `COMPATIBLE` 回落，**甚至 iptables 规则被误 flush**，也绝不可能直连漏出国内 IP 或明文代理账密，同时保障局域网 SSH/RDP 永不中断。

#### 4.1 创建放行组 + 最小权限沙箱化 mihomo 服务

```bash
# 创建专属放行组
sudo groupadd -f proxy_out
# 让 mihomo（以 Group=proxy_out 运行）能写 providers 缓存目录
sudo chown -R root:proxy_out /etc/mihomo

# 最小权限 systemd 服务：只授三项必需网络能力 + 全套沙箱约束
sudo tee /etc/systemd/system/mihomo.service > /dev/null <<'EOF'
[Unit]
Description=mihomo Daemon
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
Group=proxy_out
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_RAW CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_RAW CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/etc/mihomo
ProtectKernelModules=true
ProtectControlGroups=true
RestrictAddressFamilies=AF_INET AF_INET6 AF_NETLINK AF_UNIX AF_PACKET
Restart=always
ExecStart=/usr/local/bin/mihomo -d /etc/mihomo

[Install]
WantedBy=multi-user.target
EOF

sudo mihomo -t -d /etc/mihomo
sudo systemctl daemon-reload
sudo systemctl enable --now mihomo
sleep 5

# 确保 VMware Tools 从宿主同步时间：已去掉 CAP_SYS_TIME 且 NTP 被铁门挡死，
# 时钟漂移会导致第一跳 Reality 时间戳校验失败（表现为节点全红），必须靠 vmtools 对时
sudo vmware-toolbox-cmd timesync enable >/dev/null 2>&1 || true
```

> [!NOTE]
> **为什么只给三项能力**：mihomo 建 TUN、发原始包、绑低端口只需 `CAP_NET_ADMIN / CAP_NET_RAW / CAP_NET_BIND_SERVICE`。原先多授的 `CAP_SYS_PTRACE`（可注入其他进程）、`CAP_DAC_READ_SEARCH`/`CAP_DAC_OVERRIDE`（可越权读任意文件）在这个能读写项目文件的环境里是多余的提权面，一律去除。`ProtectSystem=strict` 后 `/etc`、`/usr` 只读，仅 `ReadWritePaths=/etc/mihomo` 放开用于写 providers 缓存。

#### 4.2 内核级防直连铁门（不依赖物理网卡名；末尾锁 DROP 实现 flush 安全）

```bash
sudo DEBIAN_FRONTEND=noninteractive apt install -y iptables-persistent

# 加规则期间先保持 OUTPUT ACCEPT，避免当前 SSH 会话在规则就位前被切断
sudo iptables -F OUTPUT
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
sudo iptables -A OUTPUT -o lo -j ACCEPT
sudo iptables -A OUTPUT -o Meta -j ACCEPT
# 封死经私网网关的明文 DNS 侧漏（强制 DNS 走 Meta TUN Fake-IP）
sudo iptables -A OUTPUT -d 192.168.0.0/16 -p udp --dport 53 -j REJECT
sudo iptables -A OUTPUT -d 192.168.0.0/16 -p tcp --dport 53 -j REJECT
sudo iptables -A OUTPUT -d 192.168.0.0/16 -j ACCEPT
sudo iptables -A OUTPUT -d 10.0.0.0/8 -j ACCEPT
sudo iptables -A OUTPUT -d 172.16.0.0/12 -j ACCEPT
# DHCP 仅放行广播（续租单播命中上面的私网 ACCEPT）
sudo iptables -A OUTPUT -d 255.255.255.255 -p udp --dport 67 -j ACCEPT
# 封死 COMPATIBLE 回落时对 oxylabs:8001 的明文直连（正常时 8001 封装在第一跳 443 隧道内不受影响）
sudo iptables -A OUTPUT -p tcp --dport 8001 -j REJECT
# 唯一出口：仅 mihomo（proxy_out 组）可向公网发包
sudo iptables -A OUTPUT -m owner --gid-owner proxy_out -j ACCEPT
sudo iptables -A OUTPUT -j REJECT

# IPv6 彻底封死一切非回环出站与转发
sudo ip6tables -F OUTPUT
sudo ip6tables -P FORWARD DROP
sudo ip6tables -A OUTPUT -o lo -j ACCEPT
sudo ip6tables -A OUTPUT -j REJECT

# 放行规则已全部就位，最后把默认策略锁为 DROP：
# 此后即便有人误运行 iptables -F（只清规则不清策略），默认 DROP 仍让系统 fail-closed 而非裸奔
sudo iptables -P OUTPUT DROP
sudo ip6tables -P OUTPUT DROP

sudo netfilter-persistent save
```

#### 4.3 即时自检 P0 加固结果

```bash
systemctl is-active --quiet mihomo && echo "✅ [P0-2] mihomo 最小权限沙箱启动成功" || echo "❌ mihomo 启动异常"
systemctl show mihomo -p ProtectHome -p CapabilityBoundingSet
sudo iptables -S OUTPUT  | grep -q "^-P OUTPUT DROP" && echo "✅ [P0-1] IPv4 OUTPUT 已锁为默认 DROP"
sudo ip6tables -S OUTPUT | grep -q "^-P OUTPUT DROP" && echo "✅ [P0-1] IPv6 OUTPUT 已锁为默认 DROP"
curl -s --max-time 8 https://ipinfo.io | jq '{ip, org, country}'
```

> [!NOTE]
> **放行规则与 DROP 策略的先后**：必须先把 `-o lo`、`-o Meta`、私网 ACCEPT、`--gid-owner proxy_out` 全部加完，最后再切 `-P OUTPUT DROP`；否则正在跑脚本的 SSH 会话会在中途被切断。`netfilter-persistent save` 会把策略（`:OUTPUT DROP`）一并持久化，重启后默认即 DROP。

---

### Step 5：安装 Claude Code 与 `cc` 启动前出口 IP 双重校验脚本

将 `<EXPECTED_US_IP>` 替换为你的固定美国 ISP IP（例如示例地址 `198.51.100.25`）：

```bash
# 1. 安装官方 Linux 原生版 Claude Code
curl -fsSL https://claude.ai/install.sh | bash

# 2. 写入 cc 启动前强校验函数（出口不匹配时直接红字阻断启动）
cat <<'EOF' >> ~/.bashrc

export PATH="$HOME/.local/bin:$PATH"
cc() {
  local expected_ip="<EXPECTED_US_IP>"
  local ip
  ip=$(curl -s --max-time 5 https://api.ipify.org)
  if [ "$ip" != "$expected_ip" ]; then
    echo -e "\033[31m[已拦截] 当前出口 IP 为 '$ip'，不等于预期固定 IP ($expected_ip)！\033[0m"
    return 1
  fi
  echo -e "\033[32m[通过] 出口 IP 校验正常: $ip\033[0m"
  claude "$@"
}
EOF
source ~/.bashrc
```

---

### Step 6：轻量桌面、远程桌面（`mstsc`）、Chrome、中文输入法与 Claude Desktop（可选 GUI 全家桶）

```bash
# 1. 轻量 XFCE 桌面 + 高分屏现代终端 + VMware 增强工具 + 中文字体 + 钥匙环（保存登录态） + xrdp 远程桌面
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt install -y \
  xfce4 xfce4-terminal lightdm open-vm-tools-desktop \
  fonts-noto-cjk gnome-keyring xrdp
sudo update-alternatives --set x-terminal-emulator /usr/bin/xfce4-terminal.wrapper
sudo systemctl enable --now xrdp

# 2. 安装官方正版 Google Chrome
curl -L -o /tmp/google-chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y /tmp/google-chrome.deb
rm -f /tmp/google-chrome.deb

# 3.（推荐）从源头关闭 Chrome 的 QUIC 与 WebRTC 非代理 UDP：
#    NETWORK,udp,REJECT 已兜底，但从源头禁可省去每次"先试 QUIC 再被拒再回退 TCP"的首连延迟，并杜绝 WebRTC ICE 候选暴露
sudo mkdir -p /etc/opt/chrome/policies/managed
sudo tee /etc/opt/chrome/policies/managed/hardening.json > /dev/null <<'EOF'
{
  "QuicAllowed": false,
  "WebRtcIPHandling": "disable_non_proxied_udp",
  "BuiltInDnsClientEnabled": false
}
EOF

# 4. 安装 Fcitx5 中文拼音输入法（保持英文系统 Locale 不变，Ctrl+Space 切换中英文）
sudo apt install -y fcitx5 fcitx5-chinese-addons fcitx5-frontend-gtk3 fcitx5-config-qt im-config
im-config -n fcitx5

mkdir -p ~/.config/fcitx5
cat <<'EOF' > ~/.config/fcitx5/profile
[Groups/0]
Name=Default
Default Layout=us
DefaultIM=pinyin

[Groups/0/Items/0]
Name=keyboard-us
Layout=

[Groups/0/Items/1]
Name=pinyin
Layout=

[GroupOrder]
0=Default
EOF

cat <<'EOF' > ~/.xsession
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
export SDL_IM_MODULE=fcitx
fcitx5 -d &
exec xfce4-session
EOF
chmod +x ~/.xsession
```

* **日常操作黄金分工**：
  * **写代码 / 传文件 / 跑 `cc`**：在 Windows 用 **VS Code `Remote - SSH`** 连入虚拟机，单文件/项目直接拖拽进左侧文件栏（**切勿在 `mstsc` 中映射挂载整个宿主机 C/D 盘**，以维持严格物理隔离）。
  * **图形浏览器 / `claude-desktop`**：在 Windows 按 `Win + R` 运行 `mstsc` 连接虚拟机 IP（注意：VMware 本机控制台窗口需保持未登录桌面状态，避免同一用户 Xorg 会话冲突）。

---

### （可选）Step 7：GUI 端出口 IP 漂移告警

`cc` 守卫只在启动 Claude Code 时查一次出口，Chrome / Desktop 全程无监控。若 Oxylabs 欠费 IP 被回收或 url-test 异常导致出口静默改变，GUI 端不会察觉。加一个每 5 分钟自检、漂移即弹桌面通知的 timer：

```bash
sudo tee /usr/local/bin/exit-ip-watch.sh > /dev/null <<'EOF'
#!/bin/bash
EXPECTED="<EXPECTED_US_IP>"
IP=$(curl -s --max-time 8 https://api.ipify.org)
if [ "$IP" != "$EXPECTED" ]; then
  logger -t exit-ip-watch "DRIFT: got '$IP' expected '$EXPECTED'"
  for d in /run/user/*; do u=$(basename "$d");
    sudo -u "#$u" DISPLAY=:0 DBUS_SESSION_BUS_ADDRESS="unix:path=$d/bus" \
      notify-send -u critical "出口IP漂移" "当前 $IP ≠ 预期 $EXPECTED，立即停用浏览器" 2>/dev/null
  done
fi
EOF
sudo chmod +x /usr/local/bin/exit-ip-watch.sh

sudo tee /etc/systemd/system/exit-ip-watch.timer > /dev/null <<'EOF'
[Unit]
Description=Exit IP drift watch
[Timer]
OnBootSec=2min
OnUnitActiveSec=5min
[Install]
WantedBy=timers.target
EOF
sudo tee /etc/systemd/system/exit-ip-watch.service > /dev/null <<'EOF'
[Unit]
Description=Exit IP drift watch
[Service]
Type=oneshot
ExecStart=/usr/local/bin/exit-ip-watch.sh
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now exit-ip-watch.timer
```

---

## 四、全套防漏一键验收脚本（部署或重启后必跑）

每次新装、迁移或重启环境后，在虚拟机终端运行以下只读自检脚本，**10 项全部达标后，立即拍摄 VMware 快照封存**：

```bash
echo "=== [1/10] 检查 TCP 出口 IP (应为你的美国固定 ISP IP) ==="
curl -s --max-time 10 https://ipinfo.io | jq '{ip, org, country, timezone}'

echo "=== [2/10] 检查目标站点边缘识别地区 (应为 ip=美国IP, http=http/2, loc=US) ==="
curl -s --max-time 10 https://claude.ai/cdn-cgi/trace | grep -E "ip=|loc=|http="

echo "=== [3/10] 验证物理网卡 ens33 防直连铁门 (必须报错 Failed to connect 才算合格！) ==="
curl --interface ens33 --max-time 3 https://ipinfo.io || echo "✅ 物理网卡直连已被防火墙成功拦截！"

echo "=== [4/10] 验证私网网关 53 端口 DNS 侧漏已被拦截 ==="
GW=$(ip route | awk '/default/ {print $3; exit}')
timeout 2 bash -c "</dev/udp/${GW}/53" 2>/dev/null && echo "⚠️ 存在网关53端口通路" || echo "✅ 私网网关 53 端口已封锁"

echo "=== [5/10] 检查系统 DNS 是否 100% 进 Meta TUN Fake-IP (应返回 198.18.x.x -- link: Meta) ==="
resolvectl query ipinfo.io | head -n 1

echo "=== [6/10] 检查最近 200 条 mihomo 日志是否存在非订阅拉取的公网 DIRECT 泄漏 ==="
sudo journalctl -u mihomo -n 200 --no-pager | grep "using DIRECT" | grep -v "mihomo -->" || echo "✅ 零应用层公网 DIRECT 泄漏！"

echo "=== [7/10] 检查 TUN 策略路由、组权限隔离、ens33 零 IPv6 及 ip6tables 封死状态 ==="
ip rule | grep -q 2022 && echo "✅ TUN 策略路由正常"
[ "$(getent group proxy_out | cut -d: -f4)" = "" ] && echo "✅ proxy_out 组无普通用户混入"
[ -z "$(ip -6 addr show dev ens33)" ] && echo "✅ ens33 网卡 IPv6 已从 Netplan 源头彻底关闭"
sudo ip6tables -S OUTPUT | grep -q "\-A OUTPUT \-j REJECT" && echo "✅ ip6tables 防火墙已持久化封死 IPv6 出站"

echo "=== [8/10] mihomo 服务存活检查 ==="
systemctl is-active --quiet mihomo && echo "✅ mihomo active" || echo "❌ mihomo 未运行"

echo "=== [9/10] OUTPUT 默认策略必须为 DROP（flush 安全的 fail-closed 地基）==="
sudo iptables -S | grep -q "^-P OUTPUT DROP" && echo "✅ IPv4 OUTPUT 默认 DROP" || echo "❌ OUTPUT 非 DROP，误 flush 即裸奔"
sudo ip6tables -S | grep -q "^-P OUTPUT DROP" && echo "✅ IPv6 OUTPUT 默认 DROP" || echo "❌ ip6tables OUTPUT 非 DROP"

echo "=== [10/10] 正向验证公网 UDP (QUIC/WebRTC) 确被封死 ==="
timeout 3 bash -c 'echo x >/dev/udp/1.1.1.1/443' 2>/dev/null && echo "⚠️ UDP 443 可直出！" || echo "✅ 公网 UDP 已封死"
```

### 账号层卫生（稳定使用 Claude 的非网络要点）
网络层做到位后，长期稳定的真正瓶颈在账号风控：
1. **指纹一致性**：固定用这一台 VM、这一个 Chrome profile，不要频繁清 Cookie / 换 UA。一致指纹 + 固定美东出口 + 美东时区 + 英文 locale 才是降低风控权重的正道；乱清反而制造新设备信号。
2. **出口恒定**：始终同一枚美东独享 ISP IP，避免 IP 漂移造成"不可能旅行"。Oxylabs 欠费前务必续费，防 IP 回收。
3. **各通道都在隧道内**：Web / Desktop / Claude Code 一律经 Meta TUN；不要给任何客户端设"系统代理例外"放它直连。
4. **历史泄漏收尾**：若曾漏过真实 IP，到后台"已登录设备"登出全部、重新登录，令旧会话 Cookie 失效。

---

## 五、附录：重大事故复盘与深层泄漏面剖析（Root Cause Postmortem）

> 本章为可选阅读。记录这套防护在排障与双模型交叉安全审计中定位并封堵的 **4 类隐蔽泄漏面**——想了解"为什么每条规则都不能删"的人可以看。其中第 1、2 类曾实际导致：`curl` 与 CLI 显示美国出口 `<EXPECTED_US_IP>`，但 Chrome 与 Electron 桌面端却泄漏出国内真实宽带 IPv4。

### Root Cause 1（核心真凶）：`udp: false` 导致 `mihomo` 跳过 `MATCH` 并将 QUIC (UDP 443) 回退为 `DIRECT`
1. **日志铁证**：
   ```text
   msg="[UDP] 198.18.0.1:58029 --> www.iplocation.net:443 doesn't match any rule using DIRECT"
   ```
2. **触发链条**：
   * Cloudflare 站点支持 **HTTP/3 QUIC（基于 `UDP 443` 端口）**；Chrome 与基于 Electron/Chromium 的桌面端默认优先发起 `UDP 443` 连接（而 `curl` 和 CLI 仅发起 `TCP 443`）。
   * 落地 SOCKS5 节点设置了 `udp: false`。在 `mihomo` 规则引擎中，当流量为 `UDP` 而目标节点不支持 UDP 时，**兜底规则 `MATCH,Oxylabs-US-Cox` 会直接跳过该数据包**；整张规则表无匹配后，内核硬编码回退执行 `doesn't match any rule using DIRECT`。
   * 由于该 `DIRECT` 包由 **`mihomo` 进程自身（拥有合法 `proxy_out` 组权限）** 发出，它合法穿过了防火墙白名单，直接将宿主机真实宽带 IPv4 暴露给目标边缘节点！
3. **永久根治**：在 `- MATCH,Oxylabs-US-Cox` 上方强制加入 **`- NETWORK,udp,REJECT`**，当场拒绝所有公网 UDP（含 QUIC 443 与 WebRTC STUN），迫使 Chromium 在 1ms 内无感降级为标准 `TCP 443` 走代理链路。

### Root Cause 2（系统层隐患）：Ubuntu Server `systemd-networkd` 自动清空 TUN 策略路由 & `sysctl` 被重置
1. **触发链条**：
   * Ubuntu Server 默认开启 `ManageForeignRoutingPolicyRules=yes`，在系统重启或 DHCP 续租时会抹除 `mihomo` 动态注入的 `ip rule`（表 `2022`），导致绕过 Fake-IP 的真实公网请求脱离 TUN 直连物理网卡。
   * 仅用 `/etc/sysctl.d/` 禁用网卡 IPv6 会在每次 `Netplan -> systemd-networkd` 启动接管 `ens33` 时被默认 `link-local: [ipv6]` 覆盖归零。
2. **永久根治**：通过 `/etc/systemd/networkd.conf.d/mihomo-tun.conf` 禁止清理外来路由；通过 `/etc/netplan/99-no-ipv6.yaml` 从源头彻底关闭 `ens33` 的一切 IPv6，并叠加 `ip6tables` 持久化全拒。

### Root Cause 3（DNS 侧漏面）：`systemd-resolved` 经私网白名单向 VMware 网关 `192.168.x.2:53` 明文查域名
1. **触发链条**：VMware NAT 的 DHCP 默认下发 `192.168.x.2` 为系统 DNS，而 `192.168.0.0/16` 位于 `tun.route-exclude-address` 与防火墙私网白名单内，导致 `systemd-resolved` 可能绕过 `Meta` TUN 的 `any:53` 劫持直接向宿主机网关发起明文 DNS 查询（注意：切勿在 Ubuntu 直接配置 `DNSStubListener=no`，否则不重建 `/etc/resolv.conf` 会导致 `127.0.0.53` 断连瘫痪）。
2. **永久根治**：在 Netplan 中设置 `dhcp4-overrides: { use-dns: false }` 并将 `nameservers` 指向 `1.1.1.1`（强制路由进 `Meta` 被 Fake-IP 1.8ms 劫持为 `198.18.x.x`），同时在 `iptables` 中显式 `REJECT` 发往 `192.168.0.0/16` 的 `TCP/UDP 53` 端口。

### Root Cause 4（订阅全空回落面）：`proxy-providers` 异常为空时 `COMPATIBLE` 触发 `8001` 明文直连
1. **触发链条**：若机场订阅文件损坏或全部解析失败为空，`mihomo` 策略组可能回退至内置 `COMPATIBLE (DIRECT)`，导致 `mihomo` 绕过第一跳直接从国内向 `disp.oxylabs.io:8001` 发起明文 SOCKS5 握手（暴露代理账号密码）。
2. **永久根治**：保持 `disp.oxylabs.io` 域名以兼容服务端负载均衡轮换，同时在 `iptables` 的 `--gid-owner proxy_out` 放行条目前置插入 `-p tcp --dport 8001 -j REJECT`（正常情况下 `8001` 封装在第一跳 `443` 加密隧道内不受影响，一旦脱离隧道直连 `8001` 立即被内核拦截）。

### 加固演进小结（本版相较初版新增）
* **OUTPUT 默认策略 `ACCEPT` → `DROP`**：初版仅靠尾部 `-j REJECT` 兜底，一旦规则被误 `flush` 或开机加载失败即全放行；现末尾锁 `DROP`，实现 flush 安全的 fail-closed 地基。
* **mihomo 服务权限收敛**：去除多余的 `CAP_SYS_PTRACE / CAP_DAC_READ_SEARCH / CAP_DAC_OVERRIDE / CAP_SYS_TIME`，仅保留三项网络能力，并叠加 `NoNewPrivileges / ProtectSystem=strict / ProtectHome / PrivateTmp` 等沙箱约束。
* **时间同步**：因去掉 `CAP_SYS_TIME` 且 NTP 被铁门挡死，改由 VMware Tools 对时，防时钟漂移导致第一跳 Reality 握手失败。
