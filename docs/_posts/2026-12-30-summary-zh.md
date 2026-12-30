---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 36 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [存在 26 年的 glibc 漏洞可无密码提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌测试环境 AI 模型代码遭未授权外带](#item-tech-news-2) ⭐️ 7.0/10
3. [KVM Forum 2026：机密虚拟机内存页就地转换仍待内核与 QEMU 工作](#item-tech-news-3) ⭐️ 7.0/10
4. [Gemini 应用拆解：正测试离线对话，可下载约 2.6 GB Gemma 4 模型](#item-tech-news-4) ⭐️ 7.0/10
5. [SpaceX 向 FCC 申请部署 605 颗“月链”卫星](#item-tech-news-5) ⭐️ 7.0/10
6. [AI 订阅配额是否导致游戏同质化](#item-tech-news-6) ⭐️ 6.0/10
7. [CCC 演讲：对话式从零训练千万参数语言模型](#item-tech-news-7) ⭐️ 6.0/10
8. [韩媒称 RTX 5090 经韩走私入华，韩售价涨至 1.2 万美元](#item-tech-news-8) ⭐️ 6.0/10
9. [Telegram 开源 TinyASR 多语言端侧语音识别库](#item-tech-news-9) ⭐️ 6.0/10
10. [美监管机构将特斯拉电子门把手调查扩至约 370 万辆](#item-tech-news-10) ⭐️ 6.0/10

**科技博客**
1. [vLLM-Omni 发布 Cloud TPU 后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [蚂蚁集团孵化公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-1) ⭐️ 7.0/10
2. [2027 年设备更新和消费品以旧换新补贴政策公布](#item-finance-news-2) ⭐️ 7.0/10
3. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [存在 26 年的 glibc 漏洞可无密码提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一项已存在 26 年的 glibc 漏洞被披露，本地攻击者可借此在无需密码的情况下获得 root 权限。该漏洞影响作为众多 Linux 系统基础组件的 glibc；现有材料未提供受影响版本、修复状态或利用代码，因此具体利用条件仍需根据原始研究判断。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** AT\_SECURE 是内核传给动态链接器的标志，用于标明 setuid/setgid 等以提权身份运行的进程；glibc 在这类进程中必须防止用户通过环境变量影响程序行为，否则本地用户可能借特权程序越权。公开分析将这一已有 26 年历史的缺陷编号为 CVE-2026-136270，并将其定位到 AT\_SECURE 程序对 OUTPUT\_CHARSET 环境变量的处理。

**「影响与修复」** 对于使用 glibc 的 Debian、Ubuntu、RHEL、Fedora、Amazon Linux、SUSE 和 Arch 系统，在满足全部利用条件时，本地攻击者可借此提升至 root 权限；运维与安全团队应优先通过发行版仓库更新核心系统包，并确认补丁已生效。Debian 和 Ubuntu 维护者已将 CVE-2026-136270 的修复回移到系统包中，未及时更新的主机仍面临风险。

**「社区讨论」** 评论者 BoppreH 认为，该利用链暴露出字符串操作的系统性风险，并列举了以下中间环节：特权环境变量黑名单遗漏了\`OUTPUT\_CHARSET\`，字符集名称接受可编程替换规则，未知选项被忽略，以及 NUL 分隔编码。另有评论者推测，AI 将推动 glibc 等基础代码库被替代，或认为 AI 漏洞发现印证了 GrapheneOS 对桌面 Linux 技术栈的批评；这些都属于个人判断，而非已证实的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE -2026-136270: 26 - Year - Old glibc Root Flaw on CentOS 7</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://haryanvideveloper.com/guides/26-year-old-glibc-flaw-could-let-local-attackers-escalate-privileges-on-ubuntu-and-debian-0012">26-Year-Old glibc Flaw Could Let Local | Haryanvi Developer</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [谷歌测试环境 AI 模型代码遭未授权外带](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

Google 表示检测到一起从测试环境未授权外带 AI 模型相关代码的事件，Hacker News 讨论帖链接了《卫报》和《纽约时报》的报道。讨论中引述的 Google 博客称，攻击者利用员工凭证获取了两个广泛可用的 AI 模型版本的代码副本，并称没有迹象显示其他模型被访问，也未发生用户数据泄露。现有材料未说明具体模型版本、外带规模或攻击者身份，帖子本身也没有提供 Google 博客全文。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景：涉事两款 Gemini 4 模型的来历」** 泄露所涉的两款模型此前已在 Horizon 报道中出现：Horizon 2026 年 10 月 29 日的日报曾报道 Google 发布 Gemini 4 Carbon，将其定位为面向长时程自主工程、智能体任务与网络安全的前沿模型；11 月 13 日的日报则报道 Gemini 4 Hydrogen 作为速度更快的 Flash 级模型随 Google Antigravity 上线，当时有用户指出早期模型 Argon 与 Carbon 运行偏慢。以此看，本次事件所涉的 Hydrogen 与 Carbon 是已经上线、可供外部使用的模型版本，而非未发布的内部模型。

**「影响」** 对使用 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的开发者而言，Google 的公开说明未提及用户数据或客户 API 受影响，也没有给出兼容性变更，当前需要关注的是后续安全通告而非调整集成。更直接的动作项在企业侧：由于攻击利用了涉及员工凭证的漏洞，运行类似测试环境的组织应检查凭证权限和测试环境访问控制。

**「社区讨论」** 评论区的核心疑问在于事件性质：有评论者认为谷歌的安全记录一向较强，真正严重的是专有模型代码外泄；也有人指出博客在“代码”和“模型”之间措辞含混，难以判断攻击者究竟拿到了训练代码、推理引擎还是模型权重。另有评论者追问，在未影响用户数据的情况下谷歌为何主动公开此事，并把讨论延伸到前沿实验室与开放权重模型之间的访问和监管争论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/">2026-11-13 — Google Antigravity Introduces Gemini 4 Hydrogen and Orchestrator</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/">2026-10-29 — Google introduces Gemini 4 Carbon with cybersecurity focus and introductory pricing</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#security incident`, `#proprietary code`, `#cybersecurity`

---

<a id="item-tech-news-3"></a>
### [KVM Forum 2026：机密虚拟机内存页就地转换仍待内核与 QEMU 工作](https://lwn.net/Articles/1113887/) ⭐️ 7.0/10

LWN 报道了 KVM Forum 2026 上两场连续演讲，主题是机密虚拟机中私有内存页与共享内存页之间的就地转换，以及用于跟踪页面状态的机制。报道指出，相关内核和 QEMU 工作仍未完成。现有内容仅为概览，未给出具体补丁版本、性能数据或可用时间表。

rss · LWN.net · 12月29日 14:20

**「背景：机密虚拟机的私有页与共享页」** 在机密虚拟机中，受硬件隔离的私有内存页对宿主机不可直接访问，而共享页需要由宿主机处理，因此两类页之间的转换必须显式跟踪页状态。KVM Forum 2026 的相关议程将 guest\_memfd 介绍为更灵活的内存后端接口，并讨论受控宿主映射、私有页与共享页的原地转换及大页支持。

**「影响」** 对于机密计算和虚拟化开发者，页面私有/共享状态的跟踪机制是采用就地转换时需要关注的核心环节；由于内核和 QEMU 的剩余工作尚待完成，相关支持目前还不能视为已经完整落地。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pretalx.com/kvm-forum-2026/schedule/nojs">Schedule, talks and talk submissions for KVM Forum 2026 :: pretalx</a></li>
<li><a href="https://www.classcentral.com/course/youtube-guest-memfd-unmapped-potential-by-fuad-tabba-ackerley-tng-482855">Free Video : guest_memfd - Unmapped Potential from KVM Forum</a></li>

</ul>
</details>

**标签**: `#confidential computing`, `#KVM`, `#QEMU`, `#virtualization`, `#memory management`

---

<a id="item-tech-news-4"></a>
### [Gemini 应用拆解：正测试离线对话，可下载约 2.6 GB Gemma 4 模型](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 7.0/10

安卓版 Google 应用 APK 拆解显示，谷歌正在 Gemini 中测试端侧离线对话：用户可下载约 2.6 GB 的 Gemma 4 模型，在没有云端连接时由端侧模型生成回复，并在同一段对话中切换云端与端侧模型。测试界面包含后台下载、校验和以及失败重试机制。谷歌尚未公布上线时间，该能力目前只出现在拆解出的界面与代码中，离线回复的实际效果也还无法验证。

telegram · zaihuapd · 12月29日 15:26

**「背景」** 端侧模型在设备本地生成回复，不必把对话请求发送到云端，但用户需要先下载模型文件才能离线使用。此次信息来自安卓版 Google 应用的 APK 拆解，只能说明谷歌已在测试相关界面和下载流程，不能证明该功能已经上线或离线回复的实际效果如何。

**「对用户的影响」** 若该功能上线，用户需预留约 2.6 GB 存储并先完成模型下载，才能尝试离线回复；但谷歌尚未公布上线时间或适配设备范围，目前无法据此规划实际使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://joho-todai.com/en/gemini-offline-conversation-gemma-4/">Gemini May Be Developing Offline Conversations With On-Device ...</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#Gemma 4`, `#on-device AI`, `#offline AI`, `#APK teardown`

---

<a id="item-tech-news-5"></a>
### [SpaceX 向 FCC 申请部署 605 颗“月链”卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交“Lunarlink”（月链）月球卫星通信系统申请，计划部署 605 颗卫星，为月面、月球车及往返地月的航天器提供通信、导航与中继服务。申请方案包括 288 颗环月卫星和 317 颗地月空间卫星：环月部分设最多 10 个轨道层，高度介于 300 至 1800 公里，并拟在 300 公里以下增加高分辨率月面成像专用层；单颗卫星约 2500 公斤、设计寿命 5 年，由星舰发射。系统计划通过光学链路回传，并与星链网络互联，依托相控阵天线支持月球车遥控、月面导航及载人航天器数据传输。该消息来自 Telegram 聚合账号，未提供可直接核验的 FCC 文件细节，且目前处于申请阶段，并非已部署或已获批的服务。

telegram · zaihuapd · 12月29日 16:39

**「申请与部署条件」** LightSpeed 将月面、月面车辆和往返地月的航天器纳入同一个网络：月球轨道层负责覆盖月面，地月空间层为星舰等航天器提供通信中继；卫星计划主要通过光学链路回传数据，并接入现有星链网络。目前 SpaceX 提交的是向 FCC 申请许可的文件，星座尚未获批，也未开始部署。

**标签**: `#SpaceX`, `#卫星通信`, `#月球探索`, `#FCC`, `#星链`

---

<a id="item-tech-news-6"></a>
### [AI 订阅配额是否导致游戏同质化](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) ⭐️ 6.0/10

一篇评论文章提出，AI 编程订阅的配额重置机制会激励开发者在额度到期前集中制作能变现的项目，从而推动独立游戏趋向同质化。文章将原因部分归于订阅经济激励，而非仅归因于模型能力；现有材料未提供支撑该论点的数据，因此这仍是作者观点。Hacker News 上的讨论则围绕根因展开：有人以早期 RPG Maker 社区同样大量产出雷同作品为例，认为这更像创作者生态的常态，也有人认为 AI 能力本身才是共同因素。

hackernews · chungusman · 12月29日 22:09 · [社区讨论](https://news.ycombinator.com/item?id=51110905)

**「假日配额重置的背景」** 文中所说的“假期订阅重置”来自近期 AI 编程工具在节假日的配额调整：OpenAI Codex 连续三天直接重置用量，Google Antigravity 则在平安夜重置 Gemini 配额并更新了重置机制。Claude 的假日方案覆盖 Pro、Max、Ultra、Team 和 Enterprise 用户，并设有单独的额度重置截止时间。这些临时增配和周期性重置，构成了开发者讨论“额度不用就作废”激励的语境。

**「社区讨论」** 评论者 gyomu 以自己 20 多年前在 RPG Maker 社区的经历说明，绝大多数作品同样雷同且半途而废，认为比例并未明显变化；proc0 则主张 AI 能力才是共同因素，人们只是分享效果好的尝试。rustyhancock 反驳了作者对“沉没成本谬误”的用法，认为为用完会重置的配额而开发更像是“不留下未用额度”，primitivesuave 则举例说自己曾为用完额度而做了一个仅限朋友使用的卡坦岛游戏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/ethan11/holiday-ai-coding-quota-resets-codexs-3-day-streak-antigravitys-unchanged-weekly-timer--a5j">Holiday AI Coding Quota Resets: Codex&#x27;s 3-Day Streak ...</a></li>
<li><a href="https://studytech.ai/news/claude-holiday-usage-limits-reset-2026">Claude holiday limits 2026. Who qualifies and when to use the ...</a></li>

</ul>
</details>

**标签**: `#AI-assisted development`, `#game development`, `#indie games`, `#developer culture`, `#AI subscriptions`

---

<a id="item-tech-news-7"></a>
### [CCC 演讲：对话式从零训练千万参数语言模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 6.0/10

在第 40 届 Chaos Communication Congress 的一场约 38 分钟演讲中，Aurelie Herbelot 团队展示了一个通过 Flask 应用以对话方式从零训练的 1000 万参数语言模型。评论介绍，他们还用相关工具在约 30 万词上训练了聊天机器人 Botchen，使其角色偏向小动物与环保议题。该项目被定位为艺术与民主化探索，旨在同时呈现小模型的能力和缺陷。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** 演讲者 Aurelie Herbelot 是计算语言学研究者，长期关注小型语言模型。NODE 论坛此前一场题为“如何从零构建一个机器人”的活动记录显示，她曾讲解 LLM 与 Transformer 架构的基础知识；她的个人网站也提到，她曾带一个名为 Botchen 的极小聊天机器人登台。

**「社区讨论」** 有评论者希望演讲进一步解释幻灯片所列的模型“省略”项，包括否定、量化、概括性、可能世界、模态等，并追问这些省略的界定和成因。另一名评论者则询问是否也能用 8GB 显存完成同样的训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurelieherbelot.net/">The personal site of Aurelie Herbelot , Computational Semanticist.</a></li>
<li><a href="https://nodeforum.org/program-items/nodecode-22-2-how-to-built-a-bot-from-scratch/">NODE+CODE #22.2 – How to build a bot from scratch – NODE</a></li>

</ul>
</details>

**标签**: `#language models`, `#tiny LLMs`, `#training from scratch`, `#AI art`, `#Chaos Communication Congress`

---

<a id="item-tech-news-8"></a>
### [韩媒称 RTX 5090 经韩走私入华，韩售价涨至 1.2 万美元](https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers) ⭐️ 6.0/10

据韩媒 ETNews 报道（由 Tom&\#x27;s Hardware 转述），英伟达 RTX 5090 正被从韩国走私进入中国，深圳华强北出现了带韩国市场正品标签和保修贴纸的显卡。报道称，由于该卡受美国出口管制、官方渠道对华销售已被切断，中国需求推高了韩国售价：2026 年上半年均价约 540 万韩元（约 4000 美元），目前最高达 1600 万韩元（约 1.2 万美元）。一名半导体行业人士称，若来自韩国的走私证据增多，美国可能将韩国视为高风险规避通道，并削减对韩 GPU 配额；上述说法尚无独立核实。

telegram · zaihuapd · 12月29日 14:20

**「背景」** 美国对华先进 GPU 出口管制此前已衍生出多起被报道的转运与执法案件：11 月 30 日的 Horizon 日报提到，据报有四起联邦案件追踪到约 9.74 亿美元的英伟达芯片和服务器流向中国；12 月 5 日的日报则介绍 Semianalysis 一篇通讯的预告，其中把 GPU 走私称为“不可否认”，并讨论美国商务部工业与安全局（BIS）的一项临时最终规则以及 RASA、MATCH 等被提及的拟议立法。此前这些报道多围绕 AI 数据中心硬件和联邦调查，而本次是韩国媒体报道消费级旗舰显卡 RTX 5090 经韩国流入深圳华强北，并援引一名行业人士的推测，称美国可能因此把韩国视为高风险规避通道。

**「韩国市场价格与配额风险」** 在韩国，RTX 5090 的零售价已从 2026 年上半年约 4000 美元涨至最高约 1.2 万美元；当地购买者因此可能面临更高的成本或更紧张的供应。报道指出，如果来自韩国的走私证据增加，美国可能将韩国视为高风险规避通道并削减对韩 GPU 配额；这目前只是行业人士的警告，并非已经实施的政策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/no-red-flags-jensen-is-back-but-things">2026-12-05 — Semianalysis Teaser: Jensen Huang, GPU Smuggling, and New Export Rules</a></li>
<li><a href="https://ailately.com/articles/chip-smuggling-route-to-china">2026-11-30 — Four U.S. Cases Reportedly Trace $974M in Nvidia Hardware to China</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers">South Korea emerges as a new route for RTX 5090 smuggling ...</a></li>
<li><a href="https://pro-gamer.gg/rtx-5090-south-korea-china-smuggling/">RTX 5090 Hits $12,000 in South Korea Amid China Smuggling</a></li>
<li><a href="https://gazewire.com/technology-innovation/semiconductors/south-korea-emerges-as-new-smuggling-corridor-for-rtx-5090">South Korea Becomes Smuggling Route for RTX 5090 GPUs to ...</a></li>

</ul>
</details>

**标签**: `#GPU export controls`, `#Nvidia RTX 5090`, `#semiconductor supply chain`, `#hardware smuggling`, `#tech industry`

---

<a id="item-tech-news-9"></a>
### [Telegram 开源 TinyASR 多语言端侧语音识别库](https://github.com/dkaraush/tinyasr) ⭐️ 6.0/10

Telegram 已在 GitHub 和 Hugging Face 发布开源语音识别库 TinyASR，其中包含 INT4 量化的 Zipformer 模型，支持 75 种语言，单个模型约 30–38 MiB。该项目面向端侧运行，可在手机、桌面电脑以及通过 WebAssembly 在浏览器中使用，并允许任何人免费用于自己的项目。创始人 Pavel Durov 称其为 Hugging Face 全类别排名第一、也是 75 种语言中最好的端侧语音转文字模型，但所给材料未提供基准测试方法或词错误率数据，因此这属于创始人表述而非经独立验证的技术比较。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 端侧语音识别通常需要在模型体积、内存占用与识别速度之间取舍；TinyASR 将 Zipformer 架构进行 INT4 量化，使单个模型降至约 30–38 MiB，以便在手机、桌面和浏览器 WebAssembly 环境中本地运行。第三方文章称该项目以 GPL-3.0 许可发布，运行时内存约 46 MB，在 Apple M5 Pro 上可达约 120 倍实时速度，但这些性能数字尚未经过独立基准验证。

**「影响」** 在把 TinyASR 集成进自己的项目前，开发者需要注意：目前公开信息只有 Pavel Durov 所称的“Hugging Face 全类别排名第一”，并未给出词错误率（WER）或基准测试方法，而 Hugging Face 的 Open ASR Leaderboard 按平均 WER 对语音识别模型排名，可作为独立比对基准。对需要把语音转文字放进浏览器或手机应用的团队而言，该库提供 WebAssembly 运行方式与 INT4 量化权重（单个模型约 30–38 MiB），可在端侧部署而无需自行构建推理服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://xerj.org/science/telegram-tinyasr-int4">Telegram TinyASR: 38 MiB INT4 streaming ASR for 75 langs</a></li>
<li><a href="https://huggingface.co/spaces/hf-audio/open_asr_leaderboard">Open ASR Leaderboard - a Hugging Face Space by hf-audio</a></li>
<li><a href="https://x.com/durov/status/2137949554876313742">Pavel Durov on X: &quot;Telegram’s TinyASR is now the #1 model on ...</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open source`, `#on-device ML`, `#model quantization`, `#multilingual AI`

---

<a id="item-tech-news-10"></a>
### [美监管机构将特斯拉电子门把手调查扩至约 370 万辆](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 6.0/10

美国国家公路交通安全管理局（NHTSA）12 月 28 日开启工程分析，将 2025 年 9 月启动的初步评估扩大至约 370 万辆特斯拉车辆，涵盖 Model S、X、3、Y 和 Cybertruck。该机构已收到 34 起电子门把手失效投诉，其中 29 起称乘员被困，另有 1 起受伤。NHTSA 指出，高压系统断电后，门把手和门锁仅靠 12V 电池供电，电池耗尽时需用跨接启动线外接供电才能进入；车内虽有机械释放杆，但找不到或不会使用的人仍面临风险。

telegram · zaihuapd · 12月30日 00:05

**「背景」** 美国国家公路交通安全管理局（NHTSA）的缺陷调查分阶段进行：先以初步评估（PE）收集投诉并界定问题，如果证据表明风险范围足够大，调查就升级为工程分析（EA），后者可能最终要求车企召回或结案。这次针对特斯拉电子门把手的调查最初于 2025 年 9 月作为初步评估启动，12 月 28 日转为工程分析，因此调查涉及的范围和深度都提高了。

**「车主应对」** 对调查覆盖范围内的车主而言，直接可采取的措施是提前确认车内机械释放杆的位置并熟悉其用法；NHTSA 描述的场景显示，12V 电池耗尽会使电子门把手和门锁失效，不熟悉机械释放装置的人可能被困。

**标签**: `#Tesla`, `#NHTSA`, `#vehicle safety`, `#automotive hardware`, `#regulatory investigation`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 发布 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型服务；团队希望把这一栈带到 Cloud TPU，并使 TPU 上的模型覆盖追上主项目。

**「方案」** 此次发布 vllm-omni-torchtpu 0.34.0，基于 2026 年 10 月推出的 vllm-torchtpu。vLLM-Omni 的扩散引擎、工作进程、模型运行器、调度器和 OpenAI 兼容 API 服务可无修改运行于 TPU v7x（Ironwood）上，插件只提供底层 TPU 平台、注意力和分布式配置；首版验证了 FLUX、Qwen-Image、Wan 和 LTX-2 四个图像/视频家族。加速来自默认的 Pallas flash attention（PyTorch SDPA 为回退）、Wan 的融合 QK-norm/RoPE 内核和可选的 torch.compile：模型默认 eager 运行，需设置 VLLM\_OMNI\_COMPILE 才编译 FLUX、Qwen-Image 和 Wan 的 transformer，LTX-2 编译仍在路线图中。并行支持张量并行、CFG 并行、Ulysses 序列并行和 Ring attention，最多扩展到单台 v7x 主机的 8 个设备，多主机暂不支持。作者还提醒，TPU 会在每个新分辨率、帧数或步数上于首个请求时编译，测延迟前应先预热；CI 和 nightly 以 diffusers 结果作参考校验输出。

**「启示」** 首版确立了可运行的基础：主流扩散模型无需改模型代码即可在 TPU 上服务，但能力仍受单主机 8 设备和未支持特性限制。多主机、LTX-2 编译、缓存与 FP8 等尚在路线图中。

**标签**: `#TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#release announcement`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [蚂蚁集团孵化公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化、2024 年 12 月成立的机器人 AI 公司 RobbyAnt 于 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，20 多家战略和财务投资方参与，未披露估值。公司称资金将主要用于进一步开发为机器人提供通用智能的具身基础模型，并加快商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 由蚂蚁集团孵化，成立于 2024 年 12 月，主攻具身智能，也就是让机器人在物理环境中感知、决策并行动，从而为机器人打造通用智能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.robbyant.com/about-robby">About Us - Robbyant</a></li>

</ul>
</details>

**标签**: `#AI funding`, `#embodied AI and robotics`, `#Ant Group`, `#China tech`, `#venture capital`

---

<a id="item-finance-news-2"></a>
### [2027 年设备更新和消费品以旧换新补贴政策公布](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部经国务院同意印发通知，部署 2027 年设备更新和消费品以旧换新政策，总体延续 2026 年支持内容。设备更新方面新增住宅电梯更新和老旧小区加装电梯支持，消费品以旧换新方面新增家庭清洁机器人购置支持，通知未公布补贴金额或申领门槛。

telegram · zaihuapd · 12月29日 11:22

**「背景」** “两新”政策即大规模设备更新和消费品以旧换新，相关支持此前已按年度实施；本次通知要求各地及时完成 2026 年消费品以旧换新资金清算，并做好跨年度政策衔接。

**「影响」** 对住户和设备厂商而言，补贴直接降低了更换住宅电梯和购买家庭清洁机器人的自付成本：2026 年老旧电梯更新已按电梯层数分档、每台由中央财政补贴 10 万至 20 万元，2027 年政策延续相应支持，老旧小区居民与电梯、清洁机器人相关企业的需求将继续得到支撑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ndrc.gov.cn/xwdt/tzgg/202612/t20261229_1410919_ext.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知</a></li>
<li><a href="https://news.qq.com/rain/a/20260314A06BDN00">国家终于出手！2026年起，4层以上老房子，电梯补贴这样领</a></li>

</ul>
</details>

**标签**: `#China fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#trade-in program`, `#housing upgrades`

---

<a id="item-finance-news-3"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划明确建设改造地下管网 77 万公里，并部署 9 项发展指标、5 个重点任务、7 个重大工程和 6 方面保障措施。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 住房城乡建设部已连续编制全国城市基础设施建设五年规划，此次是第三个，用于明确“十五五”时期的建设时间表和路线图。规划针对管网老化、反复开挖和设施衔接不足等问题，提出统筹各类设施的规划与建设。

**「影响」** 若规划中的 77 万公里地下管网建设改造以及燃气、排水防涝、道路桥梁等安全韧性工程按计划推进，管道管材、供排水与燃气管网、综合交通及市政施工等领域的相关企业将获得五年期明确的工程方向；但规划未披露投资规模与资金渠道，受益程度尚无法量化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>
<li><a href="https://china.chinadaily.com.cn/a/202612/29/WS6b33ac2ce4b0e14252fd3fdd.html">6部门联合印发《全国城市基础设施建设“十五五”规划》</a></li>

</ul>
</details>

**标签**: `#urban infrastructure`, `#China policy`, `#15th Five-Year Plan`, `#construction investment`, `#underground pipelines`

---