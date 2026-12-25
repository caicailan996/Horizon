---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 66 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [上游 anacron 自 2025 年 12 月起被植入后门](#item-tech-news-1) ⭐️ 8.0/10
2. [Arm Hackintosh 用上 AMD RDNA3 自定义 Metal 驱动](#item-tech-news-2) ⭐️ 8.0/10
3. [荷兰法院令 Meta 停售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10
4. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-4) ⭐️ 7.0/10
5. [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作](#item-tech-news-5) ⭐️ 7.0/10
6. [Rust 1.101.0 发布：支持函数级优化注解与 SyncView](#item-tech-news-6) ⭐️ 6.0/10
7. [Claude Code 项目间可互发消息](#item-tech-news-7) ⭐️ 6.0/10
8. [OpenAI 在 ChatGPT 与 Codex 推出声音生成](#item-tech-news-8) ⭐️ 6.0/10

**AI 开源项目**
1. [LMCache 发布 nightly-rocm 构建：面向 AMD Instinct 的 ROCm 7.2 wheel](#item-ai-projects-1) ⭐️ 6.0/10

**财经新闻**
1. [美国宣布将中美釜山贸易协议再延长六个月至 2027 年 7 月](#item-finance-news-1) ⭐️ 8.0/10
2. [路透社：追觅搁置 2027 年赴港 IPO 计划，转向京东寻求纾困](#item-finance-news-2) ⭐️ 7.0/10

**推特新闻**
1. [宝玉推荐 MiniMax 常驻智能体 Bunny 的 Harness 经验总结](#item-twitter-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

OSS-security 邮件列表报告称，上游 anacron 自 2025 年 12 月起被植入后门，受影响版本为 2.3-46 至 2.3-53。社区评论称，Debian 稳定版 trixie 所带的 2.3-43 不受影响，但 Ubuntu 26.10 和 Kali 曾发布受影响版本，且 Ubuntu 26.10 桌面版默认安装 anacron。有评论者还提醒，按 4096 字节在 /tmp 中查找可疑文件的做法可能漏检，因为 anacron 处理文件后会追加邮件头，使文件大小发生变化。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 Linux 上用于在机器并非持续运行的情况下补跑周期性任务的工具。据 OSS-security 邮件列表的报告，上游代码中的后门存在于 2.3-46 至 2.3-53 版本；Debian 稳定版 trixie 使用的 2.3-43 早于该范围，而 Ubuntu 26.10 和 Kali 等发行版打包了受影响版本。

**「影响与处置」** 运行 anacron 2.3-46 至 2.3-53 的主机（评论指出 Ubuntu 26.10、Kali Linux 以及 Debian testing/sid 可能包含受影响版本，而 Debian stable 的 trixie 为 2.3-43）应视为可能暴露于本地权限提升风险，优先核对软件包版本并评估是否曾执行恶意载荷。评论还指出，事后仅按 4096 字节搜索 /tmp 可能漏检，因为 anacron 会为相关文件添加邮件头，使其大小约为 4300 字节。

**「社区讨论」** 评论中，eikenberry 质疑为何要为一款老而稳定的软件合并如此大的改动，认为其没有实际价值，并担心审查只是走过场；ckwalsh 则追问攻击者需要何种机器访问权限才能利用后门。shmulc 报告称，在虚拟机中用无害载荷测试时，anacron 会追加邮件头，使文件约为 4300 字节，因此建议用 grep 在 /tmp/anacron-\* 中查找特定 Message-ID，同时提醒文件可能已被删除。

**标签**: `#security`, `#supply-chain`, `#open-source`, `#linux`, `#backdoor`

---

<a id="item-tech-news-2"></a>
### [Arm Hackintosh 用上 AMD RDNA3 自定义 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了一次在 Thelio Astra 硬件上搭建 Arm Hackintosh 的实践，并为该系统编写了面向 AMD RDNA3 GPU 的自定义 Metal 驱动。这使非苹果 Arm 硬件驱动 AMD RDNA3 显卡成为可能，关键工作在于自行实现 Metal 驱动，而非依赖现成支持。不过，现有材料未提供驱动版本、性能数据、兼容性范围或发行计划，应将其视为技术实践记录，而非普通用户可直接安装的成品。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** 这一 Arm Hackintosh 建立在已有的移植工作之上：Geerling 的 macos-on-ampere 项目以把 macOS 27 带到 Raspberry Pi 5 的 Project Malum 为基础，并由面向 AMD 显卡的 Windfall Metal 驱动负责绘制桌面和处理应用的 GPU 工作。相关记录还显示，他正与 Pectin 和 Project Malum 的维护者合作，为 Xcode 和 iPhone 模拟器补充支持。

**「影响」** 对希望用非苹果 Arm 硬件搭配 AMD GPU 运行 macOS 的开发者而言，这个项目提供了驱动层可行性的参考；但在代码、安装步骤和兼容性清单公开前，它仍难以直接复用。

**「社区讨论」** 在 Hacker News 讨论中，steelbrain 指出 Metal 没有面向 GPU 驱动作者的公开规范，并建议用其 metal2vulkan 一致性测试套件检验该驱动；georgeburdell 则持相反观点，认为苹果硬件本身最好，问题出在操作系统。orthogonal\_cube 表示原以为 M1 和放弃 Intel 支持会终结 Hackintosh，如今仍有可行路径，但成本可能更高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://github.com/geerlingguy/macos-on-ampere">GitHub - geerlingguy/macos-on-ampere: macOS on Ampere Arm ...</a></li>

</ul>
</details>

**标签**: `#Hackintosh`, `#Arm`, `#Metal`, `#AMD RDNA3`, `#GPU drivers`

---

<a id="item-tech-news-3"></a>
### [荷兰法院令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

路透社报道，荷兰一家法院已命令 Meta 停止在荷兰销售带摄像头的智能眼镜，理由涉及旁观者的隐私担忧。该命令针对荷兰市场，但报道未说明具体执行方式，也未说明 Meta 是否回应或上诉。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「案件程序与当事方」** 该禁令是阿姆斯特丹地区法院在 kort geding（荷兰简易临时救济程序）中作出的，原告为 Offlimits、The Firewall 和消费者协会 Consumentenbond，被告为 Meta 及眼镜制造商 Luxottica。法院公告提到，本案由针对这两家公司的两起诉讼组成。

**「影响」** 若 Meta 遵守命令，荷兰消费者将无法通过当地销售渠道购买该产品；已有设备能否继续使用，以及跨境购买将如何处理，报道均未说明。

**「社区讨论」** 评论者争论禁令是否合理且可执行：有人引用法官意见称，旁观者将不得不分辨普通眼镜与 Meta 眼镜并查看指示灯；也有人认为公共场所长期存在商店摄像头和手机拍摄，单凭佩戴方式禁售眼镜的理由不足。另有评论者指出，荷兰法律已禁止秘密拍摄他人，并可能附带民事责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rechtspraak.nl/organisatie-en-contact/organisatie/rechtbanken/rechtbank-amsterdam/nieuws/2027/12/verkoop-meta-bril-in-nederland-verboden">Verkoop Meta-bril in Nederland verboden | Rechtspraak</a></li>
<li><a href="https://www.rechtspraak.nl/binaries/_rts_1792757115878/content/assets/wamca/2026/stichting-offlimits-en-stichting-firewall-tegen-meta-en-luxottica.pdf">Stichting Offlimits en Stichting Firewall tegen Meta en Luxottica</a></li>
<li><a href="https://www.thefirewall.eu/artikelen/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct">Offlimits en The Firewall winnen kort geding: rechter ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#smart glasses`, `#Meta`, `#technology law`, `#surveillance`

---

<a id="item-tech-news-4"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

黄仁勋表示，英伟达今后将成为一家前沿 AI 模型公司，这意味着它可能从主要芯片供应商扩展到与 OpenAI、Anthropic 等客户同场竞争。现有材料只有标题和社区评论，未给出具体模型、发布时间、投入规模或商业模式细节。评论中引用的表态还提到，在部分终端用途存在疑问时，英伟达可能从出售芯片转向“出租”产品，并称在存在疑问的环节保留对整个供应链技术的所有权。上述内容尚属高管表态或转述，不能视为已交付的能力。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** Horizon 12 月 12 日的日报曾报道，黄仁勋在 12 月 10 日美国众议院闭门听证会上表示，英伟达计划对交付给部分海外云服务商的 AI 芯片保留所有权并定期检查，以防硬件被转运至中国；该报道指出这只是表态而非已确认的出货政策，也未说明涉及哪些客户、国家或芯片型号。此次他把“在整个供应链中保留技术所有权”的说法延伸到更广的商业策略——对存在终端用途疑问的芯片“只租不卖”，并同时宣布英伟达将成为前沿 AI 模型公司。

**「影响」** 对依赖英伟达芯片开发模型的 OpenAI、Anthropic 等客户而言，英伟达转向前沿模型开发会使其从供应商变成直接竞争者，可能促使这些客户加快自研芯片以降低依赖。Sify 的报道指出，相关客户已在推进自研芯片，其中 Anthropic 聘请了曾领导谷歌 TPU 开发的芯片专家。

**「社区讨论」** 评论者对此看法分化：有人赞赏英伟达借芯片追踪与监管需求推动硬件订阅模式，也有人担心它进入模型层后会与 OpenAI、Anthropic 等现有客户竞争，而后者可能自研 GPU 或 ASIC。另有观点认为，机器人等场景出于延迟、安全和连续性考虑会偏好工厂本地推理，而吸引到能训练前沿模型的人才及相应理念认同，才是英伟达面临的主要障碍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/us-lawmakers-grill-nvidia-ceo-classified-intelligence-briefing-2026-12-10/">2026-12-12 — Nvidia to retain ownership of some overseas AI chips to curb smuggling</a></li>
<li>Coopetition: Why’s NVIDIA Building AI Models to Compete With Customers It Sells Chips To? - Sify</li>
<li>Nvidia Targets Frontier AI Models, Raising Stakes for OpenAI and Anthropic</li>

</ul>
</details>

**标签**: `#Nvidia`, `#frontier AI models`, `#AI industry competition`, `#hardware-as-a-service`, `#AI strategy`

---

<a id="item-tech-news-5"></a>
### [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167&amp;amp;signature=MaeB1Lm*NsHIONrjx0odosrgFnXSCctkWTL68FPNWgX2w*ZB6aSSiBAEoshe8fzK-BGJpYN90u2r3bWixE25RqcUQiHplk2peY3hsnK6*pIZ7USzto7ei6sFSIaDIsH4&amp;amp;new=1&amp;amp;poc_token=HN3ELGujhgsgIcDa4snq06FfJnSwH8w_cgv5Ho_c) ⭐️ 7.0/10

12 月 24 日，腾讯 Hy 团队发布并开源 Hy4.1 flash 模型，重点提升办公、前端开发和电脑操作能力，腾讯还称其为迄今性价比最高的混元模型。该模型总参数为 2200 亿，每个 token 仅激活 120 亿，支持图文输入和 100 万 token 上下文；腾讯称其 OSWorld 2.1 任务成功率达到 74.9%，较 Hy4 flash 提升 6.8 个百分点，定价与 Hy4 flash 持平。旗舰 Hy4 同步更新，减少过度思考、更省 token，价格不变。上述性能与性价比表述来自腾讯发布信息，未获独立验证。

telegram · zaihuapd · 12月24日 07:34

**「背景」** 腾讯混元此前已推出 Hy4 flash。Horizon 在 11 月 17 日的日报中记录，它是一个总参数约 224B、激活参数 12B 的 MoE 模型，支持 1M token 上下文，并公布了 API 定价；11 月 26 日的日报又记录腾讯通过 GGUF 量化权重开源了该模型。此次发布的 Hy4.1 flash 是这一 flash 产品线的后继版本，官方表示其定价与 Hy4 flash 持平。

**「影响」** 开源权重使开发者可在自有环境评估和部署该模型，但 2200 亿总参数意味着仍需按实际硬件条件核算显存与推理成本；现有 API 用户方面，Hy4.1 flash 与旗舰 Hy4 的定价均未变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/5yBbf-ctYziM5r0i6Y17lA">2026-11-17 — 腾讯混元发布 Hy4 flash：224B MoE、1M 上下文并大幅降价</a></li>
<li><a href="https://mp.weixin.qq.com/s/o0xxShVQX6g2UllrrEv1WQ">2026-11-26 — 腾讯开源 Hy4 flash GGUF 量化权重，最小版可在 64 GB Mac mini 运行</a></li>

</ul>
</details>

**标签**: `#open-source models`, `#LLMs`, `#multimodal AI`, `#computer-use agents`, `#Tencent Hunyuan`

---

<a id="item-tech-news-6"></a>
### [Rust 1.101.0 发布：支持函数级优化注解与 SyncView](https://lwn.net/Articles/1116414/) ⭐️ 6.0/10

Rust 项目发布了 1.101.0 版本。该版本新增一类注解，可将编译器优化设置细化到单个函数；并新增标准库中的 \`SyncView\` 包装类型，用于持有发送给多个线程的数据，但只有在只剩一个引用时才能读取。此外，Cargo 现在通过 Git 命令行工具拉取远程仓库，因此会遵循用户的全局 Git 配置。

rss · LWN.net · 12月24日 16:03

**「背景」** Horizon 11 月 13 日的日报曾报道 Rust 1.100.0 发布，该版本稳定了 never 类型（\`\!\`）和 Allocator API 的核心部分，并让 Cargo 默认对未使用的依赖发出警告；本次 1.101.0 是其后紧接着的常规版本更新。按函数粒度调整编译优化的能力源自 RFC 2412 提出的 \`\#\[optimize\]\` 属性，该提案的出发点正是当时 rustc 只有少量作用于整个 crate 的全局优化选项。

**「对开发者的影响」** 函数级优化注解让开发者无需改动整个 crate 的构建设置，就能为特定函数单独调整优化；\`SyncView\` 为并发场景提供了“确认独引用后才读取”的封装。Cargo 改用 Git 命令行拉取仓库后，用户全局 Git 配置（如代理或凭据相关设置）将直接影响依赖的获取行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/">2026-11-13 — Rust 1.100 stabilizes never type, allocators, Cargo dependency checks</a></li>
<li><a href="https://rust-lang.github.io/rfcs/2412-optimize-attr.html">2412 - optimize -attr - The Rust RFC Book</a></li>

</ul>
</details>

**标签**: `#Rust`, `#programming languages`, `#compiler optimization`, `#concurrency`, `#Cargo`

---

<a id="item-tech-news-7"></a>
### [Claude Code 项目间可互发消息](http://weixin.sogou.com/weixin?type=2&amp;query=%E6%96%B0%E6%99%BA%E5%85%83+Claude%20Code%E9%A1%B9%E7%9B%AE%E8%83%BD%E4%BA%92%E5%8F%91%E6%B6%88%E6%81%AF%E4%BA%86%EF%BC%9A%E4%BD%A0%E9%97%AE%E4%B8%80%E5%8F%A5%EF%BC%8C%E5%AE%83%E8%B7%91%E5%8E%BB%E8%A6%81%E7%AD%94%E6%A1%88) ⭐️ 6.0/10

Claude Code 的 Projects 现在支持跨项目互发消息：用户可在当前项目中让 Claude 向另一个项目提问，再由 Claude 把答案带回原对话。该功能适用于网页版 claude.ai/code、桌面端和移动端的 Projects，终端版不包含在内；首次向另一个项目发消息时需要用户授权。据新智元编译的 @ClaudeDevs 官方帖子，Pro、Max 和 Ultra 套餐可用；官方演示以“网站上线”项目向“月刊”项目查询发布日期为例。上述机制与套餐信息来自官方帖子和演示，具体限制仍缺少独立验证。

rss · 新智元 · 12月24日 11:16

**「背景：项目间的上下文隔离」** Claude Code 的 Projects 是网页版 claude.ai/code 以及桌面、手机应用中的项目工作区；每个项目各自维护独立的上下文，因此在此之前，用户若想用另一个项目里的信息，只能自己切换到那个项目、提问后再把答案带回来。据 Anthropic 官方页面和相关报道，新加入的项目间消息功能目前仍处于 beta 阶段，面向 Pro、Max 和 Ultra 订阅用户开放，且首次向另一个项目发消息时需要用户先授权。

**「影响与使用注意」** 对已订阅 Pro、Max 或 Ultra 套餐、并在网页版（claude.ai/code）、桌面应用或手机应用中使用 Projects 的用户，可以把跨项目的上下文查询交给 Claude 代为完成，不必再手动切换项目、复制粘贴答案；但终端版本没有 Projects，因此这项能力不适用于 CLI 工作流。首次向另一个项目发消息时需要用户授权，这构成一次性的确认步骤；另据 Claude Code 官方文档，终端场景中的跨会话消息由 agent teams 单独提供，与本条所述的 Projects 互发消息不是同一功能。

<details><summary>参考链接</summary>
<ul>
<li>Projects can now message each other | Claude by Anthropic</li>
<li>Claude now saves you the trouble of playing messenger between projects - Digital Trends</li>
<li>Claude Code Projects Can Now Message Each Other</li>
<li>Run agents in parallel - Claude Code Docs</li>

</ul>
</details>

**标签**: `#Claude Code`, `#AI coding agents`, `#multi-agent systems`, `#Anthropic`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [OpenAI 在 ChatGPT 与 Codex 推出声音生成](https://deploymentsafety.openai.com/sound) ⭐️ 6.0/10

OpenAI 为 ChatGPT 和 Codex 推出声音生成功能，面向 Go 及以上付费方案用户开放。用户可按文字描述生成音效、环境声、器乐和语音，该功能由新训练的模型驱动，但不支持编辑已有录音。OpenAI 表示，系统在生成前后各进行一次审查，并为音频嵌入谷歌 DeepMind 的 SynthID 水印。OpenAI 还称，自残和性内容类别的综合拦截率最低，分别为 96.3% 和 96.6%。

telegram · zaihuapd · 12月24日 04:16

**「背景：SynthID 音频水印」** SynthID 是谷歌 DeepMind 推出的数字水印技术，可在不干扰内容正常使用的情况下标记 AI 生成内容。据 Horizon 2026 年 10 月 8 日日报，谷歌已向全球用户开放 SynthID Detector，允许上传图像、视频或音频检测水印，并称 OpenAI 已支持该技术；此次 OpenAI 将 SynthID 用于其新推出的音频生成功能。

**「影响与注意事项」** 对创作者而言，Go 及以上付费方案的 ChatGPT 和 Codex 用户现在可直接生成高保真立体声音效、环境声、器乐和语音，用于视频、动画、游戏等项目；但该功能不支持编辑已有音频录音，需要修改原始素材的流程仍须借助其他工具。生成的音频带有 SynthID 水印，可通过 OpenAI 的验证工具核验来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/synth-id-ai-content/">2026-10-08 — Google Opens SynthID Detector Worldwide</a></li>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex - OpenAI Help Center</a></li>
<li><a href="https://deploymentsafety.openai.com/sound">Sound System Card - OpenAI Deployment Safety Hub</a></li>
<li><a href="https://openai.com/research/verify/">Verify OpenAI-generated content</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#生成式音频`, `#产品发布`, `#AI 安全`, `#水印`

---

## AI 开源项目

<a id="item-ai-projects-1"></a>
### [LMCache 发布 nightly-rocm 构建：面向 AMD Instinct 的 ROCm 7.2 wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

LMCache 发布 nightly-rocm 包：该包是从 dev 分支构建的 ROCm 7.2 预编译 wheel，面向 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 vllm/vllm-openai-rocm 镜像的 ABI 对齐（torch 2.13、cp312）。

github · github-actions\[bot\] · 12月24日 07:44

**「解决的痛点」** 在 AMD 平台上使用 LMCache 时，此前缺少与上游 vLLM ROCm 容器依赖相匹配的预编译轮子，用户需自行从源码构建，并处理 torch 版本、Python ABI 与 GPU 架构（gfx942/gfx950）不一致的问题。该 nightly 版本提供了 ABI 对齐的 wheel，可直接通过 pip（--no-deps，配合该 release 的 expanded\_assets 作为 find-links）装入上游 vLLM ROCm 容器，免去重新编译与环境适配环节。

**「背景与影响」** LMCache 是面向 LLM 推理的 KV Cache 层，提供缓存压缩（KV Cache Compression、CacheGen）等能力，并常与 vLLM 配合部署。本次 nightly-rocm 属于从 \`dev\` 分支切出的每夜构建，并非架构级更新；其价值在于把该缓存层扩展到 AMD Instinct 平台（gfx942 对应 MI300X/MI325X，gfx950 对应 MI350X/MI355X），并让 wheel 与上游 \`vllm/vllm-openai-rocm\` 镜像的 torch 2.13 / cp312 环境保持 ABI 对齐，从而可直接装入官方容器使用。

从发布节奏看，LMCache 此前已提供对应 v0.5.9rc2 的 ROCm 7.2 wheel，同样面向 gfx942/gfx950 且做了 ABI 匹配，并随对应版本附带 GPU code object 与集成项（tool-1-1、tool-1-2）；官方安装文档也给出选择 vLLM 版本、LMCache 发布渠道与原生运行时的兼容性指引（tool-1-3）。因此 nightly 渠道更像是一个与上游镜像同步验证新依赖组合的入口：对需要在 AMD GPU 上跑 vLLM 并希望使用 KV 缓存优化的团队，这类打包与 ABI 对齐工作决定了优化能否顺利落地，但夜间构建本身应视为试验性通道而非稳定版本承诺。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://starstruk.ai/repository/LMCache/LMCache">LMCache by LMCache 10k+ | Starstruk | Python</a></li>
<li><a href="https://github.com/LMCache/LMCache/releases">Releases · LMCache / LMCache · GitHub</a></li>
<li><a href="https://docs.lmcache.ai/getting_started/installation.html">Installation | LMCache</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD Instinct`, `#vLLM`, `#nightly build`, `#AI infrastructure`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国宣布将中美釜山贸易协议再延长六个月至 2027 年 7 月](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 8.0/10

美国财政部长贝森特 12 月 23 日宣布，美中已同意将原定 2027 年 1 月到期的釜山贸易协议再延长六个月，至 2027 年 7 月 10 日，继续维持较低关税并放宽稀土等出口限制。中方暂未证实这一延期；美方称此举可避免对经济造成不必要的干扰。

telegram · zaihuapd · 12月24日 01:32

**「背景」** 釜山协议源于 2025 年 10 月 30 日特朗普与习近平的会晤，中方当时同意暂缓执行当年 10 月 9 日宣布的稀土出口管制，为期一年。据联合早报报道，该协议今年 9 月已延期至 2027 年 1 月，此次为再次延长。

<details><summary>参考链接</summary>
<ul>
<li>One Year After Busan: Has China Kept Its Rare Earth Promises? | CSIS</li>
<li>Trump-Xi Meeting: US and China Agree to Tariff, Rare Earth Concessions</li>

</ul>
</details>

**标签**: `#US-China trade`, `#tariffs`, `#rare earths`, `#trade policy`, `#export controls`

---

<a id="item-finance-news-2"></a>
### [路透社：追觅搁置 2027 年赴港 IPO 计划，转向京东寻求纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

路透社援引约 20 名知情人士报道，追觅已搁置原定于 2027 年进行的赴港 IPO 计划（此前一轮估值约 700 亿元）。报道称，在地方政府基金审批收紧后，该公司关联的 29 只基金中经地方政府参投的 23 只、累计承诺出资约 142 亿元的资金受阻，其员工人数在四个月内从约 2.3 万人降至 1.3 万人，最终转向京东寻求纾困。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅原本以扫地机器人业务起家，后借助地方政府设立的产业引导基金加速扩张。路透社称，其旗下投资平台 Sky Factory 关联的 29 只基金中，有 23 只获地方政府参投，累计承诺出资 142 亿元，投向 80 余家初创企业。

**「影响」** 据联合早报援引追觅声明报道，追觅的经营困境牵涉上万名员工的生计和数千家供应商的回款，其中绝大多数供应商是中小企业；追觅曾获多地国有资本投资，能否恢复经营也关系到相关地方政府。

<details><summary>参考链接</summary>
<ul>
<li>路透社：从 142 亿元国资承诺到京东纾困，追觅扩张梦碎 - 禁闻网</li>
<li>Exclusive-How China’s Dreame went from $2 billion in state pledges to bailout - Regional Media News</li>
<li><a href="https://www.zaokanbao.com/news/china/202612/2487745.html">下午察：京东出手相助， 追 觅 能缓过来吗？_ 联合早报网</a></li>

</ul>
</details>

**标签**: `#追觅 \(Dreame\)`, `#地方政府基金/国资`, `#IPO`, `#裁员`, `#京东纾困`

---

## 推特新闻

<a id="item-twitter-news-1"></a>
### [宝玉推荐 MiniMax 常驻智能体 Bunny 的 Harness 经验总结](https://x.com/dotey/status/2136185308425142331) ⭐️ 8.0/10

宝玉在推文中推荐了一篇关于 Agent Harness 的 MiniMax 技术文章，称其内容扎实、信息密度高，并建议与 Anthropic 的《Building always-on agents》对照阅读。两篇文章都讨论“全天候在线”的智能体：Anthropic 侧重通用组件，MiniMax 则分享常驻 AI 工作管家 Bunny 的产品实测经验。

宝玉由此提出一个背景判断：到 2026 年，他已经不再使用 IDE，新的麻烦变成项目多、会话多，来回切换很消耗注意力；因此 2027 年的新挑战是如何节省注意力。他认为，一个能帮上忙的管家式智能体需要做到四点。

一是“一直在线，但不一直烧钱”。模型并不持续运行；没有任务时，模型完全休眠，不消耗 Token，常驻的是数据库中的收件箱与发件箱。微信、飞书指令、定时任务和后台交卷先进入收件箱排队，再按需唤醒管家处理一轮。Bunny 还为发件箱设置三级通知门槛：内部返工静默处理，日常进展只留在桌面，只有高危审批、路线分叉、成品验收才主动找人；汇报控制在 450 字以内、先给结论，用户打字时简报会自动顺延。

二是“记得住你说过的话”。Anthropic 在外部维护笔记文件，并让智能体回顾旧会话“做梦”整理记忆；Bunny 则取消“新建对话”按钮，让一条对话连续使用数月。其经验包括：上下文用到六成时就在后台压缩交接，总成本还可节省 23%；压缩时机对记忆影响很小，关键是压缩后能否查回原话，关闭原文检索得分会明显下降。Bunny 因此永久留存聊天原文，并加入按项目分开的“规矩账本”，使跨周期记忆测试准确率从 51.5% 提升到 78.8%。

三是“够聪明”。Bunny 避免多层转包造成需求失真，用代码规定只派一层，并由程序把用户原话、约束和项目简报原样拼入任务；旗舰模型主要承担理解意图、排优先级和验收，消耗约占全链路 10%。文章也指出，如果只有一件急事且人就在屏幕前，直接开普通会话更划算；同时铺开三条以上工作线或准备离开电脑时，管家才更合适。

四是“靠得住”。MiniMax 重点防止“假交卷”，把“跑完”和“合格”拆成两步：先用本地程序检查目标文件是否存在、有无占位符，再由管家或独立只读验收员对照用户原话检查硬盘上的真实文件，不合格就静默退回重做；额度剩余不足 20% 时，后台巡检会自动停止。Anthropic 则强调无人值守时的权限边界，例如把密钥放在外部代理层、由分类器拦截高风险操作，需要人工拍板时保存会话并发送审批卡片。

文章最后总结称，模型越强，外围越不需要替它操心推理；真正该投入的是模型无法代劳的部分，也就是人与智能体如何配合。

twitter · 宝玉 · 12月24日 19:40

**「背景」** 这条帖子是宝玉（@dotey）对一篇 MiniMax 技术文章的推荐和拆解。该文总结 MiniMax 团队打造常驻 AI 工作管家 Bunny 的实战经验，宝玉建议把它与 Anthropic 的《Building always-on agents》对照阅读：Anthropic 侧重讲通用组件，MiniMax 则给出产品实测中的具体数字。

其背景是智能体从单次对话走向“全天候在线”后，难点越来越多落在 Agent Harness 上：如何在不持续燃烧 Token 的前提下保持随时可唤醒，如何在长周期里压缩和找回记忆，如何把任务派给子智能体又避免需求失真，以及如何用程序而非模型自觉来守住权限与验收底线。帖子用四个小节概括了 Bunny 在这些问题上的做法。MiniMax Code 的开源仓库也把 Bunny 协调服务与 session、queue、compaction、memory 等服务并列列为 harness 组件，可作为这条线索的旁证。

需要注意，现有摘录并未呈现完整线程，帖子下方也没有可用的社区评论；因此关于该文的讨论只能以现有文本为限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/minimax-code">GitHub - MiniMax -AI/ minimax -code: MiniMax Code: Delivering...</a></li>

</ul>
</details>

**标签**: `#agents`, `#LLM`, `#agent-harness`, `#MiniMax`, `#Anthropic`, `#memory`, `#context-compaction`, `#always-on-agents`, `#twitter`

---