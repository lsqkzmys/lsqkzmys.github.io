---
title: "AWVS 与 xray：两种 Web 漏洞扫描方式"
date: 2025-08-09
categories: [知识仓库,工具使用]
tags: [AWVS,Acunetix,xray,Web漏洞扫描,被动扫描,爬虫]
---

AWVS 和 xray 都扫 Web 漏洞，驱动方式不一样。AWVS 是图形界面，自己爬站点再对爬到的页面做检测，扫完给一份报告。xray 是命令行，能自己爬，也能挂成代理，你浏览到哪里它就扫到哪里。

两者覆盖的漏洞类型大体重合，SQL 注入、XSS、命令执行、目录遍历、SSRF 都有。差别在于：站点页面多、想一次跑完用 AWVS；要跟着登录后的业务流走、或者只想扫某几个功能，用 xray 的被动代理。

下面 AWVS 以 Acunetix 的扫描流程为准，xray 用社区版。目标用实验站 `testphp.vulnweb.com` 和 `192.168.1.10`。

### **<span style="color:#3498db">总结</span>**

| | AWVS | xray |
| --- | --- | --- |
| 界面 | Web 图形界面 | 命令行，单文件二进制 |
| 发现页面 | 自己爬，支持表单登录和 API 定义导入 | 基础爬虫，或挂代理由人工浏览 |
| 登录后扫描 | 配登录脚本或录制登录过程 | 代理模式下浏览器登着即可，爬虫模式要手动写 Cookie |
| 扫描深度 | 爬完再统一检测，覆盖全 | 被动模式只扫流过代理的请求 |
| 结果 | 自带报告，按漏洞和站点汇总 | 终端输出，可导出 HTML、JSON |
| 适合 | 整站评估，要正式报告 | 跟着手工测试走，边点边扫 |

xray 的扫描分三种入口，命令不同：

| 入口 | 命令 | 页面从哪来 |
| --- | --- | --- |
| 被动代理 | `webscan --listen` | 浏览器流量 |
| 主动爬虫 | `webscan --basic-crawler` | xray 自己爬 |
| 服务扫描 | `servicescan --target` | 不爬页面，直接打指定的 host:port |

### **<span style="color:#3498db">一、AWVS 的扫描流程</span>**

AWVS 一次扫描分成爬和攻击两段，但跑起来是并行的：爬虫每发现一个新链接，攻击模块就跟着上，不用等整站爬完。

**爬取阶段**决定能扫到多少页面。AWVS 不只是抓 HTML 里的 `<a>` 标签，还会解析页面里的脚本动态生成的链接、表单提交地址，也能直接导入 API 定义文件。所以同样一个站，它能碰到的地址通常比只解析链接的爬虫多。

爬取范围用两类东西限制：

| 设置 | 作用 |
| --- | --- |
| Scan Scope | 限定只爬某个目录，比如只扫 `/admin/` |
| 排除规则 | 把注销、删除这类链接排除掉，避免爬虫把账号登出或者删掉数据 |

爬虫默认会跟着它认为属于该站的链接走，支付回调、退出登录这类地址一定要加进排除，否则扫描过程中会真的把这些操作执行一遍。

**攻击阶段**对爬到的每个参数做检测。一个漏洞从怀疑到进报告要过三步：

| 步骤 | 在做什么 |
| --- | --- |
| Detection | 发探测请求，看响应有没有异常 |
| Confirmation | 换一组输入再验证一次，排除偶然情况 |
| Proof Generation | 生成一段能复现的证据，写进报告 |

因为有确认这一步，AWVS 的误报比只看一次响应的扫描器少，代价是同一个点要发好几轮请求，速度慢。

**登录**是单独配的。可以给表单登录录一段脚本，也可以配 HTTP 基础认证、请求头、OAuth2。配好之后爬虫和攻击模块发出的请求都带着登录状态，扫得到后台页面。登录没配成功的表现是扫完只有登录页相关的几个链接，漏洞数量少得不正常，先检查登录配置再重扫。

**报告**按漏洞汇总，每条带严重级别、影响的 URL、复现请求和修复建议，可以直接导出。级别同样是扫描器定的，处理顺序还是要结合页面的实际用途看，后台才有的高危和公网首页的高危不是一个优先级。

### **<span style="color:#3498db">二、xray 被动扫描</span>**

被动模式把 xray 当成代理。浏览器的请求先到 xray，xray 原样转发给站点并拿到响应，同时拷贝一份，替换参数重放做检测。站点看到的是正常访问，检测用的是另外发的请求。

HTTPS 要先生成并安装证书，否则只能看到 HTTP：

```bash
./xray_linux_amd64 genca
```
{: .nolineno }

运行后当前目录得到 `ca.crt` 和 `ca.key`。`ca.crt` 导入浏览器或系统的受信任根证书里，这一步只做一次，文件还在时重复运行会报错。

第一次启动还会在当前目录生成 `config.yaml`。被动模式默认会扫所有流过的流量，先把范围收窄到目标站，避免扫到浏览器顺带访问的其他站点：

```yaml
mitm:
  restriction:
    hostname_allowed:
    - testphp.vulnweb.com
```
{: .nolineno }

`hostname_allowed` 支持 `*.example.com`、`192.168.1.0/24` 这种写法。配置里还有个 `hostname_disallowed`，默认写了 gov、edu 等后缀，对这些站点做授权测试时要把它去掉，否则请求会被直接跳过。

然后启动监听：

```bash
./xray_linux_amd64 webscan --listen 127.0.0.1:7777 --html-output xray-testphp.html
```
{: .nolineno }

![mm](/assets/img/2025-08-09-10-00-01.jpg)

`--listen` 是代理地址，浏览器代理就填这个。`--html-output` 指定报告文件，文件已存在会报错退出，换个名字，或者在文件名里写 `__datetime__`，xray 会替换成实际时间。

浏览器代理设好、访问目标站之后，终端开始逐条输出发现的漏洞：

![mm](/assets/img/2025-08-09-10-00-03.jpg)

每一行是一个漏洞，带插件名、严重级别和触发的 URL。扫完打开 HTML 报告看汇总：

![mm](/assets/img/2025-08-09-10-00-04.jpg)

报告按漏洞类型分组，每条可以展开看请求和响应的原文，拿去复现。

被动模式扫得全不全完全取决于你点得全不全。只打开首页就关，报告里就只有首页那几个请求的结果。

### **<span style="color:#3498db">三、和 Burp 串联</span>**

手工测试本来就要开 Burp，可以让流量先过 Burp 再转给 xray，这样 Burp 里留着全部请求用于手测，xray 同时在扫。

xray 照旧监听 `127.0.0.1:7777`。Burp 里打开 Settings 的 Network，在 Upstream proxy servers 里加一条，目标主机填 `*`，代理地址填 xray 的监听地址。

![mm](/assets/img/2025-08-09-10-00-02.jpg)

浏览器代理只设 Burp 的 `127.0.0.1:8080`。请求的路径是浏览器到 Burp，Burp 再转发到 xray，xray 转发到站点。Burp 的 HTTP history 里能看到原始请求，xray 的终端里能看到它检测出来的漏洞，两边互不干扰。

要注意证书。浏览器信任的是 Burp 的 CA，不是 xray 的，所以这种接法下只需要装 Burp 的证书。xray 拿到的是 Burp 解密后再发出的 HTTP 明文，它自己不用再解密一次。

### **<span style="color:#3498db">四、xray 主动扫描和服务扫描</span>**

不想人工点页面时，用自带的爬虫：

```bash
./xray_linux_amd64 webscan --basic-crawler http://testphp.vulnweb.com/ --html-output xray-crawler.html
```
{: .nolineno }

基础爬虫不执行页面里的 JavaScript，纯前端渲染的站点它几乎爬不到内容，这种站还是得用被动模式人工点，或者换成会渲染 JS 的爬虫把请求转给 xray。

爬虫没有浏览器的登录状态。要扫登录后的页面，在配置里给所有请求加 Cookie：

```yaml
http:
  headers:
    Cookie: session=abcdef123456
```
{: .nolineno }

这个头对爬虫和漏洞检测发出的请求都生效。Cookie 过期了扫描会静默退回到未登录状态，表现和 AWVS 一样，是结果突然变少。

**服务扫描**不走 HTTP 爬虫，直接对一个服务端口做检测，用来补 Web 扫描覆盖不到的协议。输入是 `host:port`：

```bash
./xray_linux_amd64 servicescan --target 127.0.0.1:8009 --html-output service.html
```
{: .nolineno }

批量时把目标写进文件，一行一个：

```bash
./xray_linux_amd64 servicescan --target-file targets.txt --json-output service.json
```
{: .nolineno }

```text
10.3.0.203:8009
127.0.0.1:8009
```
{: .nolineno }

社区版这里主要带的是针对具体服务的 POC，比如 Tomcat 的 AJP 协议文件读取。它不做通用的端口服务识别，目标端口要自己先用 nmap 扫出来再喂给它。

### **<span style="color:#3498db">五、两个怎么选</span>**

| 场景 | 用哪个 |
| --- | --- |
| 拿到一个站，想先有份整体报告 | AWVS，配好登录让它自己跑 |
| 已经在用 Burp 手测某个功能 | xray 被动模式接在 Burp 后面 |
| 只想确认某台服务器的某个端口有没有特定漏洞 | xray 的 servicescan |
| 站点大量使用前端渲染 | AWVS，或者 xray 被动模式人工浏览 |

两个一起上也常见：AWVS 跑一遍拿整体清单，xray 跟着手工测试补 AWVS 爬虫没点到的流程，比如需要多步操作才到的页面。

### **<span style="color:#3498db">注意</span>**

- 两个工具的检测请求都会真实打到目标上，可能写入数据、触发告警。扫生产环境前先把退出登录、删除、支付这类地址排除掉。
- xray 的 `hostname_allowed` 不填就会扫描所有流过的流量，浏览器开着后台页面时会扫到无关站点。
- AWVS 报告和 xray 报告里的漏洞都需要人工复核一遍。扫描器把可疑响应都收进来了，参数化的误报要自己剔掉再交给开发。
