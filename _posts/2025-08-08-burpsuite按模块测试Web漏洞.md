---
title: "Burp Suite：按模块测试 Web 漏洞"
date: 2025-08-08
categories: [知识仓库,工具使用]
tags: [BurpSuite,Proxy,Repeater,Intruder,Web漏洞]
---

Burp Suite 把 Web 测试拆成几个模块，流量从浏览器进来后先到 Proxy，再按需要送到别的模块。Proxy 负责看和改流量，Target 管目标范围，Repeater 用来把一个请求反复改了重发，Intruder 用来对一个位置批量替换，Decoder 和 Comparer 是两个小工具，做编码和比对。

社区版就包含上面这些，Scanner 自动扫描只有专业版才有，所以社区版的用法是手动把请求在模块之间传来传去。下面用实验站 `192.168.1.10` 说明每个模块做什么、模块之间怎么传数据。

### **<span style="color:#3498db">总结</span>**

| 模块 | 作用 | 什么时候用 |
| --- | --- | --- |
| Proxy | 拦截、查看、转发浏览器流量 | 全程开着，所有流量的入口 |
| Target | 整理访问过的站点结构，设置范围 | 划定只看哪个站，滤掉杂域名 |
| Repeater | 改一个请求反复重发 | 手动验证某个参数的行为 |
| Intruder | 对标记的位置批量填入字典 | 爆破目录、参数、口令 |
| Decoder | 编码和解码 | 处理 Base64、URL 编码 |
| Comparer | 并排比对两段内容 | 比较两次响应的差异 |

一条典型的路径是：浏览器的请求在 Proxy 里看到，右键 Send to Repeater 手动试，确认某个参数会受输入影响后，再 Send to Intruder 批量跑。

### **<span style="color:#3498db">一、Proxy：拦截和历史</span>**

先把浏览器代理设到 `127.0.0.1:8080`，访问 `http://burp` 下载 CA 证书装进浏览器，HTTPS 才能解出来。

Intercept 是拦截开关。打开时每个请求都会停在这里等你处理，可以改完再放行，也可以直接丢弃。

![mm](/assets/img/2025-08-08-10-00-01.png)

图里这个请求被停住了。上面一排按钮里 Forward 是放行，Drop 是丢弃，Intercept is on 是当前开关状态，点一下变成 off 就不再拦截。请求正文可以直接改，比如改一个参数的值再放行，看服务器怎么响应。

拦截开着会挡住后面所有页面加载，看流量的时候一般关掉它，去 HTTP history 里翻：

![mm](/assets/img/2025-08-08-10-00-02.png)

历史记录按时间列了每一个请求，带主机、方法、URL、参数和状态码。点中一行，下面分 Request 和 Response 两个窗口看原文。过滤条件在顶部，可以按状态码、MIME 类型、扩展名筛。

对一条记录点右键，Send to Repeater 和 Send to Intruder 是最常用的两个，请求会原样拷到对应模块，原来的历史记录不动。

### **<span style="color:#3498db">二、Target：划定范围</span>**

历史记录里会混进浏览器自己访问的各种域名，广告、统计、更新检查都在。Target 的 Site map 把访问过的站点按树状列出来，在目标站点上右键 Add to scope，把它划进范围。

![mm](/assets/img/2025-08-08-10-00-03.png)

划定之后回到 Proxy 的 HTTP history，打开过滤里的 Show only in-scope items，列表就只剩目标站的请求。Intruder 和扫描也都以 scope 为准，所以这一步越早做越好，不然批量跑的时候会把字典打到不相干的站上。

### **<span style="color:#3498db">三、Repeater：反复修改重发</span>**

Repeater 的界面左边是请求，右边是响应。改完左边点 Send，右边就更新。

适合拿来确认一个判断。比如怀疑 `id` 参数有注入，就在这里把值改成 `1'`、`1 and 1=1`、`1 and 1=2`，每次看响应的状态码和长度有没有变化。每次修改和对应的响应都留在这个标签页里，比在浏览器地址栏里改再回头翻历史清楚。

请求可以另存为新标签页，一个标签页验一个点，互不影响。

Repeater 里确认某个位置值得批量测试后，右键 Send to Intruder 接着往下。

### **<span style="color:#3498db">四、Intruder：批量替换</span>**

Intruder 分 Positions、Payloads、Settings 三步，再加结果页。

**Positions** 决定替换哪里。Burp 会自动用 `§` 把每个参数值标出来，不需要动的点 Clear 掉，只留要测的位置。

![mm](/assets/img/2025-08-08-10-00-04.png)

图里 `uid` 的值被一对 `§` 包住，表示字典内容会填到这个位置。右边 Attack type 是多位置时的组合方式：

![mm](/assets/img/2025-08-08-10-00-05.png)

| 类型 | 行为 | 适用 |
| --- | --- | --- |
| Sniper | 一次只替换一个位置，字典轮流填入 | 单个参数测试，最常用 |
| Battering ram | 所有位置填同一个值 | 同一个值出现在多个地方 |
| Pitchfork | 多个位置各用各的字典，按行对齐同时推进 | 用户名和密码有对应关系 |
| Cluster bomb | 多个位置的字典两两组合 | 组合爆破，请求量是各字典长度相乘 |

只测一个参数用 Sniper。Cluster bomb 要算好数量，两个长度 100 的字典就是一万个请求。

**Payloads** 决定填什么。Payload set 选位置，Payload type 选 Simple list 后在下面贴字典，一行一个。也有内置的类型，比如数字范围、日期、用户名生成器，不用字典时用这些。

Payload processing 可以给每个条目加前缀后缀或者做编码，比如统一做 URL 编码，省得字典里自己处理特殊字符。

**结果**按状态码和长度排序就能看出异常项。大部分请求返回同一个长度，说明服务器给的是同一类响应；长度明显不同的那几条就是有效输入。

![mm](/assets/img/2025-08-08-10-00-06.png)

图里按响应长度排过序，长度偏离的那一行就是要回头看的。点开可以看完整的请求和响应，确认是登录成功、报错信息不同，还是仅仅多了一段时间戳。

社区版的 Intruder 有请求频率限制，跑大字典会很慢。只是做目录和参数爆破的话，dirsearch、ffuf 更快，Intruder 的优势是能对任意位置、任意编码方式下手，比如打一个 JSON body 里的嵌套字段。

### **<span style="color:#3498db">五、Decoder 和 Comparer</span>**

这两个是辅助，不直接跟目标通信。

Decoder 做编码转换。把一段内容贴进去，右边选编码或解码方式，支持 URL、Base64、HTML、ASCII hex，可以多层叠，比如先 URL 解码再 Base64 解码。看到响应里有一长串看不懂的字符时先丢这里试。

Comparer 并排比较两段文字。从 Repeater 或 Intruder 的响应上右键 Send to Comparer，送两条进去，选 Words 或 Bytes 比对。用在两次请求只差一个参数、想看响应到底哪里变了的时候，比肉眼对着两段响应找快。

### **<span style="color:#3498db">注意</span>**

- Intercept 用完记得关。开着去干别的，浏览器会一直转圈，因为请求都被停在 Burp 里没放行。
- 先设 scope 再跑 Intruder。默认字典会打在当前位置上，位置选错或者范围没限制，会把请求发到不在测试范围内的主机。
- 社区版没有自动扫描，上面的流程都是手动的。需要批量跑已知漏洞模板的，交给 nuclei 或 Nessus，Burp 用来细看和验证。
