---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 57 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [OpenAI 数学仓库预印本声称证明 abc 猜想](#item-tech-news-1) ⭐️ 8.0/10
2. [联发科 mt\_wifi 驱动漏洞可绕过 WPA2/WPA3 认证](#item-tech-news-2) ⭐️ 8.0/10
3. [GPU 图像匹配查出阿尔茨海默病论文重复图像](#item-tech-news-3) ⭐️ 7.0/10
4. [SemiAnalysis：美国建数据中心是否缺电工？](#item-tech-news-4) ⭐️ 7.0/10
5. [Raschka 分析美中 LLM 架构组件的来源与传播](#item-tech-news-5) ⭐️ 7.0/10
6. [研究人员公开 iOS 沙箱逃逸漏洞 Hotd0g](#item-tech-news-6) ⭐️ 7.0/10
7. [SECOM 证书序列号可预测，约 101 万张受影响](#item-tech-news-7) ⭐️ 7.0/10
8. [TableTop-Beamer：把投影增强现实搬到桌游桌面](#item-tech-news-8) ⭐️ 6.0/10
9. [Show HN：pwb 尝试构建点对点“互联网”](#item-tech-news-9) ⭐️ 6.0/10
10. [Datasette 新增 Bluesky 登录插件 datasette-auth-atproto](#item-tech-news-10) ⭐️ 6.0/10
11. [OpenFreeMap 称 GitHub Sponsors 分成比例反转](#item-tech-news-11) ⭐️ 6.0/10
12. [Kimi 与华为升腾完成 K3.1 Pro 超节点训练与推理适配](#item-tech-news-12) ⭐️ 6.0/10
13. [前纳德拉顾问指责微软 AI 安全计划打压开放权重模型](#item-tech-news-13) ⭐️ 6.0/10

**科技博客**
1. [软件缺陷是社会建构的](#item-tech-blog-1) ⭐️ 6.0/10

**AI 开源项目**
1. [LMCache 发布 ROCm 7.2 nightly wheel](#item-ai-projects-1) ⭐️ 7.0/10
2. [LMCache 发布 RBLN NPU nightly wheel](#item-ai-projects-2) ⭐️ 6.0/10
3. [LMCache 发布 CUDA 13.0 Nightly 构建](#item-ai-projects-3) ⭐️ 5.0/10

**财经新闻**
1. [徐直军：华为 2026 年营收有望首破 1 万亿元，升腾发货量超百万](#item-finance-news-1) ⭐️ 7.0/10

**推特新闻**
1. [用参考素材驱动 ChatGPT 生成短视频的提示词思路](#item-twitter-news-1) ⭐️ 6.0/10
2. [X 帖文估算中国可访问约 12.6 万块 Blackwell GPU，并称有 B300 隐藏证据](#item-twitter-news-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 数学仓库预印本声称证明 abc 猜想](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 8.0/10

Hacker News 12 月 12 日出现一个指向 OpenAI 数学仓库 PDF 的条目，该预印本声称证明 abc 猜想。评论者称配套 Lean 形式化约 10 万行，其中 abc 部分约 2.7 万行、Transcendence 部分约 7 万行，均不含 mathlib；同一批材料还被描述为涉及 Vojta 猜想、Schanuel 猜想和扩展黎曼假设。上述规模和关联结果均来自社区转述，当前未见独立验证，应把该预印本视为待核验的声明。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中关于互素正整数 a+b=c 时 c 与 rad\(abc\) 关系的猜想；OpenAI 仓库的说明称，该论文给出 c/rad\(abc\)^\{1+ε\} 的显式上界，并对有理 ε 给出计算最小界的算法。Horizon 2026 年 10 月 28 日日报曾报道，OpenAI 公布过若干由内部模型产出、尚待外部验证的数学结果，并邀请专家解读和验证；当前这篇预印本同样来自其数学仓库，社区评论提到配套 Lean 形式化，但独立验证状态未在给定材料中确认。

**「影响」** 对数论研究者和形式化验证开发者而言，实际可检查的是仓库中的 Lean 代码能否编译、复现并覆盖所声明的定理；在独立验证前，引用该结果应明确标注为预印本声明。

**「社区讨论」** 评论者 Tiberium 给出了 Lean 证明的代码规模，pelican0 则称这轮材料似乎还包含一个与 Alpöge 此前工作独立的扩展黎曼假设证明，并引用说明称 Alpöge 在 12 月 7 日表示曾用 Claude 处理相关 Lean 问题。bhouston 质疑 Alpöge 为何预先宣布却未发布结果，显示社区对优先权和可复现性仍有分歧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/building-scientific-understanding-with-academic-communities/">2026-10-28 — OpenAI Announces Unverified AI Proofs, Including ETH Refutation</a></li>
<li><a href="https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/README.md">math /preprints /The-abc-conjecture-December-11-2026</a></li>

</ul>
</details>

**标签**: `#abc-conjecture`, `#Lean`, `#formal-verification`, `#number-theory`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [联发科 mt\_wifi 驱动漏洞可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日在 oss-security 邮件列表披露，联发科 mt\_wifi 驱动存在一组漏洞，可让攻击者无需密码接入 WPA2 或 WPA3 网络，还能恢复 WPA3 会话密钥，或在完成认证之前触发路由器重启（预认证拒绝服务）。他称自己在 GL.iNet GL-MT6000 路由器上实测复现了上述问题，且所检查的固件均未修复。该披露目前来自研究者的单方面描述，尚未见到厂商回应或独立验证；受影响的芯片与设备型号范围在现有材料中也未完全界定。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** WPA3 通过 SAE 等机制改进 Wi-Fi 认证与密钥交换，而 MediaTek 的 mt\_wifi 是闭源 Wi-Fi 驱动，GL.iNet、ASUS、小米、TP-Link、Cudy 等厂商的部分路由器都曾采用它。由于同一驱动被多家硬件厂商使用，驱动层缺陷可能出现在多个品牌的部分型号上，具体影响范围和修复状态仍需按厂商与固件版本确认。

**「实际影响」** 对使用联发科 mt\_wifi 专有驱动的路由器（oss-sec 帖子点名 GL.iNet、ASUS、小米、TP-Link、Cudy 等品牌）而言，附近攻击者可在不知道密码的情况下接入 WPA2 或 WPA3 网络，或恢复 WPA3 会话密钥、在认证前触发设备重启。研究者检查过的固件均未包含修复，因此受影响用户目前无法靠厂商补丁消除风险；oss-sec 帖子的建议是改用 OpenWrt 及开源 mt76 驱动，但这需要更换固件并确认硬件兼容性。

**「社区讨论」** 有评论者（cesarb）以约 15 年前另一批家用路由器上的 WPS 认证绕过为例，指出这类漏洞可能在 WPS 配置为“关闭”时依然可用，当时也是靠厂商固件更新才修复，以此提醒配置项关闭不等于免疫。BlackRabbit1 认为联发科芯片在路由器与接入点中极为普遍，OpenWrt 生态也大量使用；lukevp 则追问该问题是否波及 UniFi、TP-Link Omada、Firewalla、MikroTik 等偏高端的设备，还是仅限于消费级硬件——目前讨论中并无定论。另有评论者（Doohickey-d）给出了作者更详细的技术 write-up 链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access">Wi - Fi Protected Access - Wikipedia</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://www.notebookcheck.net/Wi-Fi-password-may-not-protect-some-MediaTek-powered-ASUS-TP-Link-and-Xiaomi-routers.1476091.0.html">Wi-Fi password may not protect some MediaTek-powered Asus, TP ...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1132">oss-sec: MediaTek mt_wifi AP driver: WPA2/WPA3 authentication ...</a></li>
<li><a href="https://runtimewire.com/article/researcher-finds-mediatek-fix-absent-from-all-7-6-x-vendor-firmware-he-checked">Researcher reports MediaTek Wi-Fi authentication bypass on GL ...</a></li>

</ul>
</details>

**标签**: `#WiFi security`, `#MediaTek`, `#WPA3`, `#vulnerability disclosure`, `#embedded networking`

---

<a id="item-tech-news-3"></a>
### [GPU 图像匹配查出阿尔茨海默病论文重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

一篇发布在 science.caseyhandmer.com 的文章称，其使用 GPU 对阿尔茨海默病论文中的图像区域进行两两匹配，寻找跨论文重复使用的同一像素，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换。文章把跨论文重复图像视为研究诚信线索，并展示了用自动化图像比对筛查学术不端的可行性。现有材料没有说明涉及多少篇论文、是否已通知期刊或是否导致撤稿。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 阿尔茨海默病研究过去二十年已有一批知名论文因图像重复或操纵被撤稿或调查，其中部分工作支撑了该领域的主流理论，另一些涉及进入 III 期临床试验的药物。单篇阅读论文很难发现跨论文的图像复用，这类问题通常需要对图像区域做计算比对才能暴露。

**「实际影响」** 对研究者和期刊而言，这类方法可用来优先定位跨论文的高相似图块，但重复图像只能作为审查线索，仍需核对原始数据、作者解释和期刊结论。

**「社区讨论」** 评论中，一位自称阿尔茨海默病研究者的网友反驳了“少数造假论文把领域带偏到淀粉样蛋白方向”的常见说法，称淀粉样蛋白作为驱动因素和病因的证据是医学中重复性最高的发现之一。另一位评论者预计 AI 将推动对所有已发表论文的系统性诚信审查，也有人追问能否不按作者过滤、直接做全量图像比对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>
<li><a href="https://blog.caseyhandmer.com/2026/12/10/i-found-dozens-of-re-used-images-in-alzheimers-papers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>

</ul>
</details>

**标签**: `#research integrity`, `#computer vision`, `#GPU image matching`, `#Alzheimer&\#x27;s research`, `#scientific misconduct`

---

<a id="item-tech-news-4"></a>
### [SemiAnalysis：美国建数据中心是否缺电工？](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 7.0/10

SemiAnalysis 于 12 月 12 日发布分析文章，讨论美国数据中心建设是否因劳动力供给不足而受到制约，关注点包括电工需求、工资溢价，以及各州按每兆瓦计算的资本开支（capex/MW）。文章的小标题“The Labor Is There, Can You Get It On Site?”表明，这篇文章要讨论的不只是电工总量够不够，还包括能否把现有劳动力实际组织到施工现场。这是分析性文章，并非厂商公告；从已提供的摘要看，文章没有给出可直接引用的具体数字或最终结论，相关量化判断需查阅全文。

rss · Semianalysis · 12月12日 08:22

**「背景」** 数据中心建设不仅取决于资本和许可，还依赖现场电气施工能力：电力接入、配电和备用电源等环节都需要大量电气施工人员。Horizon 11 月 2 日的日报曾报道，SemiAnalysis 判断美国 2027 年数据中心建设基本锁定、2028 年则面临许可与政治阻力；本次分析进一步追问电工供给、工资溢价和各州单位 MW 资本开支是否构成瓶颈。

**「影响」** 对美国数据中心开发商而言，电气劳动力紧张会直接转化为排期和成本风险：行业分析估计 2026 年还需新增 34.9 万至 49.9 万名建筑工人，其中熟练电工最难填补，项目积压可能超过 11 个月；一座 60 MW 项目若延期，每月约损失 1420 万美元 \[tool-2-1\]\[tool-2-3\]。因此开发商在选址和开工前，应优先锁定电气承包资源，并把工资溢价计入预算与进度安排，不能只按常规建设周期排期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/the-datacenter-backlash-goes-bipartisan">2026-11-02 — Datacenter Backlash Goes Bipartisan, Threatening 2028 Buildout</a></li>
<li><a href="https://www.classet.ai/blog/data-center-labor-shortage-2026">Data Center Labor Shortage 2026: The Numbers by Trade | Classet</a></li>
<li><a href="https://www.sourcebyspec.com/news/data-center-electrician-shortage-2026-numbers-pay-and-fix-paths.html">Data center electrician shortage: 2026 numbers, pay, and fix ...</a></li>

</ul>
</details>

**标签**: `#datacenter construction`, `#labor market`, `#infrastructure`, `#capex`, `#electricians`

---

<a id="item-tech-news-5"></a>
### [Raschka 分析美中 LLM 架构组件的来源与传播](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on) ⭐️ 7.0/10

Sebastian Raschka 发表分析文章，讨论现代大语言模型架构中的组件分别源自哪里，以及这些设计思路如何在美中研究实验室之间传播。文章定位为技术分析，而不是新模型、新版本或新实验结果的发布。当前提供的正文仅有标题和副标题，未给出具体组件名称、实验室案例、版本或对照证据，因此文中具体论点尚无法核实。

rss · Ahead of AI · 12月12日 12:21

**「背景」** 这篇文章由 Sebastian Raschka 发布在其 Substack 通讯 Ahead of AI 上，该刊物的定位是跟踪机器学习研究进展、以大语言模型为重点，并把值得关注的发展解释到读者能在自己工作中复用的深度。文章要处理的前提问题是：现代 LLM 架构并非由单一实验室一次性设计完成，而是由注意力、归一化等可复用的组件逐层累积而成，因此需要逐个追溯这些组件的来源，以及它们在美国与中国研究实验室之间的传播路径。需要说明的是，目前可获得的只有标题与副标题，文中具体涉及哪些组件、依据何种证据作出归属判断，尚无法核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://magazine.sebastianraschka.com/">Ahead of AI | Sebastian Raschka, PhD | Substack</a></li>

</ul>
</details>

**标签**: `#LLM architectures`, `#AI research`, `#US-China tech`, `#model design`, `#technical analysis`

---

<a id="item-tech-news-6"></a>
### [研究人员公开 iOS 沙箱逃逸漏洞 Hotd0g](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

安全研究人员 lostfnm 于 12 月 11 日在 GitHub 公开了名为 Hotd0g 的 iOS 沙箱逃逸漏洞。该研究者声称，这一漏洞影响 iOS 15.0 至 27.3 RC，使应用能够越权读取和写入其他应用的部分数据。该研究者还表示，他已于 2026 年 7 月 24 日向苹果报告该漏洞，但在公开时漏洞仍未修复。上述说法目前来自单一研究者，尚未获得独立验证，公开内容也未提供充分的技术细节。

telegram · zaihuapd · 12月12日 01:13

**「背景」** iOS 的沙箱机制通常把每个应用的文件与数据隔离开，应用只能访问自己的容器；沙箱逃逸就是绕过这层隔离，让一个应用触及其他应用的数据。Horizon 2026 年 11 月 17 日的日报曾报道，苹果在 iPadOS 和 macOS 27.3 beta 2 中修复了一个文件访问类沙箱逃逸漏洞；Hotd0g 是随后被公开的另一项沙箱逃逸披露。

**「实际影响」** 由于 lostfnm 称公开时漏洞仍未修复，运行 iOS 15.0 至 27.3 RC 的设备在苹果发布补丁前无法通过系统更新消除这一风险。按研究者的说法，后果限于应用越权读写其他应用的部分数据，而非取得整机控制权；该说法尚未经过独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/tech/1034581/apple-intelligence-siri-ai-daily-usage-limits-icloud-subscription">2026-11-17 — Apple Intelligence enters beta on China-market iPad and Mac with Siri usage caps</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#mobile security`

---

<a id="item-tech-news-7"></a>
### [SECOM 证书序列号可预测，约 101 万张受影响](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 在 Bugzilla 通报，日本 CA 运营商 SECOM Trust Systems 的部分签发环境使用启动时间作为随机数生成器种子来生成证书序列号，导致约 101 万张证书的序列号不够随机、可被复现。问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日通报；SECOM 于 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不受影响。截至 11 月 30 日，仍有 143,179 张受影响证书有效。

telegram · zaihuapd · 12月12日 13:39

**「背景」** 证书序列号需要具备唯一性，并应避免可预测性；CA 通常依赖随机数生成器来满足这一要求。此次问题正出在签发环境把启动时间当作随机数种子，导致生成的序列号可被复现。

**「影响与处置」** 对使用受影响证书的站点和依赖方而言，最直接的后果是截至 11 月 30 日仍有 143,179 张有效证书带有可预测序列号；相关方应核对自身证书是否在受影响范围内，并跟进 SECOM 和 Mozilla 的后续处置信息。

**标签**: `#CA security`, `#certificate issuance`, `#random number generation`, `#Mozilla`, `#security incident`

---

<a id="item-tech-news-8"></a>
### [TableTop-Beamer：把投影增强现实搬到桌游桌面](https://github.com/McFredward/TableTop-Beamer) ⭐️ 6.0/10

TableTop-Beamer 是一个托管在 GitHub 上的开源项目，用投影把图像与特效叠加到实体桌面棋盘上，为桌游增加增强现实式的视觉层。该项目在 Hacker News 上获得 250 分和 54 条评论，讨论既有对创意的肯定，也涉及实际使用中的取舍。目前可获得的材料中没有版本号、支持游戏清单、硬件配置或实测效果等信息，因此其功能范围与完成度仍无法核实。

hackernews · coconutrandom · 12月12日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50867196)

**「背景」** 这类方案属于桌面增强现实：把投影画面叠加到实体棋盘上，而不是用屏幕替代桌面。Hacker News 评论中有人将其与 DynamicLand/Realtalk 的“投影仪+摄像头”桌面交互作类比，并提到 Tilt Five 曾用 AR 眼镜尝试类似体验但未普及。

**「社区讨论」** 有评论者将其与 DynamicLand/Realtalk 以及 Tilt Five 相比，认为“投影仪加摄像头对准桌面”的思路在硬件更便宜、投影更亮的今天，用作游戏环境比用作编程环境更有潜力。也有评论者提出相反顾虑：这类场景与特效需要游戏主持人自行购买或制作素材、设计画面，可能把大量准备时间压在主持人身上，反而抬高普通人担任主持的门槛；另有玩家表示希望用类似方案在新手第一局中提示可行走法，以加快规则学习。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/McFredward/TableTop-Beamer">GitHub - McFredward/TableTop-Beamer: Atmospheric projection ...</a></li>

</ul>
</details>

**标签**: `#projection mapping`, `#augmented reality`, `#board games`, `#open source`, `#interactive installations`

---

<a id="item-tech-news-9"></a>
### [Show HN：pwb 尝试构建点对点“互联网”](https://github.com/plainprince/pwb) ⭐️ 6.0/10

作者 plainprince 在 Hacker News 的 Show HN 板块展示了名为 pwb 的项目，其目标是构建点对点的“互联网”。由于提交材料未提供协议设计、代码成熟度或可用性细节，目前能确认的只是项目定位及围绕它的讨论，而非已经可用的替代网络。

hackernews · plainprince · 12月12日 10:35 · [社区讨论](https://news.ycombinator.com/item?id=50864434)

**「背景」** 该项目的代码库名为 PlainWeb，描述自己是一个用 Rust 编写的去中心化、无服务器 Web 栈，包含洋葱路由域名、盲签名隐私、基于 CRDT 的 gossip 网络合并，以及用于自定义压缩 .pwb 包的浏览器。它所属的点对点网络架构让参与者共享处理能力、存储或网络带宽等资源，而不是依赖中心服务器。

**「实际影响」** 在缺乏协议与实现细节的情况下，开发者目前难以评估 pwb 与 I2P、Freenet 或 ZeroNet 等现有 P2P 网络的差异、兼容性或迁移成本。

**「社区讨论」** 评论者 Alifatisk 指出已有 I2P、Freenet 和 ZeroNet 等 P2P 网络；tensegrist 则认为完全开放的匿名 P2P 网络会面临非法内容与治理问题，并推测未来可能转向基于信任网的重叠小型 VPN。nirui 还建议在签名数据中附带“签名类型”，以便未来升级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Peer-to-peer">Peer-to-peer - Wikipedia</a></li>
<li><a href="https://github.com/plainprince/pwb">GitHub - plainprince/pwb: PlainWeb: a Rust-based ...</a></li>

</ul>
</details>

**标签**: `#peer-to-peer`, `#decentralized-web`, `#networking`, `#open-source`

---

<a id="item-tech-news-10"></a>
### [Datasette 新增 Bluesky 登录插件 datasette-auth-atproto](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison 在 Advent Day 12 的视频中介绍了新插件 datasette-auth-atproto，它能为 Datasette 实例加上“使用 Bluesky 登录”，也适用于其他 AT Protocol 身份。与需要事先在第三方服务配置 OAuth 提供方的 datasette-auth-github 不同，该插件安装后即可直接工作。同一视频还概述了 Datasette 的认证与权限机制，并指向官方认证文档。以上信息来自视频和一篇简短博文，未说明版本号、测试情况或生产环境适用性。

rss · Simon Willison · 12月12日 23:54

**「背景」** Datasette 的认证与权限通过插件体系实现；此前若要使用 datasette-auth-github 支持 GitHub 登录，必须先到 GitHub 创建并配置 OAuth 应用。新的 datasette-auth-atproto 改变了这一前置条件：它直接接受 Bluesky/AT Protocol 身份，安装插件后即可开始登录，无需再向第三方注册 OAuth 提供方。

**「影响」** 对自建 Datasette 实例的运营者来说，最直接的变化是省去注册 OAuth 应用并配置第三方提供方这一步，安装插件后即可用 AT Protocol 身份登录；不过博文没有说明该插件如何与 Datasette 现有的权限规则（例如按用户限制可访问的表或查询）配合，部署前需要查阅官方认证与权限文档确认。

**标签**: `#Datasette`, `#AT Protocol`, `#Bluesky`, `#authentication`, `#open source`

---

<a id="item-tech-news-11"></a>
### [OpenFreeMap 称 GitHub Sponsors 分成比例反转](https://hyperknot.com/blog/github-sponsors-fee-bug/) ⭐️ 6.0/10

OpenFreeMap 于 12 月 10 日表示，自 2024 年 9 月收到首笔一次性赞助以来，GitHub Sponsors 将约 5400 美元赞助款计为手续费。其称，个人赞助逾 4200 美元，因 0% 抽成被反转为 100% 抽成而分文未到账；一笔 1000 美元的机构赞助仅到账 60 美元，恰好等于额外收取的 6% 手续费。OpenFreeMap 已提交支持工单，并建议在问题解决前改用月度赞助。

telegram · zaihuapd · 12月12日 02:04

**「背景」** GitHub Sponsors 的既有规则是个人账户的赞助不抽成、赞助款 100% 归开发者，机构账户的赞助最多收取 6% 手续费；这 6% 由 3% 的信用卡处理费和 3% 的 GitHub 服务费组成。OpenFreeMap 所称的问题正是把这套比例弄反：个人赞助被按 100% 抽成，机构赞助则被额外扣除 6%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-sponsorships-fees-and-taxes">About sponsorships, fees, and taxes - GitHub Docs</a></li>
<li><a href="https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/about-github-sponsors-for-open-source-contributors">About GitHub Sponsors for open source contributors</a></li>

</ul>
</details>

**标签**: `#GitHub Sponsors`, `#open source funding`, `#platform bug`, `#payout issue`, `#OpenFreeMap`

---

<a id="item-tech-news-12"></a>
### [Kimi 与华为升腾完成 K3.1 Pro 超节点训练与推理适配](https://www.chinastarmarket.cn/detail/2560416) ⭐️ 6.0/10

据《科创板日报》12 月 12 日报道，在 2026 升腾开源软件大会上，Kimi 与华为升腾宣布已完成 K3.1 Pro 大模型在升腾超节点上的训练和推理适配及协同优化。双方称完成了该模型的“首日推理适配”，并在 128 卡升腾 Atlas 950 SuperPOD 上完成 LoRA 微调验证。这是一则会议场合的简短发布，报道未给出吞吐、时延、训练规模或与其它硬件的对比数据，因此适配后的实际效率与稳定性尚无法独立评估。

telegram · zaihuapd · 12月12日 09:07

**「背景」** K3.1 Pro 是月之暗面 11 月发布开放权重的旗舰模型，总参数 2.8 万亿、激活参数 1040 亿，上下文约 100 万 token；Horizon 11 月 5 日日报曾报道其权重和 API 上线。腾讯新闻 11 月的报道称，升腾已在 128 卡 Atlas 950 SuperPoD 上完成基于 FSDP2+EP64 的 K3.1 Pro LoRA 微调训练验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">2026-11-05 — 月之暗面发布 Kimi K3.1 Pro 开放权重</a></li>
<li><a href="https://news.qq.com/rain/a/20261107A00INY00">升腾完成Kimi K3.1 Pro旗舰模型适配_腾讯新闻</a></li>

</ul>
</details>

**标签**: `#Kimi`, `#Huawei Ascend`, `#LLM training`, `#inference optimization`, `#AI hardware`

---

<a id="item-tech-news-13"></a>
### [前纳德拉顾问指责微软 AI 安全计划打压开放权重模型](https://www.windowslatest.com/2026/12/12/as-long-as-they-never-get-powerful-enough-to-compete-satya-nadellas-ex-adviser-says-thats-microsofts-real-intention-for-open-ai-models-25-years-after-ballmer-called-linux-a-cancer/) ⭐️ 6.0/10

曾任微软 CEO 纳德拉顾问、现任 Docker 首席产品官的 Mat Velloso 公开指责微软借 AI 安全计划打压开放权重模型，称微软只在这类模型“永远强不到能与闭源模型竞争”时才欢迎它们。这一指责针对的是微软总裁布拉德·史密斯 12 月 8 日的发文：他呼吁美国国会在 2027 年上半年通过 AI 安全立法，要求云服务商核验模型使用者身份，并称非前沿的开放权重模型暂不受新要求约束。现有来源呈现的是 Velloso 的指控，而非微软意图的独立证据。

telegram · zaihuapd · 12月12日 10:29

**「背景」** 12 月 9 日的 Horizon 日报曾报道，微软总裁布拉德·史密斯 12 月 8 日提出五点方案，呼吁国会在 2027 年上半年通过两党 AI 立法，内容包括核验模型使用者身份、把最先进模型纳入政府监管，以及禁止用于破解加密的 AI 等。该方案同时把非前沿的开放权重模型排除在新增要求之外，这正是 Velloso 指责的起点：在他看来，这种豁免意味着开放权重模型只有“强不到能与闭源模型竞争”时才会被容忍。

**「影响」** 若该立法按史密斯的提议推进，通过云服务调用模型的开发者将需要完成身份核验；开放权重模型只有在被认定为“非前沿”时才暂不适用这些要求，相关团队需关注这一定义和豁免范围如何落地。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnn.com/2026/12/08/tech/microsoft-ai-law">2026-12-09 — Microsoft Urges U.S. Law to Curb Dangerous AI Releases</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI regulation`, `#Microsoft`, `#open source AI`, `#AI policy`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 软件质量常被视为程序本身的客观属性，但作者提出，是否存在缺陷并不像速度或内存占用那样是纯技术事实，而是程序与使用、维护它的人之间关系的判断。

**「方案」** 他用亲身经历说明：自己曾把用户引导流程做得更“智能”，隐藏用户无权操作的设置，结果用户把这种变化当成“间歇性视觉 bug”，最终团队只能回退，也就是“修复”了这个“bug”。在作者看来，缺少某个功能、Linux 这类需要用户具备一定技能的工具，乃至崩溃和 500 错误，都处在同一光谱上；明显缺陷之所以明显，是因为人们已达成共识，判定者仍是人。谁有资格判定则随项目规模变化：个人项目由开发者决定，变大后由用户决定，“不是 bug 是 feature”的回应很少能让用户接受，大公司里则由所有者决定，并可能为法务要求或大客户牺牲免费用户。因此，无 bug 代码是概念错误，它要求开发者、老板和用户对程序应该做什么、如何使用完全一致，而这受制于让人群达成一致的不可约困难；作者仍认为减少明显 bug 值得做，但缺陷不会消失。

**「启示」** 作者的核心结论是，软件缺陷不是可被彻底清除的客观瑕疵，而是多方期望错位的持续协商；这解释了为何再强的工程能力或 AI 也无法消灭 bug 报告，同时减少明显错误依然有价值。

**标签**: `#software engineering`, `#bug reports`, `#user expectations`, `#stakeholder alignment`, `#software quality`

---

## AI 开源项目

<a id="item-ai-projects-1"></a>
### [LMCache 发布 ROCm 7.2 nightly wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 7.0/10

LMCache 发布基于 dev 分支构建的 ROCm 7.2 nightly wheel，面向 AMD Instinct gfx942/gfx950，并与上游 vLLM ROCm OpenAI 镜像的 ABI 对齐（torch 2.13、cp312），便于在容器中安装。

github · github-actions\[bot\] · 12月12日 07:46

**「解决的痛点」** 为 AMD Instinct 上的 LLM 服务提供可直接安装的 LMCache ROCm wheel，并预先对齐 vLLM ROCm 镜像的 ABI 与 Python 版本，减少用户自行编译或处理依赖不匹配的部署成本。

**「背景与影响」** 这次发布是面向 AMD 平台的夜间构建更新，而非核心架构变更：LMCache 以 ROCm 7.2 wheel 形式提供，覆盖 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 \`vllm/vllm-openai-rocm\` 镜像的 ABI 对齐（torch 2.13、cp312），目的是降低在 vLLM ROCm 容器中启用 KV cache 卸载的集成成本。放到更大生态看，LMCache 与 vLLM 集成已在 AMD MI300X 上对 Qwen3、Llama3、Qwen-VL 等模型报告 3–10× 提升（据 LMCache 博客）\[tool-1-1\]；AMD 的 Infinity Context 方案也将 LMCache 放在 vLLM 服务层之后的 KV 管理位置，反映 KV cache 正成为长上下文与多轮推理的关键基础设施 \[tool-1-3\]。因此，此次 nightly 的主要影响是让 AMD 用户能跟随上游 ROCm 容器快速试用，而非承诺稳定版功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.lmcache.ai/en/2026/01/09/amd-x-lmcache-amd-gpu-acceleration-with-lmcache/">AMD × LMcache: AMD GPU Acceleration with LMcache</a></li>
<li><a href="https://rocm.blogs.amd.com/software-tools-optimization/amd-infinity-context/README.html">Introducing ROCm™ AMD Infinity Context: A Purpose-Built KV ...</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#ROCm`, `#vLLM`, `#LLM serving`, `#KV cache`, `#AMD Instinct`, `#nightly release`

---

<a id="item-ai-projects-2"></a>
### [LMCache 发布 RBLN NPU nightly wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 6.0/10

LMCache 发布面向 Rebellions RBLN NPU 的 nightly wheel，基于 dev 分支和 torch-rbln 0.12.0 构建；torch-rbln、rebel-compiler 与 RBLN 驱动仍由宿主环境提供，不打包进 wheel。

github · github-actions\[bot\] · 12月12日 07:39

**「解决的痛点」** 它解决的是硬件后端打包与依赖边界问题：使用 RBLN NPU 的推理环境需要与 LMCache 的 KV cache 能力对接，但厂商运行时和编译器版本容易与通用 wheel 冲突。该 nightly wheel 将 torch-rbln、rebel-compiler 和驱动保留为宿主依赖，让用户可在已安装这些组件的环境中直接安装 LMCache，而不必把特定硬件栈捆绑进分发包。

**「背景与影响」** LMCache 是面向 LLM 推理的 KV cache 管理与复用层，目标是把 KV cache 变成可在集群内存储、压缩、检索和复用的“AI 原生内存”，并支持跨 worker、引擎和部署模式传输 \[tool-1-1\]；与 vLLM 集成时，它可以查找并注入已缓存的 KV 块 \[tool-1-2\]，层流水线还能让 KV 传输与推理计算重叠 \[tool-1-3\]。

此次 nightly-rbln 发布把 LMCache 以 wheel 形式接入 Rebellions RBLN NPU 软件栈：wheel 从 dev 构建，面向 torch-rbln 0.12.0（torch 2.13.0+cpu），但 torch-rbln、rebel-compiler 和 RBLN 驱动仍由宿主机提供，不随 wheel 打包。RBLN SDK 本身提供编译器、运行时、模型库和服务框架 \[tool-2-1\]；torch-rbln 是 PyTorch 的 RBLN 扩展，而 rebel-compiler 需单独从 RBLN 包索引安装 \[tool-2-2\]\[tool-2-3\]，因此“宿主自带依赖”的打包方式与上游依赖模型一致。

这次更新的意义主要在于扩大 LMCache 的硬件后端覆盖：已具备 torch-rbln 和 rebel-compiler 环境的团队可以试用 KV cache 复用。但这是 nightly 构建，发布说明未提供功能、性能或架构细节，社区也没有评论，因此目前只能确认打包层面的启用，实际成熟度仍需后续验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://www.cloudspress.com/what-is-lmcache-and-how-does-it-fit-into-an-llm-inference-stack/">What Is LMCache ? KV Cache Reuse in an LLM Inference Stack</a></li>
<li><a href="https://arxiv.org/pdf/2510.09665">LMCache : An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>
<li><a href="https://rebellions.ai/developers/">Developers - Rebellions</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#RBLN`, `#nightly release`, `#packaging`

---

<a id="item-ai-projects-3"></a>
### [LMCache 发布 CUDA 13.0 Nightly 构建](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

面向 LLM KV 缓存场景的 LMCache 发布基于 dev 分支的 CUDA 13.0 nightly wheel，覆盖 linux/amd64 与 linux/arm64，未附更新日志。

github · github-actions\[bot\] · 12月12日 09:04

**「解决的痛点」** 为使用 CUDA 13.0 的 Linux 用户提供预构建安装包，减少从源码编译和依赖匹配的成本；这是打包与分发层面的更新，不代表功能或性能变化。

**「背景与影响」** 这次 nightly 是 LMCache 的例行打包发布，并非附带更新日志的功能版本：它从 dev 分支构建 CUDA 13.0 wheel，覆盖 linux/amd64 与 linux/arm64，安装命令指向 PyTorch 的 cu130 索引。放到 LLM 推理生态看，LMCache 定位为模块化 KV cache 层，面向长提示、对话历史和检索内容被跨请求复用的场景，支持在 GPU、CPU 内存与外部后端之间存储、复用、压缩、检索、迁移和观测 KV cache（tool-1-2、tool-1-3）。因此，这类 nightly 的主要影响是让开发者更早验证 dev 分支与 CUDA 13.0 工具链的组合；由于没有 changelog 或性能数据，具体改进与稳定性仍不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lmcache.ai/en/">Building the Foundation of AI Memory Tensor with KV Cache ...</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#LLM inference`, `#CUDA`, `#nightly release`, `#wheels`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [徐直军：华为 2026 年营收有望首破 1 万亿元，升腾发货量超百万](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

华为轮值董事长徐直军在 2026 全球核心供应伙伴大会上表示，华为 2026 年营收有望首次突破 1 万亿元人民币，整体表现好于预期。他称升腾芯片 2026 年发货量已突破百万、超出年初预期，并预计未来 5 年升腾有望实现 10 倍增长、芯片接近每年更新一代且每代算力翻倍。

telegram · zaihuapd · 12月12日 06:17

**「背景」** 升腾是华为面向人工智能计算的芯片产品线；徐直军在 2026 全球核心供应伙伴大会上表示，升腾芯片将接近每年更新一代、每代算力翻倍。

**「影响」** 对使用升腾进行大模型训练和推理的中国 AI 企业与云服务商而言，百万级发货量和“每年接近更新一代、每代算力翻倍”的迭代计划，意味着可获得的国产算力供给扩大、更新加快，从而影响其算力采购与部署选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.globaltimes.cn/page/202612/1376100.shtml">Huawei eyes tenfold Ascend AI growth in five years as shipments top...</a></li>

</ul>
</details>

**标签**: `#Huawei`, `#corporate revenue`, `#Ascend AI chips`, `#China tech`, `#AI computing`

---

## 推特新闻

<a id="item-twitter-news-1"></a>
### [用参考素材驱动 ChatGPT 生成短视频的提示词思路](https://x.com/venturetwins/status/2131874344767000895) ⭐️ 6.0/10

投资人 Justine Moore（@venturetwins）在 X 上分享了她被频繁问到的短视频提示词思路，核心不是写一段复杂的指令，而是\*\*先给 ChatGPT 提供参考素材\*\*。

具体做法分为三步：

\1. \*\*提供参考来源\*\*：如果所用 ChatGPT 能访问已登录 TikTok 或 Instagram 的浏览器，可以让它直接在这些平台内搜索，并给出方向性提示，例如“高能量、造势感强的视频”，甚至直接指定某首歌（她举例提到《Thunder》）。若没有这类访问条件，则改为上传几个自己喜欢的视频作为风格样例。
\2. \*\*提出复刻任务\*\*：在参考素材的基础上，要求它为自己指定的人物或主题制作一条风格相似的视频。她表示自己还要求它广泛搜索网络上的片段（包括 YouTube），并允许它自行使用所需的浏览器工具来下载素材。
\3. \*\*指定音频或时长\*\*：可以自行提供要使用的音频；也可以只给出时长（例如“30 秒视频”），由它来裁剪音频。

整体来看，这是一条偏实操的工作流技巧：把“风格”从抽象描述转化为可检索、可下载的具体样例，再让模型在给定素材范围内完成剪辑式组合。原帖属于简短经验分享，未涉及具体模型版本、成功率或效果评测。

twitter · Justine Moore · 12月12日 22:10

**「背景」** 这条分享出现在两个趋势的交汇处。

\*\*一是对话式工具的浏览与操作能力。\*\* 当 ChatGPT 一类助手具备联网浏览、登录态页面访问和调用浏览器工具的能力后，用户的提示词就从“描述我想要什么”转向“告诉它去哪里找、可以动用什么工具”。这也解释了为什么作者强调浏览器中已登录的 TikTok/IG 账号：平台内的搜索与推荐流本身就是风格样本库，但通常需要登录才能充分访问。

\*\*二是短视频的“风格化复刻”需求。\*\* 节奏、转场、配乐、字幕密度这些要素很难用文字精确描述，用几个示例视频来传达，往往比长篇形容词更有效。这类“给样例、再改主题”的做法，在内容创作圈里常被称为参考驱动（reference-driven）的提示方式。

需要区分的是：以上是原帖描述的做法与一般性背景，并非对效果的系统验证。该流程还依赖若干外部条件——账号是否已登录、模型是否被允许下载素材、以及平台条款与素材版权方面的限制——这些在原帖中未被讨论，实际使用时应自行确认合规性。

**标签**: `#AI video`, `#prompting`, `#ChatGPT`, `#workflow`, `#content creation`

---

<a id="item-twitter-news-2"></a>
### [X 帖文估算中国可访问约 12.6 万块 Blackwell GPU，并称有 B300 隐藏证据](https://x.com/deedydas/status/2131873029315825947) ⭐️ 6.0/10

2026 年 12 月 12 日，X 用户 Deedy 发帖称，其估算中国运营方可通过中国实验室及亚洲离岸云访问约 126,000 块混合数据中心 Blackwell GPU，其中约 27,000 至 40,000 块位于中国大陆境内。帖文随后写道，这是中国存在 B300、并且存在“明确隐藏它们”行为的“相当确凿证据”。

需要区分帖文中的事实陈述与判断：上述数量是作者所称模型给出的估计，帖文没有交代估算方法、数据来源或可核验材料；关于 B300 存在于中国以及“刻意隐藏”的说法，也是作者据此作出的断言，而非文中展示的证据。因此，这些数字和结论应被视为未经独立验证的估计与判断。

背景上，该帖涉及 AI 硬件供应链与对华出口管制讨论中的核心问题：中国境内及可通过离岸云获得的先进数据中心 GPU 规模。由于缺少方法说明和外部核验，目前无法判断 126,000 块、27,000 至 40,000 块等数字的可靠性，也无法确认 B300 的具体存在与流向。

twitter · Deedy · 12月12日 22:05

**「背景」** Deedy 的帖子给出一个未经独立验证的量化估算：中国相关运营方可通过中国实验室及亚洲离岸云访问约 126,000 颗混合数据中心 Blackwell GPU，其中约 27,000 至 40,000 颗位于中国大陆境内。帖文没有说明模型方法、数据来源或核验过程，并将该估算称为中国存在 B300、且有人刻意隐藏的“相当确凿的证据”；这属于作者判断，而非已证实事实。

相关公开报道提供了背景：Horizon 归档摘要提到，Moonshot AI 曾洽谈从欧洲 neocloud 数据中心租用逾 8,000 颗 Nvidia Blackwell GPU，以绕开美国对华 Blackwell 进口禁令，交易尚未宣布完成，且据称需支付比非中国买家高 30%–50% 的预付款 \[tool-1-1\]。另一则归档报道称，国有背景的租赁公司 Semiconductor Leasing 曾为 Rongyao Shitu Technology 融资 32 台搭载被禁 B300 加速器的 ASUS 服务器，属于面向中国移动宁夏枢纽、价值逾 30 亿元人民币的 700 多台服务器交易的一部分；文件受关注后，硬件描述被重新提交并做了涂改 \[tool-1-2\]。此外，SemiAnalysis 的 Accelerator Model 称，近年有超过 1.5 GW 受美国出口限制的 Nvidia 硬件最终流入中国 \[tool-2-1\]；中国灰色市场上，八颗 B300 的旗舰 AI 服务器价格据称维持在约 2,200 万元人民币，较数月前的约 1,500 万元上涨近 50% \[tool-2-2\]；Nvidia 还被报道向美国官员展示面向中国的 B30/B30A，寻求出口许可，据称性能可达完整 Blackwell 峰值理论性能的 80% \[tool-2-3\]。这些材料只能作为背景和旁证，不能验证帖文的具体数字。

社区讨论：该帖未提供可用的社区评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/05/moonshot-ai-nvidia-chips-europe-china.html">2026-11-07 — Moonshot AI in Talks to Rent Over 8,000 Nvidia Blackwell GPUs in Europe</a></li>
<li><a href="https://theinference.org/article/china-s-state-money-bought-banned-nvidia-b300-servers-then-redacted-the-receipts">2026-10-23 — Report: Banned Nvidia B300 Servers Reached China Via State-Backed Lease</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/mass-smuggling-of-nvidia-ai-gpus-could-be-the-underlying-cause-of-jensen-huangs-departure-analysts-claim-more-than-1-5-gigawatts-of-banned-chips-tracked-to-china-despite-export-controls">Mass smuggling of up to 1.5 million Nvidia AI GPUs ... | Tom&#x27;s Hardware</a></li>
<li><a href="https://www.zerohedge.com/markets/nvidia-b300-servers-hit-3-million-chinas-grey-market-same-chips-go-sale-everywhere-else">Nvidia B 300 Servers Hit $3 Million In China &#x27;s Grey Market... | ZeroHedge</a></li>
<li><a href="https://eztoolset.com/nvidias-reported-b30-china-chip-faces-u-s-approval-and-beijings-own-restrictions/">Nvidia B30 China Chip: What the 80% Blackwell Claim Means</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#export controls`, `#China`, `#Blackwell GPUs`, `#supply chain`

---