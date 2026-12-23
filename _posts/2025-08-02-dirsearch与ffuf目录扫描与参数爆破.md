---
title: "dirsearch 与 ffuf：目录扫描与参数爆破"
date: 2025-08-02
categories: [知识仓库,工具使用]
tags: [dirsearch,ffuf,目录扫描,参数爆破,vhost,字典,模糊测试]
---

拿到一个 Web 站点之后，首页能看到的永远是冰山一角。真正的入口往往是备份文件、上传点、后台路径、没删的调试页面，这些都得靠字典去猜。dirsearch 和 ffuf 干的就是这件事，前者偏"开箱即用扫目录"，后者更灵活，能 fuzz 目录、参数、子域、甚至请求头。

实验目标是 `http://192.168.1.10`，字典用 seclists。

### **<span style="color:#3498db">参数速查</span>**

下面按工具把本篇用到的参数列一遍，后面看到命令时可以直接回来对照。

**dirsearch**

| 参数 | 说明 |
| --- | --- |
| `-u` | 目标 URL |
| `-e` | 要尝试的扩展名，逗号分隔；默认是 php,aspx,jsp,html,js |
| `-t` | 并发线程数 |
| `--exclude-status` | 屏蔽指定状态码，减少输出噪音 |
| `--exclude-sizes` | 按响应大小过滤，用于所有不存在路径都返回同一错误页的站点 |
| `--delay` | 每个请求之间的间隔秒数，降低触发限流的概率 |
| `--recursive` | 对扫出的目录继续向内扫描 |
| `--format` | 报告格式，支持 simple/plain/json/xml/md/csv/html |
| `-o` | 报告输出路径 |

**ffuf**

| 参数 | 说明 |
| --- | --- |
| `-w` | 字典文件路径 |
| `-u` | 目标 URL，里面的 `FUZZ` 会被字典内容逐个替换 |
| `FUZZ` | 占位关键字，可以放在路径、查询串、请求头或 POST body 里 |
| `-mc` | match code，只显示这些状态码的结果 |
| `-fc` | filter code，过滤掉这些状态码 |
| `-fs` | filter size，过滤指定响应大小，常用来滤掉统一的错误页 |
| `-X` | 指定 HTTP 方法，如 POST |
| `-d` | POST 请求体数据 |
| `-H` | 自定义请求头，可重复写多个 |
| `-t` | 并发数 |
| `-rate` | 每秒最大请求数 |
| `-p` | 每个请求之间的随机延迟，如 `0.1-1.5` 秒 |
| `-ic` | 忽略字典里以 `#` 开头的行为注释 |

### **<span style="color:#3498db">一、dirsearch 扫目录</span>**

**最基础的用法**：

```bash
python3 dirsearch.py -u http://192.168.1.10 -e php,txt,zip,bak
```
{: .nolineno }

```text
Target: http://192.168.1.10/

[10:23:41] 200 -  312B  - /admin/
[10:23:42] 301 -  315B  - /backup                 -> REDIRECTS TO: http://192.168.1.10/backup/
[10:23:44] 200 -  1.2KB - /config.php
[10:23:46] 403 -  279B  - /uploads/
[10:23:51] 200 -   12KB - /phpinfo.php
[10:23:53] 200 -  4.8KB - /login.php

[INFO] Output: /usr/share/dirsearch/reports/192.168.1.10/_25-08-02_10-23-20.txt
```
{: .nolineno }

每行格式是 `时间 - 状态码 - 响应大小 - 路径`。`-e` 指定扩展名，默认只有 `php,aspx,jsp,html,js` 一套，实际场景里备份文件（`.zip`、`.bak`、`.sql`）、配置文件（`.txt`、`.xml`）、编辑器残留（`.swp`）反而更容易出东西。

**状态码先看这几个**：

| 状态码 | 含义 | 后续动作 |
| --- | --- | --- |
| 200 | 直接可访问 | 优先访问，看内容是否敏感 |
| 301/302 | 重定向 | 跟到新路径，常见于目录加斜杠 |
| 403 | 存在但禁止访问 | 说明路径真实存在，找绕过或看能否列目录 |
| 401 | 需要认证 | 报错页泄露类型，可能能爆破 |
| 500 | 服务端错误 | 参数处理有问题，值得深挖 |

这里 `/config.php` 返回 200 且只有 1.2KB，大概率是数据库配置文件，直接访问就能拿到连接信息；`/backup` 是 301 到目录，`/uploads/` 是 403，说明目录存在但禁止列表，可以再试里面的文件名。

**减少噪音和限速**：

```bash
python3 dirsearch.py -u http://192.168.1.10 -e php \
  --exclude-status=404,400 --exclude-sizes=0B \
  --delay=0.2 -t 10 --recursive
```
{: .nolineno }

`--exclude-status` 屏蔽一批状态码，`--exclude-sizes` 按响应大小过滤（有些站点所有不存在的路径都返回同样大小的自定义 404 页），`--delay` 每个请求之间停一下，`-t` 并发线程数。`--recursive` 会对扫描出的目录再往里扫一层，能挖出 `/admin/backup/` 这种嵌套路径，代价是时间成倍增加。

**输出报告**，扫完别只看屏幕，结果要落盘：

```bash
python3 dirsearch.py -u http://192.168.1.10 -e php --format json -o report.json
```
{: .nolineno }

`--format` 支持 `simple/plain/json/xml/md/csv/html`，`-o` 指定文件名。做项目时用 json，方便后面用脚本批量处理；写报告用 html。

### **<span style="color:#3498db">二、ffuf fuzz 目录</span>**

ffuf 的思路和 dirsearch 不同：它不关心"扫描"，只做一件事——把 `FUZZ` 这个关键字替换成字典里的每一行，然后发请求。所以它能 fuzz 的东西比 dirsearch 多得多。

**目录 fuzz**：

```bash
ffuf -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt \
     -u http://192.168.1.10/FUZZ -mc 200,301,302,403
```
{: .nolineno }

```text
        /'___\  /'___\           /'___\
       /\ \__/ /\ \__/  __  __  /\ \__/
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\
        \ \ \_/ \ \_/\ \ \ \_\ \ \ \_/
         \ \_\   \ \_\ \_\  \ \_\ \_\
          \/_/    \/_/\/_/   \/_/\/_/

 :: Method           : GET
 :: URL              : http://192.168.1.10/FUZZ
 :: Wordlist         : FUZZ: /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
 :: Filter           : Response status: 200,301,302,403
________________________________________________

admin                   [Status: 301, Size: 315, Words: 20, Lines: 10]
backup                  [Status: 301, Size: 315, Words: 20, Lines: 10]
cgi-bin                 [Status: 403, Size: 279, Words: 20, Lines: 10]
uploads                 [Status: 403, Size: 279, Words: 20, Lines: 10]
:: Progress: [30941/30941] :: Job [1/1] :: 412 req/sec :: Duration: [0:01:15] :: Errors: 0
```
{: .nolineno }

`-mc` 是 match code，只显示这些状态码的结果。默认 ffuf 会显示所有非 404 的响应，加上 `-mc` 可以压掉一堆 301 之类的杂音。最后那行进度里的 `Job [1/1]` 是 ffuf 2.x 才有的，旧版没有这个字段。

**参数 fuzz**，dirsearch 做不到的事：

```bash
ffuf -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
     -u "http://192.168.1.10/api/user?FUZZ=test" -fs 1420
```
{: .nolineno }

```text
id                      [Status: 200, Size: 3512, Words: 210, Lines: 40]
role                    [Status: 200, Size: 3588, Words: 215, Lines: 42]
debug                   [Status: 200, Size: 51230, Words: 1204, Lines: 88]
```
{: .nolineno }

这里的 `-fs 1420` 是过滤响应大小。因为没有 `debug` 以外的参数时接口都返回固定的 1420 字节错误页，用 `-fs` 把这种"参数不对"的响应滤掉，剩下的才是真正被处理的参数。`debug` 返回 51KB，明显比别的参数大得多，多半是打开了调试输出。

**关键技巧：参数放不同位置**，FUZZ 可以塞进 URL 路径、查询串、请求头、POST body 任意位置：

```bash
# 路径 fuzz
ffuf -w wordlist.txt -u http://192.168.1.10/FUZZ/index.php

# 请求头 fuzz（找 X-Forwarded-For 之类的可信头）
ffuf -w wordlist.txt -u http://192.168.1.10/ -H "X-FORWARDED-FOR: FUZZ"

# POST body fuzz
ffuf -w wordlist.txt -u http://192.168.1.10/login -X POST -d "username=admin&password=FUZZ" -fc 401
```
{: .nolineno }

POST body 那个例子是登录口爆破，`-fc 401` 表示过滤掉 401 的响应，登录成功的响应码通常不一样(200 或 302)，跑完剩下的就是能登进去的口令。这条命令和第五篇 hydra 那一节说的是同一件事，区别只是一个打 Web 表单、一个打 SSH/FTP 这类协议。

**绕过防护的常用参数**：

```bash
ffuf -w wordlist.txt -u http://192.168.1.10/FUZZ \
  -t 20 -rate 100 -p 0.1-1.5 -H "User-Agent: Mozilla/5.0" -ic
```
{: .nolineno }

`-t` 并发数、`-rate` 每秒最多请求数、`-p` 每个请求之间随机延迟（`0.1-1.5` 秒），三个一起用能大幅降低被 WAF 封的概率。`-ic` 是忽略注释行，字典里以 `#` 开头的不发。

### **<span style="color:#3498db">三、vhost 虚拟主机枚举</span>**

同一个 IP 上可能跑了多个站点，靠 `Host` 头区分。直接访问 IP 只能看到默认站点，用 ffuf 换 Host 头就能把藏着的站点挖出来：

```bash
ffuf -w subdomains.txt -u http://192.168.1.10/ \
     -H "Host: FUZZ.example.local" -fs 10918
```
{: .nolineno }

```text
dev                     [Status: 200, Size: 8432, Words: 512, Lines: 90]
admin                   [Status: 200, Size: 22011, Words: 980, Lines: 180]
```
{: .nolineno }

默认站点的响应是 10918 字节，用 `-fs 10918` 滤掉所有"没匹配到 Host 就走默认站点"的响应。剩下 `dev` 和 `admin` 返回了不同的内容，说明这两个虚拟主机真实存在。这种内网测试环境、多租户托管环境里特别容易出东西，很多内部系统就是靠 vhost 挂上去的。

### **<span style="color:#3498db">四、两个工具怎么选</span>**

| 场景 | 推荐 | 原因 |
| --- | --- | --- |
| 快速扫一遍常见路径 | dirsearch | 默认配置合理，带扩展名递归，开箱可用 |
| 大批量子域、内网多站点 | ffuf | 支持 vhost、并发高、方便批量脚本 |
| fuzz 参数、请求头、POST | ffuf | dirsearch 只能扫路径 |
| 需要报告交付 | dirsearch | 内置多格式报告导出 |

实践中一般是先用 dirsearch 跑一遍拿个大概，再用 ffuf 针对发现的接口做参数级 fuzz，两者结果互补。

### **<span style="color:#3498db">注意</span>**

目录扫描的请求量比端口扫描还大，raft-medium 字典是三万条，一个站跑完就是三万个请求。站点如果没有做限速或者日志留存，很容易把磁盘写满；有 WAF 的会直接封 IP。所以扫描前先和对方确认允许的速率，多线程参数保守一点，扫描结束后及时整理结果再决定下一步。
