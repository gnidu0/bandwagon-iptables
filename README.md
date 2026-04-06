# 搬瓦工 iptables：三大误区和一份完整使用指南

搬瓦工 iptables 这个话题，在论坛上隔三差五就会有人问。有的人一买完 VPS 就开始折腾防火墙规则，结果把自己 SSH 锁在门外；有的人反过来，以为搬瓦工不支持 iptables，买之前就打了退堂鼓。

这两种情况都挺常见。问题不是 iptables 难，是关于搬瓦工支不支持、怎么用，流传着一些不太准确的说法。今天就把这些误区一一拆开来说，顺带把 iptables 在搬瓦工 VPS 上的正确用法理清楚。

---

## 误区一："搬瓦工不支持 iptables"

这个说法来源于很早以前的经验。那时候搬瓦工还在卖 OpenVZ 架构的 VPS，而 OpenVZ 是操作系统级虚拟化，多个实例共用同一个宿主机内核，对 iptables 的支持相当有限——你没法用 `iptables -t nat` 做 NAT 转发，也没法加载自定义内核模块。

**但那已经是 2018 年以前的事了。**

搬瓦工在 2018 年彻底下架了全部 OpenVZ 套餐，目前在售的所有套餐——不管是最便宜的 KVM 入门套餐、CN2 GIA-E 系列、还是香港/日本高端套餐——**全部是 KVM 架构**。

KVM 是完全虚拟化，每台 VPS 拥有独立内核，iptables 支持是完整的，包括：

- `iptables -t filter`（包过滤，封 IP、开端口）
- `iptables -t nat`（NAT 转发，DNAT/SNAT）
- `iptables -t mangle`（标记数据包）
- ip6tables（IPv6 防火墙）

想搭 Shadowsocks、WireGuard、做端口转发、配流量限速，统统不是问题。

👉 [点击查看搬瓦工 KVM 套餐详情与最新价格](https://bwh81.net/aff.php?aff=77528)

---

## 误区二："iptables 规则配错了，SSH 断就是 VPS 挂了"

这是最常见的操作事故，而且经常被误认为是 VPS 故障。

实际上，SSH 断开只是因为你把自己锁在防火墙外面了，机器本身还在跑。最典型的场景是：

**场景 1：把 INPUT 链默认策略设成 DROP，但忘了放行 22 端口**

bash
iptables -P INPUT DROP
# 然后啥也没加 → SSH 直接断


正确做法是先把必要端口加进去，再改默认策略：

bash
# 先放行已建立的连接和 SSH
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
# 放行 lo 回环
iptables -A INPUT -i lo -j ACCEPT
# 最后才改默认策略
iptables -P INPUT DROP


**场景 2：搬瓦工 KiwiVM 后台迁移了机房，旧 IP 的 NAT 规则还留着**

这种情况 iptables 里的 NAT 表里会有指向旧 IP 的规则，新 IP 的流量因为匹配不上就直接丢包了。

搬瓦工官方的处理方式很直接，清空 iptables 规则就好：

bash
iptables -F
iptables -t nat -F
iptables-save > /etc/sysconfig/iptables


如果通过 KiwiVM 的 SSH 也进不去，还可以用 **Interactive Console**（交互式控制台）来执行这些命令——KiwiVM 控制台是直接连到 VPS 的，不走网络防火墙。

---

## 误区三："iptables 规则重启后就没了，用起来很麻烦"

是的，直接用 `iptables` 命令添加的规则是临时的，重启之后会清空。但这不是 iptables 的设计缺陷，只是需要额外保存一步。

**CentOS 6 / CentOS 7（使用 iptables-services）：**

bash
# 安装 iptables-services（CentOS 7 默认是 firewalld，需要先安装）
yum install -y iptables-services

# 保存当前规则
service iptables save

# 开机自启
chkconfig iptables on


**Debian / Ubuntu：**

bash
# 安装持久化工具
apt-get install iptables-persistent

# 保存规则
netfilter-persistent save


或者更通用的做法，把规则写到文件里再加载：

bash
# 保存
iptables-save > /etc/iptables/rules.v4

# 重启后恢复
iptables-restore < /etc/iptables/rules.v4


搬瓦工 KVM 的 VPS 对这些操作完全支持，不需要额外配置内核参数。

---

## 搬瓦工上用 iptables 做端口转发（NAT）

端口转发是 iptables 在 VPS 上最常见的高级用法之一，在搬瓦工 KVM 上配置起来没有任何障碍。

基本流程：

**第一步：开启 IP 转发**

bash
# 临时开启
echo 1 > /proc/sys/net/ipv4/ip_forward

# 永久开启（编辑配置文件）
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf
sysctl -p


**第二步：添加 DNAT 和 SNAT 规则**

把本机 8080 端口的流量转发到内网 192.168.1.100 的 80 端口：

bash
# DNAT：把进来的目标端口改成内部地址
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.100:80

# SNAT：把转发出去的源地址改成本机地址
iptables -t nat -A POSTROUTING -p tcp -d 192.168.1.100 --dport 80 -j SNAT --to-source <本机IP>

# 允许 FORWARD
iptables -A FORWARD -p tcp -d 192.168.1.100 --dport 80 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT


对于用搬瓦工做中转节点（比如流量转发到国内服务器）的场景，这套配置是完全可行的，整个流程不需要修改内核或联系客服。

---

## 搬瓦工 iptables 常用命令速查

| 操作 | 命令 |
|------|------|
| 查看当前规则 | `iptables -L -n -v` |
| 清空所有规则 | `iptables -F` |
| 清空 NAT 表 | `iptables -t nat -F` |
| 封禁单个 IP | `iptables -A INPUT -s 1.2.3.4 -j DROP` |
| 封禁 IP 段 | `iptables -A INPUT -s 1.2.3.0/24 -j DROP` |
| 解封 IP | `iptables -D INPUT -s 1.2.3.4 -j DROP` |
| 开放端口 | `iptables -A INPUT -p tcp --dport 80 -j ACCEPT` |
| 查看 NAT 表 | `iptables -t nat -L -n -v` |

---

## 搬瓦工在售套餐全览（2026 年最新）

搬瓦工目前在售套餐分为三个大系列：KVM 基础系列、CN2 GIA-E 电商系列、高端 CN2 GIA 系列（香港/日本）。全部为 KVM 架构，iptables 功能完整支持。

| 套餐系列 | 内存 | 硬盘 | 月流量 | 价格 | 购买 |
|---------|------|------|--------|------|------|
| KVM 入门（1TB） | 1 GB | 20 GB SSD | 1 TB | $49.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528) |
| KVM 入门（2TB） | 2 GB | 40 GB SSD | 2 TB | $99.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528) |
| CN2 GIA-E（1TB）| 1 GB | 20 GB SSD | 1 TB | $49.99/季·$169.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=57) |
| CN2 GIA-E（2TB）| 2 GB | 40 GB SSD | 2 TB | $89.99/季·$299.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=58) |
| 香港 CN2 GIA（500GB） | 2 GB | 40 GB SSD | 500 GB | $89.99/月·$899.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=87) |
| 香港 CN2 GIA（1TB） | 4 GB | 80 GB SSD | 1 TB | $155.99/月·$1559.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=88) |
| 日本大阪 CN2 GIA | 2 GB | 40 GB SSD | 500 GB | $49.99/月起 |  [立即购买](https://bwh81.net/aff.php?aff=77528) |
| 日本东京 CN2 GIA | 2 GB | 40 GB SSD | 500 GB | $89.99/月起 |  [立即购买](https://bwh81.net/aff.php?aff=77528) |

> 💡 **2026 年优惠码提示**：搬瓦工于 2025 年 11 月双十一后取消了常规优惠码，2026 年 2 月曾短暂推出 `NODESEEK2026`（6.77% 循环折扣），目前该码已失效。建议购买前先到搬瓦工官网确认当前可用优惠码，或关注 TG 补货通知频道 @BandwagonHostNews。

---

## 不同需求怎么选套餐

**只是想学 Linux、跑脚本、用 iptables 练手** → KVM 入门套餐就够，$49.99/年，预算最友好，iptables 完整支持。

👉 [查看 KVM 入门套餐](https://bwh81.net/aff.php?aff=77528)

**想做端口转发中转、跑代理、搭建服务** → CN2 GIA-E 套餐，线路质量好，可选机房多（DC6、DC9、日本软银等 12+ 个机房自由切换），季付 $49.99 门槛不高。

👉 [查看 CN2 GIA-E 套餐](https://bwh81.net/aff.php?aff=77528&pid=57)

**极致低延迟、稳定性要求高** → 香港或日本 CN2 GIA 套餐，延迟可低至 30-60ms，适合对体验要求苛刻的场景。

---

## 小结

搬瓦工对 iptables 的支持情况，简单总结就是一句话：**KVM 全支持，老 OpenVZ 才有限制，而 OpenVZ 已经在 2018 年全部下架了。**

现在买搬瓦工，随便哪个套餐，拿到手就是一台完整的 KVM Linux VPS，iptables 该有的功能一个不缺。真正需要注意的，是不要在配置防火墙规则时把自己锁在外面——先放行 SSH，再设默认策略，这个顺序不能颠倒。

如果遇到 iptables 把连接搞断了，记得用 KiwiVM 的 Interactive Console 进去清空规则就好，不需要重装系统，也不用联系客服。

👉 [前往搬瓦工官网查看最新套餐](https://bwh81.net/aff.php?aff=77528)
