---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 69 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方注册表被报告遭入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：大量安全修复并初步应对经典密码学风险](#item-tech-news-2) ⭐️ 8.0/10
3. [CCC 演讲聚焦 Starlink 用户终端破解与披露](#item-tech-news-3) ⭐️ 8.0/10
4. [中国首部人工智能法草案首次提请人大审议](#item-tech-news-4) ⭐️ 8.0/10
5. [Cacti 严重漏洞：nginx 特定配置可免登录创建管理员](#item-tech-news-5) ⭐️ 8.0/10
6. [Linux man-pages 据报因资金不足停止维护](#item-tech-news-6) ⭐️ 7.0/10
7. [Umber-Finch-check：自查疑似 Claude 文件是否运行](#item-tech-news-7) ⭐️ 7.0/10
8. [DeepSeek 工程师自述译文引发翻译与 AI 讨论](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 被指在 Claude Desktop 植入可远程解锁的加密组件](#item-tech-news-9) ⭐️ 7.0/10
10. [Windows 木马瞄准 AI 开发环境](#item-tech-news-10) ⭐️ 7.0/10
11. [QBasically：虚拟 QBASIC 环境引发怀旧与教学讨论](#item-tech-news-11) ⭐️ 6.0/10
12. [Linux 拟为文件描述符增加可附加的封印机制](#item-tech-news-12) ⭐️ 6.0/10
13. [日本 12 月 27 日起免除无驾驶座自动驾驶车方向盘等要求](#item-tech-news-13) ⭐️ 6.0/10
14. [宇树开源 Dex5-S 转笔与视觉遥操作技能](#item-tech-news-14) ⭐️ 6.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 的 MoE 扩散推理](#item-tech-blog-1) ⭐️ 8.0/10

**AI 开源项目**
1. [LMCache 发布面向 Rebellions RBLN NPU 的 nightly wheel](#item-ai-projects-1) ⭐️ 6.0/10
2. [LMCache 发布 nightly-rocm：面向 AMD Instinct 的 ROCm 7.2 每日构建 wheel](#item-ai-projects-2) ⭐️ 5.0/10
3. [LMCache 发布 nightly 构建：新增 CUDA 13.0 的 Linux 轮子](#item-ai-projects-3) ⭐️ 5.0/10

**推特新闻**
1. [宝玉推荐 Open Artifacts 播客精华摘要模板：一键生成文字版播客摘要与截图](#item-twitter-news-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方注册表被报告遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

一篇关于 Ansible Galaxy 的博客文章称，这个官方注册表遭到入侵，并提示自 12 月 7 日以来直接或通过镜像、缓存下载过集合的组织核验完整性。当前材料没有提供入侵细节、受影响集合范围或官方确认，因此相关判断仍以该报告和社区转述为依据。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方的内容注册中心，用户和 CI/CD 流程从中下载 collections 等自动化内容。Lava 的安全报告称，Galaxy 于 2026 年 12 月 7 日遭零日漏洞攻击，直到 12 月 26 日才被发现，站点随后下线；因此报告建议对自 12 月 7 日起直接或经由镜像、缓存下载的 collections 进行完整性核验。

**「影响与应对」** 对使用 Ansible Galaxy 的团队而言，风险集中在从可信注册表获取的 collection：Lava 称攻击者利用注册表零日漏洞推送恶意更新，StepSecurity 则表示已恢复攻击者上传内容、发现其针对 Galaxy 凭据和用户的 GitHub OAuth token，并核验了 1,026 个 collection 版本。因此，自 12 月 7 日起直接或通过镜像、缓存下载过 collection 的组织应核对完整性，并检查相关 Galaxy 凭据与 GitHub OAuth 授权是否需要撤销或轮换。

**「社区讨论」** 评论中，andreashaerter 指向一份在 Ansible 论坛交叉发布的排查说明，内容涵盖已安装集合和角色的版本、路径、来源与日期；frostbyte64 则认为包管理器仓库目前风险最高。

<details><summary>参考链接</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy compromise on 7 December 2026, collections to check</li>
<li>Ansible Galaxy Compromise Tied to Zero-Day, Site Offline</li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#supply chain security`, `#Ansible`, `#open source security`, `#DevOps`, `#security incident`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：大量安全修复并初步应对经典密码学风险](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，面向部署 SSH 基础架构的管理员带来数量空前的错误修复，其中一些具有安全影响；发布说明称，从 10.6 到 10.7 的 2.5 个月里提交的变更比整个 2025 年还多。该版本也是 OpenSSH 项目对经典密码学日益增长的不确定性作出的初步回应，特别涉及有限域密码学和 256 位素数域椭圆曲线密码学，但尚不等同于完成抗量子迁移。社区评论还提到，该版本开始在这一层放弃压缩。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 10.6 已引入混合后量子签名算法 ssh-mldsa44-ed25519，并停用 ssh/sshd 的 LZ77 字典编码器以降低侧信道风险（Horizon 2026 年 10 月 7 日日报）。10.7 是这一方向上的后续版本；其发布说明称，该版本是 OpenSSH 对经典密码学不确定性增长的初步回应，尤其涉及有限域和 256 位素域椭圆曲线。

**「升级与兼容影响」** 对运行 SSH 服务的组织而言，10.7 引入的量子抗性密钥交换和 ML-DSA-87 复合签名等能力需要客户端与服务器两端都升级后才能协商使用，因此混合版本或发行版更新滞后的环境不会立即获得这些保护。同时，上游已预告未来版本将先在服务器端默认关闭压缩，依赖压缩的部署应提前检查相关配置。

**「社区讨论」** 有评论者欢迎放弃 SSH 层压缩，认为这更符合关注点分离，并避免相关的密码学风险；也有人提醒，升级需要两端配合且发行版传播可能耗时数月。讨论还涉及改用 ECDSA 后的随机数重用与虚拟机 RNG 配置等运维问题，以及 Noise 等替代握手协议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/1098980/">2026-10-07 — OpenSSH 10.6 adds post-quantum signatures, deprecates scp -R</a></li>
<li>OpenSSH 10.7 ships unprecedented bug fixes and post-quantum defaults | LavX News</li>
<li>OpenSSH 10.7 logs 274 Anthropic scanner fixes, speeds up releases | MLQ.ai</li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#SSH`, `#release notes`

---

<a id="item-tech-news-3"></a>
### [CCC 演讲聚焦 Starlink 用户终端破解与披露](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

CCC 2026 的一场演讲以“破解 Starlink 用户终端”为题，介绍针对这一广泛部署终端的硬件与嵌入式安全研究。当前材料仅提供会议链接，未给出漏洞的技术细节，也没有独立信息确认厂商的修复情况。Hacker News 上的讨论主要围绕漏洞披露速度与后续加固展开。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 该报告是 2026 年 12 月 27 日在 Chaos Communication Congress（40C3）举行的一场约 39 分钟演讲，讲者为 0x6fe1be2 与 berndoJ。会议资料称，由于近期冲突，Starlink 已成为国家行为体试图干扰、瘫痪的重要目标；演讲者则介绍了一条针对 Starlink 用户终端的全链路利用链。

**「本地网络用户应确认固件已修复」** 在修复前，本地网络中的攻击者可将 sxtftpd 的栈溢出（CVE-2026-90478）与 Linux io\_uring 漏洞（CVE-2025-40364）串联，取得 Starlink 用户终端的 root 权限。用户应确认终端固件已包含修复；据研究者报告，SpaceX 在报告当日完成修补，并追加了叠加于 AppArmor 的 seccomp 沙箱、栈金丝雀和 PAC 等加固。

**「社区讨论」** 有评论称，SpaceX 在收到报告当天修复了 TFTP 守护进程，并支付 10 万美元、送两名学生前往雷德蒙德，协助用 PAC、MDWE 和 seccomp 加固其余软件栈；这些说法属于评论者的陈述，未在给定材料中得到独立核实。另有评论质疑为何不先告知乌克兰方面，也有人提到需要到视频说明标题上方寻找录播链接。

<details><summary>参考链接</summary>
<ul>
<li>A SpaceX Odyssey: Hacking the Starlink User Terminal - media.ccc.de</li>
<li>A SpaceX Odyssey: Hacking the Starlink User Terminal | Tech Bytes</li>
<li>Starlink User Terminal (Dishy) sxtftpd Stack Overflow (CVE-2026-90478) Chained with Linux io_uring CVE-2025-40364 for Local-Network Root (Patched)</li>
<li>40C3: Researchers demonstrate root access to Starlink user terminal | heise online</li>
<li>Researchers Achieve Full Root Control of a Starlink Dish Over the Network — Chip Dispatch</li>

</ul>
</details>

**标签**: `#security research`, `#embedded systems`, `#hardware hacking`, `#responsible disclosure`, `#satellite internet`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案首次提请人大审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能法草案进入人大审议程序。草案共 6 章 81 条，涉及人工智能发展、安全治理和国际合作，并为各行业应用发展预留制度空间。草案提出建立覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系，并就不履行安全义务、导致安全风险或严重后果的行为规定法律责任。目前草案仍处于初次审议阶段，尚未成为生效法律。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 据新华社报道，《人工智能法（草案）》被定位为中国人工智能领域的基础性、综合性立法，其内容以自主创新、应用牵引、生态协同、开放共赢为原则。此次只是全国人大常委会的初次审议，公开报道尚未披露逐条条文细节。

**「影响」** 由于草案尚未通过，公开摘要也未披露具体义务、分类标准和处罚幅度，人工智能研发与部署方目前无法据此确定最终合规要求，仍需等待草案全文及后续审议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www1.xinhuanet.com/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">人大常委会丨人工智能法草案提请全国人大常委会会议初次审议-新华网</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#legislation`, `#tech policy`

---

<a id="item-tech-news-5"></a>
### [Cacti 严重漏洞：nginx 特定配置可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具存在一个严重漏洞：在 1.2.0 至 1.2.31 版本上，当 nginx 未先检查文件是否存在就将请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。该漏洞评分为 9.8，目前尚无修复版本或 CVE 编号，以 GHSA-qpc4-4j9q-wc9g 跟踪，且概念验证代码已公开；研究人员已在实验室复现，并称三种配置可阻止攻击。公告表示尚无确认的攻击活动，建议限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查账户与 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是开源网络监控工具，其 Web 界面依赖 PHP 处理请求。此次问题与 nginx 向 PHP-FPM 转发请求时未先校验文件是否存在的配置方式有关；公开的安全公告 GHSA-qpc4-4j9q-wc9g 于 2026 年 12 月 27 日发布，将该问题归类为 CWE-288 认证绕过，并列出 1.2.0 至 1.2.31 为受影响版本。

**「影响与缓解建议」** 在修复版本发布前，运行 Cacti 1.2.0–1.2.31 的管理员需要把重点放在 nginx 配置上：为每个将请求交给 PHP-FPM 的 PHP location 添加文件存在检查，或设置 cgi.fix\_pathinfo=0；否则在该配置条件下，公开的 PoC 可被用来免登录创建永久管理员账户。由于该漏洞可用于留下持久化账户，除限制访问外，还应审计现有管理员账户与 SNMP 字符串。该漏洞目前没有 CVE 编号，也未进入 CISA KEV，需以 GHSA-qpc4-4j9q-wc9g 跟踪；截至 2026 年 12 月 28 日，没有确认的在野攻击。

<details><summary>参考链接</summary>
<ul>
<li>Cacti GHSA-qpc4-4j9q-wc9g: admin account, no login | Tuskira</li>
<li>Cacti Authentication Bypass: Exposure and Fix (Video) - Phoenix Security</li>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts ...</a></li>
<li><a href="https://dailysecurityreview.com/resources/cacti-login-bypass-has-public-exploit-and-no-patched-release/">Cacti Login Bypass Has Public Exploit and No Patched Release</a></li>
<li><a href="https://blog.ostorlab.co/cacti-auth-bypass-ghsa-qpc4-4j9q-wc9g.html">Cacti Auth Bypass Creates Admin Account (GHSA-qpc4-4j9q-wc9g)</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Linux man-pages 据报因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目据报因资金不足已停止维护，这使依赖该手册页查询接口和系统行为的开发者失去一个持续更新的核心文档来源。现有条目未提供停更时间、相关帖文作者或后续维护安排，因此目前尚不清楚该项目是否会有接替者。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目由 Alejandro Colomar 维护；据相关报道，他于 2026 年 12 月 25 日宣布将“临时且无限期”停止 Linux man-pages 和 shadow 项目的工作，并表示项目在经济上已无法维持。报道还指出，该项目赞助方已从五家减少到三家。

**「影响」** 若停更状态持续，新增或变更的接口行为可能无法及时反映在该项目的页面中，开发者在查阅手册页时需要另行核对内核文档、发行版维护的版本或源码。

**「社区讨论」** 评论区围绕 AI/LLM 能否填补文档维护缺口展开争论：wqtz 认为技术写作岗位受 AI 冲击最重，而 NordSteve 和 jesol 则报告 LLM 生成的文档常需大量人工指导，且不应直接作为面向人的说明或设计定论。prototyp 肯定优质 man page 的清晰写法，但认为 LLM 有助于复现这种写作。

<details><summary>参考链接</summary>
<ul>
<li>Linux man-pages are no longer maintained due to lack of funding | Tech Bytes</li>
<li>Linux man-pages maintainer halts work after sponsors fall from five to three | MLQ.ai</li>
<li>Linux man-pages maintainer stops work as sponsors fall from five to three</li>

</ul>
</details>

**标签**: `#linux`, `#open-source`, `#documentation`, `#software-maintenance`, `#funding`

---

<a id="item-tech-news-7"></a>
### [Umber-Finch-check：自查疑似 Claude 文件是否运行](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 上出现了名为 Umber-Finch-check 的自查工具，用于检查一份被指可疑、与 Claude 相关的可执行文件是否曾在设备上运行。现有材料没有给出该文件的名称、检测路径、支持平台或判定方法，也没有独立证据证实相关指控，因此它目前只是针对一项有争议说法的核查工具，并非已确认的安全事件或 Anthropic 的官方结论。该项目的用途是让用户在本机自行检查。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** 此前有报道称，Claude Desktop 中的隐藏组件“umber-finch”会在用户不知情或未同意的情况下扫描设备，由此引发“间谍软件”指控。Tom&\#x27;s Hardware 随后报道称，Anthropic 已禁用这一设备检查组件；当前工具要核查的，正是设备上是否曾运行过相关的可疑 Claude 可执行文件。

**「实际影响」** 对希望自行核查的用户，运行该工具前需要先审查其代码或确认它会读取哪些本地位置，因为现有材料未说明检测范围，也没有独立验证其判定可靠性。

**「社区讨论」** Hacker News 评论中，有人认为若隐私政策未提及，这类行为可能违法，并预测 Anthropic 可能在欧盟面临罚款；也有人反问它与普通回传遥测或操作系统常见行为有何不同。另有评论者主张公开检测步骤和受影响位置，而不是只让用户下载脚本。

<details><summary>参考链接</summary>
<ul>
<li>Claude Desktop device-scanning module sparks spyware claims | Cybernews</li>
<li>Anthropic disables hidden Claude Desktop device-inspection test following &#x27;spyware&#x27; accusations — &#x27;Umber Finch&#x27; component could tally keypresses, check open ports, and scan hardware to detect misuse | Tom&#x27;s Hardware</li>

</ul>
</details>

**标签**: `#security`, `#privacy`, `#Anthropic Claude`, `#telemetry`, `#detection tool`

---

<a id="item-tech-news-8"></a>
### [DeepSeek 工程师自述译文引发翻译与 AI 讨论](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

一篇由 DeepSeek 工程师撰写的中文自述被译成英文并在 Hacker News 上发布，读者主要围绕译文准确性和文章延伸出的 AI 议题展开讨论。可核实的具体争点包括一句关于“人类黄金时代的错觉”的译法，以及开源模型、本地运行和 AGI 预期；提供的材料未包含文章正文。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** 该文由 Fred Gao 翻译并附介绍，原文是 DeepSeek 工程师 Liu Shengyu 所写的年末随笔；据 Fred Gao 介绍，Liu Shengyu 的日常工作是编写 GPU kernel，即在 AI 模型内部执行大量数学计算的底层小程序。随笔谈到了中美 AI 竞赛、人类未来，以及一个如今已像“失落黄金时代”的夏天，并描述编码智能体如何从边缘任务进入他过去亲手完成的设计与实现工作。

**「社区讨论」** 有评论者指出，译文弱化了原文对“错觉”的表述，原文明确说那只是“人类黄金时代的错觉”，另有人称现有译文相当主观并贴出用 Gemini 生成的更直译版本。另有评论者认为，开源模型若能在普通人的本地机器上完成简单任务，就能减少对大型数据中心的依赖；也有人以该文对比 Anthropic 工程师的言论，并质疑当前 LLM 在扣除知识因素后是否真比普通人更聪明，以及“RSI”为何尚未出现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://intelligentartifact.com/posts/inside-the-mind-of-a-deepseek-engineer/">Inside the Mind of a DeepSeek Engineer — Fred Gao</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#AI research culture`, `#open-source AI`, `#translation analysis`, `#Hacker News discussion`

---

<a id="item-tech-news-9"></a>
### [Anthropic 被指在 Claude Desktop 植入可远程解锁的加密组件](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Hacker News 上的一项讨论围绕针对 Claude Desktop 的指控展开：Anthropic 被指随应用分发了一个 255 KB、仅含密文且没有本地解密密钥的二进制文件 resources/umber-finch.bin。评论者称，若 Anthropic 在服务端开启开关，应用会通过 /device\_check\_token 接收解密密钥，随后把另一份加密报告传回 Anthropic，使检查网络流量的人也无法看清上报内容。该帖声称一名 Anthropic 工程师确认植入“特洛伊木马”，但现有材料只有社交媒体说法，缺少一手技术文档，因此恶意定性和具体数据内容均未得到证实。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「事件背景」** 据 Cybernews 报道，一名开发者逆向分析 Claude Desktop 时发现名为 Umber Finch 的加密模块，据称它会等待服务器指令、扫描设备并将加密报告回传 Anthropic；GitHub 上的检查工具也记录到 LiteLoaderCC 在 2026 年 12 月发现了该模块。后续报道称，该组件可能生成包含硬件标识、TPM 与 Secure Boot 状态、代理和端口数据以及键盘鼠标输入计数的 136 字段报告，Anthropic 已将其禁用，但尚未说明实际收集了哪些数据。Addy Osmani 则表示，该功能是为了发现账号农场和转售者。

**「对用户的影响」** Anthropic 已在 Windows 和 macOS 版 Claude Desktop 中停用被逆向研究者称为 “Umber Finch” 的设备扫描模块，该模块此前可在服务端指令下检查本机并把加密报告回传。由于此机制按 Anthropic 的说法属于未公开测试、且回传内容在本地加密，依赖该客户端处理高敏感数据的用户需要重新评估自身的信任边界，而不能仅凭检查本机网络流量来判断它上传了什么。

**「社区讨论」** 部分评论者把焦点放在可审计性上：tekacs 解释称，无论实际回传数据是否恶意，服务端下发密钥并加密回传都让外部无法检查；AlexErrant 和 nperez 则质疑，以“做好事”为由要求用户信任加密代码，已严重损害信任。Humans 提出更宽泛的风险，认为连接第三方推理服务的 Claude Code 或任何 harness 拥有完整本地 shell，真正危险在于可信推理服务被攻破，而非这段二进制本身。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>
<li><a href="https://www.makeuseof.com/claude-desktop-ran-153-hidden-checks-on-pcs-in-a-secret-anthropic-test/">Claude Desktop ran 153 hidden checks on PCs in a secret ... - MUO</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Claude Desktop`, `#privacy`, `#reverse engineering`, `#supply chain`

---

<a id="item-tech-news-10"></a>
### [Windows 木马瞄准 AI 开发环境](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日称，境内发现针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务，并通过延时休眠和反调试等手段规避检测；它可利用 CPU 和 GPU 算力运行 7 款挖矿程序、挖掘 30 余个币种，同时窃取 Claude Code、Cursor IDE 等 AI 编程助手、Telegram 和 Discord 等即时通信软件以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景：系统服务驻留与凭据风险」** 以 Windows 系统服务形式运行，是恶意程序常见的驻留方式：它可随系统启动在后台长期运行，并借延时休眠和反调试逃避常规检测。此次被点名的人工智能编程助手、即时通信软件与浏览器，都会在本地保存登录凭据；一旦这些凭据被窃取，攻击者便可直接冒用相应账户。

**「影响与应对」** 受影响的主要是在 Windows 上使用 Claude Code、Cursor IDE 等 AI 编程助手，以及 Telegram、Discord 和浏览器登录状态的开发者与团队：这些本地保存的登录凭据一旦被窃取，既可能造成敏感信息泄露，也可能被用于滥用账户；同时，被劫持的 CPU/GPU 算力会直接挤占本地开发和训练资源并带来额外开销。由于该病毒以系统服务形式驻留，并用延时休眠、反调试来规避检测，事后排查并不止于重装受影响的软件，而需检查系统服务与进程持久化痕迹，并轮换上述工具和浏览器中保存的凭据。

**标签**: `#security`, `#malware`, `#AI development tools`, `#credential theft`, `#Windows`

---

<a id="item-tech-news-11"></a>
### [QBasically：虚拟 QBASIC 环境引发怀旧与教学讨论](https://www.qbasically.com/) ⭐️ 6.0/10

QBasically 是一个面向想重温 DOS 时代 BASIC 编程体验的用户和编程入门学习者的虚拟 QBASIC 环境。它在 Hacker News 上获得 212 分和 87 条评论，讨论集中在复古编程体验、BASIC 是否适合作为入门语言，以及它与经典 QBASIC 的兼容性。评论者报告其在 PRINT USING 命令和 AS 子句处理上存在问题，打开 SNAKE.BAS 示例时还会触发内部 TypeError 错误（无法读取 null 的 close 属性，位于第 10985 行）。

hackernews · mysterydip · 12月28日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=51089265)

**「背景：QBasic 与浏览器复刻」** QBasic 是微软 DOS 时代的集成开发环境与解释器，其语言内核来自 QuickBASIC 编译器及解释器，蓝色编辑器界面和无需编译步骤的语法使它在 1990 年代成为常见的编程入门环境。QBasically 把这一环境搬进浏览器，提供经典蓝色编辑器、图形、声音以及 QB64 扩展，并称无需安装或注册账号即可使用。

**「社区讨论」** 有评论者报告了实际使用中的兼容性问题：vunderba 称 QBasically 与许多其他模拟器一样，在 PRINT USING 命令和 AS 子句处理上存在问题；hackyhacky 表示打开 SNAKE.BAS 示例时出现 TypeError 内部错误。讨论还延伸到 BASIC 的教学价值，hn\_submit 反驳“BASIC 会养成坏习惯”的说法，认为它能让初学者建立继续学习编程的信心，epenn 则分享了早年用 QBasic 制作文字冒险游戏的经历。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/QBasic">QBasic - Wikipedia</a></li>
<li><a href="https://www.qbasically.com/">QBasically: basically QBasic, in your browser</a></li>

</ul>
</details>

**标签**: `#QBASIC`, `#retro-computing`, `#programming-education`, `#emulators`, `#developer-tools`

---

<a id="item-tech-news-12"></a>
### [Linux 拟为文件描述符增加可附加的封印机制](https://lwn.net/Articles/1114754/) ⭐️ 6.0/10

Linux 内核开发者 Josef Bacik 提出了第三版补丁系列，拟允许文件描述符持有者为其附加“封印”（seals），以限制后续可执行的操作。持有文件描述符通常还能以不同访问模式重新打开文件、调用 ioctl\(\) 或重新绑定套接字；该提案针对文件描述符跨进程传递且发送方不完全信任接收方的场景，限制其中部分能力。目前这仍是拟议机制，现有材料未给出具体 API、合入时间或采用情况。

rss · LWN.net · 12月28日 16:15

**「背景：文件描述符与封印机制」** 在 Unix/Linux 中，文件描述符是进程内用于标识文件、管道或套接字等 I/O 资源的句柄；进程持有描述符，也就获得了对该资源执行相应操作的能力。该 v3 补丁系列将“seal（封印）”用于打开的文件，补丁说明提到可通过 openat2\(\) 直接获得从一开始就带有封印的文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/File_descriptor">File descriptor - Wikipedia</a></li>
<li><a href="https://patchew.org/linux/20261218-b4-ofd-seals-v3-0-93593b025d9b@bacik.io/">[v3] fs: add seals to open files | Patchew</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#file descriptors`, `#security`, `#open source`, `#LWN`

---

<a id="item-tech-news-13"></a>
### [日本 12 月 27 日起免除无驾驶座自动驾驶车方向盘等要求](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 6.0/10

日本国土交通省 12 月 25 日宣布修订车辆安全标准，自 12 月 27 日起，对不设驾驶座的自动驾驶车免除方向盘、踏板和后视镜等要求；该豁免仅限手动驾驶速度不超过每小时 6 公里的车辆。碰撞乘员保护标准的豁免只适用于无驾驶座货车，乘用车和巴士仍须达标。修订还引入联合国 3 级、4 级自动驾驶国际标准，要求安全性不低于具备能力且谨慎的人类驾驶员，新型车自 2027 年 1 月 30 日起适用，继续生产车型自 2028 年 9 月 1 日起适用。

telegram · zaihuapd · 12月28日 02:34

**「背景」** 日本原有车辆安全标准围绕人工驾驶配置制定，车辆认证通常要求配备方向盘、踏板和后视镜等控制装置。此次修订为不设驾驶座的自动驾驶车单列豁免，使这类车辆不再因缺少人工控制装置而无法满足相关条款；但豁免并未取消碰撞乘员保护要求，乘用车和巴士仍须达标，只有无驾驶座货车可获该项豁免。

**「影响」** 对车企来说，豁免只涵盖手动驾驶速度不超过每小时 6 公里的车辆，因此实际受益的是园区、场站或低速接驳等场景的无驾驶座车型；乘用车和巴士即便取消方向盘，仍需满足碰撞乘员保护标准。同时，新车型从 2027 年 1 月 30 日起必须符合联合国 3 级、4 级自动驾驶标准（在产车型为 2028 年 9 月 1 日），这只会免除部分设备要求，相关产品仍需通过软件与运营层面的审批。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://teslanewswire.com/articles/japan-mlit-driverless-vehicles-exempt-steering-wheel-pedal-rules-december-27-cybercab-dec-2026">Japan Exempts Driverless Cars From Steering Wheel Rules Dec. 27</a></li>
<li><a href="https://auto.timesofindia.com/news/cars/japan-relaxes-rules-for-driverless-cars-is-tesla-cybercab-coming-next/articleshow/137107110.cms">Japan Relaxes Rules for Driverless Cars: Is Tesla Cybercab ...</a></li>
<li><a href="https://autos.yahoo.com/ev-and-future-tech/articles/japan-drops-steering-wheel-pedal-151000353.html;_ylt=A2RQcFavCDNrkgIAaHlXNyoA;_ylu=Y29sbwN1cy13ZXN0LTIEcG9zAzEEdnRpZAMEc2VjA3Ny">Japan Drops Steering-Wheel and Pedal Rules for Driverless ...</a></li>
<li><a href="https://shattered.io/japan-drops-steering-wheel-rule-dec-27-cybercab-not-approved-6-kmh-dec-26/">Tesla Cybercab Japan: Wheel Rules Drop Dec. 27, 6 km/h Cap</a></li>

</ul>
</details>

**标签**: `#autonomous vehicles`, `#vehicle safety standards`, `#Japan regulation`, `#UN ADS standards`, `#transport policy`

---

<a id="item-tech-news-14"></a>
### [宇树开源 Dex5-S 转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 6.0/10

宇树于 12 月 28 日宣布，已完全开源 Dex5-S 灵巧手的转笔和视觉遥操作两项技能，代码分别托管在两个 GitHub 仓库。演示显示，视觉遥操作可用摄像头捕捉手部骨架，并实时映射到 22 自由度机械手，设备反馈延迟为 2 至 3 毫秒，还支持校准、暂停、录制和切换摄像头。宇树称这些技能上手简单、效果不错，但现有信息未提供仓库链接、性能基准或许可证细节，相关效果仍属厂商说法。

telegram · zaihuapd · 12月28日 13:37

**「开源仓库与前置条件」** 此次发布对应 GitHub 上的两个公开仓库：unitree\_dex5s\_vision\_teleop 和 unitree\_dex5s\_pen\_spin。视觉遥操作仓库明确说明，开源内容不包含宇树闭源的硬件桥接（dex5\_lonicera）及逐台标定文件。转笔仓库基于 SuperMimic 流程，用强化学习让 Dex5-S 模仿人体动作，并附有参考动作、关节参数和训练配置。

**「影响」** 机器人研究者和爱好者可获取这两项技能的代码，用于复现转笔动作或搭建摄像头驱动的遥操作；但现有信息未给出仓库链接、许可证和硬件兼容要求，实际复用或商业使用前需先核实这些条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_vision_teleop">Unitree Dex5-S Vision Teleoperation - GitHub</a></li>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin">GitHub - unitreerobotics/unitree_dex5s_pen_spin: Dexterous ...</a></li>

</ul>
</details>

**标签**: `#robotics`, `#open source`, `#dexterous manipulation`, `#teleoperation`, `#Unitree`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 的 MoE 扩散推理](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 是 482B 参数、可同时生成视频与立体声音频的扩散 Transformer，其中 36 层为 MoE；单次前向约激活 26.72B 参数，却要承载 463.86B 路由专家参数和数十万视频 token 的长序列注意力。vLLM-Omni 要在 Day-0 支持它，核心难题是如何共同安排专家权重与显存、长序列注意力以及跨卡通信。

**「方案」** 作者按路由头切分专家：16 个头各有 256 个专家并做 top-8，八路 Ulysses 下每卡持有 2 个头及全部 512 个专家，all-to-all 只传每 token 每头 512 维向量。B300 上把 FlashInfer 路由专家从 BF16 换为 NVFP4，峰值显存由 173.42 GiB 降至 89.41 GiB（48.4%），生成时间 113.36 秒对 111.58 秒，但仅测一次，作者不认为 1.78 秒加速可复现；MXFP8 为 114.73 GiB/114.15 秒，RGB 平均绝对误差从 1.44 升至 7.23，且未评音频与口型。注意力侧，Sol-Attn 以 64-token 块摘要近似部分视频交互，同时保持音频、文本和参考块稠密，在 93,795 token 输入上 RTX PRO 6000/5090 分别获 3.55×/3.31× 算子加速，但 B300 视频基准仍用稠密注意力。更快的注意力压缩了预取窗口：H100 四秒片段有 6.25% 预取未及时完成、平均等待 180 ms/GPU，服务时间仍从 62.16 秒降至 39.81 秒；B200 常驻层从 8 增至 22 使每步流量降 43.6%，单步只快 16.9 ms（0.9%），初始拷贝却多 608.7 ms，尚不能判断整请求快慢。B300 离线基准 8 卡均值由 131.12 秒降至 120.57 秒（8.0%），4 卡由 306.87 秒降至 246.03 秒（19.8%），但布局不同，不能全归因于卡数翻倍。

**「启示」** 超大 MoE 扩散模型的服务优化必须把专家切分、低精度取舍、注意力加速和权重预取当作相互制约的系统来测；显存与算子收益只有连同输出差异和端到端延迟一起报告，才具有决策价值。

**标签**: `#mixture-of-experts`, `#diffusion inference`, `#quantization`, `#GPU memory offload`, `#distributed serving`

---

## AI 开源项目

<a id="item-ai-projects-1"></a>
### [LMCache 发布面向 Rebellions RBLN NPU 的 nightly wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 6.0/10

LMCache 发布 nightly-rbln 轮子，基于 dev 分支、面向 torch-rbln 0.12.0（torch 2.13.0+cpu）构建，为 Rebellions RBLN NPU 提供安装包，属于实验性每日构建。

github · github-actions\[bot\] · 12月28日 07:35

**「解决的痛点」** 此前 LMCache 的安装分发主要面向通用 GPU 环境，RBLN NPU 用户需要自行解决后端适配与依赖装配问题。该 wheel 提供可直接 pip 安装的软件包（lmcache==0.5.10.dev229+rbln），同时把 torch-rbln、rebel-compiler 和 RBLN 驱动保留为宿主机自有依赖、不打进轮子，从而避免与宿主环境中的驱动/编译器版本冲突，简化了在已装好 torch-rbln 与 rebel-compiler 的环境中的部署流程。

**「背景与影响」** 这次发布是 LMCache 面向 Rebellions RBLN NPU 的 nightly wheel，核心作用是把 LMCache 的 KV 缓存层适配到新的硬件后端。LMCache 本身定位为 LLM 推理的 KV 缓存管理层，支持缓存复用、卸载、压缩以及跨 worker、引擎和部署模式传输，以减少重复计算并优化服务效率 \[tool-1-1\]\[tool-1-2\]。

在生态侧，RBLN 是 Rebellions 的 NPU 平台，torch-rbln 是让 PyTorch 使用该 NPU 的扩展；其中 rebel-compiler 并不随 torch-rbln 一起安装，需要用户通过 RBLN 的包索引和 Portal 账号获取 \[tool-2-2\]\[tool-2-3\]。因此该 wheel 选择不打包 torch-rbln、rebel-compiler 和 RBLN 驱动，而要求宿主机环境预装，以便与现有软件栈解耦。

需要强调的是，该发布主要涉及打包与后端适配，未提及核心推理、KV 缓存算法或性能改进；同时它仍是基于 dev 分支的 nightly 构建，不宜等同于稳定版本发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#LLM inference`, `#KV cache`, `#RBLN NPU`, `#nightly release`, `#packaging`

---

<a id="item-ai-projects-2"></a>
### [LMCache 发布 nightly-rocm：面向 AMD Instinct 的 ROCm 7.2 每日构建 wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 5.0/10

LMCache 发布的 nightly-rocm 是由 dev 分支构建的 ROCm 7.2 wheel，面向 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 vLLM ROCm 镜像保持 ABI 一致。

github · github-actions\[bot\] · 12月28日 07:48

**「解决的痛点」** 在 AMD ROCm 环境里使用 LMCache 时，用户通常需要自行编译，并处理 PyTorch 版本、Python ABI 与目标 GPU 架构（gfx942/gfx950）之间的一致性；一旦 ABI 不匹配，安装或运行时就容易失败。该 nightly 构建提供预编译 wheel，并与上游 vllm/vllm-openai-rocm 镜像（torch 2.13、cp312）对齐；在安装时配合 --no-deps 参数和 --find-links 指定的 wheel 目录，即可直接将其装入上游 vLLM ROCm 容器，省去本地编译以及版本、ABI 的核对成本。需要说明的是，该发布仅是 CI 例行的打包产物，源码说明中未提及新功能、性能优化或架构变更。

**「背景与影响」** LMCache 的定位是 LLM 推理的 KV cache 基础设施：把 KV cache 当作可在整个集群内存储、压缩、检索和复用的 AI 原生内存，围绕缓存复用、卸载（offload）、压缩与服务优化展开（tool-1-2、tool-1-3）。ROCm 侧也已出现面向 AMD 平台的量化 KV 卸载实践，例如通过 CPU DRAM 存取 bf16 与 4-bit 混合 KV 栈（tool-1-1），说明这条技术路线正在向 AMD 生态延伸。

本次发布的 nightly-rocm 是一个常规的打包产物，而非功能版本：它由 dev 分支每日构建，面向 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 vllm/vllm-openai-rocm 镜像保持 ABI 一致（torch 2.13、cp312），用户可直接 pip 安装进上游 vLLM ROCm 容器。其意义在于降低 AMD 平台上的集成摩擦——社区无需自行编译，即可让 vLLM 的 ROCm 部署用上 LMCache 的 KV 复用与卸载能力；同时按 nightly 节奏跟随 dev 分支与上游容器 ABI，有助于及时发现兼容性问题。按现有描述，该构建未包含新特性、性能优化或架构变更。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rocm.blogs.amd.com/software-tools-optimization/4bit-KV-LMcache/README.html">4-bit KV Caching in LMCache : Offloading Quantized... — ROCm Blogs</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#ROCm`, `#vLLM`, `#AMD Instinct`, `#KV cache`, `#nightly build`, `#wheels`

---

<a id="item-ai-projects-3"></a>
### [LMCache 发布 nightly 构建：新增 CUDA 13.0 的 Linux 轮子](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

LMCache 发布 nightly 版本，基于 dev 分支提供 Linux amd64 与 arm64 的 CUDA 13.0 预编译 wheel，并给出使用 uv pip 安装的命令。

github · github-actions\[bot\] · 12月28日 09:48

**「解决的痛点」** 为使用 CUDA 13.0 的 Linux 用户提供可直接安装的 nightly wheel，减少从源码编译的步骤与依赖配置成本，同时覆盖 amd64 和 arm64 两类平台。该条目聚焦打包与分发，未提供新功能、性能优化或缺陷修复信息。

**「背景与影响」** LMCache 定位为面向 LLM 推理的 KV cache 管理层，强调对主流推理引擎、硬件厂商、存储系统和基础设施提供商的厂商中立支持（tool-1-1），并致力于将 KV cache 变成可存储、压缩、检索和跨集群复用的“AI 原生内存”（tool-1-2）。本次 nightly 发布从 dev 分支构建，为 Linux amd64 和 arm64 提供 CUDA 13.0 预发布 wheel，并给出基于 uv 的安装命令。其影响主要体现在分发与试用层面：使用 CUDA 13.0 环境（包括 arm64 平台）的开发者可以更方便地验证最新开发版，但该条目本身并未说明新的缓存算法、性能优化或缺陷修复；nightly 构建的稳定性与功能状态仍应以 dev 分支及后续正式版本为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#CUDA 13.0`, `#nightly release`, `#wheels`, `#LLM inference`

---

## 推特新闻

<a id="item-twitter-news-1"></a>
### [宝玉推荐 Open Artifacts 播客精华摘要模板：一键生成文字版播客摘要与截图](https://x.com/dotey/status/2137684072419696924) ⭐️ 6.0/10

作者宝玉（@dotey）分享了一个实用工作流：如果想以文字形式阅读播客视频内容，可以使用 Open Artifacts 的「播客精华摘要」模板。安装 Open Artifacts 插件后，输入指定提示词，并把占位符替换为 YouTube URL 即可；作者称配合 Antigravity + Gemini Neon 效果最佳。

据作者介绍，该模板默认会输出两份内容：一份精华摘要（总结）和一份精华文稿（完整全文）。它还会自动截取视频画面并插入正文，尤其是 Slides，基本都能抓下来，也可以配合绘制一些信息图。

推文中给出的参考提示词为：
\`/open-artifacts podcast-digest@open-artifacts 【Video URL, subtitle or transcript】 Output language: Simplified Chinese\`

作者同时提供了 Open Artifacts 插件的 GitHub 仓库链接和一份示例文档链接，供读者参考实际效果。整体而言，这是一条面向工具使用者的模板与提示词推荐，而非原创技术研究。

twitter · 宝玉 · 12月28日 22:56

**「背景：Open Artifacts 及其播客摘要用法」** Open Artifacts 是宝玉此前在 X 上介绍过的开源项目，定位为支持白板、文档、幻灯片、表格和仪表盘等“实时 artifacts”的平台，可部署到自己的 Cloudflare Worker，并以 Worker、D1、Durable Objects 和休眠 WebSocket 支撑人与人之间以及人与 agent 之间的实时协作\[tool-1-2\]。

据项目 GitHub 仓库与插件目录信息，Open Artifacts 提供桌面端和命令行工具（npm 包 @openartifactsai/cli），能够发现本机的 agent 应用，并为 Claude Code、Codex、GitHub Copilot CLI、Grok Build、Cursor 等安装、更新或移除插件\[tool-2-1\]；其产物以本地纯文件保存，可编辑、评论和导出，涵盖幻灯片、UI 设计、设计系统、白板、表格、仪表盘、文档和动效等类型\[tool-2-2\]。

本条内容把这一插件用于播客/YouTube 视频摘要工作流：通过 podcast-digest 模板和提示词生成中文精华摘要、完整文稿，并自动截取视频画面（尤其是幻灯片）。它属于具体模板与提示词的使用建议，而非新项目发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/dotey/status/2136421321659523536">2026-12-26 — Open Artifacts: Open-Source Live Artifacts Platform for Cloudflare</a></li>
<li><a href="https://github.com/openartifactsai/open-artifacts">GitHub - openartifactsai / open - artifacts : Open , agent- and...</a></li>
<li><a href="https://deepseek-harness-plugin.com/plugins/open-artifacts-openartifactsai/">open - artifacts by openartifactsai — DeepSeek Harness Plugin</a></li>

</ul>
</details>

**标签**: `#AI tools`, `#Open Artifacts`, `#summarization`, `#prompt engineering`, `#podcast`, `#YouTube`, `#workflow`

---