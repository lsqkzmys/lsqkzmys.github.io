---
title: "nmap 与 dnsenum：网络扫描与 DNS 枚举"
date: 2025-08-01
categories: [知识仓库,工具使用]
tags: [nmap,端口扫描,服务识别,NSE,dnsenum,DNS枚举,信息收集]
---

信息收集第一步是弄清楚目标有哪些机器、开了什么端口、跑什么服务，以及域名下面挂了哪些子域。nmap 管前一件事，dnsenum 管后一件事，两个工具配合基本能把外围资产摸清楚。

下面所有命令都在 Kali 上跑，目标用实验环境（`192.168.1.0/24`、`example.local`），输出只保留关键部分。

### **<span style="color:#3498db">参数速查</span>**

下面按工具把本篇用到的参数列一遍，后面看到命令时可以直接回来对照。

**nmap**

| 参数 | 说明 |
| --- | --- |
| `-sn` | 只做主机存活探测，不发端口包，先摸清网段里有哪些机器 |
| `-sS` | SYN 半开扫描，不回 ACK 完成握手，速度快、日志痕迹少；需要 root |
| `-sT` | TCP connect 扫描，完整三次握手；没有 root 时用，慢且日志留痕多 |
| `-p-` | 扫全部 65535 个端口；不加时只扫默认 1000 个常用端口 |
| `-p 22,80,3306` | 只扫指定端口，逗号分隔，也支持范围写法如 `1-1024` |
| `-sV` | 探测端口上服务的版本号，用来对应 CVE |
| `-sC` | 调用 NSE 默认脚本集，补充 http-title、mysql-info 这类信息 |
| `-O` | 操作系统指纹识别，需要 root |
| `-sU` | UDP 扫描，TCP 全被过滤时用来找 UDP 服务 |
| `-Pn` | 跳过主机发现直接扫，目标禁 ICMP 时使用 |
| `--script` | 指定要运行的 NSE 脚本，多个用逗号分隔 |

**dnsenum**

| 参数 | 说明 |
| --- | --- |
| `-f <字典>` | 指定子域爆破字典；自带的 dns.txt 只有几百条，实际基本不够用 |
| `--threads <n>` | 并发线程数 |
| `--recursion` | 对发现的子域继续往下爆破下一层 |

**dig**

| 参数 | 说明 |
| --- | --- |
| `axfr` | 请求区域传送，服务器没配错的话能一次导出整个区域 |
| `@<server>` | 指定向哪台 DNS 服务器发查询 |

### **<span style="color:#3498db">一、nmap 常用命令</span>**

**主机存活探测**，先确认网段里有哪些机器活着：

```bash
nmap -sn 192.168.1.0/24
```
{: .nolineno }

```text
Nmap scan report for 192.168.1.10
Host is up (0.0012s latency).
Nmap scan report for 192.168.1.20
Host is up (0.0034s latency).
Nmap done: 256 IP addresses (3 hosts up) scanned in 3.11 seconds
```
{: .nolineno }

`-sn` 只做 ping 探测不发端口包，速度快。不用 `-sn` 直接扫网段的话，nmap 会对每台主机都做端口扫描，256 个地址可能跑很久，所以摸底阶段先 `-sn` 筛出存活主机，再逐个细扫。

**端口扫描**，最常用的是 SYN 半开扫描：

```bash
sudo nmap -sS -p- 192.168.1.10
```
{: .nolineno }

```text
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
3306/tcp open  mysql
```
{: .nolineno }

`-p-` 扫全端口 1-65535。不加的话默认只扫 1000 个常用端口，很多管理后台、数据库、调试服务刚好在冷门端口上，漏掉就白忙一趟。`-sS` 需要 root，因为要自己构造 SYN 包；没有 root 时用 `-sT`（TCP connect），慢一些，日志里留痕也更多。

**服务版本识别**，比端口号更有价值的是服务指纹：

```bash
nmap -sV -sC -p 22,80,3306 192.168.1.10
```
{: .nolineno }

```text
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.5 (Ubuntu Linux; protocol 2.0)
80/tcp   open  http    Apache httpd 2.4.41 ((Ubuntu))
3306/tcp open  mysql   MySQL 5.7.38
| http-title: 企业门户 - 登录
| http-server-header: Apache/2.4.41 (Ubuntu)
| mysql-info:
|   Protocol: 10
|   Version: 5.7.38
```
{: .nolineno }

版本号直接决定后面打哪个 CVE。这里 `Apache 2.4.41` 加 `MySQL 5.7.38` 都是老版本，可以先拿去查对应漏洞。`-sV` 会主动发包试探，有一定风险，在防护设备齐全的环境里可能触发告警。

**操作系统识别**：

```bash
sudo nmap -O 192.168.1.10
```
{: .nolineno }

```text
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4
OS details: Linux 4.15 - 5.6
Network Distance: 1 hop
```
{: .nolineno }

结果只给到内核大版本，具体发行版要看服务指纹里那个 `Ubuntu`——这就是为什么 `-sV` 和 `-O` 要一起用。

**NSE 脚本扫描**，nmap 自带脚本库，能直接做弱口令探测、目录枚举这类事：

```bash
nmap -p 22 --script ssh-auth-methods,ssh-brute 192.168.1.10
```
{: .nolineno }

```text
PORT   STATE SERVICE
22/tcp open  ssh
| ssh-auth-methods:
|   Supported authentication: publickey,password
| ssh-brute:
|   Accounts:
|     admin:admin - Valid credentials
|_  Statistics: Performed 21 guesses in 6 seconds
```
{: .nolineno }

`ssh-auth-methods` 告诉你服务支持哪些认证方式，`ssh-brute` 会拿内置的小字典试口令。这类脚本只适合在授权环境里验证弱口令，扫生产环境基本等于主动报警。

### **<span style="color:#3498db">二、扫描结果的读法</span>**

nmap 的端口状态有六种，实际遇到最多的就三个：

| 状态 | 含义 | 说明 |
| --- | --- | --- |
| `open` | 端口开放 | 有服务在监听，可以直接进一步探测 |
| `closed` | 端口关闭 | 主机活着但没有服务监听，说明主机在线 |
| `filtered` | 被过滤 | 收不到响应，通常是防火墙丢包，说明**前面有防护** |

`filtered` 这一项信息量很大。同一台机器上 80 开着、22 是 filtered，说明防火墙做了端口层面的策略，不是简单全封。这种情况直接爆破 22 没意义，得先找开放的端口绕进去。

另一种常见情况是全端口 `filtered` 但主机 `Host is up`，典型是做了 ICMP 放行、TCP 全封的策略，此时可以试试 `-Pn` 跳过主机发现直接扫，或者换 UDP 扫 `-sU`。

### **<span style="color:#3498db">三、dnsenum 枚举子域</span>**

dnsenum 把域名相关的几件事一次性做完：解析 A 记录、查 NS/MX、尝试域传送、用字典爆破子域。

**基础用法**：

```bash
dnsenum example.local
```
{: .nolineno }

```text
dnsenum VERSION:1.2.6
-----   example.local   -----

Host's addresses:
example.local.   3600   IN   A   192.168.1.10

Name Servers:
ns1.example.local.   3600   IN   A   192.168.1.10

Mail (MX) Servers:
mail.example.local.   3600   IN   A   192.168.1.25

Trying Zone Transfers and getting Bind Versions:
Trying Zone Transfer for example.local on ns1.example.local ...
ns1.example.local  Bind Version: 9.16.1
AXFR record query failed: REFUSED

Brute forcing with /usr/share/dnsenum/dns.txt:
________________________________________________
admin.example.local.   3600   IN   A   192.168.1.10
mail.example.local.    3600   IN   A   192.168.1.25
vpn.example.local.     3600   IN   A   192.168.1.30
dev.example.local.     3600   IN   A   10.0.8.15
```
{: .nolineno }

这一段里几个关键点：

- **Host's addresses** 是主域名解析结果，先记住这个 IP；
- **Name Servers** 列出权威 DNS，后面域传送就是对着它发请求；
- **Trying Zone Transfers** 是自动尝试 AXFR，`REFUSED` 表示没配错，枚举被拒；
- **Brute forcing** 是拿内置字典暴力查子域，这里直接发现三个子域。

`dev.example.local` 解析到 `10.0.8.15` 是内网地址，说明这个子域只在内网可访问，但 DNS 记录本身是公开的——这种"内网服务暴露在公网 DNS"的情况很常见，等于把内网结构透了个底。

**指定字典和递归**：

```bash
dnsenum -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt \
        --threads 10 --recursion example.local
```
{: .nolineno }

自带的 `dns.txt` 只有几百条，真实场景基本不够用，换成 seclists 的字典质量高很多。`--threads` 控制并发，`--recursion` 会对发现的子域继续爆破下一层，比如 `dev.example.local` 再往下找 `test.dev.example.local`。

**域传送能不能成，可以先用 dig 快速验证**：

```bash
dig axfr @192.168.1.10 example.local
```
{: .nolineno }

```text
; <<>> DiG 9.16.1 <<>> axfr @192.168.1.10 example.local
example.local.       3600  IN  SOA  ns1.example.local. admin.example.local. (
example.local.       3600  IN  NS   ns1.example.local.
example.local.       3600  IN  A    192.168.1.10
admin.example.local. 3600  IN  A    192.168.1.10
vpn.example.local.   3600  IN  A    192.168.1.30
; Transfer failed.
```
{: .nolineno }

如果配置不当允许 AXFR，这里会直接把整个区域文件吐出来，所有子域、内网记录一次拿全，是最快的枚举方式。`Transfer failed` 是常态，真遇到能传的属于捡到。

### **<span style="color:#3498db">四、两个工具怎么配合</span>**

实际流程一般是这个顺序：

1. `nmap -sn` 摸清网段存活主机；
2. 对存活主机 `nmap -sS -p-` 全端口扫描；
3. 对开放端口做 `-sV -sC` 版本和脚本扫描；
4. 发现 Web 服务后，用域名跑 `dnsenum` 找子域，扩大目标面；
5. 把子域解析到的 IP 再丢回 nmap 扫一遍。

第三步发现 80 端口开了 Apache，第四步用域名枚举出 `dev`、`vpn`、`admin` 这些子域，第五步把新 IP 加入扫描列表——很多内网系统在主域名上根本看不到，只在某个子域后面暴露。

### **<span style="color:#3498db">注意</span>**

这两个工具都是**主动探测**，发包量很大。`-p-` 全端口扫描对单个 /24 网段就是二十多万个包，在 IDS/IPS 环境里几乎必被记录。所以只在授权范围内对明确的目标使用，生产环境扫描前先确认有没有业务时间窗口要求，避免扫崩服务或者被安全设备拉黑。
