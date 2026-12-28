---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 66 条内容中筛选出 18 条重要资讯。

---

**科技新闻**
1. [GPU 上解析 JSON 的并行算法：前缀和与状态机](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 称 AI 已证明 BSD 猜想更强形式，结果仍待独立验证](#item-tech-news-2) ⭐️ 8.0/10
3. [Epoch AI：英伟达 AI 芯片占全球 EUV 产能 6–9%](#item-tech-news-3) ⭐️ 7.0/10
4. [Asahi Linux 7.4 报告解析触控板与 Taptic Engine](#item-tech-news-4) ⭐️ 7.0/10
5. [dav1d 1.6.0“Concorde”发布，改进多线程与解码性能](#item-tech-news-5) ⭐️ 7.0/10
6. [SK 海力士提前量产 HBM4E，八层 32GB 先行](#item-tech-news-6) ⭐️ 7.0/10
7. [新研究将 SHA-512 约减轮碰撞攻击推进至 38 步](#item-tech-news-7) ⭐️ 6.0/10
8. [40C3 混沌通信大会：信息页与直播](#item-tech-news-8) ⭐️ 6.0/10
9. [AI 相关企业债的信用违约互换成本升至历史高位](#item-tech-news-9) ⭐️ 6.0/10
10. [用静态托管发布只读 Git 仓库](#item-tech-news-10) ⭐️ 6.0/10
11. [Willison 推介 Ronacher 谈 agentic engineering 的年终综述](#item-tech-news-11) ⭐️ 6.0/10
12. [小红书发布面向 AI Agent 的小工具 CLI 与 MCP Server](#item-tech-news-12) ⭐️ 6.0/10
13. [Antigravity 向所有用户开放云端部署](#item-tech-news-13) ⭐️ 6.0/10
14. [首尔大学教授疑研究设想外泄，停用 Claude](#item-tech-news-14) ⭐️ 6.0/10

**AI 开源项目**
1. [LMCache 发布 nightly-rocm 构建：面向 AMD Instinct 的 ROCm 7.2 wheel](#item-ai-projects-1) ⭐️ 6.0/10
2. [LMCache 发布面向 Rebellions RBLN NPU 的 nightly 构建](#item-ai-projects-2) ⭐️ 5.0/10
3. [LMCache 发布 nightly 构建：CUDA 13.0 预编译 wheel](#item-ai-projects-3) ⭐️ 5.0/10

**财经新闻**
1. [中国前 11 个月工业企业利润同比增长 14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GPU 上解析 JSON 的并行算法：前缀和与状态机](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

作者 matthewmatthew 发表技术文章，讲解在 GPU 上解析 JSON 的算法，重点是利用并行前缀和与状态机并行化来完成解析。作者表示，该系列旨在分享底层算法并展示其 \`pleasant\` 项目，目前正用 \`graph.profile\(\)\` 指导优化，目标是在原始吞吐量和能效上超过 simdjson，但尚未给出完整的对比基准。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** JSON 解析长期主要依赖 CPU；simdjson 等项目利用 SIMD 指令并行处理输入，宣称可达每秒数 GB 的吞吐量。把解析搬到 GPU 上，则需将扫描、括号匹配等步骤改写成适合大规模并行的计算形式，这也是该文所讨论算法的主要前提。

**「影响」** 对于考虑在 GPU 上解析 JSON 的团队，讨论指出的关键约束是数据传输开销：小文档的收益可能被抵消，只有大文件或批处理、且结果无需频繁传回 CPU 时更值得评估。

**「社区讨论」** 评论中，\`halflife\` 称赞文章对并行前缀和的讲解，\`ashvardanian\` 则提到 StringZilla v6 候选版已在主分支提供 NVIDIA、AMD 和 Apple GPU 后端，并将其用于 UStore 的 JSON 分析场景。\`resarytrew\` 提醒小文档的 GPU 开销可能吃掉收益，需用包含数据传输的测量确认阈值；\`GodelNumbering\` 报告其 Metal 版 ripgrep 在选择性搜索中快 3.4–3.8 倍，但这不是 JSON 解析基准。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - simdjson/simdjson: Parsing gigabytes of JSON per second : used by Facebook/Meta Velox, the Node.js runtime, ClickHouse, WatermelonDB, Apache Doris, Milvus, StarRocks · GitHub</li>
<li>The simdjson library</li>
<li>Parsing Gigabytes of JSON per Second</li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance engineering`

---

<a id="item-tech-news-2"></a>
### [OpenAI 称 AI 已证明 BSD 猜想更强形式，结果仍待独立验证](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 表示，其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想，七大千禧年大奖难题之一）的更强形式。该结果已发布在 GitHub 上，距离 OpenAI 于 12 月 19 日公布较弱形式证明仅隔 6 天。不过，这两份证明都尚未经过独立审查和验证，因此目前只是 OpenAI 方面的声明，而非已确认的数学成果。据该报道，该模型在过程中提出了两个新数学理论，其中一个理论单独横跨 4 篇配套长文；伦敦数学教授 Abhishek Saha 评论称，这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是七大千禧年大奖难题之一。OpenAI 在 12 月 19 日先提出该猜想较弱形式的证明，仅隔 6 天又声称证明了更强形式，并将结果发布在 GitHub；两项证明都仍需独立审查和验证。

**「独立验证仍待完成」** 对研究者和依赖该结论的团队而言，现阶段应把这两份 GitHub 证明视为待审材料：有报道称公司之外尚无人独立验证这些数学结果，另有报道称 MIT 数学家已机器检查 Lean 证明，但尚无同行评审，因此 Lean 检查通过不等于更强的 BSD 形式已被数学界确认。该模型同时提出两个新理论，其中一个涉及 4 篇配套长文，这会增加独立审查所需的人力和时间；在审查完成前，不应据此引用或扩展结论。

<details><summary>参考链接</summary>
<ul>
<li>OpenAI BSD Proof: Rank Claim, 0 Independent Checks</li>
<li>OpenAI Claims AI Proof of BSD Rank Conjecture — CASRAI</li>
<li>Birch and Swinnerton-Dyer rank conjecture: OpenAI proof and Lean</li>

</ul>
</details>

**标签**: `#AI for math`, `#BSD conjecture`, `#OpenAI`, `#proof verification`, `#research claims`

---

<a id="item-tech-news-3"></a>
### [Epoch AI：英伟达 AI 芯片占全球 EUV 产能 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的一项数据简报称，英伟达的 AI 芯片目前占用全球 EUV 光刻产能的 6%–9%，而 2023 年这一比例仅为 1%。这意味着用于制造英伟达 AI 加速器的先进制程生产，在全球 EUV 产能中的份额已明显扩大，不再是约 1% 的早期小份额。该数字来自 Epoch AI 的报告，现有信息未披露其具体芯片范围和计算方法。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外光刻）是制造最先进逻辑芯片所依赖的光刻环节，而据评论者指出，全球 EUV 光刻机目前只有一家荷兰公司（ASML）能够供应，因此各方占用的 EUV 产能都对应同一种稀缺的制造资源。Epoch AI 以 2023 年约 1% 为基准，估算 2026 年 Nvidia AI 芯片占全球 EUV 产能的 6–9%；这是模型估算值，而非厂商披露的实际产能分配。

**「供应链影响」** 若该估算成立，AI 加速器扩产将与其他先进制程芯片更直接地争夺有限的 EUV 产能；芯片设计者和代工厂在规划 AI 芯片量产时，需要把光刻设备与产能分配视为潜在约束。

**「社区讨论」** 有评论者不解，既然 CPU、GPU 和比特币矿机之外还有什么会消耗其余 91% 的 EUV 产能，并认为仅有一家荷兰公司掌握这项能力是供应链脆弱点。另有评论者提出，若未来掺杂和蚀刻硅的成本趋近于零，算力瓶颈将转向能源与散热；这类说法属于个人推测。

<details><summary>参考链接</summary>
<ul>
<li>Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023 | Epoch AI</li>

</ul>
</details>

**标签**: `#semiconductors`, `#AI hardware`, `#EUV lithography`, `#supply chain`, `#Nvidia`

---

<a id="item-tech-news-4"></a>
### [Asahi Linux 7.4 报告解析触控板与 Taptic Engine](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布 7.4 进展报告，面向在 Apple Silicon Mac 上运行 Linux 的用户以及系统、硬件工程师，介绍项目的最新技术进展。报告重点剖析 Apple 触控板与 Taptic Engine 的工作机制，属于阶段性进度更新，并非完整功能发布。现有材料未给出具体硬件支持范围、性能数据或发布时间表，相关能力是否已可供普通用户使用仍需核对。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是面向 Apple Silicon Mac 的 Linux 移植项目，其进展报告主要说明硬件支持与逆向工程方面的阶段性工作。此前 2026 年 11 月 8 日的 Horizon 日报曾报道 Asahi Linux 7.3 进展报告，当时可确认的重点是 Fedora Asahi Remix 与 Fedora Linux 45 同日发布，硬件支持仍在推进。本次 7.4 报告涉及的 Taptic Engine 是触控板内的触觉执行器，通过 HID 请求配置，这些请求可经由触控板发送自身 HID 报告的同一接口送达。

**「影响」** 对驱动和输入子系统开发者而言，这份报告对触控板与 Taptic Engine 的拆解可作为实现或调试 Apple Silicon 输入支持的参考资料；但它不等同于相关驱动已稳定可用，普通用户在安装或升级前应确认目标机型的实际支持状态。

**「社区讨论」** 评论普遍赞赏报告对触控板与 Taptic Engine 逆向工程的细节，认为其信息量超出常见项目更新；同时有用户质疑 Asahi 对较新硬件的支持速度与许可问题，并询问其他 Linux-on-ARM-Mac 项目是否表现更好。另有 M1 Pro 用户表示在 NixOS 场景更偏好 Asahi，也有人称会等到 Touch ID 获得支持后再安装。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>
<li><a href="https://asahilinux.org/2026/11/progress-report-7-3/">2026-11-08 — Asahi Linux Progress Report 7.3: Fedora Asahi Remix Same-Day Release</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux`, `#hardware reverse engineering`, `#Taptic Engine`

---

<a id="item-tech-news-5"></a>
### [dav1d 1.6.0“Concorde”发布，改进多线程与解码性能](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

dav1d 1.6.0（代号“Concorde”）发布，这是一次增量更新，重点在多线程调度和解码性能优化，而非新增格式或接口支持。对使用该 AV1 解码器的播放器、浏览器以及 FFmpeg 等工具来说，变化集中在解码器内部的线程协作效率；现有材料未给出具体提速数字或兼容性变化。社区评论提到的 1.5.5 问题是，线程每领取一个任务都会唤醒另一个线程，被唤醒者常拿锁后发现队列为空而重新休眠。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 主导的 AV1 解码器，VLC、FFmpeg 和 MPV 等媒体库与播放器都会使用它。它的多线程解码依赖任务调度器，而调度器的线程唤醒方式会直接影响上下文切换和并行效率；有社区讨论指出，在 1.5.5 中，线程每取走一个任务就会唤醒另一个线程，被唤醒者往往加锁后发现队列为空，随后再次睡眠，造成大量无谓的上下文切换。

**「影响：减少多线程解码的无效唤醒」** 社区讨论指出，1.6.0 的线程调度改动针对的是 1.5.5 中“线程取任务时唤醒另一个线程，后者抢锁后发现队列为空又回去睡眠”的无效唤醒，因此集成 dav1d 的播放器和转码工具可望减少多线程 AV1 解码时的锁竞争与上下文切换开销；具体收益仍会随线程数和负载而变化，需要按实际场景测量。

**「社区讨论」** 一位评论者把这种“唤醒后无事可做再休眠”的开销类比为 PostgreSQL 19 之前 LISTEN/NOTIFY 中多余的上下文切换；另有评论者询问是否计划扩展到 AV2，并提出进一步转向全汇编实现。这些属于社区观点，并非发布说明中的计划。

<details><summary>参考链接</summary>
<ul>
<li>Dav1d 1.6.0 Released with Improved Performance &amp; Reduced Memory Usage – Linux Consultant</li>

</ul>
</details>

**标签**: `#dav1d`, `#AV1`, `#video decoding`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-6"></a>
### [SK 海力士提前量产 HBM4E，八层 32GB 先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK 海力士于 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”的开发，并比原计划提前启动量产，首发为八层 32GB 版本，由 8 颗 32Gb DRAM 裸片垂直堆叠。公司称，该产品采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16Gbps，能效较 HBM4 提升逾 20%。SK 海力士今年 6 月已开始 12 层 48GB 版本送样；彭博社指出，此次提前量产正值其与三星电子的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM4E 是 SK 海力士 HBM4 的下一代产品，通过将多颗 DRAM 裸片垂直堆叠来提升带宽，是 AI 加速器的关键配套内存。SK 海力士今年 6 月已开始 12 层 48 GB 版本送样，此次提前量产的是八层 32 GB 版本。

**「影响」** 对需要新一代 HBM 的 AI 加速器厂商而言，八层 32GB HBM4E 提前投产意味着更早可能获得能效更高的显存供应，但 SK 海力士尚未披露客户验证进度、产能规模或交付时间。

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor manufacturing`, `#Samsung`

---

<a id="item-tech-news-7"></a>
### [新研究将 SHA-512 约减轮碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 6.0/10

一篇新论文将针对约减轮 SHA-512 的碰撞攻击推进至 38 步，并显著降低攻击成本，但距离攻破完整的 80 轮 SHA-512 仍很远。这是一项约减轮密码分析进展，不是对现行完整 SHA-512 的实用破解，因此目前没有直接的部署或兼容性影响。结果对密码学研究者有参考价值，但标题容易让人高估其实际安全影响。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** 哈希碰撞攻击旨在为两条不同消息找到相同摘要；当攻击成本低于生日攻击时，该哈希函数通常被视为已被“攻破”，MD5 和 SHA-1 的碰撞攻击正是 NIST 哈希函数竞赛的重要诱因。具体到 SHA-512，该论文之前标准初始向量下的实际碰撞最多抵达 36 步，而 37 至 39 步的攻击仍属理论性质，已有成本估计达到 2^75.2、2^99.0 等量级。

**「社区讨论」** 多位评论者强调，这只是针对削弱版本的攻击：完整 SHA-512 有 80 步，一名评论者还称已有针对 57 轮的已知攻击，因此 38 步结果远未达到实用破解；该评论者又称，过去两年攻击已从 2024 年的 28 步推进到 38 步，38 步碰撞成本从 2^99 降至约 2^53.58（约 1,479 V100 小时），并称论文指出相关方法可适用于 38—39 步的 SHA-256。另有评论建议在参数选择上偏向更大的密钥和内部状态，也有评论询问为何原文使用“步”而非通常的“轮”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#reduced-round cryptanalysis`, `#security`

---

<a id="item-tech-news-8"></a>
### [40C3 混沌通信大会：信息页与直播](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 6.0/10

第 40 届混沌通信大会（40th Chaos Communication Congress，40C3）的信息页面被提交到 Hacker News；该链接是大会总入口，而非某项具体技术发布或论文。评论中列出几场受关注的演讲，包括“Routing ohne CPU”“Fuzzing is not dead”和 Lean 形式化验证相关场次。

hackernews · sebastian\_z · 12月27日 15:05 · [社区讨论](https://news.ycombinator.com/item?id=51074580)

**「背景」** 40C3 是混沌计算机俱乐部（CCC）主办的第 40 届年度技术与社会议题大会，于 2026 年 12 月 27 日至 30 日在汉堡举行，为期四天。Horizon 12 月 21 日的日报曾报道大会官方日程（Fahrplan）已经发布，当时读者特别点名了 Filip Pizlo 的“How Fil-C Makes C Memory Safe”等场次；本条提交则指向会期中的大会信息页，讨论随之转向具体场次与直播。

**「影响」** 无法到场的工程师可通过评论给出的 CCC 直播地址远程观看，但具体议程和技术内容仍需从大会总入口或各场次页面进一步查找。

**「社区讨论」** 有评论者认为今年值得看的演讲似乎逐年减少，也有人表示只能靠直播弥补无法到场，并列出自己期待的场次；另有用户反馈 NewPipie 应用虽支持 CCC 视频，但大会活动列表顺序杂乱，发现内容困难。这些属于个人观感和使用体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/">2026-12-21 — 40C3 Schedule Posted, With Fil-C Memory Safety Session Highlighted</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/">40 th Chaos Communication Congress Infos</a></li>

</ul>
</details>

**标签**: `#Chaos Communication Congress`, `#conferences`, `#fuzzing`, `#formal verification`, `#networking`

---

<a id="item-tech-news-9"></a>
### [AI 相关企业债的信用违约互换成本升至历史高位](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 6.0/10

英国《金融时报》报道称，与人工智能基础设施融资相关的企业债务信用违约互换（CDS）成本已升至历史高位，反映出市场对 AI 资本开支融资风险的担忧加深。由于未提供报道原文，目前缺少这一定价水平的具体数值、覆盖的发行人范围或统计时间窗口等可核对细节。对关注 AI 基础设施的人来说，这是一个信用市场定价信号，并不代表已经出现违约或实际损失。

hackernews · cs702 · 12月27日 19:28 · [社区讨论](https://news.ycombinator.com/item?id=51077249)

**「背景」** 信用违约互换（CDS）相当于为企业债务购买的保险：买方支付保费，若企业违约则由卖方承担损失；利差走阔意味着市场认为违约概率上升、承保成本更高。Horizon 2026 年 11 月 7 日日报曾报道，CoreWeave 的 2032 年债券收益率升至 16% 以上，其五年期 CDS 一度突破 1,289 个基点后回落至约 1,155 个基点；本次 FT 报道称，这类保险成本已在近几周升至历史新高。

**「影响」** 对依赖债务融资的 AI 数据中心运营商来说，对冲违约风险和再融资的成本已经明显上升：CoreWeave 的五年期信用违约掉期在 11 月初升破 1,289 个基点，其债券收益率也超过 16%。这意味着相关企业在安排新增借款或债务展期时，需要把更高的利息支出和信用保护成本计入融资计划。

**「社区讨论」** 有评论者称 CoreWeave 的 CDS 已高达 1400 个基点，并称其找到一张图表，显示金融危机期间银行 CDS 峰值略高于 400 基点；这些数字都来自评论者的个人转述，未经独立核实。另有评论者把标题理解为针对 AI 系统责任或网络攻击的保险，说明“AI debt insurance”这一表述容易让人混淆。还有观点认为，这显示市场上已有人在为 AI 押注做对冲，甚至反向押注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.lexx.in/news/ai-credit-default-swaps-record-oracle-coreweave-oct-2026/">AI Credit Default Swaps Hit Record as Oracle, CoreWeave Spreads...</a></li>
<li><a href="https://www.cnbc.com/2026/11/06/coreweave-bond-yield-tops-16percent-as-ai-credit-stress-rises.html">2026-11-07 — CoreWeave bond yield tops 16% as AI data center credit stress rises</a></li>
<li>CoreWeave bond yield tops 16% as AI credit stress rises</li>
<li>CoreWeave Bond Yield Tops 16%, Sounding Alarm on AI Data Center Debt Risk — BigGo Finance</li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#credit risk`, `#financial markets`, `#tech industry`, `#CoreWeave`

---

<a id="item-tech-news-10"></a>
### [用静态托管发布只读 Git 仓库](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 6.0/10

Simon Willison 推荐了 Alex Chan 的一篇文章：Alex Chan 将公开项目从 GitHub 迁移到自己的静态托管，并利用 Git 的“哑协议”（dumb protocol）通过 HTTP 静态文件提供只读仓库。该做法使仓库可以由静态站点服务器发布，而无需专门的 Git 服务器端组件；它面向只读访问，不是可推送的完整 Git 托管服务。

rss · Simon Willison · 12月27日 12:25

**「背景」** Git 的“哑协议”（dumb protocol）允许把仓库的 \`.git\` 目录作为普通静态文件通过 HTTP 提供，客户端可从中读取只读仓库，而服务器不需要实现 Git 专用逻辑。Alex Chan 正是将 \`.git\` 目录随静态站点一起发布，并在迁移中改用 shell 脚本替代原先的 GitHub Actions 工作流。

**「影响」** 对于希望自行托管公开代码的开发者，这种方式可以把只读仓库克隆与静态站点发布合并到同一套静态托管中；但需要接受只读限制，不能通过该托管进行推送和协作开发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://alexwlchan.net/2026/static-git/">Publishing Git repos with a static site generator – alexwlchan</a></li>

</ul>
</details>

**标签**: `#git`, `#static-site-generators`, `#self-hosting`, `#open-source`

---

<a id="item-tech-news-11"></a>
### [Willison 推介 Ronacher 谈 agentic engineering 的年终综述](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 6.0/10

Simon Willison 在 2026 年 12 月 27 日的博客文章中推介了 Armin Ronacher 的年终综述，该文讨论 agentic engineering 的现状与下一步方向；Willison 认同 Ronacher 的核心担忧：选择退出这一新世界的人，恰恰是最需要参与引导方向的人。Ronacher 写道，这项技术将对 Python、Rust 和 JavaScript 社区造成痛苦冲击；开源与自由软件社区曾赢得的自由许可软件之争，如今面对的是大型语言模型用公开信息训练、先行公司却在身后关门的局面。他认为，许多社区将这一变化视为生存威胁并非误判风险，但部分变化也与它们最初争取的价值观一致，因此希望目前选择退出对话的人参与进来。

rss · Simon Willison · 12月27日 11:54

**「背景」** Horizon 11 月 30 日的日报曾报道，Simon Willison 在 Lenny&\#x27;s Podcast 中表示，编程智能体正把工程工作从亲自编写代码转向指导智能体，而判断什么值得构建、权衡取舍以及保障性能与安全仍是工程师的核心职责。这段更早的讨论为 Willison 此次关注 Armin Ronacher 对智能体工程及其社区影响的年终反思提供了背景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/29/lennys-podcast/">2026-11-30 — Simon Willison: coding agents shift engineering from typing code to directing it</a></li>

</ul>
</details>

**标签**: `#agentic engineering`, `#AI`, `#open source`, `#software development`, `#industry commentary`

---

<a id="item-tech-news-12"></a>
### [小红书发布面向 AI Agent 的小工具 CLI 与 MCP Server](https://miniapp-sandbox.xiaohongshu.com/minitool/guide/docs/agent-setup) ⭐️ 6.0/10

小红书发布小工具官方命令行工具 redminitool v0.2.2，并配套开源 Skill 和 MCP Server，面向希望借助 AI Agent 开发、预览和提交小工具的开发者。该工具支持扫码登录、本地模拟器、真机预览及传包提审；个人实名号可申请开通付费与赞赏功能。工具容器内置 DeepSeek 等大模型接口，调用无需 API Key，也免收开发者 Token 费用，但该接口目前仍处于内测加白阶段。该 CLI 仅用于小工具开发、预览和上架管理，不支持站内搜索或笔记文案抓取；首次发布选定免费或付费模式后，上线不可切换。

telegram · zaihuapd · 12月27日 02:23

**「背景」** CLI 面向命令行和自动化脚本，MCP（模型上下文协议）则让 AI Agent 通过标准化接口发现并调用外部工具或服务。小红书此次将 redminitool 作为小工具开发的官方命令行入口，并配套开源 Skill 与 MCP Server，使 Agent 能接入其开发、预览和上交流程。

**「影响」** 开发者可将扫码登录、本地模拟器、真机预览和传包提审纳入命令行流程，便于 AI Agent 参与小工具开发与上架，但内置模型接口目前仅限内测加白，未获资格的开发者无法使用这一免 API Key 通道。由于首次发布时选定的免费或付费模式上线后不可切换，开发者需要在提审前确定商业化方式。

**标签**: `#Xiaohongshu`, `#redminitool`, `#MCP Server`, `#AI agents`, `#mini-tools`

---

<a id="item-tech-news-13"></a>
### [Antigravity 向所有用户开放云端部署](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 6.0/10

Google DeepMind 的 Varun Mohan 宣布，所有 Antigravity 用户都可以直接从远程代理将应用部署到 Google Cloud，无需在本地配置云工具。系统会自动配置 Cloud Run、Firestore 和 Google 登录，并生成可分享的 HTTPS 链接。符合条件的 Google AI Pro 或 Ultra 个人账号无需绑定信用卡，最多可免费部署 10 个线上应用。

telegram · zaihuapd · 12月27日 03:00

**「背景」** 据 Horizon 12 月 22 日日报，Google 此前已将 Antigravity 的云端 Remote Agents 开放给所有用户（包括免费层级），使免费用户也能在云端创建远程项目；同一报道还提到 Antigravity 已推出 Android 和 iOS 应用。此次更新把能力从创建云端项目推进到直接从远程代理发布应用，并由系统自动配置 Cloud Run、Firestore 和 Google 登录。

**「影响」** 符合条件的个人账号可在不绑卡的情况下发布最多 10 个由代理生成的应用，但免费额度仅面向 Google AI Pro 或 Ultra 个人账号，其他用户需先确认自身资格；自动部署范围也限于 Google Cloud 的 Cloud Run、Firestore 和 Google 登录。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5google.com/2026/12/21/google-antigravity-android-iphone/">2026-12-22 — Google Antigravity reportedly launches Android and iOS apps</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#Google Antigravity`, `#cloud deployment`, `#Google Cloud`, `#developer tooling`

---

<a id="item-tech-news-14"></a>
### [首尔大学教授疑研究设想外泄，停用 Claude](https://www.yna.co.kr/view/AKR20261224165100017) ⭐️ 6.0/10

计算生物学家、首尔大学教授马丁·施泰内格宣布停用 Anthropic 的 Claude。他称自己曾将未公开的研究设想输入 Claude，近期收到 Anthropic 员工发来的相关邮件，并认为邮件内容与其研究设想“明显重叠”，但无法证明两者存在因果关系。他还批评 Claude 的安全防护频繁干扰正当的计算生物学研究。

telegram · zaihuapd · 12月27日 08:45

**「此前科研界对 Claude 安全限制的争议」** 此前已有科研人员批评 Anthropic 对 Claude 设置的安全限制妨碍正当研究。《科学美国人》报道称，Anthropic 发布 Claude 撰写的 200 多份密码学研究笔记之际，部分研究者却表示连让 Claude 审阅自身工作都遇到阻碍；另有报道指出，企业可在自身研究中使用相关工具，而学术界的访问受到限制，这种差异引发不满。

**「使用影响」** 对使用 Claude 处理未发表研究材料的科研人员而言，这一说法提示应先核对 Anthropic 的数据处理与保密条款；但目前仅是施泰内格的单方面陈述，他本人也承认无法证明因果关系，不能据此认定已发生数据外泄。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/why-scientists-are-pushing-back-against-anthropics-claude-ai-restrictions/">Why scientists are pushing back against Anthropic ’s Claude AI...</a></li>
<li><a href="https://gazeteoksijen.com/bilim-ve-teknoloji/bilim-insanlari-neden-claudedan-vazgeciyor-300626">Bilim insanları neden Claude &#x27;dan vazgeçiyor? | Gazete Oksijen</a></li>

</ul>
</details>

**标签**: `#AI 隐私`, `#Claude`, `#Anthropic`, `#科研数据安全`, `#AI 安全护栏`

---

## AI 开源项目

<a id="item-ai-projects-1"></a>
### [LMCache 发布 nightly-rocm 构建：面向 AMD Instinct 的 ROCm 7.2 wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

LMCache 发布了 nightly 版 ROCm 7.2 wheel 包；这些包基于 \`dev\` 分支于 2026-12-27 构建，支持 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 \`vllm/vllm-openai-rocm\` 镜像对齐 ABI（torch 2.13、cp312）。

github · github-actions\[bot\] · 12月27日 07:43

**「解决的痛点」** 在 AMD ROcm 环境中配合 vLLM 使用 LMCache 时，wheel 必须与 vLLM ROCm 容器内的 torch 和 CPython 版本严格匹配，否则用户往往需要自行编译并处理 ABI 兼容问题。该版本提供预构建的 ROCm 7.2 wheel；用户只需通过 \`--no-deps\` 和 \`--find-links\` 将它安装到上游 vLLM ROCm 容器中即可，从而降低了部署与版本匹配的成本。

**「背景与影响」** LMCache 面向 LLM 推理的 KV cache 管理，核心能力包括缓存复用、卸载、压缩与 serving 优化；它可将 KV cache 从 GPU 卸载到 CPU 内存或本地磁盘，并在请求间复用共享前缀，以降低首 token 延迟 \[tool-1-1\]\[tool-1-2\]\[tool-1-3\]。此次发布的 nightly-rocm 属于打包与分发更新：从 dev 分支构建 ROCm 7.2 wheel，覆盖 AMD Instinct 的 gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 vLLM ROCm 镜像的 torch 2.13、cp312 ABI 对齐。其意义在于让 AMD ROCm 路线上的 vLLM 用户可以直接安装匹配的 LMCache wheel，减少自行编译和 ABI 不匹配的成本，也补强了 LMCache 在非 NVIDIA 推理栈上的可用性 \[tool-2-1\]。该条目未描述核心算法或架构改动，也未提供性能数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/leeroopedia/workflow-lmcache-lmcache-kv-cache-offloading">GitHub - leeroopedia/workflow- lmcache - lmcache - kv - cache - offloading</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://www.linkedin.com/posts/junchen-jiang-13b8581a_github-umiantalmcache-vllm-scripts-and-activity-7472562095172276225-sNGC">GitHub - umianta/ lmcache - vllm : Scripts and benchmarks for running...</a></li>
<li><a href="https://rocm.blogs.amd.com/artificial-intelligence/mujoco-warp/README.html">Robot Reinforcement Learning on AMD GPUs with... — ROCm Blogs</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD Instinct`, `#vLLM`, `#nightly build`

---

<a id="item-ai-projects-2"></a>
### [LMCache 发布面向 Rebellions RBLN NPU 的 nightly 构建](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

面向 Rebellions RBLN NPU 环境的 LMCache 夜间构建版 wheel，基于 dev 分支、torch-rbln 0.12.0 与 torch 2.13.0+cpu 构建，相关依赖由宿主环境提供。

github · github-actions\[bot\] · 12月27日 07:34

**「解决的痛点」** 为 RBLN NPU 环境提供与 torch-rbln 0.12.0 匹配的 LMCache 安装包，减少手动构建和依赖匹配的工作。torch-rbln、rebel-compiler 与 RBLN 驱动不打包进 wheel，安装前需由宿主环境提供。该发布仅说明构建与安装方式，未描述功能或性能变化。

**「背景与影响」** LMCache 定位为 LLM 推理的 KV cache 管理层，围绕缓存复用、卸载、压缩与服务优化构建，并致力于将 KV cache 变成可跨集群存储、压缩、检索和复用的 AI 原生内存（tool-1-1, tool-1-2）。torch-rbln 则是让 Rebellions NPU 计算可自然接入 PyTorch 的扩展（tool-2-1）。本次 nightly-rbln 是面向 Rebellions RBLN NPU 的夜间构建产物，基于 dev 分支与 torch-rbln 0.12.0（torch 2.13.0+cpu）打包；它采用 host-owned 依赖策略，不捆绑 torch-rbln、rebel-compiler 和 RBLN 驱动，因此要求目标环境预先具备这些组件。其意义在于把 LMCache 的 KV 缓存层接入 Rebellions 的 PyTorch/NPU 软件栈；据 LMCache 文档，RBLN 后端使用 vLLM-RBLN 作为推理服务引擎，且注册需要 torch-rbln 0.12.1a0 或更高版本，低于该版本会发出升级告警并保持缓存池未注册（tool-2-2）。这与本次 wheel 使用的 0.12.0 构建基线存在版本落差，实际可用性需在对应环境中验证。该发布条目本身只提供 wheel 构建与安装说明，未描述功能或性能变化；此前 2026-12-01 也发布过同类 nightly-rbln 构建（tool-2-3），表明这是持续产出的夜间工件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://docs.lmcache.ai/platform/devices/rbln/index.html">Rebellions NPU | LMCache</a></li>
<li><a href="https://newreleases.io/project/github/LMCache/LMCache/release/nightly-rbln">LMCache/LMCache nightly- rbln on GitHub</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#RBLN`, `#nightly build`, `#packaging`

---

<a id="item-ai-projects-3"></a>
### [LMCache 发布 nightly 构建：CUDA 13.0 预编译 wheel](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

LMCache 于 2026-12-27 发布自动化 nightly 构建，从 dev 分支打包基于 CUDA 13.0 的预编译 wheel，覆盖 linux/amd64 与 linux/arm64 两个平台。

github · github-actions\[bot\] · 12月27日 09:47

**「解决的痛点」** 从源码编译 LMCache 并匹配 CUDA 工具链，对部署方来说是比较繁琐的步骤。本次 nightly 提供预编译二进制包，用户可用一条 uv pip 命令直接从 GitHub release 资源拉取安装（需额外指定 PyTorch 的 cu130 索引），省去本地编译。需要注意：这是自动打包产物，源内容未提及任何功能、性能或代码层面的变化；CUDA 13.0 目标对使用较新工具链的环境更有意义，但具体兼容性与稳定性仍需使用者自行验证。

**「项目定位与发布背景」** LMCache 是面向 LLM 推理的 KV cache 管理层：它把原本只存在于 GPU 显存中的 KV cache 变成可存储、压缩、检索并在整个集群内复用的“AI 原生内存”，并支持跨 worker、推理引擎与部署模式迁移 KV cache，以服务分布式推理场景。项目本身定位为独立开源项目，官方材料称其正在成为 LLM 推理 KV cache 管理的事实标准。

正因为是推理链路中的基础设施，安装包与用户的 CUDA/PyTorch 工具链是否匹配，直接决定了接入成本。PyTorch 的 wheel 按计算后端分索引发布（例如 \`cu130\` 对应 CUDA 13.0），本次 nightly 提供的正是面向 CUDA 13.0 的预编译 wheel，覆盖 linux/amd64 与 linux/arm64，并需配合 PyTorch 的 \`cu130\` 索引地址安装。

从生态角度看，这是一次纯自动化的夜间打包：由 bot 从 \`dev\` 分支构建，未包含功能、性能或代码层面的改动，其意义在于让已经切换到更新 CUDA 工具链的用户能够直接装上开发分支的最新代码，而不必自行编译。uv 对多索引与指定 CUDA 后端的支持（如 \`--torch-backend=cu130\`）也降低了这类跨索引安装的复杂度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://arxiv.org/pdf/2510.09665">LMCache : An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>
<li><a href="https://michaelbommarito.com/wiki/programming/languages/python/pytorch-setup/">pytorch setup with uv | mike bommarito</a></li>
<li><a href="https://download.pytorch.org/whl/cu130">download. pytorch .org/whl/ cu 130</a></li>
<li><a href="https://docs.astral.sh/uv/guides/integration/pytorch/">Using uv with PyTorch | uv</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#LLM`, `#inference`, `#CUDA`, `#nightly release`, `#packaging`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 个月工业企业利润同比增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

中国国家统计局 12 月 27 日公布的数据显示，2026 年前 11 个月全国工业企业利润同比增长 14.8%，总额达 7.45 万亿元人民币。其中，电子设备制造商利润同比增长 103.1%，国家统计局将其归因于人工智能相关设备的持续需求。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 这组数据来自国家统计局按月发布的规模以上工业企业利润统计；其统计范围是年主营业务收入达到规定门槛的大型工业企业，因此并不覆盖全部工业企业。

<details><summary>参考链接</summary>
<ul>
<li>Profits of China&#x27;s major industrial firms up 14.8% in first 11 months - Chinadaily.com.cn</li>

</ul>
</details>

**标签**: `#China industrial profits`, `#macroeconomic data`, `#electronics manufacturing`, `#AI hardware demand`, `#National Bureau of Statistics`

---