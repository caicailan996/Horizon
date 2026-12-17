---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 79 条内容中筛选出 35 条重要资讯。

---

**科技新闻**
1. [iOS 相机权限绕过漏洞：点“不允许”仍可访问摄像头](#item-tech-news-1) ⭐️ 8.0/10
2. [Oracle 修复 24 年历史 XML DB 未授权 RCE 漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Anna&\#x27;s Archive 据称已终止服务](#item-tech-news-3) ⭐️ 7.0/10
4. [Google 发布 Gemini Live 1 与 Live Duplex 1](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis 确认 26 个客户数据库的 8.4 MB 备份被取走](#item-tech-news-5) ⭐️ 7.0/10
6. [fast.ai 文章：AI 可能削弱数十年的问题解决研究](#item-tech-news-6) ⭐️ 7.0/10
7. [Google 宣布 Gemini Titanium 网络防御模型](#item-tech-news-7) ⭐️ 7.0/10
8. [Allstate 称遭 AI 工具近乎持续攻击](#item-tech-news-8) ⭐️ 7.0/10
9. [将 Unix 动态链接器从 C 库解耦](#item-tech-news-9) ⭐️ 7.0/10
10. [Cloud Lab 用 WebGL 2 实时渲染体积云并公开源码](#item-tech-news-10) ⭐️ 7.0/10
11. [谷歌发布决策模型 Gemini Decision 2 和音乐模型 Lyria 4](#item-tech-news-11) ⭐️ 7.0/10
12. [SemiAnalysis 称 OpenAI 自研芯片 Jalapeño 每瓦性能约为英伟达 Vera Rubin NVL72 的 17 倍](#item-tech-news-12) ⭐️ 7.0/10
13. [美国四州起诉中美 AI 公司，寻求独立安全监管](#item-tech-news-13) ⭐️ 7.0/10
14. [Own Your Phone 倡议：主张用户控制手机](#item-tech-news-14) ⭐️ 6.0/10
15. [苹果与美光合作在美国生产调制解调器用 LPDDR5X 内存](#item-tech-news-15) ⭐️ 6.0/10
16. [Opensky：对标 OpenAI Skydive 的开源替代项目](#item-tech-news-16) ⭐️ 6.0/10
17. [Datasette 1.0a49 加入列提取、API 浏览器和权限调试](#item-tech-news-17) ⭐️ 6.0/10
18. [Xenomai 入门：Cobalt 实时内核与中断管道](#item-tech-news-18) ⭐️ 6.0/10
19. [Anthropic 称内部平台运行约 4.3 万个 Claude 智能体](#item-tech-news-19) ⭐️ 6.0/10
20. [字节跳动发布 Seedance 2.6 视频生成模型](#item-tech-news-20) ⭐️ 6.0/10
21. [OpenAI 报告：前沿企业人均输出 token 为普通企业 8.1 倍](#item-tech-news-21) ⭐️ 6.0/10
22. [小米联合团队低压 GaN 功放论文入选 IEDM 2026](#item-tech-news-22) ⭐️ 6.0/10

**AI 开源项目**
1. [LMCache v0.6.0rc2 发布](#item-ai-projects-1) ⭐️ 8.0/10
2. [LMCache v0.6.0rc2 Intel XPU/SYCL wheel 发布](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache v0.6.0rc2 ROCm 版本发布](#item-ai-projects-3) ⭐️ 7.0/10
4. [LMCache v0.6.0rc2 ROCm 专用 wheel 发布](#item-ai-projects-4) ⭐️ 6.0/10
5. [LMCache 发布 nightly ROCm 7.2 wheel：面向 AMD Instinct 的 vLLM KV cache 加速](#item-ai-projects-5) ⭐️ 6.0/10
6. [LMCache v0.6.0rc2-rbln 发布](#item-ai-projects-6) ⭐️ 5.0/10
7. [LMCache 发布 Intel XPU nightly 构建](#item-ai-projects-7) ⭐️ 5.0/10
8. [LMCache 发布面向 Rebellions RBLN NPU 的 nightly wheel](#item-ai-projects-8) ⭐️ 5.0/10

**财经新闻**
1. [苹果与美光达成 85 亿美元协议，2028 年起在弗吉尼亚为苹果调制解调器生产内存](#item-finance-news-1) ⭐️ 7.0/10

**推特新闻**
1. [Google 实时语音双线出击：Gemini Live 1 与 Duplex 1 解析](#item-twitter-news-1) ⭐️ 8.0/10
2. [Muse Video 2 首测：空间感、写实度与长片段一致性获好评](#item-twitter-news-2) ⭐️ 6.0/10
3. [LangChain 发布 raven-1 Trajectory Model：瞄准 LangSmith 轨迹分析](#item-twitter-news-3) ⭐️ 6.0/10
4. [Google 据称用「设计师编辑轨迹 + RL 奖励」改进 Gemini Neon 的设计](#item-twitter-news-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [iOS 相机权限绕过漏洞：点“不允许”仍可访问摄像头](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

Apple 修复了编号为 CVE-2026-86990 的 iOS 相机权限绕过漏洞：即使用户在权限提示中点按“不允许”，应用仍能访问摄像头。评论中引述的修复说明称，修复于 2026 年 10 月 26 日随 iOS/iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 和 visionOS 27.2 发布。受影响的用户需要更新到这些或更高版本才能获得修复。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** CVE-2026-86990 是一个已有公开记录的 Apple 系统漏洞，允许恶意应用绕过相机权限访问摄像头；CVE 条目显示其于 2026 年 10 月 26 日发布，并指出修复前版本可调用相机捕获接口而未获授权。iOS 18.7.11 的更新说明也将该 CVE 列为“恶意应用可在未经用户许可下访问摄像头”的修复项，表明问题并非只存在于单一系统版本。

**「影响与应对」** 对仍运行未修复版本的用户来说，点击“不允许”并不等于实际拦截：应用仍可能调用摄像头。评论者 neuralkoi 以自己在 Apple FaceTime 团队的经历称，摄像头绿灯指示由使用摄像头的应用进程自身控制，因此指示灯也不能当作可靠验证。评论者 jrmg 摘录文章信息指出，修复已于 2026 年 10 月 26 日随 iOS/iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 以及 visionOS 27.2 发布，受影响用户的实际动作是核对并升级到这些版本。

**「社区讨论」** 一位自称曾在 Apple FaceTime 团队工作的评论者称，相机绿点指示器由使用摄像头的进程控制，拥有相应权限的进程可绕过该指示；另一名评论者则对指示器并非硬件驱动表示惊讶，称只有 iPhone 18 和 Duo 强制执行。还有用户报告未获定位权限的应用似乎知道其所在国家，但这只是未经证实的个人经历。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>
<li><a href="https://watchstack.io/intel/cve/CVE-2026-86990">CVE - 2026 - 86990 - Malicious app accesses camera ... | WatchStack.io</a></li>
<li><a href="https://www.androidpure.com/iphone-xs-xr-ios-18-7-11-security-fix/">iPhone XS and XR Finally Get the Exploited Flaw Fix in iOS 18 . 7 . 11 ...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#camera permissions`, `#privacy`, `#vulnerability`, `#CVE`

---

<a id="item-tech-news-2"></a>
### [Oracle 修复 24 年历史 XML DB 未授权 RCE 漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了 Oracle XML DB 组件的高危漏洞 CVE-2026-127507（代号 Oracle24Shell），CVSS 评分为 9.8。该漏洞源于解析 HTTP 认证头时的整数下溢所导致的越界写，攻击者无需账号即可经网络在服务器上执行系统命令，且除常规 Web 接口外还可通过默认 1521 端口的数据库监听器触发，不会留下常规登录失败审计记录。受影响版本包括 19.3 至 19.32、21.3 至 21.24 及 23.4.0 至 23.26.3（含 Free 版）；19c 与 23ai 需分别升级至 19.33 和 23.26.4 及以上，21c 需安装 12 月补丁。目前暂未发现明确在野利用，但已有技术分析和第三方利用代码流出，已停止支持的老旧版本同样存在同源底层缺陷且无常规补丁。

telegram · zaihuapd · 12月16日 16:25

**「背景」** Oracle XML DB 是 Oracle Database 内置的 XML 数据与 HTTP 访问组件；本次问题出在其 HTTP Authorization 头解析函数 qmhParseAuth：16 位长度下溢导致单字节 NUL 越界写。该缺陷由 Oracle 在 2026 年 12 月 15 日（UTC）发布的关键安全补丁更新中修复，现有公开 PoC 针对 Oracle Database Free 23.26.3（x86-64 Linux）。

**「影响与处置」** 使用受影响版本的管理员应尽快安装补丁，并收紧 1521 端口的访问范围；无法获得补丁的 9.2、10.2 等老旧版本需升级到受支持版本，或通过严格的网络隔离降低未授权命令执行风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24 Shell : A 24-Year-Old Pre-Authentication RCE in Oracle ...</a></li>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/ CVE - 2026 - 127507 : CVE - 2026 - 127507 Oracle 24 Shell ...</a></li>

</ul>
</details>

**标签**: `#Oracle`, `#CVE-2026-127507`, `#database security`, `#unauthenticated RCE`, `#CVSS 9.8`

---

<a id="item-tech-news-3"></a>
### [Anna&\#x27;s Archive 据称已终止服务](https://annas-archive.gl/) ⭐️ 7.0/10

据提交至 Hacker News 的条目《The end of Anna&\#x27;s Archive》，这个影子图书馆据称已停止运营；但原始报道没有提供正文，关闭时间、原因、是否永久以及影响范围均无法从现有材料确认。对依赖其馆藏的研究者和普通读者来说，当前可确认的是社区正在讨论这一资源消失后的替代与保存问题，而不是一项已有官方细节说明的关停。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**「背景：安娜档案馆是什么」** 安娜档案馆（Anna&\#x27;s Archive）此前主要充当影子图书馆的索引与聚合入口：它汇总 Sci-Hub、Library Genesis、Z-Library 等站点的书目与下载链接，同时也以种子文件形式分发扫描件，这正是评论者提到自购二手服务器抓取并长期做种的原因。也正因如此，它的可用性依赖上游站点与志愿者的存储和带宽；主站一旦下线，用户便转向 Z-Library、Libgen 或评论中提到的 WeLib 等替代入口。

**「影响」** 对依赖该站批量获取图书的研究者和读者来说，最直接的后果是服务中断且没有官方迁移方案；已捐款者也拿不到退款。社区评论中有人建议转向 Z-Library、LibGen 或 WeLib 等替代站点，也有人称自己已下载并做种了部分数据，但这些均属用户说法，未经独立核实。

**「社区讨论」** 评论中，有人借 David Graeber 关于非正式系统的论述为影子图书馆辩护，认为正式渠道未覆盖的人群会自然催生这类地下服务；也有用户称曾自购约 1.1 万欧元的服务器并持续做种，但抱怨其种子分类不足，影响了更多人参与保存。另有评论推荐 Z-Library、Libgen、WeLib 和 open-slum 作为替代入口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://adigitalboom.com/news/annas-archive-shut-down/">Anna’s Archive Shut Down: What Happened, and No Refunds</a></li>
<li><a href="https://torrentfreak.com/annas-archive-shuts-down-following-apparent-enforcement-action/">Anna&#x27;s Archive Shuts Down Following Apparent Enforcement ...</a></li>

</ul>
</details>

**标签**: `#digital preservation`, `#shadow libraries`, `#open access`, `#copyright`, `#Anna&\#x27;s Archive`

---

<a id="item-tech-news-4"></a>
### [Google 发布 Gemini Live 1 与 Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出 Gemini Live 1 和 Gemini Live Duplex 1，分别面向生产语音代理和实时双工交互的开发者。Gemini Live Duplex 1 可通过 WebRTC 和 WebSocket 的 Live Interactions API 使用，支持异步工具调用与 Google Search grounding；Gemini Live 1 则用于 Google AI Studio 和 Gemini API 中的生产语音代理。目前信息主要来自官方发布说明和早期试用，尚缺独立技术评测。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** Gemini Live API 此前提供的是低延迟的双向语音与视频交互接口，Google 12 月 1 日的 Live API 参考文档仍按这一形态描述该平台。此次发布把模型名称区分为两个：面向生产语音代理的 gemini-live-1，以及被官方文档称为全双工（full-duplex）音视频模型的 gemini-live-duplex-1；所谓全双工，指模型可以边听边说，不必等用户讲完再回应，从而支持实时的来回对话，而不是一问一答。

**「影响」** 对开发者的直接影响是接入路径明确：实时双工应用可通过 WebRTC/WebSocket 接入 Duplex 1，生产语音代理可在 AI Studio 和 Gemini API 中使用 Live 1。实际部署仍需评估实时音频延迟和运行成本，早期评论已提到这两点。

**「社区讨论」** 有评论者称在 AI Studio 试用 Duplex 1 几分钟后出现音频滞后，屏幕转录已读到后几句而听到的语音仍停留在前文；另一人估算 Duplex 实际运行约 6 美元/小时，认为需降到 1 美元/小时以下才能覆盖多数实用场景。也有试用者称 Live 1 表现不错。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/live-api">Gemini Live API reference | Gemini Enterprise Agent Platform ...</a></li>

</ul>
</details>

**标签**: `#Gemini Live`, `#real-time voice AI`, `#developer APIs`, `#WebRTC/WebSocket`, `#Google AI`

---

<a id="item-tech-news-5"></a>
### [Redis 确认 26 个客户数据库的 8.4 MB 备份被取走](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 已确认一起安全事件，26 个客户数据库的备份被取走，合计 8.4 MB。公告确认了数据外泄的规模，但现有材料未说明入侵方式、受影响客户身份或数据是否已被公开。对相关客户而言，这意味着其数据库备份已脱离 Redis 的控制。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「背景」** 托管数据库服务通常把备份作为独立于在线实例的对象存放；备份包含某一时点的完整数据，因此未授权下载的影响要按备份覆盖的数据库数量和备份体积衡量，而不是按在线查询量衡量。

**「影响」** 对受影响的 26 个客户数据库而言，8.4 MB 备份被取走意味着备份中的业务数据应被视为已暴露；相关团队需要核查这些备份包含哪些数据，并评估是否轮换其中可能存在的凭据。

**「社区讨论」** 有评论者建议为访问令牌增加“数据量”这一权限维度，按预期读取量限制令牌，而不是让临时令牌能下载全部历史数据；另一条评论则称赞 Redis 的事件披露清晰透明，并点名 HashiCorp/IBM 参考。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>

</ul>
</details>

**标签**: `#Redis`, `#security breach`, `#data exfiltration`, `#access control`, `#open source`

---

<a id="item-tech-news-6"></a>
### [fast.ai 文章：AI 可能削弱数十年的问题解决研究](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai 发表的一篇评论文章主张，当前 AI 的能力与使用方式可能削弱数十年来关于有效问题解决的研究积累；核心争点在于，AI 究竟应当自动完成问题识别与界定，还是应当与人类协作完成。文章借设计研究中的一个课堂实验说明这一点：学生有一小时从 27 件物品中作画，一半人很快选定物品并开始，另一半人则用多达 50 分钟反复更换物品、材料与布局、擦掉重来。需要说明的是，这是观点与分析，不是新的技术突破或独立测量结果；本次抓取未能获得文章正文，上述实验细节来自评论者引用的原文段落。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「背景」** 这篇 fast.ai 文章源自作者在 NeurIPS 2026 教育轨道发表的主题演讲，是两部分系列的第一部分。它的论证起点是：多数问题最困难之处在于找到值得解决、界定正确的问题，而非求解本身；而当前 AI 模型的典型工作方式，是接收边界清晰的既定问题并输出答案。

**「影响」** 对于把 AI 引入设计、研究与产品决策的团队，文章给出的区分实际落在部署方式上：如果把“该解决什么问题”整体外包给模型，就可能跳过探索阶段才会浮现的更好问题框架；若要保留这部分价值，就需要在流程中明确留出人类探索与判断的时间。

**「社区讨论」** 评论者 iainmerrick 认为，如果先假定 AI 必须完全独立完成一切，那它现在还做不好问题识别；但若承认界定问题仍是使用者自己的工作，前沿模型庞大的背景知识就是检验假设的有力工具。gavmor 则指出文章标题与正文立场相反：正文实际论证的是现有 AI 的构建与使用方式存在缺陷、忽视了这些研究，更贴切的标题应是“AI 忽视了数十年的研究”。另有评论者用特斯拉与 Rivian 在辅助驾驶上“自动化”与“协作”的不同取向作类比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving</a></li>
<li><a href="https://daily.rclabs.in/i/ai-undermines-decades-of-research-on-effective-problem-solving-d1d50c">AI Undermines Decades of Research on Effective Problem Solving</a></li>

</ul>
</details>

**标签**: `#AI`, `#problem solving`, `#human-AI collaboration`, `#education`, `#design research`

---

<a id="item-tech-news-7"></a>
### [Google 宣布 Gemini Titanium 网络防御模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google 宣布推出 Gemini Titanium，一款聚焦前沿网络防御的 Gemini 模型。该公告将其定位为网络安全防御用途，但现有信息未包含模型能力、版本号、开放时间或访问条件，尚不能确认其已开放或经过独立验证。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景」** 网络安全模型属于攻防两用技术，厂商通常通过受控访问来降低滥用风险；Gemini Titanium 也采用这种模式。Google 为它新设 Fairwind Beacon 合作伙伴层级，要求更严格审查和额外安全控制，仅向少数获批的防御伙伴开放，并计划在数周内接入 CodeMender，同时为 Red Agent Penetration Testing 的 swarm 能力和 Scan for Good 提供支持。

**「影响」** 已获准的网络安全合作伙伴和关键基础设施客户可借助 Gemini Titanium 进行漏洞发现、验证和修复辅助；其他开发者和小型团队在通过审核前无法直接使用，只能依赖通用模型或合作方渠道。

**「社区讨论」** 有评论者认为，把逆向工程视为比渗透测试更危险很奇怪，因为防御方需要快速分析恶意脚本和可执行文件；也有人质疑这类网络安全模型主要面向大型机构，通过申请和审查限制访问，小型初创团队难以判断是否值得跟进。还有开发者担心，网络安全相关用途普遍触发访问封锁，非企业开发者缺少可用渠道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>
<li><a href="https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz">Gemini Titanium : Frontier AI for Penetration Testing | Wiz Blog</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.unite.ai/google-restricts-gemini-titanium-access-to-vetted-cyber-defenders/">Google Restricts Gemini Titanium Access to Vetted Cyber ...</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#AI security`, `#cybersecurity`, `#Google`, `#model access`

---

<a id="item-tech-news-8"></a>
### [Allstate 称遭 AI 工具近乎持续攻击](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate 在其服务更新页面称，公司几乎持续遭到 AI 工具攻击；现有公开信息未披露攻击手法、持续时长、受影响系统，也未说明客户数据是否泄露。评论中有人引述该更新内容称，Allstate 已撤销滞纳金、恢复过期保单，并承诺对因攻击进一步受损的客户进行补救。

hackernews · deroe · 12月16日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50921788)

**「背景」** Allstate 的服务更新页面（allstate.com/serviceupdate）是公司对外说明服务中断与客户补救措施的通告渠道，本次关于遭受攻击的说明即刊载于此。企业面向公众的网站与 API 长期处在自动化扫描、撞库和漏洞探测流量之下，安全团队通常把这类机器人流量当作持续存在的基线而非孤立事件；此次更新并未披露攻击的具体技术手法、起止时间或受影响系统的范围，因此“几乎持续”这一说法目前仅来自公司自身的表述。

**「客户补救」** 对受影响客户而言，社区评论引述 Allstate 的说明称，公司已撤销滞纳金并恢复已失效保单（即使与运营中断无关），还表示会对进一步受影响的客户补救损失；客户可核对保单状态和收费记录，并向 Allstate 申报与攻击相关的损失。

**「社区讨论」** 有评论者认为 Allstate 只是比同行更透明，几乎所有大型企业都在面对同类机器人攻击，并称机器人已能绕过 Cloudflare 企业边缘防护、漏洞会被动态发现并利用；另一条评论则强调，暴露在公网的主机多年来一直遭受自动化扫描和攻击，AI 并非全新现象。这些说法属于评论者的经验或判断，未附可核验数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50921788">Allstate has been attacked almost continuously by AI ... | Hacker News</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#automated attacks`, `#enterprise systems`, `#bot traffic`

---

<a id="item-tech-news-9"></a>
### [将 Unix 动态链接器从 C 库解耦](https://arxiv.org/abs/2612.23815) ⭐️ 7.0/10

一篇 arXiv 论文提出将 Unix 动态链接器从 C 库中分离，使其成为可独立于 libc 演进的组件。该工作把可移植二进制和二进制兼容性列为潜在收益，但目前属于研究阶段，并非已发布的产品、发行版默认配置或标准变更。

hackernews · mfrw · 12月16日 14:01 · [社区讨论](https://news.ycombinator.com/item?id=50919789)

**「背景」** 动态链接器（loader）负责在程序运行前构建进程的内存映像，其工作包括把共享库映射进内存、解析符号并应用重定位。在类 Unix 系统上，加载器与 C 库紧密耦合，因此一个想使用自带加载器的程序，也必须自带一份 libc 来替代系统版本，这一代价过高。

**「影响」** 对系统开发者来说，最直接的潜在影响是可以在不 fork 并维护整套 libc 的情况下试验自定义动态链接器；但要让这种拆分在 glibc、musl、FreeBSD 等实现间保持 ABI 兼容，仍是采用前需要验证的条件。

**「社区讨论」** 评论者 JdeBP 批评论文未把 Windows 的 NTDLL（Rtl/Ldr Native API）列为先行工作，认为其分层设计与本文的低耦合目标直接类似；Gensui 则认为把加载器从 libc 拆出可让开发者试验自定义加载器而无需 fork 整套 libc，但跨 glibc、musl 和 FreeBSD 保持 ABI 兼容更难。ahartmetz 还提出在符号表中编码库索引，以避免加载时线性扫描所有共享库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.23815">Decoupling the Unix Dynamic Linker from the C Library</a></li>
<li><a href="https://www.emergentmind.com/papers/2612.23815">Decoupling Unix Dynamic Linker from C Library</a></li>

</ul>
</details>

**标签**: `#dynamic linking`, `#Unix`, `#C library`, `#systems programming`, `#binary compatibility`

---

<a id="item-tech-news-10"></a>
### [Cloud Lab 用 WebGL 2 实时渲染体积云并公开源码](https://cloud-lab-lovis.vercel.app/) ⭐️ 7.0/10

Cloud Lab 是一个在浏览器中实时渲染体积云的项目，基于 WebGL 2，源码发布在 GitHub 的 lovisdotio/cloud-lab 仓库。现有讨论把它视为视觉效果演示，而非经过验证的气象模拟；有评论者指出，其中的积云物理被明显简化。对 WebGL 2 开发者来说，公开代码提供了可直接查看的体积云渲染实现。

hackernews · Ericuka · 12月16日 10:14 · [社区讨论](https://news.ycombinator.com/item?id=50917360)

**「背景」** 体积云渲染通常沿视线在三维云体积中反复采样密度并累积光照，计算量大，需要借助 GPU 着色器并行执行；WebGL 2 为浏览器提供了这类实时着色器渲染接口。该项目的 GitHub 仓库将演示描述为 WebGL 2 体积云，带有按种子生成云层、动态气流和实时光照管线。

**「影响」** 图形开发者可以查看并复用这套 WebGL 2 体积云实现；但如果用于飞行、气象或训练场景，评论者指出它缺少热气流、凝结和云消散等物理过程，因此不能当作真实云行为模型。

**「社区讨论」** 有渲染开发者称赞效果，并追问云是否完全动态、是否采用经典 Perlin-Worley 噪声方案，希望作者给出技术拆解；一位滑翔伞飞行员则认为，积云的热气流强度、露点凝结、下风消散和涡旋都未体现，称其“骨架不错”但物理尚缺。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/lovisdotio/cloud-lab">GitHub - lovisdotio / cloud - lab : Volumetric clouds in WebGL ...</a></li>

</ul>
</details>

**标签**: `#WebGL`, `#real-time rendering`, `#volumetric clouds`, `#computer graphics`, `#open source`

---

<a id="item-tech-news-11"></a>
### [谷歌发布决策模型 Gemini Decision 2 和音乐模型 Lyria 4](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2) ⭐️ 7.0/10

据科技茶馆简报，谷歌发布决策模型 Gemini Decision 2，称其提高了多模态和长文本任务的判断准确率，在 Artificial Analysis 决策指数上的得分从上一代的 66 分升至 79 分。简报还称，该模型 API 端到端延迟降至 120 至 170 毫秒，单次请求可针对同一份材料评估数百个问题，共享输入只计费一次，价格仍为每百万输入 Token 0.10 美元、输出免费。谷歌同日推出音乐模型 Lyria 4，宣称可先按时间轴规划各段的速度、配器和歌词，再生成 45 秒至 5 分钟、48 kHz 的歌曲，并支持用对话指令改写歌词、替换单件乐器、保留原唱重编伴奏，以及把 15 秒哼唱扩展成完整歌曲。上述信息来自简短聚合简报，未提供模型卡、API 文档或独立测试结果。

telegram · zaihuapd · 12月16日 05:08

**「背景」** Horizon 2026 年 11 月 12 日与 13 日的日报曾报道，谷歌当时推出首个决策模型 Gemini Decision 1 及其 Decisions API，面向是非、多选和评分等封闭式判定任务，支持多模态输入与单次最多 1000 个问题，定价为每百万输入 Token 0.10 美元、输出 Token 免费。此次 Gemini Decision 2 沿用同一价格结构，变化在于 Artificial Analysis 决策指数得分由 66 升至 79，端到端延迟降至 120 至 170 毫秒。

**「影响」** 对需要拿同一份长材料批量提问的开发者，共享输入只计费一次会直接影响评测成本；对音乐制作，局部改写歌词或替换乐器可避免整曲重新生成。但简报未说明这两款模型的开放范围、可用地区或正式定价细节，采用前仍需查证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/">2026-11-12 — Google Announces Gemini Decision 1 API</a></li>
<li><a href="http://weixin.sogou.com/weixin?type=2&amp;query=%E6%96%B0%E6%99%BA%E5%85%83+%E8%B0%B7%E6%AD%8C%E5%8F%91%E5%B8%83%E9%A6%96%E4%B8%AA%E5%86%B3%E7%AD%96%E6%A8%A1%E5%9E%8B%EF%BC%81%E8%BE%93%E5%87%BA%E5%85%A8%E5%85%8D%E8%B4%B9%EF%BC%8C%E7%99%BE%E4%B8%87Token%E4%BD%8E%E8%87%B30.1%E7%BE%8E%E5%85%83">2026-11-13 — Google Launches Gemini Decision 1: Free Output, $0.10 per Million Input Tokens</a></li>

</ul>
</details>

**标签**: `#Google`, `#Gemini Decision 2`, `#Lyria 4`, `#multimodal AI`, `#music generation`

---

<a id="item-tech-news-12"></a>
### [SemiAnalysis 称 OpenAI 自研芯片 Jalapeño 每瓦性能约为英伟达 Vera Rubin NVL72 的 17 倍](https://x.com/SemiAnalysis_/status/2132922319513239687) ⭐️ 7.0/10

一个 Telegram 聚合频道援引 SemiAnalysis 的社交帖称，OpenAI 首款自研芯片 Jalapeño 已提交至 AgentX 测试，其每瓦吞吐约为英伟达 Vera Rubin NVL72 的 17 倍。帖中给出的数字是：在 P90 端到端延迟分别约 4.36 秒和 4.39 秒的情况下，Jalapeño 每兆瓦约 2210 万 tok/s，Vera Rubin NVL72 约 129 万 tok/s，测试使用 Meta 开源模型 Muse Spark Open 816B。该说法目前只有这一条被转述的社交帖作为来源，没有原始报告、测试方法、硬件配置细节或独立复现，因此应视为未经证实的分析方声称，并非已确认的实测结果。

telegram · zaihuapd · 12月16日 07:26

**「背景：从 Hot Chips 发布到 AgentX 基准」** 据 SemiAnalysis 2026 年 8 月 25 日的文章，OpenAI 的 Jalapeño 是一颗面向推理的自研芯片，已在 Hot Chips 上正式公布；OpenAI 邀请该机构进入实验室查看芯片实物，并用其 InferenceX 套件进行了基准测试。此次引发讨论的 AgentX 是 SemiAnalysis 面向智能体推理场景的测试套件；芯片由 OpenAI 提交参测，基准由该机构自行设计。因此，这批数字来自厂商配合下的第三方基准测试，而非独立实验室的重复验证。

**「暂不宜据此做容量规划」** 在第三方复现之前，按每兆瓦 token 吞吐量估算集群规模或电力预算的团队不应采用 17.1 倍这一数字，因为该结果只来自一条社交媒体帖子，没有公开的方法说明或独立验证。作为对照的基准同样来自厂商声明：英伟达称 Vera Rubin NVL72 相较 GB300 每兆瓦吞吐量最高提升 30 倍、token 成本降低 35 倍，两套数字都没有统一的第三方测量标准，因此不能直接横向比较。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/articles/openai-jalapeno-ai-chip-beats-040011649.html">OpenAI’s Jalapeno AI Chip Beats Nvidia’s Vera Rubins By 17X ...</a></li>
<li><a href="https://newsletter.semianalysis.com/p/openai-jalapeno-better-than-nvidia">OpenAI Jalapeño: Better Than Nvidia Blackwell</a></li>
<li><a href="https://docs.cubence.com/en/news/2026-12-16/20261216-openai-jalapeno-agentic-inference-efficiency-benchmark">OpenAI Jalapeño posts up to 17x Rubin efficiency in ...</a></li>
<li><a href="https://blogs.nvidia.com/blog/vera-rubin-nvl72-efficiency-ai-agents/">NVIDIA Vera Rubin NVL 72 Sets a New Efficiency ... | NVIDIA Blog</a></li>
<li><a href="https://techbeat.co/story/nvidia-vera-rubin-nvl72-claims-30x-more-agentic-ai-throughput-per-megawatt">NVIDIA Vera Rubin NVL 72 Claims 30x More Agentic AI Throughput ...</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#OpenAI`, `#custom silicon`, `#Nvidia`, `#energy efficiency`

---

<a id="item-tech-news-13"></a>
### [美国四州起诉中美 AI 公司，寻求独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.0/10

据 CNBC 报道，美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长周三在罗德岛联邦地区法院起诉 Anthropic、OpenAI、Meta、SpaceX、Alphabet，以及中国的阿里巴巴、DeepSeek、月之暗面和智谱，指这些公司竞相开发更先进模型却未妥善处理既有安全问题。四州请求法院强制实施独立安全监管、认定公司应对模型造成的损害担责并保护举报人，同时申请初步禁令，要求在美国公司证明其系统足够安全前不得训练或发布前沿模型。目前报道只描述了诉讼和请求，未说明法院是否受理或批准禁令。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 10 月 1 日的日报曾报道，特朗普与谷歌、Anthropic、Meta、OpenAI、xAI 和 Nvidia 签署了一份仅具“道德约束力”的一页版 AI 安全协议，其中包含独立外部审计和董事会级监督委员会等承诺；此次诉讼则寻求由法院强制实施独立安全监管，与上述自愿框架形成对比。11 月 28 日的日报还报道，多州总检察长已就 Grok 生成儿童性虐待材料和未经同意的私密图像起诉 SpaceX；本次诉讼将被告扩大到多家美国和中国 AI 公司，并把诉求延伸到暂停前沿模型训练或发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform">2026-11-28 — States sue SpaceX to stop Grok from generating child sex images, revenge porn</a></li>
<li><a href="https://www.zaobao.com.sg/news/world/story20260930-9758185">2026-10-01 — Trump signs non-binding AI safety deal with six tech companies</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#lawsuits`, `#frontier models`, `#tech policy`

---

<a id="item-tech-news-14"></a>
### [Own Your Phone 倡议：主张用户控制手机](https://www.ownyourphone.org/) ⭐️ 6.0/10

Own Your Phone 倡议是一项围绕手机所有权的倡导活动，强调用户对设备的控制权，并主张避免应用和服务对用户进行歧视性对待。目前可获取的材料只有该活动的页面，未提供具体政策文本、支持厂商、实施时间或技术方案。因此，这更像是一项立场宣示，而非已交付的产品功能或可验证的兼容性变更。

hackernews · todsacerdoti · 12月16日 19:58 · [社区讨论](https://news.ycombinator.com/item?id=50925154)

**「背景：手机所有权与第三方系统支持」** 这项倡议延续的是手机所有权与自定义系统这条既有脉络：用户能否真正“拥有”手机，很大程度上取决于厂商是否允许解锁引导加载程序，以及是否为 GrapheneOS 等第三方系统提供官方支持。Horizon 2026 年 11 月 6 日的日报曾报道，摩托罗拉发布起售价 1599 美元、官方支持 GrapheneOS 的 Signature 27，面向注重隐私的 Android 用户，但当时未确认上市时间，其硬件信任也未获独立验证。由于抓取到的页面没有正文，倡议的具体条款只能从讨论中推断——有评论者将其概括为“权力对等”（用户对售后代码执行的控制不应少于厂商）与“非歧视”（不应因用户行使这种控制而被应用或服务区别对待）两点。

**「社区讨论」** 多位评论者表达支持；其中一条评论将核心原则概括为“权力对称”和“非歧视”，即用户购机后对代码执行的控制权不应低于厂商，并且这种选择应免受应用和服务歧视。另有评论提到页面底部的 Analytics 链接是公开统计面板，还有人报告用邮箱注册时遇到“Something went wrong. Please try again later.”错误。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://motorolanews.com/motorola-signature-27-2/">2026-11-06 — Motorola Signature 27 Announced With GrapheneOS Support</a></li>

</ul>
</details>

**标签**: `#device ownership`, `#mobile platforms`, `#software freedom`, `#tech policy`

---

<a id="item-tech-news-15"></a>
### [苹果与美光合作在美国生产调制解调器用 LPDDR5X 内存](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) ⭐️ 6.0/10

苹果与美光宣布扩大合作，计划在美国为蜂窝调制解调器生产 LPDDR5X 内存，采用美光的 1α 工艺。双方称这将是美国首次生产 LPDDR5X，也是美国制造的最先进低功耗 DRAM；这些是公司公告中的说法。生产预计 2028 年开始，并持续到 2030 年之后，因此目前还不是已投产的供应能力。

hackernews · frizlab · 12月16日 14:29 · [社区讨论](https://news.ycombinator.com/item?id=50920167)

**「背景：LPDDR5X 与 1α 制程」** LPDDR5X 是低功耗 DRAM 的一类，常用于手机等对功耗敏感的移动设备；此次公告把它用于蜂窝调制解调器。公告强调的是“美国首次生产 LPDDR5X”，而不是推出新的内存标准；1α 则是 Micron 用于该产品的 DRAM 工艺节点。

**「影响」** 对苹果的调制解调器内存供应而言，这一安排要到 2028 年才可能增加美国境内的 LPDDR5X 来源；在此之前，相关供应不会因该公告立即改变。

**「社区讨论」** 评论者 jeroenhd 质疑苹果是在为美光的投资“抢功”，并指出所谓“端到端硅供应链”只覆盖调制解调器内存、不涵盖苹果多数芯片；sroussey 则怀疑 2028 年才生产 LPDDR5X 的时点，认为届时苹果可能已转向 LPDDR6。另有评论者认为本土内存工厂和供应链多元化是好事，但这是他们的判断而非公告事实。

**标签**: `#semiconductor manufacturing`, `#supply chain`, `#Apple`, `#Micron`, `#LPDDR5X`

---

<a id="item-tech-news-16"></a>
### [Opensky：对标 OpenAI Skydive 的开源替代项目](https://github.com/saadkamal/opensky) ⭐️ 6.0/10

开源项目 Opensky 在 GitHub 上线，定位为 OpenAI Skydive 的替代方案，讨论集中在语音识别与本地推理上，其 Hacker News 帖子获得 420 分和 108 条评论。评论者注意到项目在约两天内积累了 356 次提交，且来自多位贡献者，并非琐碎改动。不过演示被指经过加速：文档记录耗时 73 秒，视频只有 33 秒，旁白为后期配音；所谓毫秒级延迟仅指转录环节，整体流程仍是串行的。由于来源未提供项目正文，其支持的模型、平台与实测性能等细节暂时无法核实。

hackernews · alfanick · 12月16日 15:19 · [社区讨论](https://news.ycombinator.com/item?id=50920909)

**「背景」** OpenAI 的 Skydive 是让 ChatGPT 通过语音或键入指令实时查看并操作 Mac 的计算机使用界面。Horizon 2026 年 12 月 15 日的日报曾报道其演示视频，并指出当时材料未给出技术规格、支持平台、可用日期或价格，尚不能确定它是已交付能力还是预览。OpenSky 以这一产品的开源替代方案出现。

**「影响」** 对有隐私顾虑的用户来说，评论者认为该项目的核心价值在于可以改用本地模型，而不必把设备上的数据交给 OpenAI 等厂商；但若要替代直接消费音视频流的模型，串行转录流程是否够用，目前没有证据支持。

**「社区讨论」** 评论者的分歧集中在两点：一方惊叹多人协作能在两天内产出 356 次提交，并好奇项目半年后的样子；另一方则质疑加速演示掩盖了真实延迟，认为串行转录难以与直接处理音视频流的模型竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use">OpenAI claims ChatGPT will use your computer faster... | The Verge</a></li>
<li><a href="https://openai.com/index/meet-skydive/">2026-12-15 — OpenAI&#x27;s Skydive demo shows hands-free, voice-driven computer use</a></li>

</ul>
</details>

**标签**: `#open-source`, `#OpenAI alternatives`, `#speech recognition`, `#local inference`, `#AI tooling`

---

<a id="item-tech-news-17"></a>
### [Datasette 1.0a49 加入列提取、API 浏览器和权限调试](https://simonwillison.net/2026/Dec/16/datasette/) ⭐️ 6.0/10

Datasette 1.0a49 已发布，这是 1.0 之前的一项 alpha 更新。该版本支持在表中选择一列或多列并提取到另一张表，再通过外键关联；同时新增 API 浏览器，可在 latest.datasette.io/-/api 试用。权限调试方面，Datasette 仍记录最近 200 次权限检查，但核心现在会把真正用于门控用户操作（如更新或删除行）的检查标记为“已使用”，以减少仅用于判断按钮可见性等检查带来的噪声。插件可通过新的 request\_permission\_checks\(\) 钩子，对一次请求中被使用的权限检查列表执行自定义操作。

rss · Simon Willison · 12月16日 05:30

**「背景」** 12 月 15 日的日报曾报道，Datasette 的“提取列”功能已通过 PR 3225 落地，但当时尚未进入任何 alpha 版本；1.0a49 现在将其纳入发布。此前的 12 月 10 日日报还记录了 1.0a48 增加筛选自动补全和受限 API token 界面，说明 1.0 仍处于连续 alpha 迭代阶段。

**「影响」** 拥有 permissions-debug 权限的管理员在排查权限策略时，可以区分哪些检查真正影响了更新或删除等操作；插件开发者则可利用 request\_permission\_checks\(\)，基于单次请求中实际使用的权限检查扩展调试或审计逻辑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/9/datasette/">2026-12-10 — Datasette 1.0a48 adds filter autocomplete, token UI, trusted queries</a></li>
<li><a href="https://simonwillison.net/2026/Dec/14/refactoring-tables/">2026-12-15 — Datasette demo shows unreleased extract-columns UI for table refactoring</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#open source`, `#release notes`, `#API tooling`, `#permissions`

---

<a id="item-tech-news-18"></a>
### [Xenomai 入门：Cobalt 实时内核与中断管道](https://lwn.net/Articles/1114418/) ⭐️ 6.0/10

LWN 介绍了 Sigma Star 博客上 Richard Weinberger 撰写的 Xenomai 入门文章。文章说明 Xenomai 并不试图把 Linux 本身变成实时内核，而是把名为 Cobalt 的实时内核放进 Linux 内核中并行运行。两个内核共享同一套硬件，因此需要由中断管道决定中断先由谁处理；文章称这正是 Xenomai 实现实时性的关键。文章还强调，从应用程序的角度看，为 Xenomai 编程仍然像是在为 Linux 编程。

rss · LWN.net · 12月16日 15:07

**「背景」** 理解 Xenomai 的关键前提是硬实时与通用 Linux 的差别：实时应用要求中断响应和任务调度具有可预测的延迟上界，而通用 Linux 内核并不以此为主要设计目标。Xenomai 因此采用双内核思路，让实时核心与 Linux 共享硬件，并由中断管线决定中断先交给谁处理；没有这层仲裁，Linux 的中断路径就会直接影响实时响应。

**标签**: `#Xenomai`, `#realtime Linux`, `#embedded systems`, `#kernel`, `#interrupt pipeline`

---

<a id="item-tech-news-19"></a>
### [Anthropic 称内部平台运行约 4.3 万个 Claude 智能体](https://www.anthropic.com/institute/scaling-agents) ⭐️ 6.0/10

Anthropic 在 12 月 15 日发布的报告中称，截至 2026 年 10 月，其最常用的内部智能体平台同时运行约 4.3 万个 Claude 智能体，约为当时 5300 名员工的八倍，其中约四分之三的智能体以至少 10 个为一组协作。报告还称，3 月至 10 月，内部智能体成功处理复杂开放性工作的比例从 5% 升至 41%，并称这些智能体一个下午就能完成相当于 3 月全月的工作量。在一项模拟 AI 研发的测试中，20 个智能体组成的团队用约一半时间达到 5 个智能体团队对模型训练步骤的加速效果。上述数字来自 Anthropic 自行发布的报告及 Telegram 转述，尚未提供独立验证。

telegram · zaihuapd · 12月16日 03:55

**「背景」** 这里的“智能体”指能自行分解任务、调用工具并与其他 Claude 实例协作的 AI 程序，而不是单轮聊天助手；大规模并发运行正是此次报告强调的对象。Horizon 11 月 10 日的日报曾收录 Anthropic 的另一项说法：由 1,000 个 Fable 5.2 智能体组成的团队在 30 小时内完成费马大定理形式化，早期研究版本则耗时 11 天并依赖专用框架和人工指导；当前报告把多智能体协作从研究演示延伸到内部平台，但 Telegram 摘要中的数字尚未独立核实。

**「规模化的边际收益递减」** 对打算在内部铺开多智能体团队的组织来说，这份报告给出的直接信号是：团队规模并不能带来线性收益。外部解读指出，每增加一个智能体通常仍有帮助，但边际贡献小于前一个。因此，只以“智能体数量”衡量效率容易高估收益；更可靠的评估依据是任务结果，例如该平台处理的复杂开放任务成功率从 3 月的 5% 升到 10 月的 41%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-fable-and-mythos-5-2">2026-11-10 — Anthropic announces Claude Fable 5.2 and Mythos 5.2; 1,000 agents formalize FLT in 30 hours</a></li>
<li><a href="https://cellcog.ai/blog/anthropic-agent-teams-scaling/">Anthropic Has 43 , 000 Agents for 5 , 300 Employees | CellCog</a></li>
<li><a href="https://www.anthropic.com/institute/scaling-agents">Evidence from scaling agents at Anthropic \ Anthropic</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI agents`, `#multi-agent systems`, `#enterprise AI`, `#AI R&amp;D automation`

---

<a id="item-tech-news-20"></a>
### [字节跳动发布 Seedance 2.6 视频生成模型](https://mp.weixin.qq.com/s/KNI7nlQ8jEwN5Q1_qqXcXA) ⭐️ 6.0/10

在 2026 火山引擎原动力大会上，字节跳动旗下火山引擎发布视频生成模型 Seedance 2.6，提供旗舰版和 Flash 版，API 将于近期上线。官方称其为当前能力覆盖最全面、表现最均衡的 SOTA 视频生成模型，但未公布基准测试、技术细节或具体上线日期。火山引擎同时透露 Seedance 3.0 即将上线。

telegram · zaihuapd · 12月16日 06:28

**「背景」** Horizon 2026 年 10 月 24 日的日报曾报道，火山引擎发布 Seedance 2.5 4K 视频生成模型，称其为该系列最强版本，支持先用 480P 样片验证分镜、再生成 4K 正片的 Draft 模式，但当时仅供部分企业客户试用，尚未公开开放。此次 Seedance 2.6 延续同一产品线，提供旗舰版和 Flash 版两个版本，API 将于近期上线，火山引擎同时预告 Seedance 3.0 即将推出。

**「影响」** 对计划接入火山引擎的开发者而言，当前可确认的只有旗舰版和 Flash 版两个版本，API 尚未上线且缺少定价与兼容性信息，因此还无法评估迁移成本或进行正式集成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/yUa8oh-IWfl5lDQzGSKWeg">2026-10-24 — 字节发布 Seedance 2.5 4K 模型，面向大荧幕</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#video generation`, `#ByteDance`, `#model release`, `#Volcano Engine`

---

<a id="item-tech-news-21"></a>
### [OpenAI 报告：前沿企业人均输出 token 为普通企业 8.1 倍](https://openai.com/signals/enterprise-data/) ⭐️ 6.0/10

OpenAI 在《Enterprise Signals》报告中称，11 月前沿企业每名活跃用户的输出 token 数是普通企业的 8.1 倍，而 5 月这一倍数为 4.9 倍。同一时期，智能体产品占企业输出 token 的比例从 38% 升至 76%。报告还称，前沿企业中经常使用浏览器或计算机工具的用户占 15%，普通企业仅为 2%；但在插件、技能等四类智能体能力上，前沿企业的经常使用率均未过半。上述数据均为 OpenAI 自行发布的报告口径，未提供独立核验。

telegram · zaihuapd · 12月16日 12:35

**「背景」** 输出 token 是模型生成内容的计量单位，OpenAI 这份报告用它除以活跃用户数来衡量使用强度，衡量的是用量而非效果；报告没有在摘要中给出“前沿企业”的具体界定，一条转述该报告的社交帖子则称其指 ChatGPT Enterprise 账户中用量最高的 10%，8.1 倍是这一群体与普通企业人均输出 token 的比值。同类数据此前已有先例：12 月 9 日的日报曾报道 OpenRouter 的《State of AI 2026》，那也是一份厂商自行发布的 token 使用与支出报告，当时有评论者提醒它只覆盖 OpenRouter 自身流量而非整个 AI 市场；OpenAI 的《Enterprise Signals》同样由厂商发布，未见独立核实。

**「影响」** 对企业的直接影响是 token 消耗与成本的分布极不均衡：同等人力规模下，活跃用户产出相差 8 倍，意味着一部分组织的推理预算和配额规划需要按前沿用量而非平均水平来估算。同时，智能体已占企业输出 token 的四分之三，但具体智能体能力的经常使用率仍低于半数，说明用量集中在少数重度用户，而非全员普及。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/state-of-ai/2026">2026-12-09 — OpenRouter&#x27;s State of AI 2026: usage, spending, and model switching</a></li>
<li>Prasenjit Sarkar on X: &quot;76 percent. That&#x27;s the share of enterprise AI ...</li>

</ul>
</details>

**标签**: `#OpenAI`, `#enterprise AI adoption`, `#AI agents`, `#token usage`, `#industry report`

---

<a id="item-tech-news-22"></a>
### [小米联合团队低压 GaN 功放论文入选 IEDM 2026](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 6.0/10

12 月 16 日，小米技术披露，小米手机部联合苏州能讯高能半导体、香港科技大学的一篇论文入选第 72 届国际电子器件大会（IEDM 2026），这是该团队连续第二年有论文被这一会议收录。论文报道了覆盖 6.425–7.125 GHz 的 U6G 候选频段、采用 10V 供电的低压氮化镓（GaN）射频功放芯片，在连续波测试下实现 57%功率附加效率和 39 dBm 饱和输出功率。小米称，该工作针对传统 GaN 功放电压过高、难以适配手机供电的问题进行了优化。目前披露的仍是入选论文的芯片测试结果，而非已量产的手机功放或 6G 终端。

telegram · zaihuapd · 12月16日 13:37

**「背景」** 氮化镓（GaN）射频功放以高功率密度和高效率著称，但传统器件的供电电压较高，难以直接适配手机的电池与电源管理架构；面向 6G 的 U6G 候选频段（6.425–7.125 GHz）还要求功放具备宽带、高效率特性。小米此次论文的重点，是在 10V 低压供电下验证 GaN 功放能否同时满足这两方面要求。

**「对射频设计的意义」** 对手机射频前端开发者而言，这项结果提供了一个在 10V 供电下覆盖 U6G 候选频段的低压 GaN 功放设计参考，直接对应传统 GaN 功放电压偏高、难以匹配手机电源的限制。不过，公开信息只给出连续波测试下的芯片级指标，尚不能说明其已通过量产模块或 6G 终端所需的其他验证。

**标签**: `#6G`, `#GaN 射频功放`, `#IEDM`, `#半导体`, `#小米`

---

## AI 开源项目

<a id="item-ai-projects-1"></a>
### [LMCache v0.6.0rc2 发布](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2) ⭐️ 8.0/10

LMCache v0.6.0rc2 是 LLM KV 缓存服务候选版，重点优化 GDS/NVMe 传输、CUDA IPC、vLLM 兼容与缓存淘汰，并加入 DeepSeek-V4 有界 SWA 重放。

github · travisVux · 12月16日 16:48

**「解决的痛点」** 它针对 LLM 推理中 KV 缓存复用、卸载与跨实例传输的效率及一致性问题：减少重复计算和内存占用，降低 GDS/NVMe 与 CUDA IPC 的数据搬运开销，并修补 vLLM/SGLang 适配和淘汰策略缺陷。该版本还以可选方式支持 DeepSeek-V4 的 SWA 重放，属于面向生产服务层的渐进增强，而非架构级突破。

**「背景与影响」** LMCache 的定位是 LLM 推理的 KV cache 管理与复用层：它把 KV cache 变成可在集群内存储、压缩、检索和复用的“AI 原生内存”，面向企业级推理场景（tool-1-1、tool-1-2）。它与 vLLM 等推理栈配合，在输入内容被复用时查找并注入已缓存的 KV 块（tool-1-3）。因此，本版对 vLLM in-tree connector 旧导入路径的兼容，以及对 SGLang 相关问题的修复，直接决定 LMCache 能否低摩擦地嵌入现有 serving 栈。

性能改动集中在 KV cache 的搬运路径上。GDS 传输在 NVMe DMA 上下文中重叠，对应 GPUDirect Storage 让数据在 GPU 显存与 NVMe 存储之间直接 DMA、绕过 CPU bounce buffer 的机制（tool-2-1、tool-2-3）；CUDA IPC 预打开映射时释放 GIL、inline KV 传输去掉多余拷贝，则是在 Python 运行时与 host/GPU 协同层面降低开销。再加上 OpenDS 后端与 XPU cuFile GDS 的引入，存储后端和硬件覆盖面都在扩展。

DeepSeek-V4 的 opt-in bounded SWA replay 是较有信号意义的一项：SWA bounded replay 只重放窗口内少量最近 token 并截断窗口，以降低需要保留的 KV cache 容量；DeepSeek 称质量损失可忽略，vLLM 侧也有对应实现（tool-3-1、tool-3-3）。LMCache 将其做成可选能力，说明 KV cache 层开始针对新模型架构的注意力模式做专门适配，而不只是通用缓存。

同时，Rust core 的 bootstrap 与构建/发布流水线、raw-block 的 SPDK 零拷贝 DMA I/O 引擎，显示项目在向更底层实现演进。不过 v0.6.0rc2 仍是候选版本，这些能力在正式版中的默认行为与去留需以最终发布为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://www.cloudspress.com/what-is-lmcache-and-how-does-it-fit-into-an-llm-inference-stack/">What Is LMCache ? KV Cache Reuse in an LLM Inference Stack</a></li>
<li><a href="https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html">Overview Guide — GPUDirect Storage Overview Guide</a></li>
<li><a href="https://developer.nvidia.com/gpudirect">GPUDirect | NVIDIA Developer</a></li>
<li><a href="https://www.clawpit.io/clawpit/1257/deepseek-v4-1-flash-runs-5-3x-faster-vllm-after-three-weeks">DeepSeek - V 4 .1-Flash runs 5.3x faster on vLLM after three... — Clawpit</a></li>
<li><a href="https://xenospectrum.com/en/deepseek-v8-sandbox-claim-exploitbench-analysis/">DeepSeek Chrome Exploit Claim Lacks Evidence... | XenoSpectrum</a></li>

</ul>
</details>

**标签**: `#LLM`, `#inference`, `#serving`, `#KV cache`, `#CUDA`, `#vLLM`, `#performance`, `#LMCache`, `#release candidate`

---

<a id="item-ai-projects-2"></a>
### [LMCache v0.6.0rc2 Intel XPU/SYCL wheel 发布](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2-xpu) ⭐️ 7.0/10

LMCache 发布 v0.6.0rc2 的 Intel XPU/SYCL wheel，用于在 Intel vLLM XPU 容器中部署其 KV 缓存组件。

github · github-actions\[bot\] · 12月16日 18:51

**「解决的痛点」** 它针对 Intel XPU 平台上 LMCache 需要自行适配 SYCL/oneAPI 工具链、构建和打包的问题，提供预构建 wheel，可直接安装进上游 Intel vLLM XPU 容器，降低该平台的部署门槛。

**「背景与影响」** LMCache 的定位是把 LLM 推理中的 KV cache 变成可存储、压缩、检索并跨集群复用的「AI 原生内存」，vLLM Production Stack 也使用它实现远程 KV cache 共享（tool-1-1、tool-1-2、tool-1-3）。此前其部署生态主要围绕 NVIDIA GPU 与 vLLM；本次 v0.6.0rc2-xpu 并非核心架构更新，而是平台专用构建产物：它为 v0.6.0rc2 提供 Intel XPU/SYCL wheel，基于固定的 torch-xpu + oneAPI 工具链编译，运行时绑定宿主机上的 oneAPI/SYCL 库，并明确要求安装进上游 Intel vLLM XPU 容器（源内容）。

从生态角度看，PyTorch 的 Intel XPU 后端本身依赖 SYCL runtime 与 oneAPI（tool-2-1），vLLM 的 XPU 安装流程同样需要 oneAPI 环境（tool-2-3），因此该 wheel 的实际作用是让 LMCache 接入 Intel GPU 推理栈，使基于 Intel vLLM XPU 容器的部署也能获得 KV cache 复用能力。需要保留的限定是：这属于 release candidate 阶段的打包支持，不能据此推断性能提升或生产可用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://www.datacamp.com/tutorial/lmcache-tutorial">LMCache Tutorial: Build a Scalable KV Cache Layer for LLM Inference</a></li>
<li><a href="https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/sharing-kv-cache.html">Sharing KV Cache Across Instances — production-stack</a></li>
<li><a href="https://deepwiki.com/pytorch/pytorch/3.4-xpu-backend-%28intel-gpu%29">XPU Backend ( Intel GPU) | pytorch/pytorch | DeepWiki</a></li>
<li><a href="https://docs.vllm.ai/en/v0.6.6/getting_started/xpu-installation.html">Installation with XPU — vLLM</a></li>

</ul>
</details>

**标签**: `#LLM`, `#inference`, `#KV cache`, `#Intel XPU`, `#SYCL`, `#vLLM`, `#release candidate`

---

<a id="item-ai-projects-3"></a>
### [LMCache v0.6.0rc2 ROCm 版本发布](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2-rocm) ⭐️ 7.0/10

LMCache 发布 v0.6.0rc2 的 ROCm 7.2 wheel，面向 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 vLLM ROCm OpenAI 镜像的 torch 2.13、cp312 环境做 ABI 匹配。

github · github-actions\[bot\] · 12月16日 18:51

**「解决的痛点」** 它主要解决 AMD Instinct + ROCm 环境下部署 LMCache 时的二进制兼容与依赖匹配问题。该 wheel 针对 gfx942/gfx950 构建，并与 vLLM ROCm 容器中的 torch 2.13、cp312 ABI 对齐，用户可直接通过 pip 安装，减少自行处理 ABI 或依赖冲突的成本。

**「背景与影响」** LMCache 是面向 LLM 推理的 KV cache 管理层，目标是把 KV cache 从临时的 GPU 状态转为可持久化、可跨 serving engine 复用的资源，以降低首 token 延迟（TTFT）并提升吞吐，尤其适合长上下文负载（tool-1-1）。随着长上下文与多并发推理普及，将 KV cache 移出 GPU、在不同查询和引擎间复用，已从优化项变成实际部署中的关键需求（tool-1-2）。

此次 v0.6.0rc2-rocm 是该能力在 AMD 平台上的发布候选打包：ROCm 7.2 wheel 覆盖 gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 vllm/vllm-openai-rocm 镜像做 ABI 对齐（torch 2.13、cp312），通过独立 GitHub Release 而非 PyPI 分发（tool-2-1、tool-3-2）。对使用 AMD Instinct 的 vLLM 部署来说，这提供了一条与上游容器匹配的预编译安装路径，降低了平台适配门槛；但其影响主要在硬件/平台 enablement 和分发层面，属于 RC 阶段的打包更新，而非 LMCache 核心架构变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://arxiv.org/abs/2510.09665">[2510.09665] LMCache: An Efficient KV Cache Layer for ...</a></li>
<li><a href="https://rocm.docs.amd.com/en/docs-7.2.4/how-to/rocm-for-ai/inference-optimization/workload.html">AMD Instinct MI300 Series / MI350 Series workload optimization</a></li>
<li><a href="https://docs.lmcache.ai/getting_started/installation.html">Installation | LMCache</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#ROCm`, `#KV cache`, `#vLLM`, `#AMD Instinct`, `#LLM inference`, `#serving`

---

<a id="item-ai-projects-4"></a>
### [LMCache v0.6.0rc2 ROCm 专用 wheel 发布](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2-rocm-torch210) ⭐️ 6.0/10

LMCache 发布 v0.6.0rc2 的 ROCm 专用 wheel，内置 gfx942/gfx950 GPU 代码对象，并精确绑定 AMD PyTorch 2.10.0+rocm7.2.4、Python 3.12 与 C++11 ABI 环境。

github · github-actions\[bot\] · 12月16日 18:51

**「解决的痛点」** 解决 AMD GPU 上 LMCache 的安装与 ABI 匹配问题：ROCm 版 PyTorch、HIP 运行时、Python 平台标签和 C++ ABI 必须精确对应，否则预编译 wheel 难以直接使用。该发布提供针对固定容器栈构建并测试的包，降低用户自行编译和依赖对齐的成本，但未引入新的核心功能或性能声明。

**「背景与影响」** LMCache 定位为 LLM 推理的 KV Cache 管理与复用层，可将 KV Cache 持久化、跨服务引擎复用，并通过压缩、搜索、迁移和观测来降低首 token 延迟（TTFT）、提升吞吐，尤其适合长上下文和多轮对话等复用场景；项目自述正成为 KV Cache 管理的事实标准。本次 v0.6.0rc2-rocm-torch210 属于平台适配型发布：它将同一版本打包为 ROCm wheel，并精确锁定 AMD PyTorch 2.10.0+rocm7.2.4、ROCm 7.2.4、Python 3.12 和 C++ ABI 等组合，附带 gfx942/gfx950 GPU 代码对象，减少 AMD GPU 用户自行匹配依赖与 ABI 的成本。放到更大生态看，ROCm 是 AMD 面向数据中心 AI/HPC 的开放软件栈；该 wheel 让 LMCache 在 AMD 加速卡上的可安装性更明确，但发布说明未提出新的核心功能、架构变化或性能数据，影响主要在部署可用性与版本兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://www.amd.com/en/products/software/rocm.html">ROCm Software - AMD</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#LLM inference`, `#ROCm`, `#AMD GPU`, `#release wheel`, `#PyTorch`

---

<a id="item-ai-projects-5"></a>
### [LMCache 发布 nightly ROCm 7.2 wheel：面向 AMD Instinct 的 vLLM KV cache 加速](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

LMCache 发布自动化 nightly ROCm 7.2 wheel（v0.5.10.dev168+rocm7.2），基于 dev 分支构建，面向 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 vllm/vllm-openai-rocm 镜像（torch 2.13、cp312）ABI 对齐。

github · github-actions\[bot\] · 12月16日 07:44

**「解决的痛点」** LMCache 在 LLM 推理中承担 KV cache 的复用与分层缓存，用于减少重复 prefill 计算、压低首 token 延迟并提升服务吞吐。但它的原生生态长期以 NVIDIA CUDA 为主，AMD 用户此前基本只能自行从源码编译，且编译产物必须与 vLLM 容器内的 torch 版本、Python ABI（此处为 torch 2.13 / cp312）严格一致，否则容易出现二进制不兼容、导入失败或运行时崩溃。

这个 nightly wheel 的价值在于「免编译 + ABI 预对齐」：直接 pip 安装进上游 vLLM ROCm 容器即可使用，省去了源码构建、依赖解析和版本对齐的工程成本，让 AMD Instinct 平台上的 KV cache 服务部署路径与 NVIDIA 侧更接近。

需要注意的边界：这是 github-actions 自动构建的例行夜间产物，发布说明中未描述架构变更、性能数据或新功能，其内容实质是平台打包与分发，稳定性与性能表现均未在源信息中给出验证。

**「背景与影响」** LMCache 处在 LLM 推理的 KV cache 管理层：它把 KV cache 从 GPU 显存卸载到 CPU 等目的地，并与 vLLM v1 集成，用于 KV cache 卸载、disaggregated prefilling（分离式预填充）和 KV cache 共享 \[tool-1-1\]\[tool-1-2\]。这类能力关系到长上下文、高并发 serving 的显存压力和部署成本，因此 LMCache 的可用性会跟随主流推理框架与硬件后端一起扩展。

本次 nightly-rocm 的意义主要是平台覆盖而非功能更新：它把 LMCache 的 nightly ROCm 7.2 wheel 带到 AMD Instinct 的 gfx942/gfx950 目标上，并 ABI 匹配上游 vLLM ROCm 镜像（torch 2.13、cp312）。gfx942 与 gfx950 分别对应 AMD Instinct MI300/MI350 系列 \[tool-2-2\]，所以该产物让在 AMD GPU 上运行 vLLM + LMCache 的团队可以直接安装对齐好的 wheel，减少自行编译和依赖匹配的成本。

需要强调的是，这是自动化 nightly 构建，发布说明没有描述架构变化、性能数据或新功能；它的影响应理解为 ROCm 平台打包与兼容性维护，而不是一次能力跃迁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.lmcache.ai/getting_started/quickstart/offload_kv_cache.html">Example: Offload KV cache to CPU | LMCache</a></li>
<li><a href="https://docs.vllm.ai/en/stable/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>
<li><a href="https://gist.github.com/AC-amd/f904f64cc4af9538b0865ef8c2d6e03b">ROCm Validation Guide — MI 300 / MI 350 / MI400-Series ONLY · GitHub</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#vLLM`, `#KV cache`, `#inference`, `#serving`, `#ROCm`, `#AMD Instinct`, `#nightly build`

---

<a id="item-ai-projects-6"></a>
### [LMCache v0.6.0rc2-rbln 发布](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2-rbln) ⭐️ 5.0/10

这是 LMCache v0.6.0rc2 面向 Rebellions RBLN NPU 的专用 wheel，基于 torch-rbln 0.12.0（torch 2.13.0+cpu）构建；torch-rbln、rebel-compiler 与 RBLN 驱动需由宿主机提供。

github · github-actions\[bot\] · 12月16日 18:51

**「解决的痛点」** 它解决 RBLN NPU 环境下 LMCache 的平台适配与安装打包问题：提供可通过 pip 安装的硬件专用包，同时不捆绑宿主机负责的 torch-rbln、rebel-compiler 和驱动，减少依赖管理负担。发布说明未提及架构、性能或功能变化。

**「背景与影响」** LMCache 的定位是 LLM 推理的 KV cache 管理层：把 KV cache 变成可在集群内存储、压缩、检索和复用的“AI 原生内存”，并支持在不同 worker、推理引擎与部署模式之间迁移 KV cache（tool-1-1、tool-1-2、tool-1-3）。这类能力长期围绕 GPU 显存与分层存储展开；本次 v0.6.0rc2-rbln 属于平台专用的预发布 wheel，把 LMCache 的打包形态延伸到 Rebellions RBLN NPU，构建时对齐 torch-rbln 0.12.0（torch 2.13.0+cpu），并要求宿主机自行提供 torch-rbln、rebel-compiler 与 RBLN 驱动。

torch-rbln 是 Rebellions NPU 的 PyTorch 扩展，沿用 rbln device、torch.rbln 与 torch.compile 的接口风格，通过 PyTorch 的 out-of-tree 扩展路径与 RBLN 编译器/运行时协同执行，并提供 eager 模式以覆盖开发到服务的生命周期（tool-2-1、tool-2-2、tool-2-3）。因此该 wheel 的意义更偏向生态适配——让 KV cache 复用层有机会覆盖 GPU 之外的加速器——而非引入新的架构或性能特性。

需要说明的是，所给发布说明只包含安装方式与依赖归属，未提及架构变更、性能提升或新功能，对这些方面应保持未知。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://arxiv.org/pdf/2510.09665">LMCache : An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch-rbln · PyPI</a></li>
<li><a href="https://docs.rbln.ai/v0.8.2/software/rbln_pytorch/overview.html">PyTorch RBLN: A PyTorch extension for RBLN NPU - docs.rbln.ai</a></li>

</ul>
</details>

**标签**: `#LLM inference`, `#KV cache`, `#NPU`, `#LMCache`, `#release candidate`, `#packaging`

---

<a id="item-ai-projects-7"></a>
### [LMCache 发布 Intel XPU nightly 构建](https://github.com/LMCache/LMCache/releases/tag/nightly-xpu) ⭐️ 5.0/10

该发布是 LMCache 从 dev 分支构建的 Intel XPU nightly wheel（0.5.10.dev168+xpu），需在指定的 vLLM XPU 运行时镜像内通过 pip 安装，属于平台适配打包而非正式功能版本。

github · github-actions\[bot\] · 12月16日 08:45

**「解决的痛点」** 它主要解决 Intel XPU 环境下 LMCache 的预构建安装包与 vLLM XPU 运行时集成问题：发布提供 wheel 和安装入口，便于在指定镜像中部署，降低平台适配与打包成本。该 nightly 发布未提供新的性能优化或架构变更证据。

**「背景与影响」** LMCache 聚焦 KV cache 复用、卸载、压缩与 serving 优化，并与 vLLM v1 在 KV cache 卸载、分离式预填充和缓存共享等场景集成（tool-1-1、tool-1-2）。此次 nightly-xpu 属于面向 Intel XPU 的平台打包发布：源信息仅说明其从 dev 构建、需在指定 vLLM XPU 运行时镜像中安装，未体现新功能或架构变化；其 XPU wheel 与上游 vLLM XPU 镜像的 torch/oneAPI 环境做 ABI 匹配（tool-1-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://docs.vllm.ai/en/stable/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>
<li><a href="https://docs.lmcache.ai/getting_started/installation">Installation | LMCache</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#vLLM`, `#Intel XPU`, `#nightly build`, `#inference serving`

---

<a id="item-ai-projects-8"></a>
### [LMCache 发布面向 Rebellions RBLN NPU 的 nightly wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

LMCache 发布 nightly-rbln 预编译 wheel，面向 Rebellions RBLN NPU 环境，基于 dev 分支和 torch-rbln 0.12.0（torch 2.13.0+cpu）构建；torch-rbln、rebel-compiler 与 RBLN 驱动仍由宿主机提供，不打包进 wheel。

github · github-actions\[bot\] · 12月16日 07:39

**「解决的痛点」** 它主要解决 RBLN NPU 上的分发与部署摩擦：用户需要已有匹配的 torch-rbln 和 rebel-compiler 环境，而该 wheel 让 LMCache 可直接安装，同时避免把宿主机管理的编译器、运行时和驱动依赖重复打包，减少环境配置与依赖耦合的负担。

**「背景与影响」** LMCache 的核心定位是面向 LLM 推理的 KV cache 基础设施，将 KV cache 作为可存储、压缩、检索并跨集群复用的 AI 原生内存来管理，并围绕缓存复用、卸载、压缩和服务优化展开 \[tool-1-1\]\[tool-1-2\]；其公开材料也强调在 RAG、多轮问答等场景中可减少延迟 \[tool-1-3\]。

此次 nightly-rbln 是 LMCache 面向 Rebellions RBLN NPU 的平台专用 nightly wheel：基于 dev 分支、于 2026-12-16 构建，对应 torch-rbln 0.12.0（torch 2.13.0+cpu）。torch-rbln 是让 PyTorch 使用 Rebellions NPU 的扩展，而 rebel-compiler 需从 RBLN 包索引安装且依赖 RBLN Portal 账号 \[tool-2-1\]\[tool-2-3\]；该 wheel 将 torch-rbln、rebel-compiler 和 RBLN 驱动保留为宿主机自有依赖，不随包捆绑，因此安装前需自行准备这些组件。其影响主要是把 LMCache 的部署面扩展到 RBLN NPU 环境，属于平台适配与打包发布，而非核心架构或性能更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://llmsystem.github.io/llmsystem2025spring/assets/files/llmsys-23-LMCache_yuhan_liu-168b4d638987bf0e6408d553486059b1.pdf">Better KV Cache for LLM Serving</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#LLM serving`, `#RBLN NPU`, `#nightly release`, `#packaging`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [苹果与美光达成 85 亿美元协议，2028 年起在弗吉尼亚为苹果调制解调器生产内存](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

苹果与美光宣布达成 85 亿美元协议，美光将从 2028 年起在弗吉尼亚州马纳萨斯工厂为苹果未来 5G 调制解调器生产 LPDDR5X 内存，生产预计持续至下个十年。美光还将额外投入至少 10 亿美元扩建该厂，使其弗吉尼亚州投资总额超过 35 亿美元，项目预计支持逾 3100 个岗位。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 苹果自研 5G 调制解调器需要配套的低功耗内存；据两家公司介绍，马纳萨斯工厂将成为美国首个以 1-alpha 工艺（内存芯片的一代制造节点）生产 LPDDR5X 的设施，而这类内存此前主要在美国以外生产。该协议也延续了苹果把芯片供应链更多放在美国境内的方向。

**「影响」** 对弗吉尼亚州马纳萨斯而言，美光追加逾 10 亿美元扩建将使当地投资总额超过 35 亿美元，并支撑逾 3100 个直接制造及社区岗位，当地就业与先进制造业将直接受益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/dram/apple-to-procure-american-made-memory-from-micron-starting-in-2028-and-beyond-2030-companies-announce-usd8-5-billion-deal">Apple to use U.S.-made memory from Micron inside its modems .</a></li>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American-made... - Apple</a></li>
<li><a href="https://www.fool.com/investing/2026/12/16/why-apples-8-5-billion-deal-matters-for-micron/">Why Apple &#x27;s $ 8 . 5 Billion Deal Matters for Micron | The Motley Fool</a></li>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American-made memory</a></li>

</ul>
</details>

**标签**: `#Apple`, `#Micron`, `#semiconductors`, `#US manufacturing`, `#supply chain`

---

## 推特新闻

<a id="item-twitter-news-1"></a>
### [Google 实时语音双线出击：Gemini Live 1 与 Duplex 1 解析](https://x.com/dotey/status/2133304653571924140) ⭐️ 8.0/10

据宝玉在 X 上的梳理，Google 同日发布两款实时语音模型：Gemini Live 1 面向客服、电话助理等语音 Agent，支持 70 多种语言，已接入 Gemini App 手机版 Gemini Live 并免费提供；Gemini Live Duplex 1 面向开发者，仅在 AI Studio 和 API 提供，主要针对英语优化。

Duplex 1 的核心是全双工：可边听边说，用户插话、停顿或随口应声时不会被粗暴打断；它也会用“嗯嗯”等短反馈回应，发现用户说错时可主动插话。开启摄像头或共享屏幕时，它还能边说边看；Google 演示中，它看着人画海盗船并持续修正猜测。作为对比，OpenAI 的全双工模型 GPT-Live-1 已于 9 月开放 API，但只接收声音和文字，不看视频。

跑分方面，帖子称第三方机构 Artificial Analysis 的语音对话综合榜上，Duplex 1 以 90.9 分排第一，创业公司 Phonic 的 Phonic 1.1 以 90.2 分排第二，Live 1 以 89.6 分排第三，GPT-Live-1 为 83.6 分。Live 1 在多语言客服任务测试 Tau-Bench 3.0 Voice 上完成率 88.0%，上一代为 79.2%，比第二名高 0.7 个百分点。帖子同时提示，Tau-Bench 分数出自 Google 自己的图表，对比对象是 OpenAI 9 月的 GPT-Live-1；在 AA 的“对话节奏”分项上，Duplex 1 为 95.2%，反而低于 Live 1 和搭配 Sol 的 GPT-Live-1。

价格上，两款模型在 Gemini API 都有免费层。Duplex 1 按连接时长收费：纯语音每分钟 0.09 美元，开视频每分钟 0.105 美元，后台思考另算，无人说话也照常计费；OpenAI GPT-Live-1.1 为每分钟 0.05 美元，Duplex 1 贵将近一倍。Live 1 单价与上一代 Gemini 4 Live 相同，新增缓存后，重复上下文只收 5% 的费用。

面向普通用户，12 月 14 日 Google 曾宣布 Gemini Live 能边聊边办事、挂断电话后继续执行，当时称由 Gemini 4 Live 驱动，发布当天改称由 Live 1 驱动，正在 Android 和 iOS 推送；这些办事功能暂不含英国和欧洲经济区。OpenAI 两天前推出的 Skydive 也支持“边说边看屏幕”，但会直接替用户点击鼠标、敲键盘操作 Mac，仅面向 Pro 和 Business Premium 用户；Duplex 1 能看屏幕并与用户讨论，但不会操作电脑，Gemini Live 的办事功能则通过 Gmail、日历、Docs 等已连接的 Google 应用完成。

twitter · 宝玉 · 12月16日 20:53

**「背景：实时语音模型的竞争格局」** 2026 年下半年，实时语音模型成为几家主要厂商的竞争焦点，核心分歧在于是否支持“全双工”，也就是模型能否在说话的同时持续听和看，而不是像对讲机那样轮流发言。Google 此次发布的 Gemini Live 1 与 Gemini Live Duplex 1 正处在这一脉络上：前者面向日常语音对话与语音 Agent，后者主打全双工的音视频交互。Google AI Studio 的模型文档将 Duplex 1 描述为运行在 Live Interactions API 上的全双工音视频模型（tool-2-1）。

从竞品看，OpenAI 的 GPT-Live-1.1 此前已更新语音、口音与延迟表现（tool-1-1）；源帖称 GPT-Live-1 早在 9 月就开放了 API，但只处理声音和文字。Mistral 在 10 月发布 Voxtral 3 语音模型与 Agent SDK，定位实时口语交互，但属于闭源模型，未公布定价与跑分（tool-1-2）。Boson AI 的 Higgs Realtime Duplex 以 45B MoE、按 160ms 分块处理音频/视频/文本为卖点，不过其全双工 API 仍处于等待名单阶段，且对比数据为厂商自述（tool-1-3）。这些产品共同把“边说边听边看”从演示推向可计费的 API。

价格与评测是另一条背景线。第三方汇总显示，Duplex 1 按每分钟 0.09 美元另加思考费用计费（tool-2-2）；The New Stack 的报道也提到，全双工对话的成本明显更高，约为四倍（tool-2-3）。源帖引用的 Artificial Analysis 与 Tau-Bench 3.0 Voice 分数中，Tau-Bench 部分出自 Google 自己的图表，独立验证程度有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/OpenAI/status/2110797830361436604">2026-10-16 — OpenAI announces GPT-Live-1.1 with new voices and lower latency</a></li>
<li><a href="https://mistral.ai/news/voxtral-3/">2026-10-21 — Mistral announces Voxtral 3 voice AI model and agent SDK</a></li>
<li><a href="https://www.reddit.com/r/MachineLearning/comments/1xpn5pv/higgs_realtime_duplex_a_45b_moe_fullduplex_model/">2026-11-07 — Higgs Realtime Duplex: Boson AI 45B MoE Full-Duplex API</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://thegenaimagazine.com/gemini-live-duplex-1-benchmarks-pricing-comparison">Gemini Live Duplex 1: Benchmarks, Pricing and Rivals</a></li>
<li><a href="https://thenewstack.io/gemini-live-duplex-voice/">Google&#x27;s Gemini Live Duplex 1 can listen, watch, and talk at ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#Google Gemini`, `#voice models`, `#real-time speech`, `#benchmarks`, `#OpenAI`, `#industry news`

---

<a id="item-twitter-news-2"></a>
### [Muse Video 2 首测：空间感、写实度与长片段一致性获好评](https://x.com/venturetwins/status/2133332794365620602) ⭐️ 6.0/10

Justine Moore 发布了 Muse Video 2 的首次测试体验，并给出正面评价。她认为该模型在空间感知、照片级写实度和“表演”表现上相当强，而且这些优势在较长生成片段中仍能保持。她还提到模型生成速度快、成本较低：在 @fal 上生成一段纯文本到视频的片段花费 2.40 美元。该内容属于简短的第一手主观体验，未提供更详细的技术说明或对比基准。

twitter · Justine Moore · 12月16日 22:45

**「背景与上下文」** Justine Moore 于 2026 年 12 月 16 日发布了对 Muse Video 2 的首次试用反馈。她称该模型在空间感知、照片级真实感和“表演”方面表现较强，而且这些优点在更长时长的生成中仍能保持；同时生成速度快、价格较低，她在 @fal 上生成的一段纯文本转视频片段花费 2.40 美元。需要说明的是，这是一次简短的亲身试用，未给出技术细节、对比基准或可复现设置，因此应视为初步的主观评价。

背景方面，fal 的 Muse Video 2 文本转视频模型页介绍其可根据场景、动作、镜头运动和对话描述生成带音频的视频，时长可在 4 到 30 秒之间配置。该模型在 fal 上的路径显示为 meta/muse-video-2；现有材料未进一步说明其发布方、训练数据、架构或与其他模型的横向比较。

社区讨论方面，本条目未附社区评论，暂无可补充的社区反馈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fal.ai/models/meta/muse-video-2/text-to-video">Muse Video 2 (Text to Video) API on fal</a></li>

</ul>
</details>

**标签**: `#AI video`, `#Muse Video 2`, `#text-to-video`, `#model evaluation`, `#fal`

---

<a id="item-twitter-news-3"></a>
### [LangChain 发布 raven-1 Trajectory Model：瞄准 LangSmith 轨迹分析](https://x.com/dongxi_nlp/status/2133322353648050281) ⭐️ 6.0/10

2026 年 12 月 16 日，Dongxi 东锡 NLP 在推文中称，LangChain 发布了名为 raven-1 的 Trajectory Model。该推文的核心观察是：在实际使用中，LangSmith trace 往往会被直接交给 Claude 分析，而这种做法的 token 消耗很高；raven-1 正是针对这一场景，让模型配合 LangChain 自身产品，直接分析 trajectory。

背景上，LangSmith 是 LangChain 的 LLM 应用可观测与调试产品，trace 用于记录应用或 agent 的调用链和多步执行过程。在 agent 场景中，一次任务可能包含多轮模型调用、工具调用和中间结果，因此把完整轨迹放进通用模型上下文既占用大量 token，也可能带入无关信息。Trajectory Model 可理解为针对这类多步执行轨迹做专门分析的模型方向，但推文没有展开其技术路线。

需要注意的是，这条信息来自一条简短推文，未提供 raven-1 的模型规模、训练方式、基准结果、开放程度或具体可用范围。因此，目前能确认的只是 LangChain 发布了该模型，以及作者对其产品场景的判断；raven-1 相比直接用 Claude 分析 trace 的实际效果和成本收益，仍有待更多信息验证。

twitter · Dongxi 东锡 NLP · 12月16日 22:04

**「背景：raven-1 与轨迹评估」** 东锡（Dongxi NLP）在 2026 年 12 月 16 日的帖文中提到，LangChain 发布了 Trajectory Model“raven-1”。他描述的现实背景是：实际使用中，LangSmith 的 trace 往往被直接交给 Claude 分析，token 消耗很高；raven-1 正瞄准这一场景，让模型配合 LangChain 自身产品直接分析 agent trajectory。帖文本身较简短，未展开模型架构或基准；“基本都交给 Claude”属于作者的实践观察，帖文未给出统计或基准数据。

LangChain 的公开材料进一步说明，raven-1 面向完整 agent 轨迹的评估：轨迹包含消息、工具调用与工具结果，长度可达 500 万 token；模型可回答是/否、多选和打分问题，并返回概率与指向具体消息和工具调用的证据片段（tool-1-1、tool-1-3）。其架构据称由一个 7000 万参数的投影模型与一个剪枝的混合专家决策模型组成，以较低成本评估最长 500 万 token 的轨迹（tool-1-2）。LangChain 还宣称，raven-1 以约 450 倍更低的成本保留了约 90% 的前沿 judge 准确率，并在发布时通过 LangSmith Online Evaluators 和 OpenRouter 的 System One API 免费提供（tool-1-3）。这些性能与可用性信息来自厂商或平台介绍，尚非独立验证。

该帖没有附带社区评论，因此暂无社区讨论可供补充。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.langchain.com/langsmith/online-evaluations-trajectory-model-security">raven-1 security - Docs by LangChain</a></li>
<li><a href="https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories">How we built raven-1 to evaluate million-token agent trajectories</a></li>
<li><a href="https://www.youtube.com/watch?v=65RiSOu0ZX0">raven-1: A Model for Evaluating Agent Trajectories - YouTube Raven 1 API, Pricing &amp; Playground | Vercel AI Gateway LangChain launches raven-1, a cheap trajectory model for ... Langchain releases raven-1 model for evaluating agent ... Raven 1 now available on AI Gateway for free - Vercel</a></li>

</ul>
</details>

**标签**: `#langchain`, `#raven-1`, `#trajectory-model`, `#llm-observability`, `#langsmith`, `#model-release`

---

<a id="item-twitter-news-4"></a>
### [Google 据称用「设计师编辑轨迹 + RL 奖励」改进 Gemini Neon 的设计](https://x.com/lennysan/status/2133292217649488037) ⭐️ 6.0/10

Lenny Rachitsky 在 X 上发帖称，外界对 Gemini Neon 的头号批评集中在\*\*设计\*\*上，并援引 @MelvinJohnsonp 的说法，介绍 Google 打算如何在下一代模型中解决这一问题。

帖文给出的四步流程是：

\1. 让自家顶尖设计师使用不受限的 token 额度；
\2. 由他们不断提示并编辑，直到对输出满意为止；
\3. 训练时使用\*\*每一次修改的完整轨迹\*\*，而非只使用最终成品；
\4. 把其中「好」与「坏」的元素转化为强化学习奖励。

这套思路的关键在于把\*\*设计过程本身\*\*当作训练信号：传统做法通常只收集最终结果做偏好对比，而这里强调的是捕捉设计师从初稿到定稿的每一步修改，并据此构造奖励，从而让模型学到「怎样改才算变好」，而不只是「哪个结果更好」。帖文将这一方向概括为让 AI 摆脱「千篇一律的米色」式平庸输出。

需要说明的是，这些内容属于\*\*二手转述的未经验证说法\*\*：帖文没有提供技术细节、数据规模、涉及的模型版本、时间表或任何评估结果；也未说明 @MelvinJohnsonp 的身份及其信息来源。「无限 token」宜理解为一种修辞性表述，而非字面意义上的无限制。因此，上述四步应视为对 Google 内部做法的一种描述性传闻，而非已确认的官方方法论。

twitter · Lenny Rachitsky · 12月16日 20:04

**「背景」** Lenny Rachitsky 的推文称，Gemini Neon 受到的首要批评是设计，并引述 @MelvinJohnsonp 的说法：Google 的改进流程包括给顶级设计师不限量 token、让他们反复提示和编辑直到满意、用每一次修改的完整轨迹（而非只取最终结果）训练，以及把好/坏元素转化为强化学习奖励。该说法是二手转述，所给材料中没有 Google 官方确认或独立评测，具体实现与效果仍不确定。

Horizon 归档摘要称，Google 于 2026 年 11 月 18 日发布官方博客，宣布 Gemini 4 Neon，并将其描述为面向软件工程、知识工作和科学流程的前沿模型；归档摘要未提供基准结果、技术论文或独立评估，且归档日期为摘要日期，并非已独立核实的事件日期。\[tool-1-1\]\[tool-1-2\] 模型卡称 Gemini 4 Neon 基于 Gemini 4 Carbon 适配，知识截止时间为 2026 年 3 月；OpenRouter 将其列为当前版本。\[tool-2-2\]\[tool-2-3\] 这些材料能确认产品背景，但不能验证推文中的训练方法。

所给材料没有社区评论，因此没有可补充的社区讨论或争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">2026-11-19 — Google announces Gemini 4 Neon</a></li>
<li><a href="https://x.com/GoogleAI/status/2123168242797809944">2026-11-19 — Google announces Gemini 4 Neon, a frontier model with 1M-token context and adjustable thinking</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-neon/">Gemini 4 Neon - Model Card — Google DeepMind</a></li>
<li><a href="https://openrouter.ai/google/gemini-neon">Google: Gemini Neon model versions | OpenRouter</a></li>

</ul>
</details>

**标签**: `#AI models`, `#reinforcement learning`, `#design`, `#Google Gemini`, `#training data`

---