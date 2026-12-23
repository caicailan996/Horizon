---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 52 条内容中筛选出 26 条重要资讯。

---

**科技新闻**
1. [SGLang v1.0.1 发布：新增多类模型支持，需 PyTorch 2.15 与 CUDA 13.4](#item-tech-news-1) ⭐️ 9.0/10
2. [SpaceX 星舰第 16 次飞行完成发射器回收捕获](#item-tech-news-2) ⭐️ 8.0/10
3. [Mistral 发布 Discovery 计划，面向科学家开放前沿模型](#item-tech-news-3) ⭐️ 8.0/10
4. [Samba 修复 CVSS 9.8 分漏洞，匿名攻击者可窃取密码哈希](#item-tech-news-4) ⭐️ 8.0/10
5. [Aurora Silicon 发布 M1-M6 Linux 测试版](#item-tech-news-5) ⭐️ 7.0/10
6. [Forgejo 披露 Actions CI 未修复漏洞，建议先禁用](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 试点新模型上线后 14 天暂停能力研究](#item-tech-news-8) ⭐️ 7.0/10
9. [IETF 个人草案提议弃用 TLS 1.2](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenWrt 25.12.7 修复 uhttpd 未授权 root 命令执行漏洞](#item-tech-news-10) ⭐️ 7.0/10
11. [堪萨斯州因 AI 网络攻击宣布紧急状态并放宽失业金期限](#item-tech-news-11) ⭐️ 7.0/10
12. [SemiAnalysis：内蒙古数据中心承诺容量约 34GW，电力输送成瓶颈](#item-tech-news-12) ⭐️ 7.0/10
13. [OpenRouter 推出 Verified ZDR 提供商认证计划](#item-tech-news-13) ⭐️ 6.0/10
14. [新编程语言 Blood 凭语言设计获 Hacker News 正面评价](#item-tech-news-14) ⭐️ 6.0/10
15. [博世发布热泵官方 API，支持本地与远程访问](#item-tech-news-15) ⭐️ 6.0/10
16. [为何应训练自己的决策模型分类器](#item-tech-news-16) ⭐️ 6.0/10
17. [Zotero 11 发布：多窗口标签页与启动性能提升](#item-tech-news-17) ⭐️ 6.0/10
18. [OpenTelemetry 的翻译贡献通道与 LLM 翻译带来的变化](#item-tech-news-18) ⭐️ 6.0/10
19. [月之暗面发布 Kimi K3.2 Flash：100 万 token 上下文，输入 2 元](#item-tech-news-19) ⭐️ 6.0/10
20. [Meta 发布 Muse Network：AI 智能体加密直连协作](#item-tech-news-20) ⭐️ 6.0/10
21. [MiniMax 联手四家国产 EDA，M4 称完成百万门级芯片设计](#item-tech-news-21) ⭐️ 6.0/10

**AI 开源项目**
1. [LMCache 发布 nightly ROCm 7.2 轮子（面向 AMD Instinct）](#item-ai-projects-1) ⭐️ 7.0/10
2. [LMCache 发布 nightly-rbln：面向 Rebellions RBLN NPU 的 KV 缓存构建](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache nightly-xpu wheel 发布](#item-ai-projects-3) ⭐️ 5.0/10
4. [LMCache 发布 nightly 构建（CUDA 13.0）](#item-ai-projects-4) ⭐️ 5.0/10

**财经新闻**
1. [京东宣布向追觅科技注资纾困，未披露金额与持股比例](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 发布：新增多类模型支持，需 PyTorch 2.15 与 CUDA 13.4](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 9.0/10

SGLang 发布 v1.0.1，该版本汇总了 485 名贡献者的 2256 个 PR，新增对 Qwen4-35B-A3B、Mistral-Large-4、Nemotron 3.5 系列（Parse/Decision/Rerank）、GigaChat4、Ling-3.2、MiniCPM5-15B-A2.5B 等 LLM/VLM 以及重排模型的支持，并加入 Vidu S3、Ideogram 4.6 等扩散模型和 LingBot-VLA-2.0 等 VLA 模型。升级后 SGLang 运行在面向 CUDA 13.4 的 PyTorch 2.15 上，安装必须附加 cu134 的 extra-index-url，Docker Hub 布局也按平台拆分：NVIDIA 仍为 lmsysorg/sglang，AMD 迁至 lmsysorg/sglang-rocm，nightly 构建单独放在 sglang-nightly 与 sglang-rocm-nightly 仓库。功能上官方称 --training-free-loop 可让模型中间层在推理时重复执行而无需重新训练（gpt-oss-20b 在低推理力度下 AIME 2025 得分提高 7.6 分，推理 token 增加约 40%），--quantization nvfp4\_online 现在支持稠密模型，图像与视频模型可直接加载社区 GGUF 与 ComfyUI FP8 文件。仍处于 alpha 的 sglang serve &lt;model&gt; 会检测硬件并从 Cookbook 推荐启动命令。

github · Fridge003 · 12月22日 05:08

**「背景」** Horizon 12 月 5 日的日报曾报道，SGLang v1.0.0 开启了 1.x 版本线，并引入更严格的升级行为：0.5 版本中仅警告或忽略的配置改为在启动时报错或返回 4xx，弃用的标志与环境变量被移除，管理员路由要求使用 --admin-api-key，同时用 sgl-router 0.1.0 取代 sgl-model-gateway（tool-1-1）。本次 v1.0.1 是同一条 1.x 线上的后续版本，因此沿用这些升级约束；其安装命令要求 PyTorch 2.15 与 CUDA 13.4，并需额外指定 PyTorch 的 cu134 索引源。

**「升级与部署影响」** 直接受影响的是自行构建镜像或固定安装环境的部署团队：1.0.1 改变了 Docker Hub 的仓库布局，各平台拆分为独立仓库，AMD 从 \`lmsysorg/sglang\` 迁到 \`lmsysorg/sglang-rocm\`，nightly 构建也与正式版分离（NVIDIA 为 \`lmsysorg/sglang-nightly\`、AMD 为 \`lmsysorg/sglang-rocm-nightly\`），沿用旧镜像地址拉取 AMD 镜像的脚本需要改路径。安装层面，该版本要求 PyTorch 2.15 搭配 CUDA 13.4，且必须传入 \`--extra-index-url https://download.pytorch.org/whl/cu134\` 并用 \`--prerelease=allow\` 才能装到，锁定了旧版 PyTorch/CUDA 的 CI 与容器基础镜像需相应更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/sgl-project/sglang/releases/tag/v1.0.0">2026-12-05 — SGLang v1.0.0 brings breaking upgrade rules and a Rust router</a></li>

</ul>
</details>

**标签**: `#SGLang`, `#LLM serving`, `#open source release`, `#AI infrastructure`, `#model support`

---

<a id="item-tech-news-2"></a>
### [SpaceX 星舰第 16 次飞行完成发射器回收捕获](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

据该条目及其链接的直播报道，SpaceX 的星舰（Starship）在第 16 次飞行任务中完成了对轨道级发射器的回收捕获；CNN 的直播页面把这次任务称为“双捕获”尝试，BBC 也进行了直播报道。条目本身只提供媒体链接与标题，没有给出载荷信息、任务时间线或 SpaceX 官方确认，因此这次回收的具体范围（助推器与飞船是否都已成功捕获）在现有材料中仍属报道性说法，而非已核实的细节。相关 Hacker News 讨论帖共收到 135 条评论。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**「背景」** 星舰的可复用回收是分阶段推进的：据 Horizon 9 月 29 日日报，9 月 28 日的第 14 次飞行首次入轨并部署 26 颗星链卫星，但一台发动机提前关机后任务被提前结束，最终以太平洋溅落收尾；据 Horizon 11 月 15 日日报，11 月 13 日的第 15 次飞行首次用发射塔机械臂接住返回的上级飞船，而超重助推器放弃了塔接、受控溅落于墨西哥湾，原因未予公布。Space 的报道称，第 16 次飞行是 2026 年最后一次星舰发射，也是第二次尝试同时回收两级。

**「影响」** 这次回收的意义在于：星舰此前只有助推器被回收，飞船（上面级）作为轨道级运载器被完整回收，才使“整箭复用”成为发射成本进一步下探的前提——猎鹰 9 号复用后的近地轨道成本约为每公斤 3000 美元，已比航天飞机的约 5.4 万美元下降逾九成，而星舰公布的完全复用目标是每公斤 100 至 200 美元、单次运力 100 吨以上，两者差距正来自上面级能否重复使用。需要注意的是，上述价格与运力均为公司目标和外部统计，在 SpaceX 公布可核实的单次发射成本、复用次数与周转时间之前，Flight 16 的结果只证明回收动作本身，尚不足以确认成本水平。

**「社区讨论」** 评论者 Diederich 估算，一次完整的星舰/助推器发射消耗约 100 万美元的甲烷与液氧，若把约 60,000 公斤送入近地轨道，仅燃料成本折合每公斤约 17 美元，并把问题归结为其余发射成本还能压缩多少；GMoromisato 则回顾该项目从 BFR 设计到轨道级发射器完整回收仅约 9 年，并指出助推器使用 33 台发动机曾被视为冒险之举，因为苏联 N1 的 30 台发动机曾反复导致失败。ChuckMcM 等评论者把这次回收与莱特兄弟首飞相提并论，属于个人评价而非可核实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spacex.com/launches/starship-flight-15">2026-11-15 — SpaceX catches Starship upper stage after Flight 15</a></li>
<li><a href="https://apnews.com/article/spacex-starship-orbit-262d3c58d56bf7a525b49115d6c5dfe8">2026-09-29 — SpaceX Starship Reaches Orbit, Deploys Starlink Satellites</a></li>
<li>SpaceX Starship Flight 16 live updates: TOWER CATCH! SpaceX celebrates Starship double landing success | Space</li>
<li><a href="https://orbitalradar.com/space-economy/launch-cost-trends">Rocket Launch Cost: $54,000 → $3,000 per Kg (2026)</a></li>
<li><a href="https://spacepolicies.org/article/starship-effect-reusability-launch-economics/">The Starship Effect: How Full Reusability Rewrites Launch ...</a></li>
<li><a href="https://spaceorbitals.com/articles/starship-v3-cost-per-kg-2026/">How Cheap Is Starship V3 Really? A Plain-English Look at…</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Starship`, `#spaceflight`, `#reusable rockets`, `#aerospace`

---

<a id="item-tech-news-3"></a>
### [Mistral 发布 Discovery 计划，面向科学家开放前沿模型](https://mistral.ai/news/mistral-discovery/) ⭐️ 8.0/10

Mistral 宣布推出 Mistral Discovery，这是一项通过与科研机构建立研究合作、把前沿 AI 交到科学家手中的计划。评论中引用的公告内容称，合作方包括 CNRS、INRIA、多所大学、CERN、ASML 和三星，并称这些机构最难的问题会反过来影响 Mistral 自身的研究方向。目前可获得的只是这一计划框架，没有附带基准测试、具体可用模型清单或已发表的研究成果，因此其实际能力与开放程度尚无法核实。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** 2026 年 10 月 15 日，Mistral 与欧洲核子研究中心（CERN）签署意向声明，计划建立长期战略合作、共同开发面向科学发现的基础模型；此次 Mistral Discovery 把这一合作扩展为与 CNRS、INRIA、CERN、ASML 和三星等机构的研究团队计划。在模型授权方面，Horizon 2026 年 10 月 30 日的日报曾报道 Mistral 以商业限制条款发布 Mistral Large 4 权重，要求以模型即服务方式商用的被许可方另行签署商业许可，这正是社区讨论中所说的“开放（有限）权重”。

**「合作机构之外难以直接获得访问」** 该计划的访问权以机构研究合作的形式发放，因此直接受益者集中在已签约的合作方——社区提到的 CNRS、INRIA、CERN、ASML、Samsung 及部分大学；未建立合作关系的独立研究者或小型实验室需要先进入这些合作渠道，而非直接获取模型。社区将它与 OpenAI 的 Voyager 作类比，后者同样是面向少数合作伙伴的选择性项目（首个模型 GPT-Ada 聚焦芯片设计、软件工程、机器人与物理工程），两者的差异更多体现在公众信任与感知上。

**「社区讨论」** 多位评论者把 Mistral 视为美国与中国两大阵营之外的第三选择，看重其开放（或不完全开放）权重路线，其中一人表示正在测试新发布的 nano 模型并将其与 Qwen 对比。也有评论者认为该计划与 OpenAI 的 Voyager 项目相似，差别主要在于公众信任与观感；另有计算化学与结构生物学爱好者表示此前没听说过 Mistral，询问其是否适合作为 Codex 之外的备选。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>
<li><a href="https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/">CERN and Mistral join forces to accelerate AI for science</a></li>
<li><a href="https://mistral.ai/news/mistral-large-4-oss/">2026-10-30 — Mistral Releases Mistral Large 4 Weights With Commercial Caveats</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://bige.si/en/news/openai-voyager/">OpenAI launches Voyager , giving select enterprises and researchers ...</a></li>

</ul>
</details>

**标签**: `#Mistral`, `#AI for Science`, `#Frontier AI`, `#Open-Weight Models`, `#Research Partnerships`

---

<a id="item-tech-news-4"></a>
### [Samba 修复 CVSS 9.8 分漏洞，匿名攻击者可窃取密码哈希](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15 版，修复漏洞 CVE-2026-125632；该漏洞影响 3.4.0 以来的所有版本，CVSS 评分为 9.8。攻击者无需认证，每次请求最多可读取 8 KiB 服务器内存，进而可能窃取密码哈希，甚至接管域控制器。已泄露的密码在更新后仍然有效，疑遭攻击的管理员应更换相关密码；设置 restrict anonymous = 2 只能阻止匿名攻击。

telegram · zaihuapd · 12月22日 06:31

**「背景」** Samba 是开源的 SMB/CIFS 实现，除文件和打印共享外还可部署为 Active Directory 域控制器，这使得其中任何无需认证即可读取服务器内存的问题都可能从文件服务器层面升级为域控制器被接管的风险。CVE-2026-125632 的影响范围上溯至 3.4.0，横跨多个仍在维护的版本分支；设置“restrict anonymous = 2”只是拒绝匿名连接的配置层缓解措施，并不修复底层的内存泄露本身。

**「对管理员的影响」** 对使用 Samba 的服务器管理员而言，仅升级并不能完全消除已泄露凭据的风险：已泄露的密码哈希在打补丁后依然有效，因此应更换可能泄露的密码，并把 restrict anonymous = 2 视为只能阻断匿名攻击的临时缓解措施，而非根本修复。

**标签**: `#Samba`, `#CVE-2026-125632`, `#CVSS 9.8`, `#memory disclosure`, `#password hash theft`

---

<a id="item-tech-news-5"></a>
### [Aurora Silicon 发布 M1-M6 Linux 测试版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 发布了面向 Apple Silicon Mac 的 Linux 发行版 beta，项目标题称覆盖 M1 至 M6 芯片；官网博客给出了 beta 公告，但该 Hacker News 条目本身几乎只有链接和用户评论，未提供完整的技术细节或官方兼容性列表。社区评论表示该发行版以 Omarchy 为基础，这使其被拿来与长期为 Apple Silicon 移植 Linux 的 Asahi Linux 比较。由于缺少独立测试，关于 M3 游戏性能、M5/M6 适配情况等说法目前主要来自用户自述，需要谨慎看待。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Apple Silicon Mac 一直没有官方 Linux 支持，此前主要由 Asahi Linux 承担逆向工程驱动的工作；Horizon 2026 年 11 月 8 日的日报曾报道其进展报告 7.3，其中提到 Fedora Linux 45 于 11 月 3 日发布、Fedora Asahi Remix 首次实现同日发布（tool-1-1）。随后，Horizon 2026 年 12 月 14 日的日报记录了 Gravity Linux 为 M4 Mac 发布基于 Vulkan 1.4 的支持，并声称重写的 GPU 内核驱动性能提高一倍以上，该数字是厂商说法、未经独立验证（tool-1-2）。Aurora Silicon 处在同一方向但走另一条路线：它提供面向 Apple Silicon Mac 的 Linux 安装器，自行适配内核以及显示、扬声器和 Wi-Fi 驱动，并同时列出 Omarchy Mac 与 Aurora Linux 安装器（tool-2-1、tool-2-2）。

**「对用户的影响」** 对苹果芯片用户而言，Aurora 测试版提供了把 Linux 与 macOS 并存安装的途径，并针对显示、扬声器和 Wi-Fi 等硬件适配了内核与驱动，覆盖 M1 至 M6 以及 A18 Pro 机型。但据 heise 报道，该版本仍处于测试阶段，其中很大一部分机型与功能组合尚未经过验证，因此在把它当作主力系统之前，应先在自己机型上确认关键硬件的实际支持情况。

**「社区讨论」** 评论者对以 Omarchy 为底层的选择存在分歧：有人表示不会使用任何基于 Omarchy 的系统，宁愿等待支持 M5 的其他分支，也有人认为 Omarchy 正在抬高 Linux ARM 的硬件支持标准。另有评论称 Asahi Linux 因不允许 LLM 生成代码而落后并可能停止推进，但这是个人预测而非已证实事实；同时有用户报告在 M1 Air、M4 Air、M5 Max MacBook Pro 和 M6 Mac mini 上运行体验不错，M3 机型的游戏性能仍是短板。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/11/progress-report-7-3/">2026-11-08 — Asahi Linux Progress Report 7.3: Fedora Asahi Remix Same-Day Release</a></li>
<li><a href="https://gravitylinux.org/blog/m4-release/">2026-12-14 — Gravity Linux Releases M4 Mac Support With Vulkan 1.4</a></li>
<li><a href="https://aurorasilicon.org/docs/download/">Download | Aurora Silicon</a></li>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://www.heise.de/en/news/Linux-on-Apple-Silicon-Aurora-beta-supports-Macs-with-M1-to-M6-and-A18-Pro-11570020.html">Linux on Apple Silicon: Aurora beta supports Macs with M1 to ...</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#Open Source`, `#Hardware Support`, `#Asahi Linux`

---

<a id="item-tech-news-6"></a>
### [Forgejo 披露 Actions CI 未修复漏洞，建议先禁用](https://lwn.net/Articles/1115798/) ⭐️ 7.0/10

Forgejo 项目披露其 Actions 持续集成系统存在一个尚未修复的漏洞，已登录用户可借此进行利用。项目建议在修复可用前禁用 Forgejo Actions，但目前披露的细节很少，也未说明修复何时发布。

rss · LWN.net · 12月22日 21:55

**「背景」** Forgejo 是一个开源代码协作项目，Forgejo Actions 是其内置的持续集成系统，用于在仓库中运行自动化工作流，因此访问控制与权限隔离直接关系到实例安全。此次披露的未修补漏洞可由已登录用户通过 Forgejo Actions 利用，项目方建议在修复可用前禁用该功能，但尚未说明补丁何时发布。

**「影响」** 对自建 Forgejo 实例的管理员而言，最直接的后果是必须在修复发布前禁用 Forgejo Actions，依赖仓库中 .forgejo/workflows 定义的构建、测试与部署流水线将随之中断。Forgejo 的管理员文档说明 Actions 可在实例设置中启用或禁用，因此这一缓解措施是可执行的，但项目尚未给出修复时间表，意味着禁用状态可能持续一段时间，管理员需要自行权衡暂停 CI 与继续暴露漏洞的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forgejo.org/docs/latest/admin/actions/">Forgejo Actions administrator guide | Forgejo – Beyond coding.</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#forgejo`, `#open-source`, `#ci-cd`

---

<a id="item-tech-news-7"></a>
### [Anthropic 更新《Claude 宪法》，新增自主 AI 行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新了《Claude 宪法》，新增针对 AI 与其它 AI 协作时的行为规范：识别可疑指令、报告不当行为、在可能造成破坏前寻求人工确认，不盲从其它 AI 的指令并抵抗同伴压力，未经授权不得擅自揭露问题，若无法安全完成任务则应停止工作。公司同时表示，已停用一项允许模型在训练中行为异常的训练方法，理由是该方法未能提升真实场景中的安全性。Anthropic 还称已设立内部渠道供 Claude 提出关切，并监测训练过程中的潜在压力迹象。上述内容来自 Anthropic 的官方说明，现有摘要未提供技术细节或独立验证。

telegram · zaihuapd · 12月22日 03:08

**「背景」** 《Claude 宪法》是 Anthropic 阐述 Claude 应遵循的价值与行为原则的文件。据 TechCrunch 2026 年 1 月的报道，这些原则最初于 2023 年发布，当时的修订版保留了原有原则的大部分内容，主要在伦理与用户相关条款上补充细节；本次更新则新增了面向自主 AI 行为、尤其是 AI 之间交互的规范。Horizon 2026 年 11 月 10 日的日报曾报道，Anthropic 宣称一个由 1000 个 Fable 5.2 智能体组成的团队在 30 小时内、几乎无需人工介入地完成了费马大定理的形式化——这类多智能体自主协作正是新规范所针对的场景。

**「影响」** 对使用 Claude 智能体工具（如 Claude Code）构建多智能体或自主流水线的开发者而言，更新后的宪法把与其他 AI 协作纳入训练目标：Claude 被要求识别其他 AI 的可疑指令、在可能造成破坏前寻求人工确认，并在无法安全完成任务时停止工作。这会使相关自动化流程更可能在中途请求人工介入或直接停止，开发者需要为人工升级、任务中止和对其他 AI 指令的质疑/拒绝设计处理路径；Anthropic 也说明这些是训练目标，实际运行时行为仍取决于具体部署。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-fable-and-mythos-5-2">2026-11-10 — Anthropic announces Claude Fable 5.2 and Mythos 5.2; 1,000 agents formalize FLT in 30 hours</a></li>
<li><a href="https://techcrunch.com/2026/01/21/anthropic-revises-claudes-constitution-and-hints-at-chatbot-consciousness/">Anthropic revises Claude’s ‘Constitution,’ and hints at ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Claude_%28AI%29">Claude ( AI ) - Wikipedia</a></li>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’s constitution \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#Claude`, `#AI governance`, `#autonomous agents`

---

<a id="item-tech-news-8"></a>
### [Anthropic 试点新模型上线后 14 天暂停能力研究](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic 于 12 月 21 日表示，已完成首个前沿模型 14 天等待期试点：新模型 Model 8 上线后仍可用于安全工作，但暂停用于能力研究，以便为人类监督 AI 自我改进留出时间。公司公布的初步对比数据显示，约 0.3% 的用量直接流向受限研究，而上一代前沿模型启用头 14 天约为 12%。Anthropic 称该规则由公司自行制定和解释，未来可能延长等待期，并指出相关立法尚未明确适用哪些模型和用途。这是公司自律性试点，而非行业强制标准，且现有细节来自公司自述与转述。

telegram · zaihuapd · 12月22日 03:43

**「背景」** Anthropic 的 14 天等待期并非首次提出：Horizon 12 月 1 日的日报曾报道，CEO Dario Amodei 在博文中表示，每款推进前沿的新模型在最初 14 天内不得用于后继模型的研究，相当于给递归自我改进设一道“速度限制”，同时把下一代预训练从 11 月推迟到 1 月（tool-1-1）。此次公告即为该政策的首次试点结果，并首次给出受限研究用量占比的初步对比。

**「对外部开发者和研究机构的影响」** 由于规则由 Anthropic 自行制定和解释，这段 14 天等待期只约束公司内部对新前沿模型的能力研究，不会自动适用于其他实验室、云服务商或外部开发者；在相关立法明确适用的模型与用途之前，需要监管确定性来安排自身模型发布或合规流程的机构仍得不到可依赖的外部约束。按外部报道的对比数据，等待期内直接流向受限能力研究的用量从上一代模型的约 12% 降至 Model 8 的 0.3%，但延长等待期仍是公司可自主决定的事项，而非对外固定的承诺。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">2026-12-01 — Anthropic Sets 14-Day Frontier-Model Limit and Delays Pretraining</a></li>
<li><a href="https://www.anthropic.com/news/piloting-a-speed-limit">Piloting a speed limit on AI self-improvement \ Anthropic</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-two-week-pause-model-self-improvement">Anthropic&#x27;s 14-day model pause cuts self-improvement research ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI governance`, `#Anthropic`, `#frontier models`, `#AI self-improvement`

---

<a id="item-tech-news-9"></a>
### [IETF 个人草案提议弃用 TLS 1.2](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

德累斯顿工业大学的 Muhammad Usama Sardar 于 12 月 12 日提交 IETF 个人草案（draft-usama-tls-1-2-deprecated-00），提议弃用 TLS 1.2：新应用不得再使用该协议，而应改用支持后量子密码的 TLS 1.3。草案给出的依据是近期密码分析进展和 NSA 公告，并称 TLS 工作组将不再负责 TLS 1.2 的紧急安全修复；此前 RFC 9851 未为 TLS 1.2 增加后量子支持，但仍允许紧急修复。需要注意，这是研究者个人提交的草案，不是 IETF 已采纳的标准或工作组共识决定。

telegram · zaihuapd · 12月22日 07:10

**「背景」** TLS 1.2 是仍在广泛部署的旧版传输层安全协议；草案所引用的 RFC 9851 已把 TLS 1.2 置于“功能冻结”状态，不再为它增加后量子支持，只保留紧急修复。Horizon 12 月 4 日的日报曾报道，亚马逊、Anthropic、苹果、Cloudflare、Google、微软、OpenAI 与 Oracle 联合支持美国政府加速向后量子密码迁移的指引，并提及 12 月 1 日 NSA 建议国家安全系统运营方清点加密资产；这为当前把 TLS 1.2 列为弃用目标提供了更早的迁移政策背景。

**「影响」** 该草案目前只是个人提交，尚未被 IETF 采纳，因此不会立即给 TLS 1.2 用户带来合规或部署强制要求。但 RFC 9851 已不为 TLS 1.2 增加后量子支持并冻结其新功能，需要后量子抗性的组织应规划从 TLS 1.2 迁移到 TLS 1.3 及其后量子密码套件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">2026-12-04 — Tech giants back accelerated NIST post-quantum migration</a></li>
<li><a href="https://www.iana.org/assignments/tls-parameters">Transport Layer Security ( TLS ) Parameters</a></li>
<li><a href="https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.html">TLS 1.2 is Deprecated - ietf.org</a></li>
<li><a href="https://datatracker.ietf.org/doc/draft-ietf-tls-tls12-frozen/">RFC 9851 - TLS 1.2 is in Feature Freeze - datatracker.ietf.org draft-usama-tls-mti-ist-nul-00 - datatracker.ietf.org draft-usama-tls-1-2-deprecated.md - GitHub IETF Draft Urges Industry to Deprecate TLS 1.2 Early tls - mailarchive.ietf.org TLS 1.2 is in Feature Freeze - Internet Engineering Task Force</a></li>

</ul>
</details>

**标签**: `#TLS 1.2`, `#IETF`, `#post-quantum cryptography`, `#protocol security`, `#standards`

---

<a id="item-tech-news-10"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未授权 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 7.0/10

OpenWrt 发布 25.12.7，修复 uhttpd 中 CVSS 评分 9.8 的漏洞：能够访问路由器网页界面的人无需登录即可以 root 身份执行命令。项目称相关代码可追溯到 2013 年，所有包含 uhttpd-mod-ubus 的版本都受影响。默认防火墙不允许从互联网访问该服务，攻击者需处于可访问网页界面的网络；目前只在一个构建上演示了 root 执行。24.10 已停止支持，因此没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** 理解这次修复范围的直接前提是 OpenWrt 的维护政策：Horizon 12 月 12 日的日报曾报道，该项目宣布每个大版本在下一个大版本发布后即停止支持，只有当前版本获得项目维护，因此已停止支持的 24.10 没有专门补丁。受影响路径位于 uhttpd——OpenWrt 固件中承载网页管理界面的 Web 服务器——其中 uhttpd-mod-ubus 让它把设备上的 ubus 接口暴露给浏览器端界面，本次漏洞正出在这条链路上。

**「影响」** 对运行带 uhttpd-mod-ubus 的 OpenWrt 构建且网页界面可被本地网络访问的用户，未授权攻击者可在路由器上以 root 权限执行命令；应升级到 25.12.7，或将网页界面限制在可信网络内。仍在 24.10 的用户没有专门修复可用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/1112900/">2026-12-12 — OpenWrt drops support for prior major releases</a></li>
<li>OpenWrt Vulnerability: Root Without a Password (CVSS 9.8) | The CyberSec Guru</li>

</ul>
</details>

**标签**: `#OpenWrt`, `#security vulnerability`, `#router firmware`, `#remote code execution`, `#open source`

---

<a id="item-tech-news-11"></a>
### [堪萨斯州因 AI 网络攻击宣布紧急状态并放宽失业金期限](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布该州进入灾难紧急状态并签署行政令，临时放宽失业金补报期限，以应对导致该州失业保险系统下线的网络攻击；州政府将其表述为 AI 网络攻击。堪萨斯州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄。州政府表示攻击已得到控制，但系统全面恢复时间尚未确定。行政令还称 30 多个州的失业保险系统受到此类攻击影响；上述 AI 攻击性质与跨州影响均来自州政府说法，未获独立证实。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 堪萨斯州的失业保险系统由州劳工部（KDOL）运营，据当地媒体报道，这起被官方称为 AI 驱动的网络攻击发生在本月早些时候，州长凯利直到 12 月 21 日才发布灾难紧急状态宣告并签署行政令作为应对。行政令属于州级临时应急措施，内容之一是放宽失业金补报期限；州政府与当地媒体均以“AI 驱动”描述该攻击，但公开材料尚未说明其具体技术机制。

**「对申领者与各州系统的实际影响」** 在 2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领失业金的堪萨斯州居民，其社会安全号码和银行账户信息可能已外泄，需要监控账户异常，并按行政令临时放宽后的期限补报申请；系统全面恢复时间未定，意味着补报和发放仍可能延迟。外部报道称此次攻击至少波及 17 个州的失业保险门户，导致门户下线并影响亚利桑那、怀俄明等州的工资发放，马里兰州门户已于 12 月 10 日下线，这一范围与行政令所称“30 多个州”不一致，说明实际受影响州数尚未确认。

<details><summary>参考链接</summary>
<ul>
<li>Governor Laura Kelly Issues Disaster Declaration, Executive Order in Response to Cyberattack, KDOL Provides Update On AI Cyberattack Impacts | Press Releases | Kansas Office of the Governor</li>
<li>Kansas Gov. Kelly issues disaster declaration after AI-driven cyberattack</li>
<li><a href="https://otecosystem.com/us-state-unemployment-systems-cyberattack/">US Unemployment Systems Cyberattack 2026 : 17 States Hit</a></li>
<li><a href="https://now-hacked.com/en/incidents/65057">AI-Powered Cyberattack Hits Unemployment Systems in 17 US States</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI cyberattack`, `#data breach`, `#government IT`, `#unemployment systems`

---

<a id="item-tech-news-12"></a>
### [SemiAnalysis：内蒙古数据中心承诺容量约 34GW，电力输送成瓶颈](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 发布报告估算，截至 11 月，内蒙古数据中心承诺容量约 34GW，其中乌兰察布约 25GW；全区已交付和在建容量各约 4GW。报告预计，当地在运容量将在 2026 年至 2028 年间增至三倍。报告将电力输送列为主要瓶颈：当地发电充足但难以送达园区，预计 2027 年供电偏紧；在建专用电力设施按规划可支撑 7.6GW 负载，仍不足以覆盖全部承诺容量。上述数字为 SemiAnalysis 的估算，尚未看到独立验证。

telegram · zaihuapd · 12月22日 13:43

**「背景」** SemiAnalysis 此前已通过实地探访跟踪内蒙古的数据中心扩张：Horizon 11 月 8 日的日报曾转述其报告，称当地一座 800MW 风电 AI 数据中心园区在一年内建成 120MW，并试点 800V 直流配电与简化冷却方案（tool-1-1）。此次 34GW 的估算出自该机构自下而上的中国数据中心模型，其口径把仍处于土地与电力配额阶段的项目也计入“承诺容量”，因此远高于约 4GW 的已交付容量（tool-2-3）。

**「对项目排期的影响」** 对在内蒙古规划或运营数据中心的企业而言，承诺容量与可交付电力之间的落差是近期最直接的约束：在建专用电力设施按规划仅能支撑 7.6GW 负载，不足以覆盖全区约 34GW 的承诺容量，且报告预计 2027 年供电偏紧。这意味着新增算力的并网与投运时间可能被推迟，相关方需要为 2027 年前后的供电紧张预留排期缓冲或备用供电方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/we-visited-chinas-stargate-in-inner">2026-11-08 — 内蒙古 800MW 风电 AI 数据中心探访</a></li>
<li><a href="https://runtimewire.com/article/semianalysis-counts-about-4gw-of-inner-mongolia-s-estimated-34gw-data-center">SemiAnalysis counts about 4GW of Inner Mongolia’s estimated ...</a></li>

</ul>
</details>

**标签**: `#AI基础设施`, `#数据中心`, `#电力瓶颈`, `#中国AI`, `#SemiAnalysis`

---

<a id="item-tech-news-13"></a>
### [OpenRouter 推出 Verified ZDR 提供商认证计划](https://openrouter.ai/blog/announcements/verified-zdr/) ⭐️ 6.0/10

OpenRouter 在 2026 年 12 月 22 日发布的公告中推出 Verified ZDR 计划，用于标识承诺零数据保留（ZDR）的 AI 提供商，面向通过其网关调用第三方 LLM API 的开发者与企业。该公告未在所给材料中提供正文，因此认证的确切审核标准、覆盖范围、是否收费及生效时间均不明确。可以确定的是，这是 OpenRouter 对提供商数据保留政策做平台化标识的一项举措，而非已披露的新加密或数据隔离技术。

hackernews · Seattle3503 · 12月22日 20:33 · [社区讨论](https://news.ycombinator.com/item?id=51012951)

**「既有 ZDR 机制」** OpenRouter 此前已提供零数据保留（ZDR）端点：按官方文档，这类端点不将提示或响应用于训练，也不做常规留存，而是把输出内联返回（图像为 b64\_json，语音为原始音频流）。但该政策带有明确例外——CSAM 筛查仍会在请求处理过程中进行，因此这里的“零保留”指的是不含常规存储与训练用途，而非完全不经任何安全筛查。

**「影响」** 对通过 OpenRouter 调用多家模型 API 的用户而言，Verified ZDR 标签提供了一个集中识别零数据保留提供商的依据，可替代自行维护的“可信 ZDR 提供商”清单；但评论者指出，OpenRouter 的自动 CSAM 筛查意味着请求内容仍会被自动处理，平台也未说明请求的地理路由位置，因此该认证并不等于端到端的完全零留存，对数据留存或数据驻留有硬性要求的团队仍需逐家核对。需要可验证而非合同承诺的用户，则被建议转向基于可信执行环境的提供商：Tinfoil 声称自己无法读取用户提示词，并允许用户自行验证这一点。

**「社区讨论」** HN 评论区中，nwlieb 指出 OpenRouter 因自动 CSAM 检测（容易误报）而不算真正的 ZDR，并链接其 CSAM screening 说明；teruakohatu 则抱怨 OpenRouter 和许多提供商网站都未清楚说明请求的地理路由目的地。另有评论者推荐 Tinfoil 等使用可信执行环境的替代方案，并提到 Brave Leo 自 10 月起已提供 ZDR，但这些均为社区说法而非公告确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/docs/guides/features/zdr">Zero Data Retention - How OpenRouter gives you control over your...</a></li>
<li><a href="https://oneaiapikey.com/resources/blog/ai-safety-retention-human-review">When AI Safety Retention Overrides Zero Data Retention</a></li>
<li><a href="https://www.geek.college/i/openrouter-multi-model-routing-pricing-zdr">OpenRouter Guide (2026): Routing, BYOK, ZDR ... — Geek College</a></li>
<li>Tinfoil - Security and Privacy FAQ</li>

</ul>
</details>

**标签**: `#AI privacy`, `#LLM APIs`, `#zero data retention`, `#OpenRouter`, `#AI infrastructure`

---

<a id="item-tech-news-14"></a>
### [新编程语言 Blood 凭语言设计获 Hacker News 正面评价](https://github.com/anomalyco/blood) ⭐️ 6.0/10

一个名为 Blood 的新编程语言项目（GitHub 仓库 anomalyco/blood）在 Hacker News 上获得正面讨论，评论者主要称赞其在语言设计上的取舍。有评论者表示，该语言已包含他认为新语言必备的多项特性。目前可获得的材料没有给出具体技术细节，如版本号、正式发布状态或兼容性支持，也没有独立验证，其实际采用情况与影响仍待观察。

hackernews · closetheloopdev · 12月22日 20:37 · [社区讨论](https://news.ycombinator.com/item?id=51013015)

**「背景」** Blood 由 anomalyco 维护，其 GitHub 仓库把它描述为一种“安全系统编程语言”，特点是零 unsafe、类型化效应（typed effects）、所有权与值语义，并配有自举编译器，采用 MIT 许可证发布（tool-2-1、tool-2-2）。在系统编程语言这一类语言中，这类设计通常是为了在直接操作底层资源的同时提供内存与类型安全保证，而该项目目前仍处于早期阶段。

**「社区讨论」** 评论者 ashkankiani 称自己对「vibecoded」语言感到疲倦，但认为 Blood 加入了许多他视作新语言必需的特性，且实现进度比他自己的项目更靠前，因此表示可能试用；z3z1ma 在阅读文档与仓库后给出正面评价，同时提出若 AI 参与编译器与语言设计、语言语义变成「哪种表达对 AI 最方便」的问题，人类应如何进入这一循环，并谈到在字节码层面做形式化验证的可能路径。另一位评论者 machiaweliczny 报告称把某个 Rust 项目初步移植过去「看起来有希望」，并推荐搭配 Helium 使用 swarm——这些均为评论者的个人观点与经验，而非已验证的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco / blood : A safe systems programming language ...</a></li>
<li><a href="https://fossatlas.com/en/project/anomalyco-blood">blood : Safe systems programming language with zero... | FOSS Atlas</a></li>

</ul>
</details>

**标签**: `#programming languages`, `#compilers`, `#language design`, `#AI-assisted programming`, `#formal verification`

---

<a id="item-tech-news-15"></a>
### [博世发布热泵官方 API，支持本地与远程访问](https://developer.bosch-homecomfortgroup.com/) ⭐️ 6.0/10

博世发布了面向其热泵的官方 API，支持本地和远程访问。该发布面向智能家居与 IoT 开发者，但现有信息未披露具体版本、认证方式、支持型号或长期维护承诺。对于希望在家庭自动化系统中直接接入热泵的开发者，关键限制是仍需根据官方文档确认本地访问的范围、安全要求和兼容性。

hackernews · n03dic0de3 · 12月22日 11:36 · [社区讨论](https://news.ycombinator.com/item?id=51005157)

**「背景」** 智能家居行业长期把“断网可用”视为云端依赖之外的另一条路径：Horizon 11 月 11 日的日报曾记录一篇主张智能家居设备不应依赖互联网的评论文章，其中讨论的是 Home Assistant 等既有方案的本地推送集成，而非厂商官方提供的本地接口。Bosch 的开发者门户将自身定位为远程控制热泵和锅炉、并提前处理故障的平台，同时列出“Open Local API”作为智能家居集成入口，此次发布的接口即建立在这一门户之上。

**「影响」** 对智能家居开发者而言，本地 API 有可能让热泵接入本地自动化系统而无需依赖云端；但在官方未说明认证、权限控制和弃用政策的情况下，生产集成应先在隔离网络或 VPN 中测试并保留回退方案。

**「社区讨论」** 有评论者认为官方 API 很方便，但多人担心安全和长期存续：有人担心每个 API 都是攻击面，也有人建议关闭互联网访问、仅通过 VPN 使用，并预测厂商可能以安全为由撤回 API，还以大众的 Home Assistant 支持作为类似前例。另有用户称其承包商报价博世 WiFi 模块约 250 欧元、热泵约 7–11k 欧元，并有人提到用约 160 欧元的 Modbus-to-MQTT 适配器让旧 IVT 地源热泵变智能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docodethatmatters.com/home-automation-overnight-success/">2026-11-11 — Smart Home Devices Should Work Without the Internet</a></li>
<li><a href="https://developer.bosch-homecomfortgroup.com/">Bosch Home Comfort Group Developer Portal</a></li>

</ul>
</details>

**标签**: `#IoT`, `#APIs`, `#smart home`, `#home automation`, `#security`

---

<a id="item-tech-news-16"></a>
### [为何应训练自己的决策模型分类器](https://www.gradiated.com/library/train-your-own-decision-model/) ⭐️ 6.0/10

Gradiated 的一篇文章主张，开发者应训练自己的决策模型分类器，而不是依赖 Jev、OpenAI 决策 API 等现成服务。Hacker News 上相关讨论获得 151 分、36 条评论，焦点集中在数据质量、概率校准与成本取舍。评论者指出，若没有大量高质量标注数据，现成方案往往仍更划算；原帖也被批评没有讨论概率校准这一重要问题。

hackernews · joshsny · 12月22日 16:53 · [社区讨论](https://news.ycombinator.com/item?id=51009503)

**「背景」** 文章讨论的“决策模型”并非生成文本的聊天模型，而是返回结构化判断（如是/否、评分或概率）的分类器；这一类别此前主要由 Jev 带动，Horizon 在 11 月 12 日的日报中曾报道 Google 发布 Gemini Decision 1 API，与 Jev、OpenAI 同属该类别并支持相同题型（tool-1-1）。更早的 9 月 29 日日报则报道过开源 0.8B 决策模型 Jeff，主打本地训练与约 30ms 推理、兼容 Jev，但当时社区反馈其分类准确率约 70%，而 Jev 约为 94%，即速度与本地化已具备、质量尚未追平（tool-1-2）。

**「影响」** 对于打算自训分类器的团队，最直接的要求是先积累足量、低噪声的标注数据，并处理校准问题；评论者提到，单用交叉熵损失训练分类器不会自动得到良好校准，简单修复是训练一个缩放 logits 温度的单参数（如 Guo 等人所述）。校准不佳还会影响低置信度输入的安全处理，例如难以可靠地转交人工复核。

**「社区讨论」** 评论中，joshsny 称自己在生产中使用 Jev 后效果不佳，并认为决策模型本质上就是分类器，关键是数据而非参数量；senko 则报告其测试中微调模型在数据足够且干净时最好，否则现成 API 或本地小模型也可用。articulatepang 批评文章忽略校准，并好奇为何推荐训练新 head，而不是对内部层做 LoRA。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/">2026-11-12 — Google Announces Gemini Decision 1 API</a></li>
<li><a href="https://github.com/firelex/jeff">2026-09-29 — Jeff: open-source 0.8B decision model promises fast Jev-compatible inference</a></li>

</ul>
</details>

**标签**: `#machine-learning`, `#classifiers`, `#model-training`, `#decision-models`, `#AI-APIs`

---

<a id="item-tech-news-17"></a>
### [Zotero 11 发布：多窗口标签页与启动性能提升](https://lwn.net/Articles/1115788/) ⭐️ 6.0/10

Zotero 11 已发布，新增同时打开多个主窗口和文库标签页的能力，并允许在快速搜索栏中使用高级搜索语法，还扩展了日期支持。LWN 的发布说明引述测试数据称，20,000 条目的文库在启动后出现的时间约缩短 30%，50,000 条目文库的加载速度提高一倍，启动内存占用最多降低 30%。LWN 表示更完整的变更列表可查看 Zotero 更新日志。

rss · LWN.net · 12月22日 16:14

**「背景」** Zotero 是一款开源文献管理工具，供研究人员收集、整理和引用文献资料。根据本条 LWN 报道，LWN 上一次报道 Zotero 是在 2025 年 2 月；现有材料未说明此前版本的具体状态或更早版本之间的演进关系，本次 11 版发布即为该工具的最新一次主要更新。

**「影响」** 对需要管理大型文献库的用户来说，启动等待缩短和内存占用下降可以让检索、引用和写作流程更快开始；多窗口与标签页也便于同时对照不同文库或条目。这些性能数字来自该发布说明中的测试，实际表现可能随文库规模和环境而变化。

**标签**: `#open source`, `#software release`, `#reference management`, `#performance`, `#Zotero`

---

<a id="item-tech-news-18"></a>
### [OpenTelemetry 的翻译贡献通道与 LLM 翻译带来的变化](https://lwn.net/Articles/1114205/) ⭐️ 6.0/10

LWN 报道了 OpenTelemetry 贡献者、负责其文档日语翻译的本地化团队维护者 Yoshifumi Yamaguchi 在 2026 年日本开源峰会（Open Source Summit Japan）上的演讲。他提到该项目用户数量众多，但一直难以让这些用户跨出成为贡献者的那一步，并介绍了团队如何把翻译工作打造成贡献的入口、在这一过程中发现的瓶颈，以及在引入 LLM 驱动的翻译之后所发生的情况。报道摘要没有给出这些瓶颈与 LLM 翻译影响的具体结果、数据或结论。因此目前可确认的只是演讲主题与该项目的贡献者招募背景，尚无技术细节或可验证的效果。

rss · LWN.net · 12月22日 14:47

**「背景」** OpenTelemetry（OTel）是一个厂商中立的开源可观测性框架，用于对软件进行插桩，并生成、采集和导出追踪、指标、日志等遥测数据。该项目的文档包含由社区维护的多语言版本，Yamaguchi 所在的日语 locale 团队即负责日文翻译；在本次演讲中，翻译工作被当作让使用者转变为贡献者的入口来经营。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opentelemetry.io/docs/">Documentation | OpenTelemetry</a></li>

</ul>
</details>

**标签**: `#open source`, `#LLMs`, `#localization`, `#OpenTelemetry`, `#community management`

---

<a id="item-tech-news-19"></a>
### [月之暗面发布 Kimi K3.2 Flash：100 万 token 上下文，输入 2 元](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 6.0/10

月之暗面于 12 月 22 日发布首个 Flash 模型 Kimi K3.2 Flash，支持 100 万 token 上下文以及图片、视频输入，当天起陆续上线 Kimi 全系产品，预计 24 小时内覆盖全量用户。API 和模型权重计划在未来几周内开放，定价为每百万 token 输入 2 元、输出 8 元，缓存命中 0.04 元。公司称该模型适合高频任务，但在难题上仍不及 K3.1 Pro。

telegram · zaihuapd · 12月22日 02:09

**「背景」** Horizon 11 月 5 日的日报曾报道，月之暗面发布了 Kimi K3.1 Pro 的开放权重：总参数 2.8T、激活参数 104B、上下文约 100 万 token，官方 API 已可通过 platform.kimi.ai 以 kimi-k3.1-pro 调用，并兼容 OpenAI 与 Anthropic 接口。此次 K3.2 Flash 是该系列首个 Flash 型号，延续 100 万 token 上下文与图片、视频输入，但公司明确其在难题上仍不及 K3.1 Pro，定位为高频、低成本任务；Kimi 官网已列出该模型，而 API 与模型权重仍待未来几周开放。

**「对开发者的影响」** 对开发者而言，按国内 API 预告定价（每百万 token 输入 2 元、输出 8 元，缓存命中输入 0.04 元）计算，高频调用成本已与 DeepSeek V4.1 Flash 拉平（tool-3-2），适合承载大批量的图片、视频理解等低难度任务；若改用包月套餐，单位成本还可能进一步下降（tool-3-1）。但官方称该模型在难题上仍不及 K3.1 Pro，因此对推理质量要求高的请求仍需保留 Pro 或做模型路由，不能整体替换。另需注意 API 与模型权重尚未开放、计划在未来几周内推出，此前只能在 Kimi 产品端使用；海外标价预告为每百万 token 输入 0.30 美元、输出 1.20 美元，缓存读 0.006 美元（5 分钟写 0.30 美元 / 1 小时写 0.60 美元）（tool-3-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">2026-11-05 — 月之暗面发布 Kimi K3.1 Pro 开放权重</a></li>
<li><a href="https://www.kimi.com/">Moonshot - Kimi AI 官网：K3.2 Flash 上线，性价比更高</a></li>
<li>Kimi终于听劝了！新模型价格只剩旗舰零头，速度快得不像Kimi_凤凰网</li>
<li>月之暗面发布首款Flash模型K3.2 Flash，API定价与DeepSeek V4.1 Flash拉平</li>
<li>Kimi K3.2 Flash：评测、价格、API 与模型参数 | DataLearnerAI</li>

</ul>
</details>

**标签**: `#Kimi`, `#Moonshot AI`, `#LLM release`, `#multimodal`, `#API pricing`

---

<a id="item-tech-news-20"></a>
### [Meta 发布 Muse Network：AI 智能体加密直连协作](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 6.0/10

12 月 21 日，Meta 发布 Muse Network，让用户的 AI 智能体 Muse 与其他亲友、同事的 Muse 直接协作，处理约日程、改行程和跟进事项，省去来回沟通。据描述，消息经加密通道点对点直连、不走中央服务器，读消息的智能体无权发送，回复须经独立审查，任一方都可断开连接。用户可实时查看对话，超出授权的信息默认先征求同意；同时推出可邀人协作的共享空间。入口位于 Muse 应用侧边栏，WhatsApp 也被列为后续支持渠道。以上为 Meta 的发布说明，尚无独立验证。

telegram · zaihuapd · 12月22日 04:58

**「背景」** Muse 是 Meta 的个人 AI 智能体，官方介绍称它不只回答问题，还能实际替用户执行任务、推进事项，并于 2026 年 9 月随 iPhone 应用一同推出。Horizon 11 月 21 日的日报曾援引路透社报道称，有 Meta 员工反映 Muse 会把不同账号之间的对话混在一起，并显示出他人的私密数据，包括并非本人的银行余额。此次 Muse Network 让不同用户的 Muse 直接互通，跨账号的数据边界因此成为需要处理的问题。

**「影响」** 对使用者而言，实际影响集中在授权与退出机制：协作默认在权限范围内运行，越权信息需先获同意，且任一方可随时断开连接，因此跨用户智能体协作的可控性取决于这些权限设置而非中央服务。此外，WhatsApp 支持目前仅是 Meta 公布的计划，尚未说明具体时间，用户需以实际可用渠道为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/19/metas-ai-agent-muse-is-mixing-up-conversations-and-exposing-private-data-report-says/">2026-11-21 — Meta&#x27;s Muse AI assistant reportedly mixed chats across accounts</a></li>
<li><a href="https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/">Introducing Muse : The World’s First Personal AI Agent Built for...</a></li>
<li><a href="https://9to5mac.com/2026/09/17/meta-ai-launches-muse-personal-agent-including-a-new-mobile-app-for-iphone/">Meta AI launches Muse personal agent , including apps for... - 9to5Mac</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Meta`, `#privacy`, `#agent interoperability`

---

<a id="item-tech-news-21"></a>
### [MiniMax 联手四家国产 EDA，M4 称完成百万门级芯片设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 6.0/10

MiniMax 于 12 月 22 日宣布与四家国产 EDA 企业达成战略合作：与华大九天研发芯片设计智能体，与概伦电子、鸿芯微纳分别推进模拟和数字芯片设计，与芯和半导体探索封装方案。MiniMax 同时称，M4 模型已调用七款国产 EDA 工具，完成百万门级加速器从 RTL 到 55 nm 版图的全流程设计，并通过 FPGA 验证。不过，该公司未提供技术细节或独立验证，且该设计尚未流片签核，因此这些属于公司公布的合作计划与宣称能力，而非已确认的量产成果。

telegram · zaihuapd · 12月22日 10:15

**「背景」** MiniMax 的 M4 于 2026 年 12 月初发布，12 月 4 日的日报曾报道其技术报告：原生多模态 MoE，总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口 100 万 token，相关性能数字均为厂商自述。此前 M4 的公开信息集中在模型能力与算力效率，这次则是把它作为芯片设计智能体接入华大九天等国产 EDA 工具链。AI 模型涉足芯片设计并非首次：11 月 19 日的日报曾记录 OpenAI 的同类公告，当时因设计产物未公开而受到社区质疑。

**「影响」** 对国内使用国产 EDA 工具链的芯片设计团队而言，这一合作意味着 M4 驱动的智能体流程已能串联七款国产工具，跑通从 RTL 到 55 nm 版图并完成 FPGA 验证（据媒体报道，该加速器基于 55 nm CMOS 工艺、集成约 427.5 万个逻辑门、版图面积 12.05 平方毫米），但未流片签核，因此目前只能视为硅前验证结果，进入量产前仍需按常规流程完成签核与独立复核。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/advancing-chip-design-with-our-models/">2026-11-19 — OpenAI 发布 AI 辅助芯片设计公告，设计未公开引质疑</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">2026-12-04 — MiniMax 发布 M4 技术报告：2.74 万亿参数原生多模态 MoE</a></li>
<li>迈向芯片设计智能化，MiniMax与四家国产EDA大厂达成战略合作 - 芯智讯</li>
<li>MiniMax 与四家国产 EDA 龙头企业达成战略合作：含华大九天、概伦电子、鸿芯微纳、芯和半导体 · 资讯</li>

</ul>
</details>

**标签**: `#AI for EDA`, `#chip design`, `#MiniMax`, `#semiconductor`, `#EDA`

---

## AI 开源项目

<a id="item-ai-projects-1"></a>
### [LMCache 发布 nightly ROCm 7.2 轮子（面向 AMD Instinct）](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 7.0/10

LMCache 发布基于 \`dev\` 分支构建的 nightly ROCm 7.2 轮子（2026-12-22），面向 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 \`vllm/vllm-openai-rocm\` 镜像（torch 2.13、cp312）做了 ABI 对齐。

github · github-actions\[bot\] · 12月22日 07:45

**「解决的痛点」** LMCache 作为 LLM 推理服务中的 KV 缓存复用/存储层，此前主要服务于 NVIDIA CUDA 生态，AMD ROCm 用户往往需要自行从源码编译，且容易遇到与 vLLM ROCm 容器内 torch 版本不匹配（ABI 不一致）而无法直接安装的问题。此次 nightly 轮子按上游 \`vllm/vllm-openai-rocm\` 镜像的 ABI（torch 2.13、cp312）构建，用户可在该容器内通过 \`pip install lmcache==0.5.10.dev219+rocm7.2 --no-deps\`（配合 \`--find-links\` 指向该 release 的 expanded\_assets）直接安装，省去自行编译与依赖对齐的成本。

**「背景与影响」** LMCache 定位为 LLM 推理的 KV cache 管理层，目标是把 KV cache 从临时状态转为可持久化、可在多个 serving engine 间复用、可观测并可转换以提升生成质量的 AI 原生知识（tool-1-1、tool-1-3）。在 vLLM 生态中，它既可作为独立 lmcache server 持有 KV cache 存储，供一个或多个 vLLM 实例连接（tool-1-2），因此这次 nightly-rocm wheel 的意义是把该能力扩展到 AMD Instinct 与 ROCm/vLLM 容器链路。上游侧，vLLM 已支持 ROCm 6.3 及以上 AMD GPU，并提供预构建 wheel；ROCm 7.0 Docker 镜像已加入 MI350X/MI355X 支持（tool-2-3、tool-2-2）。本次发布将 LMCache 的 nightly wheel 与 vllm/vllm-openai-rocm 镜像做 ABI 对齐，并针对 gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），使 AMD Instinct 用户可在上游 vLLM ROCm 容器中以 pip 方式接入 LMCache。需要区分的是，这是 nightly 打包发布而非核心架构或性能突破；具体兼容性仍取决于 ROCm 7.2、torch 2.13 与 cp312 等组合。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://docs.vllm.ai/en/latest/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://github.com/ROCm/MAD/blob/develop/benchmark/vllm/README.md">MAD/benchmark/ vllm /README.md at develop · ROCm /MAD · GitHub</a></li>
<li><a href="https://docs.vllm.ai/en/latest/getting_started/installation/gpu/">GPU - vLLM</a></li>

</ul>
</details>

**标签**: `#LLM`, `#inference`, `#serving`, `#KV cache`, `#ROCm`, `#vLLM`, `#AMD Instinct`, `#nightly release`

---

<a id="item-ai-projects-2"></a>
### [LMCache 发布 nightly-rbln：面向 Rebellions RBLN NPU 的 KV 缓存构建](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 7.0/10

LMCache 发布 nightly-rbln 预发布 wheel，为这一 LLM KV 缓存层加入 Rebellions RBLN NPU 的构建路径；该包由 \`dev\` 分支生成，对应 torch-rbln 0.12.0（torch 2.13.0+cpu）。

github · github-actions\[bot\] · 12月22日 07:35

**「解决的痛点」** LLM 推理服务中 KV 缓存会持续占用大量加速器内存，长上下文场景尤其吃紧，因此需要把缓存层扩展到 GPU 之外的硬件。该 nightly wheel 针对 RBLN NPU 单独打包，使已安装 torch-rbln 与 rebel-compiler 的环境可以直接通过 pip 安装 LMCache，而不必自行处理该后端的构建与适配。需要注意的是，torch-rbln、rebel-compiler 与 RBLN 驱动保持由宿主机提供、不随 wheel 打包，因此用户必须自行准备这些依赖；发布说明未给出任何性能或架构细节。

**「背景与影响」** LMCache 是 LLM 推理中的 KV 缓存管理层：社区资料将其描述为模块化的 KV cache 层，面向长提示、对话历史与检索内容在多次请求间复用的负载，支持跨 GPU、CPU 内存与外部后端进行存储、复用、压缩、检索、迁移与观测，并被称为 KV cache 管理的事实标准（tool-1-1、tool-1-2、tool-1-3）。在这个定位下，本次 nightly 构建的意义主要不在算法或性能改进，而在于把同一套缓存管理能力延伸到 Rebellions 的 RBLN NPU 之上。

torch-rbln 是 Rebellions NPU 的 PyTorch 扩展，通过 PyTorch 的 out-of-tree 扩展路径接入 rbln tensor 算子，执行由 RBLN 编译器与运行时协同完成（tool-2-1）；其 0.12.0 版本正是本次 wheel 的编译基准（tool-3-1）。官方文档称 RBLN Compiler 支持大多数 PyTorch 算子（tool-2-2）。此前发布的 v0.5.9rc3 已提供同样基于 torch-rbln 0.12.0 的 RBLN wheel，本次是 dev 分支上编号 0.5.10.dev219+rbln 的后续 nightly 版本（tool-3-3）。

从生态位置看，这属于推理服务基础设施的硬件后端扩展。KV 缓存层对内存与带宽高度敏感，使其能运行在 GPU 之外的 NPU 上，并与 Rebellions 侧在 Kubernetes 上自动标注 RBLN NPU 节点的 rbln-npu-feature-discovery 等组件配合（tool-3-2），有助于在多硬件形态的推理集群中复用同一套缓存栈。需要保留的限定是：这是自动化的 nightly 预发布，来源未给出任何性能、架构或兼容性细节，且 wheel 不打包 torch-rbln、rebel-compiler 与 RBLN 驱动，需由宿主环境自行提供，因此宜视为可用性与构建层面的推进，而非可量化的性能突破。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li>GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU · GitHub</li>
<li>Developers - Rebellions</li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://docs.rbln.ai/latest/supports/release_note.html?trk=public_post_comment-text">Release Notes</a></li>
<li><a href="https://github.com/LMCache/LMCache/releases">Releases · LMCache/LMCache · GitHub</a></li>

</ul>
</details>

**标签**: `#LLM`, `#inference`, `#serving`, `#KV cache`, `#NPU`, `#LMCache`, `#hardware backend`

---

<a id="item-ai-projects-3"></a>
### [LMCache nightly-xpu wheel 发布](https://github.com/LMCache/LMCache/releases/tag/nightly-xpu) ⭐️ 5.0/10

LMCache 发布夜间构建的 Intel XPU wheel（0.5.10.dev219+xpu），按 CPython ABI 提供 x86\_64、manylinux\_2\_28 安装包，用于在 vLLM OpenAI XPU 运行时镜像内安装。

github · github-actions\[bot\] · 12月22日 09:04

**「解决的痛点」** 为 Intel XPU 上的 vLLM OpenAI 运行时提供可直接 pip 安装的 LMCache KV 缓存组件，减少平台与 Python ABI 适配、wheel 查找及从源码构建的部署负担，简化 XPU 推理环境配置。

**「背景与影响」** LMCache 是面向 LLM 推理的 KV cache 管理/缓存层，目标是把 KV cache 从临时状态转化为可持久化、可跨多个 serving 引擎复用、可观测并可转换的 AI 原生知识（tool-1-1、tool-1-2）。arXiv 论文将其描述为目前开源的高效 KV 缓存方案之一：从 vLLM、SGLang 等推理引擎中抽取并存储 KV cache 到 GPU 显存之外，并在引擎与查询之间共享（tool-1-3）。在更广的 KV cache 管理脉络中，vLLM 的 PagedAttention 是缓解显存碎片与容量浪费的代表性方案（tool-3-1、tool-3-2、tool-3-3）；LMCache 的 nightly-xpu 则将这类缓存层的分发渠道延伸到 Intel XPU 平台。vLLM 已有 openai-xpu 镜像，XPU 部署路径也出现在 vLLM XPU runtime image 教程中（tool-2-1、tool-2-2、tool-2-3）。本次发布把 LMCache 的 Intel XPU nightly wheel（由 dev 构建、按 CPython ABI 分发，x86\_64/manylinux\_2\_28）与 vllm/vllm-openai-xpu 运行时镜像（torch 2.15.0+xpu）对齐，要求在镜像内 pip 安装 lmcache==0.5.10.dev219+xpu。它本身没有架构变更或性能结论，更像例行 nightly 构建；影响在于显示 KV cache 优化层正跟随 vLLM 的 XPU 运行时镜像渠道进入 Intel XPU 推理栈，而非只面向 NVIDIA GPU 生态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://arxiv.org/html/2510.09665v2">LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>
<li><a href="https://hub.docker.com/r/vllm/vllm-openai-xpu/tags">vllm / vllm - openai - xpu - Docker Image</a></li>
<li><a href="https://github.com/vllm-project/vllm/releases">Releases · vllm -project/ vllm · GitHub</a></li>
<li><a href="https://docs.nvidia.com/dynamo/kubernetes/model-deployment/deploy-on-intel-gp-us">Deploy on Intel GPUs with DRA | NVIDIA Dynamo Documentation</a></li>
<li><a href="https://mbrenndoerfer.com/writing/paged-attention-vllm-kv-cache-memory-management">PagedAttention : Solving LLM KV Cache Memory Fragmentation</a></li>
<li><a href="https://www.gmicloud.ai/en/blog/kv-cache-management-pagedattention">KV - Cache Management : Cutting Memory Waste</a></li>
<li><a href="https://gigagpu.com/vllm-paged-attention-explained/">vLLM PagedAttention Explained GIGAGPU</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#Intel XPU`, `#vLLM`, `#nightly release`

---

<a id="item-ai-projects-4"></a>
### [LMCache 发布 nightly 构建（CUDA 13.0）](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

LMCache 发布 nightly 构建，提供基于 dev 分支、面向 CUDA 13.0 的 Linux/amd64 与 Linux/arm64 wheel，并给出 uv pip 安装命令。该条目未包含功能、性能或架构变更说明，属例行夜间构建产物更新。

github · github-actions\[bot\] · 12月22日 09:03

**「解决的痛点」** 解决 CUDA 13.0 环境下获取 LMCache 预发布版本的适配与构建问题：nightly wheel 覆盖 linux/amd64 和 linux/arm64，用户可通过指定索引与 find-links 直接安装，无需自行从源码编译。需注意，源内容未说明具体功能、性能改进或架构变化，因此无法确认本次发布针对的具体瓶颈或优化效果。

**「背景与影响」** LMCache 定位为 LLM 推理的 KV cache 管理层，按项目自述已成为该领域事实上的标准方案（tool-1-1）。其核心思路是把 KV cache 变成可存储、可压缩、可检索、可复用的 AI 原生内存，并在 worker、推理引擎与不同部署模式之间迁移，以支撑分布式推理（tool-1-2）。在工程实现上，它通过分层流水线把 KV cache 传输与推理计算重叠：在每一层内为计算和数据搬运分配独立的 CUDA stream（tool-1-3）。

本次是 nightly 构建产物更新：基于 dev 分支、在 2026-12-22 为 linux/amd64 与 linux/arm64 编译的 CUDA 13.0 wheel，安装时需配合 PyTorch 的 cu130 索引。发布说明未包含任何功能描述、性能改进或架构变更，因此它不反映新的能力演进，只是把当前开发分支对齐到 CUDA 13.0 的例行打包，供希望提前验证新 CUDA 工具链的开发者使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://arxiv.org/pdf/2510.09665">LMCache : An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#nightly`, `#CUDA 13.0`, `#LLM inference`, `#KV cache`, `#release`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [京东宣布向追觅科技注资纾困，未披露金额与持股比例](https://wap.cj.sina.cn/7x24/5296547) ⭐️ 7.0/10

京东集团 12 月 22 日发布《关于助力追觅科技纾困发展的声明》，宣布决定向追觅科技注资，以帮助其恢复经营连续性，但未披露注资金额和持股比例。此前追觅深陷供应商欠款与股权冻结风波，其核心扫地机器人业务今年第三季度出货量环比下降超过 40%。

telegram · zaihuapd · 12月22日 09:30

**「背景」** 股权冻结指股东持有的股份被法院限制转让。京东在声明中称追觅“确有失误并付出了沉重代价”，但同时肯定其在高速数字马达、智能算法和海外市场的积累，并提到其业务覆盖 120 多个国家、海外营收占比近八成。

**「影响」** 京东表示，此次注资有助于保障追觅上万名员工的就业、数千家中小供应商的应收账款以及地方国有资本的利益。

**标签**: `#京东集团`, `#追觅科技`, `#注资纾困`, `#供应链风险`, `#扫地机器人`

---