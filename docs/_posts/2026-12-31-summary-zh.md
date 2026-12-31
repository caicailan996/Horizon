---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 71 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [开源工具借 UEFI 解锁 RTX 40 系屏蔽核心](#item-tech-news-1) ⭐️ 8.0/10
2. [NIST 加密迁移页面引发后量子时间表讨论](#item-tech-news-2) ⭐️ 7.0/10
3. [Ladybird 推出 Windows 平台 alpha 构建](#item-tech-news-3) ⭐️ 7.0/10
4. [USB-C 充电兼容性与协商问题梳理](#item-tech-news-4) ⭐️ 7.0/10
5. [节假日网站关停清单引发安全讨论](#item-tech-news-5) ⭐️ 7.0/10
6. [报告称 glibc 存在潜伏 26 年的本地提权漏洞](#item-tech-news-6) ⭐️ 7.0/10
7. [阿里发布 Qwen-Audio-4 系列，称 TTS 两项榜单第一](#item-tech-news-7) ⭐️ 7.0/10
8. [LLM 工作原理可视化指南](#item-tech-news-8) ⭐️ 6.0/10
9. [《纽约时报》称 SpaceX 用 Anthropic AI 训练 Grok](#item-tech-news-9) ⭐️ 6.0/10
10. [LWN 评论文档管理系统 Paperless-ngx](#item-tech-news-10) ⭐️ 6.0/10
11. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-11) ⭐️ 6.0/10
12. [小米发布 Xiaomi-Robotics-2 具身模型](#item-tech-news-12) ⭐️ 6.0/10
13. [谷歌应用代码现新按钮：Gemini Live 或可实时操控前台应用](#item-tech-news-13) ⭐️ 6.0/10
14. [L2 组合驾驶辅助首个强制性国标 2027 年实施](#item-tech-news-14) ⭐️ 6.0/10
15. [希腊 1 月 1 日起实施欧盟首个 15 岁以下社交媒体禁令](#item-tech-news-15) ⭐️ 6.0/10

**AI 开源项目**
1. [LMCache v0.6.0：统一 gRPC 传输，扩展直连存储与硬件支持](#item-ai-projects-1) ⭐️ 8.0/10
2. [LMCache v0.6.0-rocm：面向 AMD Instinct 的 ROCm 7.2 预编译 wheel](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache v0.6.0-xpu：面向 Intel XPU/SYCL 的 KV 缓存组件预编译包](#item-ai-projects-3) ⭐️ 6.0/10
4. [LMCache v0.6.0 ROCm/PyTorch 2.10 专用构建版本发布](#item-ai-projects-4) ⭐️ 6.0/10
5. [LMCache v0.6.0 发布 RBLN NPU 专用轮子](#item-ai-projects-5) ⭐️ 6.0/10
6. [LMCache 发布 ROCm 7.2 Nightly 轮子包，面向 AMD Instinct](#item-ai-projects-6) ⭐️ 5.0/10
7. [LMCache 发布面向 Rebellions RBLN NPU 的每夜构建 wheel](#item-ai-projects-7) ⭐️ 5.0/10

**财经新闻**
1. [市场监管总局发布外卖平台补贴规范十条](#item-finance-news-1) ⭐️ 8.0/10
2. [甲骨文据报已安排向博通借款至多 157 亿美元采购 OpenAI 定制芯片](#item-finance-news-2) ⭐️ 7.0/10
3. [工信部、市场监管总局赴比亚迪、赛力斯等企业督导优化供应商账期](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [开源工具借 UEFI 解锁 RTX 40 系屏蔽核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

开源项目 nv-uefi-unlocker 声称，可在不刷写 VBIOS、不改硬件的情况下，于 UEFI 阶段修改临时寄存器，唤醒 RTX 40 系显卡中被软屏蔽的计算单元，断电后恢复原厂状态。社区实测报告称，RTX 4050 移动版核心数增加 20% 至 3072 个、跑分提升 13%，RTX 4080 可解锁至追平 4080 Super，RTX 4090 核心数增至 16896 个。不过该工具无法绕过物理熔断，显存规格保持不变，使用时还需调整安全启动设置，目前仅建议硬核玩家尝鲜。

telegram · zaihuapd · 12月31日 00:00

**「背景」** Horizon 10 月 25 日的日报曾报道开源工具 gpu-unlock：它借助固件层漏洞、无需直接修改驱动即可提升 RTX 3000 系显卡的 FP/BF16 指令发射速率，但社区测试者提醒部分显卡需要把功耗上限提高到 450W 并加强散热，已超出原装散热器的设计范围。据 Tom&\#x27;s Hardware 报道，本次的 nv-uefi-unlocker 此前也曾用于解除部分 N 卡上 AI 运算的半速限制，如今则尝试在 UEFI 阶段恢复被屏蔽的计算单元；而 Horizon 11 月 12 日日报记录的 A100 矿卡解锁走的是电压毛刺绕过物理熔断的硬件改动路线，与这种可随时撤销的软件切换不同。

**「实际影响」** 希望尝试的玩家必须先调整安全启动设置，并且不能期待解锁后获得更高级型号的全部规格，因为显存规格不变且物理熔断无法绕过。现有性能数据来自社区实测，仍缺广泛独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX ... | Tom &#x27; s Hardware</a></li>
<li><a href="https://blog.kate.land/posts/using-voltage-glitching-to-unlock-the-a100/">2026-11-12 — Voltage Glitching Unlocks Disabled A100 GPU on Mining Card</a></li>
<li><a href="https://github.com/Zagitta/gpu-unlock">2026-10-25 — GPU-unlock tool boosts FP/BF16 issue rates on Nvidia 3000 cards via firmware exploit</a></li>

</ul>
</details>

**标签**: `#GPU modding`, `#NVIDIA RTX 40`, `#UEFI`, `#open-source tool`, `#hardware hacking`

---

<a id="item-tech-news-2"></a>
### [NIST 加密迁移页面引发后量子时间表讨论](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

该条目收录的是 NIST“加密算法迁移”项目页面，但未附带页面正文；Hacker News 讨论主要围绕评论者对该页面时间表的解读。评论者 eterм 称，与上个月相比，唯一值得注意的变化是出现了更激进、要求完全迁移到后量子密码的时间表，而不只是切换到更大的曲线。AnotherGoodName 引用页面文字称，2028 年 12 月 31 日之后 RSA 以及 P-384 及以上曲线的椭圆曲线密码将被弃用，并质疑这一期限过长。由于这些具体期限来自评论者转述，仍需以 NIST 原文为准。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 据 12 月 6 日的 Horizon 日报，NIST 在 12 月 3 日表示将很快发布修订后的时间表，以加速淘汰易受量子攻击的现行加密标准，但当时未给出发布日期或具体期限；12 月 4 日的 Horizon 日报则报道，亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文联合表态支持美国政府推动加速向后量子密码迁移的指导。此次引发讨论的 NIST 密码算法迁移页面为这些更激进的时间安排提供了具体日期，评论者据此引用其中关于 RSA 与椭圆曲线密码（如 P-384 及以上曲线）在 2028 年 12 月 31 日之后被弃用的表述，并争论这样的期限是否足够紧迫。

**「影响」** 若评论者转述的期限成立，使用 RSA 或 ECC 的组织需要把“迁移到更大曲线”和“完全转向后量子算法”列为两个不同阶段；仅把 ECC 升级到 P-384/521 不能满足后者的时间要求。

**「社区讨论」** 评论者对该时间表是否足够紧迫存在明显分歧：Chance-Device 猜测 NIST 可能在酝酿更严重的事情，并推测 2027 年上半年会出现针对 DH 的现实攻击；AnotherGoodName 认为 2028 年弃用节点在变化如此快的领域里太长；layer8 则把 2032 年期限解读为主要针对量子威胁，并认为这暗示并未预期 AI 会导致 RSA/EC P-384/521 被攻破。eterм 还推测 NIST 可能在 1 月中旬、假期结束后发布更具体的消息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">2026-12-06 — NIST to accelerate retirement of quantum-vulnerable encryption standards</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">2026-12-04 — Tech giants back accelerated NIST post-quantum migration</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cryptographic transitions`, `#RSA/ECC`, `#security engineering`

---

<a id="item-tech-news-3"></a>
### [Ladybird 推出 Windows 平台 alpha 构建](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 已发布 Windows 平台的 alpha 构建，Windows 用户现在可以试用这款从零开发的独立浏览器引擎。该版本仍处于早期测试阶段，现有材料未披露具体的兼容性要求或功能范围。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是从零编写的独立浏览器引擎，并非基于 Chromium、Gecko 或 WebKit 的分支。2026 年 11 月 24 日的日报曾报道它进入首个公开 alpha，当时材料未说明支持平台；此次发布的 Windows alpha 表明，该项目已将这一早期版本带到了 Windows。

**「影响与注意事项」** Windows 用户和开发者现在可以安装 Ladybird 的 alpha 构建并进行评估，但项目在 GitHub 上明确标注其为 alpha 软件，部分网站可能无法正常工作，浏览器也可能崩溃；遇到这些问题时可在浏览器内提交破损网站报告。因此它目前更适合作为兼容性测试和早期反馈渠道，而不宜作为日常主力浏览器依赖。

**「社区讨论」** 有评论者认为 Ladybird 是首个适合嵌入的非 Chromium 引擎，并看好其用于 Electron/Tauri 类项目；也有用户在 macOS 上报告，重 canvas 站点和 Wasm 乐器比 Chrome 略慢，但认为从零开发的进展令人印象深刻。另有用户测得空白启动约 112MB、打开五六个重站点约 1.5GB 且关闭后内存迅速回落，同时有人批评其在 Linux 上自带旧版 fontconfig 等库，建议改为声明最低版本依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/alpha/">2026-11-24 — Ladybird browser engine enters alpha</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**标签**: `#browsers`, `#web-engines`, `#open-source`, `#Ladybird`, `#Windows`

---

<a id="item-tech-news-4"></a>
### [USB-C 充电兼容性与协商问题梳理](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇题为《Down the USB-C rabbit hole》的技术文章探讨了 USB-C 充电的复杂性与互操作性问题。随附的 Hacker News 讨论中，读者报告了不合规设备、线缆能力诊断工具以及多口充电器重新协商端口等实际经历。讨论也反映了用户对真正统一线材和充电器的期待。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 的默认供电能力有限，更高功率需要充电器与设备通过 USB Power Delivery 进行协商握手，协议与线缆能力的差异正是不同充电器、设备之间兼容性问题的来源。欧盟《通用充电器指令》自 2024 年 12 月 28 日起要求手机等设备支持 USB-C 充电，并将适用范围于 2026 年 4 月 28 日扩展至笔记本电脑，从而推动了充电器与线缆的标准化。

**「实际影响」** 对希望在家庭或出行中统一使用 USB-C 的用户来说，讨论中的案例表明仅靠接口外形无法保证充电成功：非合规设备可能需要保留 USB-A 转 USB-C 线，多口充电器在插拔设备后重新协商也可能影响同一充电器上的其他设备。因此在集中供电前，应确认设备与充电器的实际兼容性，并为关键设备预留独立供电或兼容线缆。

**「社区讨论」** 有评论者报告，部分廉价 USB-C 设备无法从符合 PD 规范的充电器取电，并认为原因与两颗电阻有关；其最不麻烦的变通办法是携带 USB-A 转 USB-C 短线，但这只是个人排障经验，并非经过验证的普遍结论。另有评论者推荐 macOS 的 whatcable 和基于 Rust 的 Linux 项目 usbeehive 等工具来识别已插入线缆的能力，还有人分享了多口充电器重新协商所有端口、导致其他设备重启的经历。

<details><summary>参考链接</summary>
<ul>
<li>power all your devices with a single USB-C charger : r/hardware - Reddit</li>
<li>The EU&#x27;s Universal USB-C Mandate: The April 2026 Laptop Deadline</li>
<li>EU Common Charger Directive: What Businesses Need to Know - Lindy</li>

</ul>
</details>

**标签**: `#USB-C`, `#power delivery`, `#hardware standards`, `#interoperability`, `#consumer electronics`

---

<a id="item-tech-news-5"></a>
### [节假日网站关停清单引发安全讨论](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 7.0/10

12 月 30 日，一篇题为《A list of websites that are closed for the holidays》的博客文章发布，汇总节假日期间关闭的网站，面向关注服务中断和网络安全事件的读者。文章本身是清单式聚合，未提供技术细节；Hacker News 上的讨论则围绕机构在网络事件期间如何权衡可用性与安全展开。

hackernews · hubraumhugo · 12月30日 10:37 · [社区讨论](https://news.ycombinator.com/item?id=51117176)

**「背景」** 这类为应对安全事件而让面向客户的服务下线的做法已有近期先例。Erie Insurance 于 12 月 21 日披露未经授权第三方访问并取走了保单和理赔数据，随后下线在线账户和移动应用；Hanseatic Bank 则在圣诞期间以安全更新为由保持网上银行和应用离线，截至 12 月 28 日仍未恢复。

**「影响」** 对依赖这些服务的客户来说，平台级下线会直接切断控制台、API 或网银访问；评论者报告，Paperspace 的订阅客户自 12 月 22 日起同样无法使用控制台和 API，订阅关系并未保证服务连续。

**「社区讨论」** 评论者报告了多个具体案例：DigitalOcean 的 Paperspace 自 12 月 22 日起关闭控制台和 API，称在调查“可疑活动”；德国 Hanseatic Bank 的网银在停摆九天后才披露网络事件；Erie Insurance 客户门户自 12 月 15 日下线，并有用户称收到路由号和账户号可能已泄露的通知。另有评论认为澳大利亚政府网站“安全优先于可用性”的做法合理，并称自 12 月 25 日起出现大量自动化机器人扫描小型网站的表单和 API 漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://geopoliticsandempire.com/2026/12/28/cyber-christmas-pandemic-solution/">Cyber Christmas: The Cyber Pandemic is Here &amp; the Solution is...</a></li>
<li><a href="https://dfirwire.com/articles/erie-insurance-customers-lose-online-access-after-data-breach">Erie Insurance Data Breach Disrupts Online Services — DFIR Wire</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#incident-response`, `#service-outages`, `#threat-intelligence`, `#hacker-news`

---

<a id="item-tech-news-6"></a>
### [报告称 glibc 存在潜伏 26 年的本地提权漏洞](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 7.0/10

据转述 sysxplore 内容的帖子称，Linux 核心库 glibc 存在一个潜伏约 26 年的本地提权漏洞：普通用户只需更改语言设置，就可能利用报错信息以 root 权限写入内存，无需密码。帖子称，该漏洞由 Wakefield 的 AI 智能体在测试德语报错信息时发现，并已在 Ubuntu、Debian 和 Fedora 等发行版上取得 root 权限。帖子还称漏洞已于 12 月 8 日修复，并呼吁未更新者立即更新。不过，该条目只转述 X 帖子和 Telegram 消息，未提供 CVE 编号、官方公告、受影响版本或复现细节，相关说法仍待权威确认。

telegram · zaihuapd · 12月30日 05:37

**「背景」** glibc 是大多数 Linux 发行版的基础 C 库，负责程序启动、系统调用封装以及本地化报错信息等基础功能。它会读取 LANGUAGE 等环境变量，并按 OUTPUT\_CHARSET 指定的字符集转换输出。据 Wakefield 公布的研究记录，该漏洞出现在以 UTF-7 字符集输出报错信息的处理路径上，触发条件包括设置 LANGUAGE=de、OUTPUT\_CHARSET=UTF-7，并调用 su 传入无效参数；其编号被列为 CVE-2026-136270。

**「影响与处置」** 该漏洞影响的是本地权限边界：在受影响的发行版上，普通本地用户可借 LANGUAGE 环境变量与错误信息中的 UTF-7 处理缺陷提升为 root，因此多用户主机的风险最直接。管理员应尽快依据发行版公告安装 glibc 更新或回移补丁，而不能只等待上游修复；相关研究页面称多数系统仍未修补。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE- 2026 -136270 · Wakefield</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26-year-old glibc bug gives you root without a password</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc -cve- 2026 -136270: Read-only check for the glibc ...</a></li>

</ul>
</details>

**标签**: `#Linux安全`, `#glibc漏洞`, `#本地提权`, `#漏洞修复`, `#AI辅助安全研究`

---

<a id="item-tech-news-7"></a>
### [阿里发布 Qwen-Audio-4 系列，称 TTS 两项榜单第一](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

阿里巴巴发布 Qwen-Audio-4 系列语音模型，覆盖实时交互（Live）、语音合成（TTS）和语音识别（ASR），部分后训练在自研平头哥真武 810 芯片上完成。TTS 支持 138 种语言和 24 种方言，中文错误率为 2.16%；阿里方面称该模型在 Artificial Analysis 榜单上取得语音合成与声音复刻两项全球第一，但这一排名由厂商自行宣称，所给材料未提供独立验证。三款模型已通过千问 AI 平台提供 API，其中 Live 每分钟价格低至 0.18 元。

telegram · zaihuapd · 12月30日 07:04

**「背景」** Artificial Analysis 的 TTS 榜使用各厂商原生音色，并以 Elo 分数比较语音合成效果。在 Qwen-Audio-4 发布前，该榜已收录 Qwen-Audio-3.1-TTS-Plus；12 月初的一份对比记录显示其 Elo 为 1,210，高于 Fish Audio Drama 3 的 1,072，这为理解此次“两项全球第一”的说法提供了基线。

**「影响」** 开发者现在可以直接通过千问 AI 平台的 API 调用 Live、TTS 和 ASR 三款模型，其中 Live 实时交互的价格低至每分钟 0.18 元，语音合成覆盖 138 种语言和 24 种方言，这使实时语音交互和多语种合成应用的调用成本可以事先估算。不过，TTS 在 Artificial Analysis 榜单上的两项“全球第一”以及 2.16% 的中文错误率目前都是阿里给出的说法，缺少可供独立验证的细节；因此在选型前，建议开发者先用自有语料和场景实测，再决定是否迁移现有语音链路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice">Text to Speech Leaderboard - Top AI Speech ... | Artificial Analysis</a></li>
<li><a href="https://www.orcarouter.ai/blog/qwen-audio-3-1-tts-plus-vs-fish-audio-drama-3">Qwen - Audio -3.1- TTS -Plus vs Fish Audio Drama 3: 138 Elo</a></li>
<li><a href="https://ratelimitnow.com/audio/">AI Audio Models Ranked : Voice , Music, SFX, Prices</a></li>

</ul>
</details>

**标签**: `#speech synthesis`, `#speech recognition`, `#Qwen/Alibaba`, `#AI benchmarks`, `#AI hardware`

---

<a id="item-tech-news-8"></a>
### [LLM 工作原理可视化指南](https://www.jonathanlhuang.com/llms/) ⭐️ 6.0/10

Jonathan Huang 发布了一份以直观图示讲解大语言模型（LLM）内部工作机制的在线指南，面向希望建立基础认识的读者。该指南按步骤说明模型处理流程中发生了什么，但对参数如何学习、系统为何如此设计等解释性内容着墨有限。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** 大语言模型（LLM）基于 Transformer 架构，其生成过程可以概括为：把输入文本切分为 token，经多层注意力与神经网络计算后，逐一预测下一个最可能的 token，这些计算依赖训练阶段学到的大量参数。正因如此，面向大众的图解式解释通常围绕“输入如何变成下一个词”展开，例如以“法国的首都是……”这类问答为例。

**「影响」** 这份材料适合作为帮助读者可视化 LLM 处理流程的入门读物；若要进一步理解参数如何习得以及架构与训练中的设计取舍，仍需配合讲解这些主题的资料。

**「社区讨论」** 评论者普遍称赞其视觉呈现清晰，但有人批评它更像按顺序罗列“先发生什么、再发生什么”，几乎没有解释这些参数如何学习，因而对深入理解帮助有限。另有评论者质疑其中“在提示末尾重复指令可提高准确性”的说法，认为在推理模型时代，推理 token 可以起到类似作用，并建议后续补充工具调用与推理机制。

**标签**: `#LLM education`, `#visual explainer`, `#machine learning`, `#technical communication`, `#Hacker News discussion`

---

<a id="item-tech-news-9"></a>
### [《纽约时报》称 SpaceX 用 Anthropic AI 训练 Grok](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 6.0/10

《纽约时报》12 月 30 日报道称，SpaceX 曾使用 Anthropic 的 AI 模型来训练 Grok；路透社则将此描述为“暗中使用”并转述了该报道。报道提到 SpaceX 将 Claude 用于日常工作和编程，也解释了模型蒸馏，但没有直接说明 SpaceX 实施了蒸馏；有评论者据此质疑报道措辞含糊，公开材料也没有提供技术细节或独立验证。另有评论者转述称，报道提到 Anthropic 曾向 SpaceX 提出异议，随后 SpaceX 切断了对 Anthropic 模型服务的访问。

hackernews · mraniki · 12月30日 18:09 · [社区讨论](https://news.ycombinator.com/item?id=51121955)

**「背景」** 此前，Horizon 2026 年 10 月 9 日的日报曾报道，马斯克称 Grok Bot 会按任务将请求路由到最合适的后端模型，并点名 Anthropic 的 Claude Opus 5.5，说明 xAI 与 Anthropic 模型之间已有商业调用关系。另据外部报道，《纽约时报》此前已就 Grok 的训练和回答涉及版权内容起诉 SpaceX；此次关于用 Anthropic AI 训练 Grok 的报道延续了同一争议。

**「影响」** Anthropic 商业条款明确禁止使用 Claude 输出训练竞争模型，并已因涉嫌蒸馏活动封禁约 2.4 万个账户；因此，依赖 Claude 的团队若把生成内容用于训练自有模型，可能面临合同违约与 API 访问被切断的风险。

**「社区讨论」** Hacker News 的讨论集中在蒸馏是否真实发生及其合法性：有评论者称，马斯克在针对 OpenAI 的诉讼中曾承认 xAI 蒸馏过前沿模型，并认为这并非不当行为；也有人质疑报道没有明确说 SpaceX 实施了蒸馏，并对“蒸馏攻击”这一概念本身持怀疑态度。另有评论者注意到，《纽约时报》起诉了 SpaceX 和 OpenAI，却没有起诉 Anthropic，认为这反映出媒体与各家 AI 公司之间存在不同的法律和商业关系。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://weixin.sogou.com/weixin?type=2&amp;query=%E6%96%B0%E6%99%BA%E5%85%83+%E9%A9%AC%E6%96%AF%E5%85%8B%E8%AE%A9Grok%20Bot%E6%8E%A5%E5%85%A5Claude%EF%BC%81%E8%B0%81%E5%A5%BD%E7%94%A8%EF%BC%8C%E5%B0%B1%E7%94%A8%E8%B0%81">2026-10-09 — Musk&#x27;s Grok Bot Will Use Claude Opus 5.5 When It Works Best</a></li>
<li><a href="https://en.cryptonomist.ch/2026/12/08/new-york-times-lawsuit-spacex/">New York Times Lawsuit SpaceX Over Grok AI Copyright Use</a></li>
<li><a href="https://wokey.ai/blog/claude-request-blocked-reverse-engineering-tos">Fix &quot;violate Anthropic &#x27;s Terms of Service restrictions on reverse...&amp;q...</a></li>
<li><a href="https://thehackernews.com/2026/02/anthropic-says-chinese-ai-firms-used-16.html">Anthropic Says Chinese AI Firms Used 16 Million Claude Queries to...</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#model distillation`, `#xAI/Grok`, `#Anthropic`, `#AI litigation`

---

<a id="item-tech-news-10"></a>
### [LWN 评论文档管理系统 Paperless-ngx](https://lwn.net/Articles/1107829/) ⭐️ 6.0/10

LWN 发布了对开源文档管理系统 Paperless-ngx 的评测文章。该系统由早期项目 Paperless 和 Paperless-ng 演进而来，提供扫描文档的光学字符识别（OCR）、标签、全文搜索，以及由文档更新等事件触发的自动化工作流（workflows）。文章指出，Paperless-ngx 适合在尽量少人工干预的情况下批量导入文档；LWN 上一次报道无纸化办公话题已是在十年前，但现有摘要未给出具体版本号、性能测试或部署条件。

rss · LWN.net · 12月30日 14:55

**「项目渊源与报道背景」** Paperless-ngx 是从 Paperless 和 Paperless-ng 两个早期项目演变而来的开源自托管文档管理系统；LWN 在介绍中明确指出，该系统的特点是能批量接收扫描文档，并且只需用户少量介入。LWN 大约十年前曾谈过“无纸化办公”这一话题，此次评测正是追问：自那以后，这一目标实现了多少。

**标签**: `#open source`, `#document management`, `#OCR`, `#self-hosting`, `#LWN`

---

<a id="item-tech-news-11"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 6.0/10

12 月 30 日，Qwen 宣布推出图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称该模型经过 100 轮以上编辑仍能保持像素级一致，可参考最多 10 张图片，原生输出 RGBA 透明图像，并支持数十种语言渲染；这些能力尚无独立评测验证。价格按张计费：输入每张 0.008 美元，1K 与 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。来源未提供基准测试或 API 接入细节。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Qwen 此前已把 Qwen-Image 作为统一的图像生成与编辑模型，通过 QwenCloud 和阿里云 Model Studio 的模型服务提供 API。据阿里云模型服务文档，Qwen-Image-3.5 相较前代在推理速度和视觉一致性上有提升，不过相关页面没有指明前代的具体型号。

**「影响」** 对需要透明素材或多图参考编辑的开发者，原生 RGBA 输出和最多 10 张参考图可减少后处理与分步拼接；但按张计费虽便于估算成本，生产使用前仍需验证长轮次编辑的一致性和实际接入条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen - image - 3 . 5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#image generation`, `#image editing`, `#multimodal AI`, `#model pricing`

---

<a id="item-tech-news-12"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 6.0/10

小米宣布推出自研具身模型 Xiaomi-Robotics-2，称其是国内首个可在真实场景“开箱即用”的具身模型，并在 48 项开放任务评测中达到 78.1% 的平均任务进度和 54.2% 的成功率。小米称，在小米汽车工厂拆料箱工位，该模型驱动两台机器人连续自主作业 20 小时、折叠 3,294 个料箱，且仅用上一代五分之一的微调数据即可达到其全量数据下的表现。上述数据均为厂商口径，报道未说明评测基准、模型细节或第三方验证；模型开源与 API 服务目前也仍属计划。

telegram · zaihuapd · 12月30日 11:40

**「前代模型与数据基础」** 在 Xiaomi-Robotics-2 之前，小米已推出具身基座模型 Xiaomi-Robotics-1 并宣布正式开源；其预训练使用了覆盖 1,700 多个场景的 10 万小时无本体（UMI）轨迹。Horizon 12 月 3 日的日报还报道，小米发布多视角生成与编辑模型 Xiaomi-Robotics-U1，并称用编辑数据训练 Xiaomi-Robotics-1 时，每项任务仅需 1–8 小时真实示范即可提升其在未见环境中的成功率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://card.weibo.com/article/m/show/id/2309405371737000247323">2026-12-03 — Xiaomi releases embodied multi-view generation and editing model U1</a></li>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://www.zhixungeo.com/reports/xiaomi-robotics-1-open-source/">小米 具 身 基座 模 型 Xiaomi - Robotics -1正式 开 源</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#robot learning`, `#open source`

---

<a id="item-tech-news-13"></a>
### [谷歌应用代码现新按钮：Gemini Live 或可实时操控前台应用](https://www.androidauthority.com/gemini-live-real-time-android-app-voice-control-3750849/) ⭐️ 6.0/10

Android Authority 在谷歌安卓应用 17.88 版代码中发现了与前台屏幕控制相关的引用，以及 Gemini Live 快捷入口旁新增的光标按钮；长按提示为“Start Real Time Computer Use”，暗示 Gemini Live 可能在对话中实时操控当前安卓应用。该按钮目前点击无效，相关代码还显示前台会话可能只允许启动部分应用。这些线索来自正在开发中的代码，功能尚未推出，也没有官方确认或实际演示。

telegram · zaihuapd · 12月30日 12:10

**「背景」** Horizon 12 月 17 日日报报道，谷歌发布了面向实时语音交互的 Gemini Live 1，并将其接入手机版 Gemini 应用中的 Gemini Live 免费提供，支持 70 多种语言；同期推出的 Gemini Live Duplex 1 则面向开发者，主要针对英语优化。此次在 17.88 版谷歌应用代码中出现的“Start Real Time Computer Use”及相关前台屏幕控制引用，暗示 Gemini Live 可能在实时语音会话之上进一步加入操作当前安卓应用的能力，但目前仍只是开发中代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/dotey/status/2133304653571924140">2026-12-17 — Google 实时语音双线出击：Gemini Live 1 与 Duplex 1 解析</a></li>

</ul>
</details>

**标签**: `#Gemini Live`, `#Android`, `#AI 智能体`, `#应用控制`, `#APK 代码分析`

---

<a id="item-tech-news-14"></a>
### [L2 组合驾驶辅助首个强制性国标 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 6.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准将自 2027 年 1 月 1 日起实施。这是我国 L2 级组合驾驶辅助的首个强制性国标，按功能分为基础单车道、基础多车道和领航驾驶辅助三类。标准还明确了驾驶员状态检测和人机交互要求，厘清驾驶员与系统的责任边界，并将施工区域识别与响应、环岛通行等国内典型道路场景纳入试验，同时规定数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 组合驾驶辅助系统即行业内通称的 L2 级辅助驾驶，此前中国没有针对该功能的强制性国家标准。据工业和信息化部及地方工信部门的信息，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）已于 2026 年 7 月正式发布；此次市场监管总局宣布的 2027 年 1 月 1 日实施日期补上了该标准从发布到生效的关键环节。

**「影响」** 提供上述三类 L2 组合驾驶辅助功能的车企和系统供应商，需要把驾驶员状态检测、人机交互、施工区域和环岛等典型场景响应以及数据记录纳入功能设计与验证；责任边界的明确也为组合驾驶辅助使用中的驾驶员与系统职责划分提供了统一依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.miit.gov.cn/zwgk/zcjd/art/2026/art_43dcb370f6a4459cb6dea8cfe5564abf.html">一图读懂 强 制 性 国 家 标 准 GB 47955 — 2026 ...</a></li>
<li><a href="https://jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml">jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml</a></li>
<li><a href="https://news.qq.com/rain/a/20260702A02XKI00">news.qq.com/rain/a/20260702A02XKI00</a></li>

</ul>
</details>

**标签**: `# intelligent connected vehicles`, `#L2 driver assistance`, `#automotive safety standards`, `#China regulation`, `#ADAS`

---

<a id="item-tech-news-15"></a>
### [希腊 1 月 1 日起实施欧盟首个 15 岁以下社交媒体禁令](https://thenextweb.com/news/greece-social-media-ban-under-15-starts-1-january) ⭐️ 6.0/10

希腊自 1 月 1 日起禁止 15 岁以下儿童使用社交媒体，成为欧盟首个实施此类全国性禁令的成员国。该法于 10 月通过，覆盖 Facebook、Instagram、TikTok 和 LinkedIn；YouTube 和 Snapchat 仅限制其社交功能。年龄按出生年份划分：2012 年出生者仍可使用，2013 年出生者须等到 2028 年 1 月 1 日。Meta 和 TikTok 已承诺停用未成年账号，违规平台最高面临全球年销售额 6%的罚款。

telegram · zaihuapd · 12月30日 15:23

**「背景」** 希腊的相关立法于今年 10 月通过，并采用按出生年份划线的过渡安排：2012 年出生者仍可使用，2013 年出生者须等到 2028 年 1 月 1 日。Meta 和 TikTok 已承诺停用未成年账号，这是禁令实施所需的平台侧配合。

**「平台合规影响」** 对受覆盖平台而言，合规要求落在账号层面：Facebook、Instagram、TikTok 和 LinkedIn 需按出生年份停用 2013 年及以后出生用户的账号，并建立年龄核验机制，而 YouTube 和 Snapchat 只需限制其社交功能，这意味着同一产品内需要划清功能边界。由于罚则按全球年销售额的 6% 计算，希腊单一市场的违规敞口与全球营收挂钩，平台需在 1 月 1 日前落实核验与账号停用流程，Meta 和 TikTok 已承诺停用未成年账号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ntd.com/social-media-ban-for-children-under-15-goes-into-effect-in-greece-on-new-years-day_1194082.html">Social Media Ban for Children Under 15 Goes Into Effect in Greece ...</a></li>

</ul>
</details>

**标签**: `#social media regulation`, `#child safety`, `#EU tech policy`, `#platform compliance`, `#Greece`

---

## AI 开源项目

<a id="item-ai-projects-1"></a>
### [LMCache v0.6.0：统一 gRPC 传输，扩展直连存储与硬件支持](https://github.com/LMCache/LMCache/releases/tag/v0.6.0) ⭐️ 8.0/10

LMCache v0.6.0 将多进程传输统一为 gRPC，为未满块提供独立 L1，并扩展 OpenDS、SPDK 等直连存储路径及 XPU、升腾等硬件支持。

github · travisVux · 12月30日 01:59

**「解决的痛点」** 该版本针对 KV Cache 跨进程服务与分层存储中的部署复杂度和数据路径瓶颈：移除 ZMQ 客户端与服务端，使 gRPC 成为唯一多进程传输方式，但依赖 ZMQ 的部署需同步升级客户端和服务端；未满块改由独立 L1 管理，需显式设置 \`--unfull-chunk-l1-size-gb\` 才会存储，并可与 EAGLE/MTP 推测解码配合。新增的直连存储后端和硬件支持则减少对通用路径的依赖，扩展了可部署的存储与加速器范围。

**「背景与影响」** LMCache 定位为 LLM 推理的 KV cache 管理/缓存复用层，目标是让 KV cache 可在集群内被存储、复用，并服务于推理优化；其集成路径包括 vLLM 等推理栈。

v0.6.0 是一次覆盖面较广的基础设施更新：MP 传输统一为 gRPC（ZMQ 用户需同步升级），未满 chunk 获得独立 L1 存储并支持投机解码，新增 OpenDS、Ascend NDS、XPU cuFile、SPDK 等直接存储路径，同时扩展 Intel XPU、Ascend 与 Apple Silicon 支持，并增强 SGLang MP 模式下的连接器行为。这些变化使其在推理引擎集成、存储后端选择和异构硬件适配上更完整，但其中 gRPC-only 与 unfull-chunk 默认行为属于需要关注的兼容性变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://www.cloudspress.com/what-is-lmcache-and-how-does-it-fit-into-an-llm-inference-stack/">What Is LMCache ? KV Cache Reuse in an LLM Inference Stack</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#LLM inference`, `#gRPC`, `#direct storage`, `#GPU`, `#Ascend NPU`, `#Intel XPU`, `#SGLang`, `#release`

---

<a id="item-ai-projects-2"></a>
### [LMCache v0.6.0-rocm：面向 AMD Instinct 的 ROCm 7.2 预编译 wheel](https://github.com/LMCache/LMCache/releases/tag/v0.6.0-rocm) ⭐️ 7.0/10

LMCache 发布 v0.6.0-rocm，为 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X）提供 ROCm 7.2 的预编译 wheel，ABI 与上游 vllm/vllm-openai-rocm 镜像对齐（torch 2.13、cp312）。

github · github-actions\[bot\] · 12月30日 04:07

**「解决的痛点」** 在 AMD GPU 上使用 LMCache 做 KV cache 卸载时，此前通常要自行从源码编译，并自行对齐 PyTorch/Python 版本与 vLLM 容器镜像的 ABI，否则容易出现二进制不兼容导致安装或运行失败。该 release 直接给出与上游 vLLM ROCm 镜像匹配的 wheel，用户只需在镜像内用 pip 配合 --no-deps 与 --find-links 指向 release 资源即可安装，省去编译与依赖对齐成本。

**「背景与影响」** LMCache 是 vLLM 生态中的 KV cache 卸载组件：它把推理过程中生成的 KV cache 转移到 CPU 内存等层级，并在后续请求中取回，从而缓解 GPU 显存压力；与 vLLM 自带的 CPU offload 不同，LMCache 以独立服务形式还可接入磁盘和共享存储层，Ray Serve LLM 也可选用其 KV-aware 路由能力 \[tool-1-1\]\[tool-1-2\]。LMCache 文档中的 vLLM 接入方式是通过 KVTransferConfig 使用 LMCacheConnectorV1 \[tool-1-3\]。

本次 v0.6.0-rocm 是面向 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X）的 ROCm 7.2 wheel，并与上游 vllm/vllm-openai-rocm 镜像的 ABI 对齐（torch 2.13、cp312），目标是让上述 AMD GPU 上的 vLLM 服务可直接安装并启用 LMCache。这属于平台适配与打包发布，而非核心架构变更。

从版本脉络看，此前已发布过面向相同 GPU 和 ROCm 7.2 的 v0.5.6rc1-rocm wheel；v0.6.0-rocm 延续了这条 AMD 平台支持路径 \[tool-2-1\]。放到更大的推理服务栈中，这类适配扩大了 LMCache 在 AMD Instinct 上的可用性，对在该平台部署 vLLM 的团队有直接意义；但该 release 本身主要解决 ROCm 平台的二进制兼容与安装问题，不改变 LMCache 的核心能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.ray.io/en/master/serve/llm/user-guides/kv-cache-offloading.html">KV cache offloading — Ray 3.0.0.dev0</a></li>
<li><a href="https://www.systemdesign.academy/lmcache">LMCache Explained: KV Cache Offloading to CPU Memory in vLLM</a></li>
<li><a href="https://docs.lmcache.ai/getting_started/quickstart/offload_kv_cache.html">Example: Offload KV cache to CPU | LMCache</a></li>
<li><a href="https://starstruk.ai/repository/LMCache/LMCache/release/v0.5.6rc1-rocm">LMCache v0.5.6rc1- rocm Release Notes | Starstruk</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#ROCm`, `#AMD Instinct`, `#KV cache`, `#vLLM`, `#LLM serving`, `#inference`

---

<a id="item-ai-projects-3"></a>
### [LMCache v0.6.0-xpu：面向 Intel XPU/SYCL 的 KV 缓存组件预编译包](https://github.com/LMCache/LMCache/releases/tag/v0.6.0-xpu) ⭐️ 6.0/10

这是 LMCache v0.6.0 的 Intel XPU/SYCL 版 wheel。它基于固定版本的 torch-xpu 与 oneAPI 工具链构建，运行时绑定宿主机的 oneAPI/SYCL 库，用来安装到上游 Intel vLLM XPU 容器中。它本身不引入新功能。

github · github-actions\[bot\] · 12月30日 04:07

**「解决的痛点」** 在大模型推理中，KV 缓存会占用大量加速器内存；LMCache 负责把 KV 缓存卸载（offload）出去，以缓解这一瓶颈。但在 Intel XPU 平台上，用户面临的分发问题是：需要自行匹配 torch-xpu 与 oneAPI/SYCL 工具链来构建，并且运行时还要依赖宿主机上的一整套 SYCL 库。这个 release 以预编译 wheel 的形式提供给 XPU 使用，并给出离线安装方式（\`--no-deps --no-index\`，使用 release 页面提供的 \`--find-links\`），因此可以直接安装进 Intel vLLM XPU 容器。

**「背景与影响」** LMCache 面向 LLM 推理中的 KV cache 卸载与复用：把推理过程中产生的 key/value 中间张量移到外部存储，从而降低显存占用与延迟（tool-1-1）；该技术要成立，外部存储的读写速度必须快于 GPU 重算的速度（tool-1-2）。在硬件侧，PyTorch 的 XPU 后端通过 SYCL 运行时与 oneAPI 为 Intel GPU 提供支持（tool-2-3）。

本次发布的 v0.6.0-xpu 是针对 Intel XPU/SYCL 的 wheel 打包：基于固定版本的 torch-xpu 与 oneAPI 工具链构建，运行时绑定宿主机的 oneAPI/SYCL 库，可直接安装到上游 Intel vLLM XPU 容器中。这是同一 XPU 打包路线的延续——此前已有 v0.5.7-xpu 的同规格 Intel XPU/SYCL wheel（tool-2-2）。

值得注意的是，该发布未附带新功能、基准测试或性能数据，因此其影响主要在于让 LMCache v0.6.0 的既有能力可在 Intel GPU 的 vLLM 容器环境中部署使用，属于平台适配与分发层面的更新，而非核心功能迭代。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://handbook.modular.com/inference-optimization/kv-cache-offloading/">KV cache offloading | LLM Inference Handbook</a></li>
<li><a href="https://www.backend.ai/blog/engineering/2026-04-how-to-save-gpu-memory-in-llm-serving-kv-cache-offloading">How to save GPU memory in LLM serving: Principles and operating...</a></li>
<li><a href="https://starstruk.ai/repository/LMCache/LMCache/release/v0.5.7-xpu">LMCache v0.5.7- xpu Release Notes | Starstruk</a></li>
<li><a href="https://deepwiki.com/pytorch/pytorch/3.4-xpu-backend-%28intel-gpu%29">XPU Backend ( Intel GPU) | pytorch/pytorch | DeepWiki</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#LLM serving`, `#Intel XPU`, `#SYCL`, `#vLLM`, `#release`, `#packaging`

---

<a id="item-ai-projects-4"></a>
### [LMCache v0.6.0 ROCm/PyTorch 2.10 专用构建版本发布](https://github.com/LMCache/LMCache/releases/tag/v0.6.0-rocm-torch210) ⭐️ 6.0/10

LMCache 为 AMD GPU 环境发布 v0.6.0 的 ROCm 专用 wheel：基于 ROCm 7.2.4 与 PyTorch 2.10 构建，严格锁定 ABI，并包含 gfx942/gfx950 代码对象及该版本原有的全部集成。

github · github-actions\[bot\] · 12月30日 04:07

**「解决的痛点」** KV 缓存层需要与推理框架的底层运行时紧密耦合，而 AMD 平台上 PyTorch、ROCm、Python 版本与 C++ ABI 的组合稍有偏差就会导致二进制不兼容、无法加载或运行期崩溃。此构建在固定镜像中编译和测试，并明确写出精确的 ABI 组合：torch 2.10.0+rocm7.2.4.git3d3aa833、ROCm 7.2.4（HIP 7.2.53211）、cp312-cp312-manylinux\_2\_39\_x86\_64 以及 \_GLIBCXX\_USE\_CXX11\_ABI=1，同时预打包 gfx942/gfx950 GPU 代码对象。这样一来，用户不必自行从源码编译，也不必逐一排查版本错配问题，只需在指定的 AMD PyTorch 容器中通过 pip 与该版本的 find-links 安装即可完成部署。

**「背景与影响」** LMCache 定位为 LLM 推理的 KV cache 管理层，覆盖缓存复用、卸载与压缩，并以独立 daemon 形式把 KV cache 存放在推理引擎之外的 CPU 内存、本地磁盘与远端存储中（tool-1-3、tool-1-1）。KV cache 卸载与复用本身是当前大模型服务降低重复 prefill 开销的常见手段（tool-1-2）。

本次发布并非功能更新，而是面向 AMD GPU 环境的平台化打包：在 \`rocm/pytorch:rocm7.2.4\_ubuntu24.04\_py3.12\_pytorch\_release\_2.10.0\` 容器中构建并测试，交付 v0.6.0 的 ROCm 7.2.4 / PyTorch 2.10.0 wheel，精确锁定 torch 运行时、Python/平台标签与 \`\_GLIBCXX\_USE\_CXX11\_ABI=1\`，并包含 gfx942/gfx950 的 GPU code object。按发布说明，它携带对应 LMCache 版本的全部集成，但没有新增特性、优化或修复。

其意义在于把原本偏 NVIDIA/CUDA 生态的 KV cache 层带入 AMD ROCm 部署路径：由于二进制扩展对 torch 与 C++ ABI 高度敏感，明确的 ABI 钉定和安装指引降低了在 AMD 容器化推理环境中集成与复现的成本，使 AMD 用户也能使用同一套 KV cache 卸载与复用能力；但该 wheel 的适用范围受限于所列的精确运行时组合。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://archestack.com/best-of-ai/projects/lmcache/">lmcache : KV cache offloading and reuse layer for LLM serving ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD`, `#wheel`, `#release packaging`, `#LLM inference`, `#serving`

---

<a id="item-ai-projects-5"></a>
### [LMCache v0.6.0 发布 RBLN NPU 专用轮子](https://github.com/LMCache/LMCache/releases/tag/v0.6.0-rbln) ⭐️ 6.0/10

LMCache 发布 v0.6.0-rbln 轮子，基于 torch-rbln 0.12.0（torch 2.13.0+cpu）构建，为 Rebellions RBLN NPU 提供 KV Cache 卸载支持。

github · github-actions\[bot\] · 12月30日 04:07

**「解决的痛点」** 此前 LMCache 的 KV Cache 卸载能力主要面向既有加速平台；该版本解决了 RBLN NPU 环境下缺少可直接安装的 LMCache 包的问题，同时避免将 torch-rbln、rebel-compiler 和 RBLN 驱动打包进轮子，减少与宿主厂栈的版本冲突和部署负担。

**「背景与影响」** 这不是 LMCache v0.6.0 的核心功能更新，而是面向单一硬件厂商的打包与移植：轮子复用 v0.6.0 代码，并对齐 torch-rbln 0.12.0 的 PyTorch 环境。其意义在于把 KV Cache 卸载层扩展到更多加速器平台，降低 RBLN 用户接入 LMCache 的门槛；厂栈仍由宿主环境维护，说明适配边界保持清晰。

**标签**: `#LMCache`, `#KV cache`, `#NPU`, `#RBLN`, `#release`, `#wheel packaging`, `#PyTorch`

---

<a id="item-ai-projects-6"></a>
### [LMCache 发布 ROCm 7.2 Nightly 轮子包，面向 AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 5.0/10

这是 LMCache 面向 ROCm 7.2 的夜间（nightly）wheel 构建，于 2026-12-30 从 dev 分支打包，针对 AMD Instinct gfx942（MI300X/MI325X）与 gfx950（MI350X/MI355X），并与上游 vllm/vllm-openai-rocm 镜像的 ABI（torch 2.13、cp312）对齐。

github · github-actions\[bot\] · 12月30日 07:47

**「解决的痛点」** LMCache 此前主要通过源码或在特定环境编译来使用，而 KV 缓存层需要与推理框架的 Python、PyTorch 版本和 GPU 架构严格一致才能正常加载。这个需求通过直接安装构建好的 wheel 来满足：其中 cp312 对应容器中的 Python 3.12、torch 2.13 对应容器中的 PyTorch 版本，gfx942/gfx950 则对应 AMD GPU 架构。需要的用例如下：如果要把 LMCache 装进现成的 vLLM ROCm 容器（例如 AMD 提供的官方镜像），就需要有匹配的 wheel；该 wheel 按需编译对应 CUDA/ROCm 版本和 GPU 架构，因此可以直接与容器匹配使用，无需用户自行编译；安装时还需要使用 --no-deps 和 --find-links 指定 GitHub Release 的 expanded\_assets 地址，避免依赖解析拉取不匹配的包。

**「背景与影响」** LMCache 是用于 vLLM 等推理引擎的 KV 缓存复用/管理层，常被用来降低重复前缀计算的开销；ROCm 是 AMD GPU 的软件栈。本次发布本身是常规的夜构建产物，代码来自 dev 分支，版本号 lmcache==0.6.1.dev70+rocm7.2 也体现了这一点；发布说明强调它与上游 vllm/vllm-openai-rocm 镜像的 torch/cp 版本 ABI 对齐，使 AMD Instinct 平台上的用户可以直接安装并配合 vLLM 部署，而不需要自己在 ROCm 环境中编译。需要注意的是，这是 nightly 构建，官方未声明功能或性能层面的变更，其稳定性与兼容性也无法由此条目得到保证；由于没有社区讨论，社区反响与真实使用反馈暂无信息。

**标签**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD Instinct`, `#vLLM`, `#nightly build`, `#packaging`

---

<a id="item-ai-projects-7"></a>
### [LMCache 发布面向 Rebellions RBLN NPU 的每夜构建 wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

这是面向 Rebellions RBLN NPU 的 LMCache 每夜构建 wheel：它由 \`dev\` 分支于 2026-12-30 基于 torch-rbln 0.12.0（torch 2.13.0+cpu）打包，仅通过 GitHub Release 资产分发，不捆绑 NPU 运行时。

github · github-actions\[bot\] · 12月30日 07:34

**「解决的痛点」** 对于使用 RBLN 加速卡的团队，LMCache 此前主要依赖通用 PyTorch 路径；要获得针对该硬件的构建，通常需要自行从源码编译，并自行对齐 torch-rbln 等依赖版本。该 nightly wheel 提供可直接 \`pip install\` 的预编译产物（\`lmcache==0.6.1.dev70+rbln\`），并通过 \`--find-links\` 指向发布资产完成安装，从而降低本地搭建构建环境的成本。

值得注意的是，torch-rbln、rebel-compiler 与 RBLN 驱动仍由宿主环境提供、不随 wheel 打包。这种设计可避免与宿主机已安装的编译器、驱动版本发生冲突，但也意味着安装前必须确保环境中已存在匹配版本。

需说明的是，该条目只是 CI 生成的每夜构建产物，未附带更新日志、性能数据或功能说明；它能侧面说明 LMCache 存在 RBLN 后端适配，但无法据此确认该后端是否带来了实质性的架构变化或性能收益。

**「背景与影响」** 放到更大的 AI 推理栈里看，LMCache 是位于推理引擎与存储层之间的 KV cache 管理层，把 KV cache 从 GPU 显存抽出、跨层级保存并跨请求/会话/引擎复用（tool-1-3）。RBLN 是其中的非 GPU 加速器后端：按项目文档，LMCache 检测到 torch.rbln 且 NPU 可打开时会自动选择 rbln，也可用 LMCACHE\_DEVICE\_BACKEND=rbln 固定，并接受 vLLM-RBLN 分配的逐层 KV cache 布局（tool-1-1）。本次 nightly-rbln 是 CI 从 dev 分支构建的 wheel，面向 torch-rbln 0.12.0，且把 torch-rbln、rebel-compiler 和驱动留给宿主机；这为 RBLN 环境提供了预构建的 LMCache 安装包，同时避免 wheel 与主机运行时版本捆绑。同一发布渠道此前也出现过 v0.5.9rc3 的 RBLN wheel（tool-1-2），说明这是持续的夜间打包而非带 changelog 的功能发布；本条也未提供基准或特性细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.lmcache.ai/platform/devices/rbln/index.html">Rebellions NPU | LMCache</a></li>
<li><a href="https://github.com/LMCache/LMCache/releases">Releases · LMCache / LMCache · GitHub</a></li>
<li><a href="https://tokenstack.smoldev.com/posts/lmcache/">LMCache : shared and tiered KV - cache layer for LLM inference ...</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#RBLN`, `#nightly build`, `#wheel distribution`, `#hardware backend`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [市场监管总局发布外卖平台补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

12 月 30 日，市场监管总局发布《外卖平台补贴行为规范十条》，禁止外卖平台强制或变相强制平台内商家参加补贴活动，并规定平台不得要求商家或骑手承担补贴成本。平台开展补贴时，须至少提前 7 日公开补贴金额、类型和起止时间。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局称，外卖平台“拼补贴、拼价格、控流量”的做法会损害商家、骑手和消费者利益，并加剧非理性竞争；该规范还要求平台不得以长期、大额补贴排除或限制竞争。

**标签**: `#platform economy regulation`, `#food delivery`, `#competition policy`, `#merchant and rider protections`, `#subsidies`

---

<a id="item-finance-news-2"></a>
### [甲骨文据报已安排向博通借款至多 157 亿美元采购 OpenAI 定制芯片](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引两名知情人士消息，甲骨文已安排向博通借款至多 157 亿美元，用于购买 OpenAI 的 Jalapeño 芯片，并可将这些芯片租给 OpenAI。报道称两家公司在监管文件中披露的条款一致，但未点名对方公司或芯片。

telegram · zaihuapd · 12月30日 07:31

**「背景」** Jalapeño 是 OpenAI 与博通合作推出、于 2026 年 6 月 24 日发布的 OpenAI 首款自研芯片，专为大语言模型推理设计。

**「影响」** 据 The Information 报道，甲骨文通过借款购得并持有这些芯片、再向 OpenAI 出租，意味着这笔最高 157 亿美元的债务和芯片资产留在甲骨文账上，其偿债能力与 OpenAI 支付租金的能力相关；OpenAI 则可在不自行出资购买芯片的情况下获得算力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rits.shanghai.nyu.edu/ai/openai-and-broadcom-unveil-jalapeno-a-custom-llm-inference-chip/">OpenAI and Broadcom Unveil Jalapeño , a Custom LLM Inference...</a></li>
<li><a href="https://www.zerohedge.com/markets/oracle-borrows-157-billion-broadcom-buy-broadcoms-own-chips">Oracle Borrows $ 15 . 7 Billion From Broadcom To Buy... | ZeroHedge</a></li>
<li><a href="https://finance.yahoo.com/technology/article/broadcom-not-nvidia-is-financing-oracles-157-billion-ai-chip-deal-report-125958447.html">Broadcom , not Nvidia, is financing Oracle &#x27;s $ 15 . 7 billion AI chip deal...</a></li>

</ul>
</details>

**标签**: `#Oracle`, `#Broadcom`, `#OpenAI`, `#AI chips`, `#debt financing`

---

<a id="item-finance-news-3"></a>
### [工信部、市场监管总局赴比亚迪、赛力斯等企业督导优化供应商账期](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工业和信息化部会同市场监管总局近期派员赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场开展优化账期管理督导调研，检查企业货款支付方式、管理机制和实际付款周期，并督促这些企业落实《保障中小企业款项支付条例》，及时支付供应商账款。工信部表示，下一步将会同有关部门建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路，常态化开展汽车、动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「政策背景」** 《保障中小企业款项支付条例》（国令第 802 号）于 2025 年公布，要求大型企业按合同约定的付款期限及时向中小企业付款，并不得以收到第三方付款作为付款条件。此次督导正是为了推动该条例在汽车和动力电池供应链中落实。

**「影响」** 随着监管部门将建立常态化监督检查机制并公开发布评估结果，汽车和动力电池企业的供应商（尤其是中小企业）的回款周期将受到更严格的外部监督。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://credit.hlj.gov.cn/zcfg/gjzcfghb/2024_756/202504/t20250421_79466.html">保 障 中 小 企 业 款 项 支 付 条 例 - 2025 - 信 用 中 国（黑龙江）</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保 障 中 小 企 业 款 项 支 付 条 例 _国务院文件_ 中 国政府网</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#automotive supply chain`, `#payments/accounts payable`, `#battery industry`, `#SME policy`

---