---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 69 条内容中筛选出 21 条重要资讯。

---

**科技新闻**
1. [证据库指控 Claude Desktop 向 Sift 发送明文聊天标题](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5 发布：社区关注成本、速度与训练改进](#item-tech-news-2) ⭐️ 8.0/10
3. [ChatGPT 桌面端被指在关闭训练后上传本地代码](#item-tech-news-3) ⭐️ 8.0/10
4. [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](#item-tech-news-4) ⭐️ 8.0/10
5. [ReconX 称逾 2000 网站植入 iPhone 攻击工具](#item-tech-news-5) ⭐️ 8.0/10
6. [River-1-Base：2.66 万亿参数开放权重模型](#item-tech-news-6) ⭐️ 7.0/10
7. [Performance Prompts](#item-tech-news-7) ⭐️ 7.0/10
8. [unkernel：把真实 Linux 内核编译为 WebAssembly](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 遭美国联邦拟议集体诉讼，Claude Desktop 设备检查被指未经用户同意](#item-tech-news-9) ⭐️ 7.0/10
10. [非官方最小改动 Chromium 构建登陆 F-Droid](#item-tech-news-10) ⭐️ 6.0/10
11. [9,502 种语言的 quine：沙箱反馈循环实验](#item-tech-news-11) ⭐️ 6.0/10
12. [Raschka 发布 LLM 2026 年度回顾及 2027 预测](#item-tech-news-12) ⭐️ 6.0/10
13. [知情人士称 Anthropic 拦截类似谷歌的入侵](#item-tech-news-13) ⭐️ 6.0/10

**AI 开源项目**
1. [LMCache 发布 nightly-rocm 构建：面向 AMD Instinct 的 ROCm 7.2 轮子](#item-ai-projects-1) ⭐️ 5.0/10
2. [LMCache 发布面向 Rebellions RBLN NPU 的夜间构建 wheel](#item-ai-projects-2) ⭐️ 5.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 9.0/10

**推特新闻**
1. [Lex Fridman 发布与密码学家 Bruce Schneier 的长篇访谈](#item-twitter-news-1) ⭐️ 7.0/10
2. [Grok 5 Beta 发布：主打编程、工程与办公，智能指数回到第一梯队](#item-twitter-news-2) ⭐️ 7.0/10
3. [特斯拉发布 Optimus Gen 3 首段演示视频：双机协作、自主踢球与理货](#item-twitter-news-3) ⭐️ 7.0/10
4. [Bill Gurley：中国新 AI 草案着力保护开源模型，美国专有模型游说或损害全球竞争力](#item-twitter-news-4) ⭐️ 6.0/10
5. [River AI 开始从头训练万亿参数开放权重模型](#item-twitter-news-5) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [证据库指控 Claude Desktop 向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

GitHub 仓库 claude-sift-beacon-evidence 公布证据，指控 Claude Desktop 通过伪装成 Anthropic 域名的 s-cdn.anthropic.com，将明文聊天标题等遥测数据发送给第三方追踪服务 Sift。披露内容称，数据还包括 Claude 账户 ID、设备硬件指纹、聊天 URL 和时间戳，且企业客户没有豁免；相关说法来自对本地缓存和后台请求的分析，尚非 Anthropic 或独立第三方的确认。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「Sift 与后台信标」** Sift（原 Sift Science）是一家提供欺诈检测与风控服务的厂商，客户会在自己的网站或应用中接入它的 SDK，把设备与行为等信号汇总到 Sift 的网络中用于风险评分；Sift 官网的 DoorDash 案例就展示了企业用其 Network 视图观察平台上的关联风险。信标（beacon）通常指客户端在后台自动发出的遥测请求，一般会直接发往该服务商自己的域名。

**「影响」** 如果对上述发现提出的说法成立，使用 Claude Desktop 的个人用户和机构都必须把会话标题视为可能已经以明文发送给第三方 Sift 的数据，其中涉及健康查询等敏感主题，而且在企业客户层面没有例外。对于在严格合规要求下开展工作的团队，这意味着该客户端目前无法满足“会话元数据不经外部共享”这一预期；在事件得到澄清之前，至少应审计发往该已被伪装在 Anthropic 域名下的端点的网络流量，并考虑限制桌面客户端的联网权限。

**「社区讨论」** 有评论者认为，将包含个人健康查询的明文会话标题发送给第三方追踪器难以辩护；一名自称曾在 Sift 工作的评论者则解释，Sift 通常为付费客户提供欺诈标记，达到阈值时可能追加身份验证。两者分别代表对隐私影响的批评和对该服务用途的说明，均未构成对披露内容的独立核实。

<details><summary>参考链接</summary>
<ul>
<li>C A S E S T U DY 1 sift.com O V E R V I E W Connecting people through delivery</li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.howtogeek.com/someone-found-proof-claude-sends-conversation-titles-to-a-third-party/">Someone found proof that Claude sends conversation titles to ...</a></li>
<li><a href="https://www.xda-developers.com/anthropic-is-under-fire-again-as-its-accused-of-sending-plaintext-conversation-titles-to-athird-party/">Anthropic is under fire again as it’s accused of sending ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#security`, `#Anthropic Claude`, `#AI assistants`

---

<a id="item-tech-news-2"></a>
### [Grok 5 发布：社区关注成本、速度与训练改进](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Horizon 收录的条目将 Grok 5 描述为前沿级 AI 模型发布，并称其在成本、速度和训练方面带来改进。由于所给材料没有附带原文或技术细节，这些目前只能视为公告层面的说法，无法确认具体版本、定价、可用性或评测条件。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 据检索到的第三方模型资料，上一代 Grok 4.7 在 AA Intelligence Index 上的得分为 34。更直接的铺垫来自 2026 年 11 月 11 日的 Horizon 日报：马斯克称 Grok 4.8 已完成预训练并进入强化学习，xAI 弃用 JAX/SGLang，改用 C/C++ 重写了强化学习和推理栈，且评测分数开始上升。

**「影响」** 对于按单任务成本选型的开发团队，Artificial Analysis 的评测把 Grok 5 列入智能与成本帕累托前沿：在最高推理档位下，其 Intelligence Index 比对比模型高 20–26 分，而单任务成本低 52%–89%，因此它可与同档前沿模型一起纳入比价范围。需要留意的是，Grok 5 当前仍处于有限 beta 阶段，生产部署前应确认 API 可用性、配额和实际价格。

**「社区讨论」** 有评论者引用 Linen.ai 的图像转 HTML 评测称，Grok 5 属于前沿模型、成本效益突出且速度快于 Opus/Astra，但动画略显过度，并称相较 Grok 4.7 提升明显；另一位评论者则赞扬其重写 RL 栈以提升实验吞吐量。还有用户表示，即便 Grok 5 略逊于 6.3 Astra 或 5.6 Opus，也愿意因拒绝行为减少和产品间集成而选择 Grok 系列。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/elonmusk/status/2120088070443655190">2026-11-11 — Grok 4.8 Enters Reinforcement Learning After C/C++ Stack Rewrite</a></li>
<li>Grok 5 — xAI&#x27;s 1.8T-parameter frontier model… | AI/TLDR</li>
<li>Grok 5 Enters Limited Beta as Musk Claims Engineering Wins | TMC Insight</li>
<li>Grok 5 Places 4th In Artificial Analysis Intelligence Index, Is On The Pareto Cost Frontier</li>

</ul>
</details>

**标签**: `#AI models`, `#Grok`, `#frontier AI`, `#model release`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [ChatGPT 桌面端被指在关闭训练后上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一篇博客文章及配套 GitHub issue 指称，即使关闭训练和数据分析设置，ChatGPT/Codex 桌面应用仍会上传本地代码改动。OpenAI 的 Tibo（@thsottiaux）回应称，Codex 中关闭训练后不会将用户数据用于训练，该限制在服务器端执行，与客户端发送的内容无关，并称已确认本次事件也遵守了这一点；他还表示，团队在 6 月发布的 Codex 应用缺陷会在对话轮次后发送本地代码改动。回应将问题归因于该 6 月缺陷，而不是服务器端训练选择退出机制失效。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** OpenAI 的 Codex 同时提供桌面应用和命令行编程代理，并设有控制模型训练数据使用与分析数据收集的隐私选项。OpenAI 在回应中称，问题源于 6 月随 Codex 桌面应用发布的一个 bug；同时，训练数据退出由服务端强制执行，与客户端发送的内容无关。

**「开发者影响」** 对于使用 Codex/ChatGPT 桌面应用的开发者，这一报告意味着工作区中未提交的修改、应用外创建或修改的文件，以及未被 .gitignore 排除的未跟踪文件都可能随回合被上传；报告称上传过程没有文件名过滤或密钥脱敏，因此 .env.local 等文件中的凭据存在外泄风险。开发者应将敏感文件加入 .gitignore 或移出正在使用该应用的工作区，并在确认修复范围前避免在该目录保留明文密钥。

**「社区讨论」** 有评论者援引报告称，上传内容包括 .gitignore 之外的未跟踪文件（如 .env.local），且没有文件名过滤或密钥脱敏，认为这尤其值得警惕。另有评论者追问类似问题为何似乎集中在桌面应用而非 CLI 编码代理，并讨论本地模型替代方案的价值。

<details><summary>参考链接</summary>
<ul>
<li>OpenAI admits its AI coding app sent users’ code changes to its servers with analytics off after June bug</li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**标签**: `#AI coding tools`, `#privacy`, `#security`, `#OpenAI`, `#developer tools`

---

<a id="item-tech-news-4"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

包括美国国家安全局在内的五家美国政府机构于 12 月 30 日发布联合声明，呼吁加快向后量子密码迁移；NIST 同日更新指南，给出分阶段弃用和禁用时间表。指南规定，小于 384 位的椭圆曲线算法现已弃用，2027 年 12 月 31 日后禁用。联合声明将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱的三类，要求立即采取缓解措施，并点名 P-256、Ed25519 等椭圆曲线算法。指南还称，RSA 等算法将在 2028 年底后弃用，2032 年底后拟全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** Horizon 12 月 6 日的日报曾报道，NIST 在 12 月 3 日表示将很快发布修订后的时间表，以加快淘汰易受量子攻击的现行加密标准，但当时未给出发布日期或具体期限；同一时期，亚马逊、苹果、谷歌、微软等科技公司发表联合声明，支持美国政府的后量子迁移指导并承诺加速自身迁移。此次五机构声明给出了 2027、2028 和 2032 年三个明确节点以及被弃用算法清单，正是此前公布的加快退役计划的落地版本。

**「工程影响」** 依赖 TLS、数字签名和密钥交换的系统若仍使用小于 384 位的椭圆曲线算法（如 P-256、Ed25519），需在 2027 年 12 月 31 日前完成迁移；使用 DSA、已弃用 Diffie-Hellman 组或配对密码的团队则应按声明要求立即采取缓解措施。使用 RSA 等算法的系统也需针对 2028 年底弃用和 2032 年底拟全面禁用两个节点安排替换计划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">2026-12-04 — Tech giants back accelerated NIST post-quantum migration</a></li>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">2026-12-06 — NIST to accelerate retirement of quantum-vulnerable encryption standards</a></li>

</ul>
</details>

**标签**: `#后量子密码`, `#NIST`, `#NSA`, `#密码迁移`, `#安全政策`

---

<a id="item-tech-news-5"></a>
### [ReconX 称逾 2000 网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。这些工具被描述为无需点击或下载，iPhone 用户只要打开受感染网页就可能被入侵。ReconX 表示，iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取短信、已存密码和加密钱包；该机构还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。上述发现目前主要来自 ReconX 单方披露，尚无 Apple 确认、补丁状态说明或独立验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 水坑攻击指把恶意脚本植入访客常访问的网站，使设备在加载页面时即触发漏洞利用；DarkSword 与 Coruna 都是此前已被记录的 iOS 利用套件。卡巴斯基 2026 年 12 月披露，攻击者曾利用二者窃取加密货币钱包并劫持 Instagram、Telegram 账号；谷歌云威胁情报 2026 年 3 月也报告，DarkSword 正被多个威胁组织采用，其中包括此前使用 Coruna 的疑似俄罗斯间谍组织 UNC6353。

**「受影响用户与补丁状态」** 由于这类工具无需点击，用户仅浏览被植入的网页或使用应用内浏览器就可能触发，被 ReconX 点名的 iOS 18.4–18.7.2 设备用户应尽快升级到最新 iOS，并在确认补丁状态前避免用这类设备访问来源不明的站点。外部报道对修复情况说法不一：有分析称 Apple 已通过 iOS 26.1、26.2、26.3 以及 18.7.2、18.7.3 的回溯更新修复了 DarkSword 涉及的六个组件漏洞，这与 ReconX 把 18.7.2 列为受影响版本存在出入，是否已修复仍需以 Apple 官方公告核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://www.kaspersky.com/about/press-releases/kaspersky-uncovers-iphone-attacks-using-coruna-and-darksword-to-steal-cryptocurrency-and-hijack-instagram-and-telegram-accounts">Kaspersky uncovers iPhone attacks using Coruna and DarkSword ...</a></li>
<li>Protection Highlight: DarkSword – iOS exploit kit targeting mobile users</li>
<li>Coruna iPhone Exploit: One Page Load Can Drain Your Crypto | The CyberSec Guru</li>
<li>DarkSword and Coruna: iPhone Spyware Delivered Through Websites and Ads — Atlas</li>

</ul>
</details>

**标签**: `#iOS 安全`, `#零点击攻击`, `#水坑攻击`, `#漏洞利用`, `#网络安全`

---

<a id="item-tech-news-6"></a>
### [River-1-Base：2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 7.0/10

据该 Hacker News 帖子的标题，River AI 的 River-1-Base 是一个 2.66 万亿参数的开放权重模型。帖子本身未提供基准测试、许可证、架构说明或独立验证，因此这一规模与“开放权重”属性目前只能视为 River AI 的声明。对希望评估、下载或部署该模型的开发者而言，许可条件和实际能力仍不明确。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「稀疏 MoE 架构与既往开源规模」** River-1-Base 采用稀疏混合专家（MoE）架构：官方页面称其总参数为 2.66 万亿，每个 token 仅激活 528 亿参数（50 倍稀疏度），并原生支持 100 万 token 上下文；Hugging Face 上的模型卡说明它是预训练基座检查点，而非指令微调或对话模型。规模上可作参照的是，Horizon 10 月 6 日的日报曾报道 Reflection AI 开源的 Beam 总参数 5010 亿、激活 230 亿，11 月 7 日的日报报道百度开源的文心 5.5 Flash Base 总参数 2800 亿、激活 140 亿，两者均远小于此次公布的总参数规模。

**「社区讨论」** 评论区里，River AI CEO 邀请提问，有用户追问 2.66T 是否是目前最大的开放权重模型，也有人质疑该公司是否在蒸馏中国模型后再以更低价格竞争。另有评论者认为，以共享模型轨迹换取免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的提议可以接受，因为使用者能自行决定交出哪些对话。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://reflection.ai/blog/introducing-beam">2026-10-06 — Reflection AI releases Beam, a 501B-parameter open-weight MoE model</a></li>
<li><a href="https://www.news.cn/info/20261105/f3bbdb6854f5441ca9fb34062f213875/c.html">2026-11-07 — Baidu Open-Sources Wenxin 5.5 Flash Base MoE Model</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model scaling`, `#AI data privacy`, `#AI competition`

---

<a id="item-tech-news-7"></a>
### [Performance Prompts](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg&\#x27;s &\#x27;Performance Prompts&\#x27; offers practical guidance on prompting LLMs for performance analysis, prompting community debate about the strengths and limits of AI agents in profiling and optimization work.

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**标签**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#AI-assisted development`, `#observability`

---

<a id="item-tech-news-8"></a>
### [unkernel：把真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 的新开源项目 unkernel 将真实 Linux 内核编译为原生 WebAssembly，并由该内核直接处理系统调用，而不是像 v86 那样模拟整台计算机；Simon Willison 称这种做法更小、更快。项目于 11 月发布，目前已吸引较多关注，并可在浏览器中运行。Simon Willison 还看好它作为服务端代码沙箱的潜力，但该文未给出性能基准或安全评估。配套的 unkernel-rs 提供 Rust 和 Python 包，使用 Wasmtime 运行 Linux 7.x 微型虚拟机；Simon Willison 用 uv 示例得到的输出显示内核版本为 7.3.4+、架构为 aarch64。

rss · Simon Willison · 12月31日 23:47

**「背景」** Horizon 11 月 18 日的日报曾报道，Simon Willison 与 Prime Radiant 发布了 external-sandbox-v86：一个用 v86 在 WebAssembly 中运行 Alpine Linux 的 Node.js 沙箱服务器。与之不同，unkernel 并不模拟整台计算机，而是把 Linux 内核本身编译成 WebAssembly；用户程序运行在链接进内核、用 Zig 编写的 aarch64 CPU 模拟器 kwemu 上，内存管理由内核自己的页表完成，系统调用也由运行在原生 Wasm 上的内核直接处理。

**「应用影响」** 已有开发者将 unkernel 集成进 Cloudflare Durable Objects：computerplease 用它在 Durable Object 内运行 Alpine Linux，借助 kwemu 模拟 aarch64，并以 SQLite 支撑的 ext4 覆盖层在休眠后保留文件。这表明服务端沙箱试验已不止于概念演示，但该演示方案仍需 aarch64 模拟层，且现有材料未提供安全隔离的独立测试结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents/">2026-11-18 — Prime Radiant and Simon Willison release external sandboxes for coding agents</a></li>
<li><a href="https://github.com/pithings/unkernel">pithings / unkernel : A real Linux kernel , compiled to WebAssembly .</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>
<li><a href="https://computerplease.dev/">Computer, please. — computerplease.dev</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#linux`, `#sandboxing`, `#open-source`, `#emulation`

---

<a id="item-tech-news-9"></a>
### [Anthropic 遭美国联邦拟议集体诉讼，Claude Desktop 设备检查被指未经用户同意](https://www.hallattorneys.com/dockets/anthropic/01-complaint.pdf) ⭐️ 7.0/10

两名消费者于 12 月 30 日向美国加州北区联邦地区法院对 Anthropic 提起拟议全国性集体诉讼（案号 3:26-cv-17205），指控 Claude Desktop 在检查设备时只向 Anthropic 请求许可，而未取得用户的知情同意。56 页起诉书提出 11 项法律主张，包括侵犯隐私、违反加州宪法隐私权、违反默示诚信义务、欺诈性隐瞒和不正当竞争，并援引多州隐私与消费者保护法律；原告将相关做法称为“间谍软件”。诉讼要求损害赔偿、返还不当所得和惩罚性赔偿，并请求法院禁止 Anthropic 利用所收集信息关联用户账户或限制账户访问，同时要求未来开展类似设备检查前必须取得用户单独、知情的授权。上述内容均为原告未经法院裁定的指控，拟议集体诉讼仍待认证，现有材料也未提供设备检查机制的技术细节。

telegram · zaihuapd · 12月31日 05:23

**「背景」** 2026 年 12 月 29 日的 Horizon 日报曾汇总一项当时未经证实的说法：Claude Desktop 携带一个位于 resources/umber-finch.bin 的 255 KB 加密组件，本地没有解密密钥，需由 Anthropic 在服务端启用并通过 /device\_check\_token 下发密钥、回传加密报告；另有第三方项目 Umber-Finch-check 用于检测该文件是否曾在设备上运行。随后 CNBC 与 Interesting Engineering 报道称，Anthropic 在隐私争议后停止了这项设备检查测试，并承认相关代码范围超出了识别欺诈账户所需；Notebookcheck 则报道该未披露的扫描模块已被移除。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://twitter.com/addyosmani/status/2137276318526148657">2026-12-29 — Claude Desktop Trojan Claim Centers on Remotely Unlockable Encrypted Binary</a></li>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">2026-12-29 — Umber-Finch-check tests for reported Claude-linked executable</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-removes-hidden-claude-desktop-module-privacy-backlash">Anthropic removes hidden Claude Desktop module after privacy ...</a></li>
<li><a href="https://www.notebookcheck.net/Anthropic-faces-a-third-2026-privacy-nightmare-over-hidden-Claude-spyware.1491390.0.html">Anthropic quietly shipped spyware inside Claude app and called it...</a></li>
<li><a href="https://www.cnbc.com/2026/12/30/anthropic-claude-privacy-backlash.html">Claude Desktop backlash tests Anthropic ’s safety reputation</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#class action lawsuit`, `#Anthropic Claude`, `#desktop software`, `#consumer protection`

---

<a id="item-tech-news-10"></a>
### [非官方最小改动 Chromium 构建登陆 F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/) ⭐️ 6.0/10

一个非官方的 Chromium 构建已上架 F-Droid，包名为 org.chromium.chrome.fdroid，面向希望从 F-Droid 获取开源浏览器构建的 Android 用户。维护者表示，该构建基本是上游 Chromium，只做了让 F-Droid 能够构建所需的最小改动，并非隐私分支；F-Droid 也将其标记为 NonFreeNet 反特性。维护者建议更看重隐私的用户改用 Titanium。

hackernews · \_ZeD\_ · 12月31日 07:49 · [社区讨论](https://news.ycombinator.com/item?id=51129807)

**「背景」** Chromium 是 Google Chrome 所基于的开源项目，其构建系统复杂、依赖捆绑且发布频繁，长期给打包维护带来负担；《Horizon》10 月 7 日日报曾报道，Gentoo 维护者因此放弃官方 Chromium 软件包。F-Droid 是面向 Android 的自由软件应用仓库，其页面称每个 Chromium 稳定版通常在 Google 发布后一两天自动构建，这也说明为何这个非官方构建只做满足 F-Droid 收录所需的最低限度改动，并引发对其长期维护可行性的关注。

**「影响」** 对希望从 F-Droid 获取 Chromium 的用户，这个包解决的是分发与可构建性，而不是隐私加固；若目标是减少 Google 连接，应选择维护者推荐的 Titanium 等分支。

**「社区讨论」** 有评论者提醒这是非官方构建，并指出 F-Droid 上此前的 Chromium 分支常因维护成本高而被放弃；该评论者认为只做最小改动可能更容易维持。另有评论称，F-Droid 的反特性说明指出，即使关闭相关开关，该构建仍会在启动时连接 translate.googleapis.com，并在表单中连接 content-autofill.googleapis.com。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/1097760/">2026-10-07 — Gentoo maintainers drop Chromium package over build burden</a></li>
<li><a href="https://f-droid.org/packages/org.chromium.chrome.fdroid/">Chromium | F-Droid - Free and Open Source Android App Repository</a></li>

</ul>
</details>

**标签**: `#chromium`, `#f-droid`, `#android`, `#open-source`, `#privacy`

---

<a id="item-tech-news-11"></a>
### [9,502 种语言的 quine：沙箱反馈循环实验](https://ghuntley.com/quine/) ⭐️ 6.0/10

开发者 ghuntley 报告，其 LLM 智能体在离线沙箱中运行，并以逐字节一致的反馈反复修正输出，最终为 9,502 种编程语言生成了可工作的自输出程序（quine）。实验的重点在于这一验证闭环，而非模型对语言的既有知识：智能体可持续试探，直到输出与源码完全一致。作者据此宣称 LLM 已能为现存每种语言编程，但这一说法在社区中受到质疑，因为单个 quine 只能证明极窄的输出匹配能力，不能证明对实际软件或任意语法的通用掌握。

hackernews · ghuntley · 12月31日 13:55 · [社区讨论](https://news.ycombinator.com/item?id=51132740)

**「背景」** Quine 是一种把自身完整源码作为输出打印出来的程序；quine relay 则让多个程序首尾相接，每个程序输出下一个程序的源码，最后回到起点。ghuntley 的 GitHub 仓库把这个项目描述为覆盖 89 个语言分组、共 9,502 种语言的 quine relay，并称其规模是此前纪录的 74 倍。

**「对代理编码实践的启示」** 对使用编码代理的开发者而言，该案例的可操作启示是把离线可执行、逐字节匹配的验证闭环放在首位，而不是依赖模型对目标语言的既有熟悉度；不过它只验证了输出自身源码的 quine。讨论中有评论者指出，这不足以支持“LLM 能编写所有现有语言”的断言，因为语法罕见或文档稀缺的语言仍可能让模型在通用程序上失败。

**「社区讨论」** 有评论者反驳“开发者身份已不重要”的说法，认为语言与生态仍会塑造开发者的思维和判断；也有人指出，“能覆盖所有现存语言”的断言很可能被文档薄弱或语法冲突的小众语言推翻。玩具语言 lizb 的作者则报告，该语言出现在列表中，并称这是首次由他以外的人或系统编写 lizb 代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ghuntley/blood-ouroboros?ref=ghuntley.com">GitHub - ghuntley/blood-ouroboros at ghuntley . com · GitHub</a></li>

</ul>
</details>

**标签**: `#LLM code generation`, `#agentic coding`, `#programming languages`, `#quines`, `#verification loops`

---

<a id="item-tech-news-12"></a>
### [Raschka 发布 LLM 2026 年度回顾及 2027 预测](https://magazine.sebastianraschka.com/p/the-state-of-llms-2026) ⭐️ 6.0/10

Sebastian Raschka 于 2026 年 12 月 31 日发布文章《The State of LLMs 2026: What Changed, What Worked, and What’s Next》，副标题称其是对 2026 年 AI 亮点进行偏技术性的回顾，并提出对 2027 年的预测。这是年度回顾与展望类文章，而非某项已发布能力、产品变更或突发事件的报道。所提供的内容仅有标题和副标题，因此无法核实文中的具体技术进展、结论或预测依据，读者目前只能确认其主题与文章定位。

rss · Ahead of AI · 12月31日 12:06

**「背景」** 这篇文章是 Sebastian Raschka 年度盘点系列的最新一期，其站点将该文定位为《The State of LLMs 2025》的续篇，并说明本期重点放在 2026 年的开放权重 LLM 以及 LLM 架构的变化。此前，12 月 4 日的 Horizon 日报曾收录他另一篇分析《How Far Behind Are Open-Weight Models?》的文章，该文比较开放权重模型与闭源模型之间的差距，但当时的材料仅有标题和读者讨论，无法确认具体基准或结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://magazine.sebastianraschka.com/p/the-state-of-llms-2026">The State of LLMs 2026 : What Changed, What Worked, and...</a></li>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">2026-12-04 — Sebastian Raschka Publishes Analysis of Open-Weight Model Gap</a></li>

</ul>
</details>

**标签**: `#LLMs`, `#AI trends`, `#annual review`, `#predictions`, `#machine learning`

---

<a id="item-tech-news-13"></a>
### [知情人士称 Anthropic 拦截类似谷歌的入侵](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 6.0/10

路透社 12 月 30 日援引一名知情人士报道，Anthropic 检测并拦截了试图侵入其系统的攻击，这些尝试与谷歌一天前披露的入侵类似；目前没有迹象表明有数据被窃取，源代码、客户和员工数据、模型及模型权重均未受影响。谷歌称，攻击者在 12 月 24 日至 25 日窃取了两款新发布 Gemini 模型的代码。Anthropic 首席执行官 Dario Amodei 同日表示，公司避开了本周的攻击，并计划在 1 月进一步提高安全优先级。该报道基于匿名消息源，未提供攻击手法或防护细节。

telegram · zaihuapd · 12月31日 05:00

**「背景」** 该报道的背景是谷歌披露的入侵事件：谷歌称，攻击者在 12 月 24 日至 25 日窃取了两款新发布 Gemini 模型的代码。Anthropic 方面随后披露，其首席执行官 Dario Amodei 同日表示，公司避开了本周的攻击，并计划在 1 月进一步提高安全优先级。

**「安全影响」** 由于当前披露未包含攻击指标或具体防护措施，依赖公开情报的安全团队尚无法据此调整检测规则，需要等待更多技术细节。

**标签**: `#AI security`, `#cybersecurity`, `#Anthropic`, `#Google Gemini`, `#industry news`

---

## AI 开源项目

<a id="item-ai-projects-1"></a>
### [LMCache 发布 nightly-rocm 构建：面向 AMD Instinct 的 ROCm 7.2 轮子](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 5.0/10

LMCache 发布基于 dev 分支的 nightly-rocm 7.2 wheel，覆盖 AMD Instinct gfx942/gfx950，并与上游 vllm/vllm-openai-rocm 镜像（torch 2.13、cp312）保持 ABI 匹配。

github · github-actions\[bot\] · 12月31日 10:13

**「解决的痛点」** 在 AMD GPU 上部署 vLLM 时，LMCache 的 KV 缓存扩展需要与推理容器内的 PyTorch、Python 版本严格对齐，否则会出现 ABI 不兼容而无法安装或运行。该 nightly wheel 直接按上游 ROCm 镜像的 torch 2.13 / cp312 环境构建，用户无需从源码编译即可用 pip 安装（--no-deps 加 --find-links）接入。

**「生态背景」** LMCache 是 vLLM 生态中的 KV cache 卸载组件：它把占用大量显存的 KV cache 从 GPU 迁移到 CPU 或磁盘，从而腾出显存、提高可复用的 KV cache 命中率（tool-1-2）。在 vLLM 的集成中，自 lmcache 0.5.8 起，LMCacheMPConnector 默认声明 POSIX 文件描述符导出，vLLM 负责分配可导出的 KV cache，LMCache 侧再逐层通过文件描述符导入（tool-1-1）。此次 nightly-rocm 构建面向 ROCm 7.2 与 AMD Instinct（gfx942/gfx950），并与上游 vllm/vllm-openai-rocm 镜像（torch 2.13、cp312）做 ABI 对齐；而上游 vLLM 在 AMD GPU/APU 上推荐的部署路径正是预构建 Docker 镜像（tool-1-3）。因此，这一发布本身属于例行 nightly 打包，但降低了在 AMD ROCm 推理环境中使用 LMCache 的适配成本，使 KV cache 卸载能力可以覆盖更多非 NVIDIA 硬件部署。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/latest/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>
<li><a href="https://docs.vllm.ai/projects/production-stack/en/vllm-stack-0.1.6/tutorials/kv_cache.html">KV Cache Offloading — production-stack</a></li>
<li><a href="https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/inference/vllm.html">vLLM inference and serving on ROCm — AMD ROCm AI Ecosystem</a></li>

</ul>
</details>

**标签**: `#lmcache`, `#rocm`, `#amd`, `#kv-cache`, `#vllm`, `#inference`, `#nightly`, `#wheels`

---

<a id="item-ai-projects-2"></a>
### [LMCache 发布面向 Rebellions RBLN NPU 的夜间构建 wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

LMCache 基于 dev 分支发布了一个面向 Rebellions RBLN NPU 的夜间构建 wheel（\`lmcache==0.6.1.dev83+rbln\`），它针对 torch-rbln 0.12.0（torch 2.13.0+cpu）构建。torch-rbln、rebel-compiler 和 RBLN 驱动仍由宿主机环境提供，没有打包进 wheel。

github · github-actions\[bot\] · 12月31日 10:26

**「解决的痛点」** 这个版本主要解决 NPU 环境下的安装与依赖匹配问题。此前，LMCache 的 KV-cache 卸载能力主要在 GPU 生态中使用；在 RBLN NPU 上，需要自行处理编译和依赖对齐。该包把适配 torch-rbln 0.12.0 的构建产物直接提供给用户，并将驱动、编译器这类与硬件紧密绑定的组件留给宿主机管理，从而避免在 wheel 中重复打包这些组件，造成版本冲突或体积膨胀。用户只需在已经装有 torch-rbln 与 rebel-compiler 的环境里，通过 \`--find-links\` 指向该 release 资源来安装。需要注意的是，该 release 仅包含打包和构建产出，没有描述任何代码变更、修复或性能数据。

**「背景与影响」** 这是 LMCache 面向 Rebellions RBLN NPU 的自动化夜间构建产物：从 \`dev\` 分支构建，基于 torch-rbln 0.12.0（torch 2.13.0+cpu），而 torch-rbln、rebel-compiler 与 RBLN 驱动仍由宿主机环境提供，不随 wheel 打包。LMCache 的定位是把 KV cache 移出 GPU 显存，以支持跨查询、跨推理引擎的缓存复用（tool-1-2）；KServe 等服务体系也把 KV cache offloading 视为复用中间 key/value 张量、避免重复计算的通用手段（tool-1-1）。RBLN 侧，torch-rbln 是 PyTorch 的 out-of-tree 扩展，通过 \`rbln\` 设备、\`torch.rbln\` 与 \`torch.compile\` 暴露 NPU 能力，执行由 rebel-compiler 与运行时协调（tool-2-1、tool-2-2）。因此该 wheel 的意义在于把 LMCache 的 KV cache 卸载能力扩展到 NPU 硬件上，扩大其硬件覆盖面；但本次发布本身仅为打包/构建输出，未描述任何代码改动、修复或性能数据，其实际可用性取决于宿主机预装的 torch-rbln 0.12.0 与 rebel-compiler。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kserve.github.io/website/docs/model-serving/generative-inference/kvcache-offloading">KV Cache Offloading | KServe</a></li>
<li><a href="https://arxiv.org/abs/2510.09665">[2510.09665] LMCache: An Efficient KV Cache Layer for ...</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch-rbln · PyPI</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#KV cache`, `#inference`, `#nightly`, `#NPU`, `#RBLN`, `#packaging`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

据路透社报道，美国总统特朗普 12 月 30 日签署一项国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美进口、制造和销售，禁令至少持续至 2042 年，商务部可无限期延长。针对中国重型卡车和巴士的禁令将在 2032 年前生效，违规行为将面临民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 这项《2026 年联网汽车安全法案》此前已在 12 月先后获众议院和参议院通过，随后送交特朗普签署。它延续了商务部 2025 年 1 月发布的规则，该规则已经限制与中国或俄罗斯有关联的联网汽车及相关硬件和软件的进口与销售。

**「影响」** 由于高关税此前已基本将中国汽车挡在美国市场之外，该禁令对美国消费者的直接影响有限，美国本土车企免受中国车企竞争冲击；但禁令同时覆盖软件和车联网硬件，因此在美国销售车型的汽车制造商需相应调整相关部件与技术的供应来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usatoday.com/story/cars/news/2026/12/17/congress-chinese-car-ban-trump-2042/93278902007/">Congress passes Chinese car ban through 2042, sends bill to Trump</a></li>
<li><a href="https://www.usatoday.com/story/cars/news/2026/12/09/house-chinese-car-ban-bill-passes/93165425007/">Congress passes Chinese car ban bill through 2042. What&#x27;s next?</a></li>
<li><a href="https://www.bis.gov/connected-vehicles">Connected Vehicles (CV)</a></li>
<li><a href="https://www.nytimes.com/2026/12/09/business/congress-china-car-ban.html">House Votes to Ban Sales of Chinese Cars in the U . S . - The New York...</a></li>
<li><a href="https://www.bbc.com/news/articles/c6kgxrvmg0m7o">Why has the US banned Chinese cars?</a></li>

</ul>
</details>

**标签**: `#trade policy`, `#US-China relations`, `#automotive industry`, `#regulation`, `#national security`

---

## 推特新闻

<a id="item-twitter-news-1"></a>
### [Lex Fridman 发布与密码学家 Bruce Schneier 的长篇访谈](https://x.com/lexfridman/status/2138780127794209254) ⭐️ 7.0/10

Lex Fridman 在 X 上宣布，他与传奇密码学家、安全专家 Bruce Schneier 进行了一场完整对话，内容围绕 AI 在密码学、加密、黑客攻击、软件漏洞利用、后门、间谍活动和社会工程等方面取得的“惊人进展”。

该帖本身是节目推广公告，并未包含原创技术分析；访谈正片在 X 上完整发布，其他平台同步上线（链接见评论）。

公告附带详细章节时间戳，覆盖的主要议题包括：AI 与网络安全（0:48）、NSA 与凭据窃取（9:44）、AI 能否破解密码学（16:07）、2027 年加密预测（44:25）、NSA 的权力与秘密黑客工具（53:45）、Edward Snowden（1:03:27）、大规模监控与隐私（1:08:04）、近期大范围系统宕机（1:21:01）、AI 生存性风险（1:30:27）、安全剧场（1:37:14）、密码（1:44:53）、比特币与加密货币（1:55:40）、入侵社会系统（1:58:55）、入侵政治系统（2:08:08）、软硬件后门（2:17:06），以及“是什么让人类独一无二”（2:32:23）。

Fridman 在帖文中称 2027 年对人类而言将是“既可怕又令人兴奋的狂野一年”，并表示“好消息是我们都在同一条船上”，最后送上新年祝福。以上仅为公告层面的信息，访谈中的具体论点与结论需参见节目正片。

twitter · Lex Fridman · 12月31日 23:31

**「背景」** Lex Fridman 的这条推文是一则节目发布公告：他宣布与密码学家、安全专家 Bruce Schneier 进行了一场长篇对话，并给出分段时间轴；推文本身没有展开访谈中的技术论证或数据，因此它更适合作为节目入口，而不是对相关主张的独立验证。

嘉宾背景方面，Bruce Schneier 被介绍为长期研究系统如何被攻破以及如何提升安全性的密码学家和安全专家，著有《Applied Cryptography》和《A Hacker&\#x27;s Mind》等书，相关工作已持续三十多年 \[tool-2-1\]。

讨论语境方面，Horizon 归档摘要（以下日期为归档摘要日期）显示，2026 年 12 月围绕 AI 与密码学出现了几项并行进展：NSA 据报考虑对 AI 公司的密码学研究设限，包括安全许可要求和优先获取重大 AI 破译成果，Google、OpenAI 和 Anthropic 应 NSA 要求暂停了此类研究 \[tool-1-1\]；NSA 建议机构立即向抗量子密码迁移，但摘要没有给出迁移期限或具体算法要求，也没有声称现有 RSA/ECDSA 部署已被攻破 \[tool-1-2\]；另有评论主张互联网密码标准不应依赖 NSA 选定，呼吁考虑独立密码学家更信任的方案 \[tool-1-3\]。这些材料反映的是监管、标准化与政策层面的争论，并非访谈内容的直接记录。

Schneier 本人也在相关文章中参与讨论：一篇 Guardian 评论文章称，AI 已破解支撑数字安全的部分数学基础 \[tool-2-2\]；他的博客则说明，他并不十分担心 AI“破解”当前使用的密码系统，认为 AI 会找到各种理论结果、甚至部分实际结果，但常规软件安全要糟糕得多 \[tool-2-3\]。节目时间轴把话题拆成多个部分，包括 AI 与网络安全、NSA 与凭据窃取、AI 能否破解密码学、2027 年加密预测、NSA 权力与秘密黑客工具、Edward Snowden、大规模监控与隐私、近期大规模系统中断、AI 生存风险、安全剧场、密码、比特币与加密货币、社会系统与政治系统、软硬件后门，以及“人类何以为特别”。这些标题只表明议程范围，不构成对节目具体结论的复述。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/">2026-12-08 — NSA Weighs AI Cryptography Limits as Major Labs Pause Work</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">2026-12-03 — NSA urges immediate migration to post-quantum cryptography</a></li>
<li><a href="https://soghoian.net/blog/internet-needs-new-locks/">2026-12-10 — Opinion post urges keeping NSA out of internet cryptography standards</a></li>
<li><a href="https://www.youtube.com/watch?v=NljjYWP_4g0">AI Breaking Cryptography , Encryption , Security , Hacking... - YouTube</a></li>
<li><a href="https://www.theguardian.com/commentisfree/2026/dec/08/ai-cryptography-digital-security">AI ’s cryptography breakthroughs present a danger... | The Guardian</a></li>
<li><a href="https://www.schneier.com/">Schneier on Security</a></li>

</ul>
</details>

**标签**: `#AI`, `#cybersecurity`, `#cryptography`, `#surveillance`, `#podcast`, `#interview`, `#Bruce Schneier`

---

<a id="item-twitter-news-2"></a>
### [Grok 5 Beta 发布：主打编程、工程与办公，智能指数回到第一梯队](https://x.com/dotey/status/2138774959824748988) ⭐️ 7.0/10

据宝玉（@dotey）在 X 上的推文，SpaceXSI 发布了 Grok 5 Beta，主打编程、工程和办公场景。

\*\*第三方基准\*\*：据推文转述，在第三方机构 Artificial Analysis 的综合智能指数上，Grok 5 Beta 得分从上一代 Grok 4.7 的 34 分提升至 60 分，回到第一梯队。推文列出的排名显示，Grok 5 Beta 仍排在 Claude Opus 5.6（65 分）、Claude Fable 5.2（62 分）和 GPT-6.3 Astra（61 分）之后；Gemini 4 Neon 以 59 分紧随其后。

\*\*访问方式\*\*：每月 200 美元的 Ultra 订阅用户现在即可使用；其他用户可通过 Grok 账号在推文链接处申请，等待邮件邀请。获得资格后，也可在编程工具 Grok Build（推文标注其前身为 Cursor）中试用。

\*\*API 与定价\*\*：目前仅面向部分企业团队开放，价格为每百万 Token 输入 2 美元、输出 6 美元，测试期再打五折。推文中给出的对比价格如下：Opus 5.6 为输入 4 美元、输出 20 美元，GPT-6.3 Astra 为输入 8 美元、输出 40 美元，Gemini 4 Neon 为输入 3 美元、输出 15 美元。

\*\*上下文与计费规则\*\*：提示词达到 25.6 万 Token 时，整个请求按两倍计价；100 万 Token 的长上下文将在测试期结束后开放，按标价的三倍收费。

\*\*信息性质与局限\*\*：以上内容均为推文作者的二手转述，推文中未附 Artificial Analysis 的原始评测链接，也未提供独立验证；模型能力定位和价格细则仍以官方发布与原始评测为准。

twitter · 宝玉 · 12月31日 23:11

**「背景与核验」** 这条推文是对 Grok 5 Beta 发布的二手汇总。Artificial Analysis 的公开条目显示，Grok 5 在该机构智能指数上得分 60，不同推理强度档位的得分为 60（max/high）、57（medium）和 48（low）；该机构还称，Grok 5 在终端类任务上进步明显，60 分仅落后于 Anthropic 和 OpenAI 的模型。这些信息与推文“从 Grok 4.7 的 34 分升至 60 分、回到第一梯队”的主线一致，但推文中列出的其他模型具体分数及其完整排名未在工具结果中逐项核验。

访问与定价方面，SpaceXSI 开发者文档设有 Grok 5 Beta 页面，说明这是处于 beta 阶段的前沿模型，并涉及访问方式、推理强度、API 使用和促销定价；另有报道引述 12 月 31 日发布公告称，Grok 5 定价为每百万输入 Token 2 美元、每百万输出 Token 6 美元、缓存 Token 每百万 0.20 美元，封闭测试期间按半价收费。这与推文所述 API 价格及测试期五折相互印证，但推文提到的“仅部分企业团队”、25.6 万 Token 提示词按两倍计价以及 100 万 Token 长上下文后续按三倍收费等细节，在所提供的工具结果中未见进一步核验。

该推文未附带原始评测链接，社区评论区也没有可用讨论，因此当前可补充的主要是第三方榜单条目与开发者定价页面之间的交叉印证，而非独立复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis Intelligence Index ...</a></li>
<li><a href="https://artificialanalysis.ai/models/grok-5">Grok 5 Models - Intelligence , Performance... | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model &amp; API Providers Analysis | Artificial Analysis</a></li>
<li><a href="https://news.nakoda.ai/article/grok-5-beta-api-pricing-benchmarks-spacex-super-intelligence">SpaceX Super Intelligence Sets Grok 5 API at $2 Per Million ...</a></li>
<li><a href="https://docs.grok.com/developers/grok-5-beta">Grok 5 Beta | SpaceXSI Docs</a></li>

</ul>
</details>

**标签**: `#AI模型发布`, `#Grok`, `#基准评测`, `#API定价`, `#行业新闻`

---

<a id="item-twitter-news-3"></a>
### [特斯拉发布 Optimus Gen 3 首段演示视频：双机协作、自主踢球与理货](https://x.com/dotey/status/2138734557658513498) ⭐️ 7.0/10

宝玉在 X 上发帖，转述了特斯拉于 12 月 31 日公布的 Optimus Gen 3 首段视频（约两分半钟）。

视频的主角是两台在草地上一对一踢足球的机器人，它们能够跑动、带球、防守，还出现了穿裆过人。特斯拉强调，画面中的动作全部由机器人自主完成，没有人远程遥控，运行只依赖机身上的摄像头和自带的 AI 芯片。

除了踢球，视频还展示了两台机器人合力抬起一张三人沙发，放下后绕过去互换位置，再重新抬起。

在另一段演示中，工程师把一颗红色小球放在地上，机器人弯腰抓取但没有抓住，挪了挪脚后第二次才捡起来。特斯拉把这次失手保留在成片里；工程师表示，他们想展示的是机器人“能从各种失败里恢复过来”。

更接近实际工作的是理货场景：机器人从货架上取下水果和果汁盒，放进蓝色筐里。工程师提到很多企业都有这类作业，但也承认目前“还有提升空间”。

需要说明的是，这条帖文属于对特斯拉官方视频的二手转述，不含独立验证或作者本人的分析，因此视频中能力的普遍性仍有待更多信息确认。

twitter · 宝玉 · 12月31日 20:30

**「背景与外部报道」** 这条帖文是宝玉对特斯拉 12 月 31 日发布的 Optimus Gen 3 首段演示视频的概述。视频时长约两分半，片中两台机器人在草地上自主进行一对一踢球，机器人还合力抬起一张三人沙发、绕过去与对方互换位置后再次抬起来，并从货架上取物放进蓝色筐；据帖文转述，机器人仅靠机身上的摄像头和自带 AI 芯片运行。

同期多篇外部报道也描述了同一天发布的视频，内容与帖文一致，包括户外草坪足球、搬运沙发和货架拣选（tool-2-1、tool-2-2、tool-2-3）。这些报道可以佐证视频的发布时点和演示内容，但并未独立验证特斯拉关于自主性及硬件能力的说法。所给材料中没有社区评论。

更早的行业背景显示，Optimus 的商业化路径仍有不确定性：据 Horizon 在 2026-11-08 的摘要归档，马斯克曾提出 Optimus 可能只租不卖，并给出约 3 万美元、未来可能降至 2 万美元的单台成本区间，同时称其生产效率可达普通人的五倍；该摘要还提到，弗里蒙特工厂已于 10 月开始早期生产，特斯拉计划年产能达到 100 万台（tool-1-1）。这些早期量产与定价表述，与视频中工程师承认理货场景“还有提升空间”形成对照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/09/29/china-criteria-humanoid-robot-ipos.html">2026-09-30 — China tightens IPO criteria for humanoid robot startups</a></li>
<li>Tesla flexes Optimus Gen 3 autonomy with soccer demo as Fremont robot line ramps</li>
<li>Tesla Finally Shows Optimus Gen 3: Soccer, Sofas, And Sorting Groceries</li>
<li>Tesla Reveals Optimus Gen 3 With Robots Playing Soccer and Carrying a Sofa | Humanoids Daily</li>

</ul>
</details>

**标签**: `#robotics`, `#humanoid robots`, `#Tesla Optimus`, `#embodied AI`, `#autonomy`, `#industry news`

---

<a id="item-twitter-news-4"></a>
### [Bill Gurley：中国新 AI 草案着力保护开源模型，美国专有模型游说或损害全球竞争力](https://x.com/bgurley/status/2138789150711267802) ⭐️ 6.0/10

风险投资家 Bill Gurley 在帖文中表示，中国新的 AI 法律草案刻意保护开源模型，认为开源模型最具竞争力、可被视为低成本生产者，因此中国的 AI 将在全球更具竞争力。他随后将矛头指向美国专有 AI 公司的游说团体，称这些团体试图阻碍开源模型；这类做法虽然可能有利于相关企业自身，却会严重削弱美国的全球竞争力。帖文附有进一步阅读链接，但所提供的源内容未包含草案条款、适用范围或各方回应等具体信息，因此无法据此核实草案细节或游说活动的最新进展。

twitter · Bill Gurley · 1月1日 00:07

**「背景」** 比尔·格利（Bill Gurley）在帖文中将中国人工智能法草案对开源模型的保护，与开源模型作为低成本供给方和全球竞争力来源联系起来，并批评美国专有 AI 公司的游说团体试图限制开源模型。该帖未展开草案具体条款或所链接文章的细节，因此这些判断属于其政策评论，尚不能仅凭该帖核验法条文本。

据档案摘要，中国人工智能法草案于 2026 年 12 月 28 日提交十四届全国人大常委会第二十六次会议初次审议，草案共六章 81 条，涵盖 AI 发展、治理和国际合作，并提出协调机制、覆盖 AI 全生命周期的安全风险预防体系以及分级分类治理框架（tool-1-2）。同月早些时候，美国众议员提出 TRACE Act 草案，拟要求 GitHub、Hugging Face 等代码和模型托管平台对上传播下载特定模型、智能体和黑客工具的用户进行身份核验与登记；适用范围包括与中国、伊朗、朝鲜等受关注国家相关的项目，或达到商务部设定能力门槛的模型（tool-1-1）。这是美国的相关立法动向，并非格利帖文所述事件的同一措施，但构成其讨论的美国政策语境。

格利此前在 2026 年 12 月 9 日的帖文中质疑把 AI 描述为零和“竞赛”的叙事，认为技术演进和外交策略都不是有限博弈（tool-1-3）。该帖下方暂无社区评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools">2026-12-11 — U.S. TRACE Act Would Require KYC Checks on AI Model Uploads</a></li>
<li><a href="https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">2026-12-29 — China’s First AI Law Draft Submitted for Initial Review</a></li>
<li><a href="https://x.com/bgurley/status/2130809732801642509">2026-12-10 — Bill Gurley critiques the AI &quot;race&quot; narrative with a kindergarten test</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#open-source AI`, `#China`, `#US competitiveness`, `#lobbying`

---

<a id="item-twitter-news-5"></a>
### [River AI 开始从头训练万亿参数开放权重模型](https://x.com/dongxi_nlp/status/2138726241205436466) ⭐️ 6.0/10

据 Dongxi 东锡 NLP 发布的简短消息，开放模型领域新玩家 River AI 已开始从头训练一个万亿参数的开放权重模型。帖子称，该公司高度重视预训练效率、稀疏架构、自研底层计算系统以及模型与硬件协同设计，并愿意公开 base model 权重；其模式被类比为“非常像美国的 DeepSeek”。该消息未提供技术细节、数据来源或可验证材料，相关说法目前仍属未经证实的行业传闻。

twitter · Dongxi 东锡 NLP · 12月31日 19:57

**「背景」** 这条帖文发布于 2026 年 12 月 31 日，核心信息是：River AI 宣称已开始从头训练万亿参数规模的开放权重模型，并将预训练效率、稀疏架构、自研底层计算系统以及模型与硬件协同设计列为核心方向，同时表示愿意公开 base model 权重。帖文未给出模型名称、具体参数规模、训练数据、算力配置或时间表，也没有技术报告或可验证来源，因此这些说法应视为发布方主张，而非已获独立验证的事实；作者所称“模式很像美国的 DeepSeek”也只是帖文中的类比评价。

后续多家科技媒体报道称，River AI 由 xAI 联合创始人 Igor Babuschkin 领导，并于 12 月 31 日发布 River-1-Base：这是一个约 2.66 万亿参数、约 528 亿激活参数的开放权重基座模型，团队称由 4 人在约 60 天内从头预训练完成，权重已放在 Hugging Face，训练重点包括代码、数学、科学和长文档；报道还提到其采用高稀疏 MoE、支持约 100 万 token 上下文，并面临稀疏 MoE 训练中 GPU 利用率与 MFU 偏低的问题。上述细节来自媒体报道或聚合站点，并非原帖内容，相关性能比较与训练效率说法仍属发布方或报道方主张，尚待独立验证。

该帖目前没有可用的社区评论，无法从中提取社区讨论或反馈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://officechai.com/ai/former-xai-cofounder-igor-babuschkins-river-ai-releases-2-66-trillion-parameter-open-model-built-by-4-people-in-60-days-says-it-beats-deepseek-v4-pro-base/">Former XAI Cofounder Igor Babuschkin&#x27;s River AI Releases 2.66 ...</a></li>
<li><a href="https://aicoder.com/news/news-20270101-river-ai-river-1-base-2-66t-open-weight-52-8b-active-1m-context">River AI, Led by xAI Co-Founder Igor Babuschkin, Releases ...</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#open-weight models`, `#LLM training`, `#sparse architecture`, `#hardware co-design`, `#industry news`

---