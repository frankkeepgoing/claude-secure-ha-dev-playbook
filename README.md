<img width="2563" height="346" alt="image" src="https://github.com/user-attachments/assets/4d43a2fc-eb6b-4c3b-9da1-cdc9dac142ee" />
Claude 高可用安全开发环境部署手册（AI 可直接执行版）



本手册目标：在 Windows 宿主机上，用 本地 Ubuntu 虚拟机 + 机场订阅自动故障转移（第一跳） + 美国原生独享静态 ISP 代理（第二跳），部署一套 稳定、不泄漏真实 IP、物理隔离 的个人 Claude（Web / Desktop / Claude Code）环境。按 第三章 Step 1 → Step 6 顺序执行，部署末尾跑 第四章 的一键验收脚本确认全绿即可投入使用。文末 第五章 是事故复盘，记录这套防护为什么长这样、堵了哪些坑，有兴趣再看。



[!IMPORTANT]
给执行者（含 AI 代理）的硬性约束：以下任意一项都不可删除，删一项就开一个泄漏面——
NETWORK,udp,REJECT（封 QUIC/WebRTC 直连）、systemd-networkd 路由保护、Netplan + ip6tables 禁 IPv6、私网 53 DNS 封锁、8001 直连回落封锁、iptables OUTPUT 默认 DROP 铁门、mihomo 最小权限沙箱。



核心解决的 4 大目标


本机资产物理隔离：Claude Code 具备读写文件与执行 Shell 的权限。将其关进独立 Ubuntu 虚拟机（不挂载宿主机 C/D 盘，仅通过 VS Code 拖拽单项目文件），宿主机个人隐私与核心资产 100% 物理隔绝。



宿主机网络彻底解耦：虚拟机内部独立运行 mihomo 系统服务，24 小时死锁美国静态 ISP 出口；Windows 宿主机关梯子、切节点、用国内软件完全互不干扰。



前置被墙自动无感切换：通过 proxy-providers + url-test 自动拉取机场订阅并剔除被封节点，第一跳随便换，第二跳美国静态 IP 纹丝不动。



物理级 Fail-Closed（断网不漏 IP）：任何节点全挂、mihomo 重启、规则被误清，或浏览器发起非常规协议（QUIC/IPv6/WebRTC）时，默认策略 DROP 让系统宁可连接报错，绝不向国内物理网卡漏出 1 个字节。
