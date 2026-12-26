---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 67 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 发布：扩展模型、KV 缓存与多后端支持](#item-tech-news-1) ⭐️ 8.0/10
2. [Debian anacron 软件包发现植入后门](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0：Rust 重写与 WebAssembly 应用模型](#item-tech-news-3) ⭐️ 7.0/10
4. [ZeroTier 称系统遭未授权访问并建议重建网络](#item-tech-news-4) ⭐️ 7.0/10
5. [日本数字厅系统遭非法访问，约 30 万人信息或外泄](#item-tech-news-5) ⭐️ 7.0/10
6. [《The Grug Brained Developer》再度分享：倡导控制软件复杂度](#item-tech-news-6) ⭐️ 6.0/10
7. [NixOS 论坛用户报告伪装成更新服务的后门](#item-tech-news-7) ⭐️ 6.0/10
8. [用模板与 GitHub Actions 构建并发布 Datasette 插件](#item-tech-news-8) ⭐️ 6.0/10
9. [Ruby 4.1.0 发布：降低内存占用并新增后量子密码支持](#item-tech-news-9) ⭐️ 6.0/10
10. [博睿康 NEO 完成浙江首例植入](#item-tech-news-10) ⭐️ 6.0/10
11. [八家 AI 开发商承诺年底前接受外部安全评估，逾期无罚则](#item-tech-news-11) ⭐️ 6.0/10

**AI 开源项目**
1. [vLLM v0.36.0：FP8/FP4 KV Cache、新注意力后端与 NVIDIA 性能大幅提升](#item-ai-projects-1) ⭐️ 10.0/10
2. [LMCache/LMCache released nightly-xpu](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache 发布 ROCm 7.2 nightly 版 wheel，适配 AMD Instinct 与 vLLM ROCm 容器](#item-ai-projects-3) ⭐️ 6.0/10
4. [LMCache 发布 nightly-rbln 预构建包（面向 Rebellions RBLN NPU）](#item-ai-projects-4) ⭐️ 5.0/10

**推特新闻**
1. [Open Artifacts：可自行部署到 Cloudflare Worker 的开源实时协作画板平台](#item-twitter-news-1) ⭐️ 7.0/10
2. [Deedy 谈 CLAT 2027 的 AI 生成试题争议](#item-twitter-news-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 发布：扩展模型、KV 缓存与多后端支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，包含来自 427 名贡献者的 1,055 次提交，新增 Qwen4 MoE 在 NVIDIA、AMD ROCm 和 Intel XPU 上的支持，以及 Molmo3、Cohere Transcribe 2.0、SigLIP2 NaFlex 等模型和多模态能力。引擎侧新增 Hopper SM90 上经 FlashAttention 4 的原生 FP8-KV 注意力、全注意力 NVFP4 KV 缓存配合滑动窗口 FP8 层、\`--attention-backend CAKE\` 和 Intel XPU \`XPU\_ATTN\` 后端；发布说明还报告了多项 NVIDIA 和 ROCm 性能改进。Rust 前端新增 Anthropic \`/v1/messages\`、\`/v1/messages/render\` 及 \`/v1/responses/render\` 等接口，并改用原生 gpt-oss Harmony 渲染器和统一解析器，移除 \`oss-harmony\`。该版本默认提供 CUDA 13.2 / Python 3.14 镜像，也提供 ROCm 10.1、CPU 和 XPU 的 wheel 与 Docker 镜像；上述性能数字来自发布说明，并非独立实测。

github · khluu · 12月25日 10:21

**「版本背景」** 上一版 vLLM v0.35.0 已将所有 Docker 镜像默认迁移到 Python 3.14，并将默认 CUDA 构建升至 CUDA 13.2.1，ROCm 镜像和 wheel 则基于 ROCm 10.1。v0.36.0 延续了这些平台基线，同时在 ROCm 10.1 镜像中将 PyTorch 升级到 2.14、AITER 升级到 v0.1.31.post1。

**「升级影响」** 对推理服务运维者而言，升级到 v0.36.0 需按硬件选择对应制品：默认 CUDA 镜像为 CUDA 13.2 与 Python 3.14，ROCm 10.1 和 XPU 则使用独立索引；使用旧 \`oss-harmony\` 解析路径或依赖被替换的 \`gptq\_gemm\`/\`ExllamaLinearKernel\` 的部署需要先做兼容性验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/vllm-project/vllm/releases/tag/v0.35.0">2026-12-09 — vLLM v0.35.0 adds models and moves to Python 3.14, CUDA 13.2</a></li>

</ul>
</details>

**标签**: `#vLLM`, `#LLM inference`, `#open source`, `#GPU acceleration`, `#KV cache`

---

<a id="item-tech-news-2"></a>
### [Debian anacron 软件包发现植入后门](https://lwn.net/Articles/1116500/) ⭐️ 8.0/10

公开报告称，Debian 的 anacron 软件包 2.3-46 至 2.3-53 版本中存在故意植入的后门，相关代码于 2025 年 12 月以错误修复的形式加入。该后门可让攻击者以 root 权限运行一段约 4 KB 的载荷；载荷内容尚不清楚，推测用于加载更多代码，报告者已在本地验证其可用，并于 12 月 23 日通知 Debian。Ubuntu 已发布修复版本 2.3-50ubuntu1.1，但截至报道时 Debian 尚未发布安全公告（DSA）或更新包，报告还附有用于检测 anacron 是否受影响的 Python 脚本。

rss · LWN.net · 12月25日 17:18

**「背景」** anacron 是面向不持续开机系统、用于补跑定时任务的 cron 类调度器，Debian 将其作为系统软件包维护。公开报道将此次后门编号为 CVE-2026-159651，并称该后门在 2025 年 12 月以一项错误修复的形式加入，可让攻击者以 root 权限运行一个匹配特定 SHA-256 哈希的 4 KB 载荷。Tenable 的说明称，受影响构建曾进入 Kali Linux 并随 Ubuntu 26.10 Desktop 发布，而 Debian 稳定版和 Ubuntu LTS 不受影响。

**「影响与处置」** 系统管理员不能只凭发行版名称判断是否受影响：Tenable 表示 Debian stable 和 Ubuntu LTS 不受影响，而 Ubuntu 26.10 的 2.3-50ubuntu1 仍在受影响范围内，应通过 \`dpkg -l anacron\` 核对实际安装版本。Ubuntu 已提供 2.3-50ubuntu1.1 修复包，但 Debian 暂时既没有安全公告，也没有更新后的软件包，因此仍运行受影响版本的 Debian 系统管理员需要先使用检测脚本确认风险并留意后续修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#debian`, `#vulnerability`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0：Rust 重写与 WebAssembly 应用模型](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 已发布，是对这一长期运行的去中心化 P2P 平台的 Rust 重写，并转向基于 WebAssembly 的应用模型。现有材料未说明该版本的下载地址、兼容性、部署要求或匿名性保证的具体变化。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 当前名为 Freenet 的项目并非早期的 Java 版：原项目在 2023 年更名为 Hyphanet，而现在的 Freenet 是内部代号为 Locutus 的 Rust 重写版（2019–2023），于 2023 年 3 月接管 Freenet 这一名称。两者并不向后兼容。

**「影响」** 对尝试停止参与网络的用户来说，有 HN 评论者报告称，执行 \`freenet service uninstall\` 并关闭 macOS 应用后服务仍在运行，且卸载还留下需要手动删除的 root 所有符号链接。这是单个用户的体验，不能据此推断所有平台都会出现同样问题。

**「社区讨论」** 有评论者认为，若 Freenet 不能提供强匿名性，它相对于赖以运行的互联网就缺少独特价值，并强调匿名性既可能带来有害内容，也是自由表达的条件。另有开发者赞赏其 WebAssembly 应用模型，但指出各 Wasm 平台采用各自专有 ABI，会增加工具链直接支持该宿主的难度；还有评论者称早期 Java 版已改名为 Hyphanet，当前版本是 Rust 重写。

<details><summary>参考链接</summary>
<ul>
<li>Freenet reaches 1.0 after a year live, promising app compatibility | Global Eye 24</li>
<li>Freenet — OpenHaven</li>
<li>Idea: Freenet 1.0 support: open Freenet apps through a local peer (connect to existing peer first, optional bundled peer later) · Issue #1635 · solardev-xyz/freedom-browser · GitHub</li>

</ul>
</details>

**标签**: `#p2p networking`, `#decentralized web`, `#privacy and anonymity`, `#Rust`, `#WebAssembly`

---

<a id="item-tech-news-4"></a>
### [ZeroTier 称系统遭未授权访问并建议重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 表示于 2026 年 12 月 21 日发现系统遭未授权访问，初步认定访问发生在 12 月 18 日至 22 日，涉及内部网络、数据库和有限的账单数据，代码仓库也可能受影响。公司称攻击者可能接触过托管控制器密钥，但无法确认密钥是否被访问，也没有证据显示网络配置已被篡改。ZeroTier 因此建议用户新建网络并迁移设备、重置多因素认证，并留意账户异常活动。

telegram · zaihuapd · 12月25日 04:13

**「背景：托管控制器密钥的作用」** ZeroTier 的托管控制器密钥用于管理虚拟网络的配置，属于控制层面的凭证；持有它可能修改网络规则或成员权限，其影响不限于接入某个网络。正因如此，一旦这类密钥可能暴露，继续沿用原网络就可能保留被篡改的配置，官方才会建议新建网络并迁移设备。

**「对用户的影响」** 使用 ZeroTier 托管控制器的用户应按建议迁移到新建网络，因为一旦控制器密钥外泄，就可能被用于篡改网络配置；同时应重置多因素认证并检查账户异常。

<details><summary>参考链接</summary>
<ul>
<li>ZeroTier Central Security Incident Could Have Exposed Hosted Controller Keys: Migrate Networks and Reset MFA Now | Rescana</li>
<li>ZeroTier breach may have exposed controller keys and limited billing data | LavX News</li>

</ul>
</details>

**标签**: `#ZeroTier`, `#security incident`, `#unauthorized access`, `#network security`, `#controller keys`

---

<a id="item-tech-news-5"></a>
### [日本数字厅系统遭非法访问，约 30 万人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日通报，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中约 9000 人的个人编号和 1.1 万人的账户号码也可能受影响。该厅 12 月 19 日检测到异常，并于当天停用相关服务；目前尚未确认出现二次损害，正争取明年 1 月尽早恢复服务。上述人数仍可能随调查调整，当前信息属于初步调查结果。

telegram · zaihuapd · 12月25日 09:10

**「背景」** Mynaportal（マイナポータル）是日本数字厅运营的政务服务在线门户，用户通过个人编号卡（My Number 卡）办理各类行政手续；此次受影响的正是经由该门户使用的电子申请系统和法人设立一站式服务。数字厅在 12 月 19 日检测到异常后当天即停用了这两项服务，目前仍在调查并采取包括预防性措施在内的应对。

**「影响与应对」** 在服务恢复前，相关用户无法通过 Mynaportal 和法人设立一站式服务办理申请；被列入可能受影响范围的个人编号或账户号码持有人需留意身份冒用和钓鱼风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digital.go.jp/press/20261225_01">マイナポータルを利用した电子申请システム及び法人设立等ワンストッ...</a></li>
<li><a href="https://abe-legal.jp/ja/news/digital-agency-corporate-setup-one-stop-unauthorized-access-suspension-2026-12">マイナポータルの电子申请・法人设立ワンストップサービスが不正アク...</a></li>
<li><a href="https://www.itmedia.co.jp/enterprise/articles/2612/25/news090.html">マイナポータル関连システムに不正アクセス、约30万人分漏えいか 中断...</a></li>

</ul>
</details>

**标签**: `#security breach`, `#government digital services`, `#personal data`, `#Japan`, `#My Number`

---

<a id="item-tech-news-6"></a>
### [《The Grug Brained Developer》再度分享：倡导控制软件复杂度](https://grugbrain.dev/) ⭐️ 6.0/10

这篇标注为 2022 年的文章《The Grug Brained Developer》此次在 Hacker News 上被再次分享，它以幽默风格讨论软件工程，核心主张是保持简单、避免不必要的复杂度。文章提倡务实的编程实践，并提醒开发者警惕过度设计和无谓复杂化，其观点在评论区引发了对如何理解与处理复杂度的讨论。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 《The Grug Brained Developer》是 grugbrain.dev 上的一篇讽刺性编程随笔，用“grug”这一原始人式叙述者把复杂性称作软件工程的“顶级掠食者”与心魔，主张以显式、简单、克制抽象的方式写代码。据一篇 2022 年 7 月的博客，当时已有开发者被同事推荐阅读该网站，可见它作为“反复杂性”阵营的经典文本已流传多年；本次 HN 帖子是旧文的再次转载，而非新发布。

**「社区讨论」** 评论区中，有开发者表示自己遵循“复杂度非常非常糟糕”以及表达式复杂度原则，并建议从五年后维护者的角度编写简单、显式的代码；也有人认为，许多意大利面式代码库恰恰源于过多简单增量改动、缺少抽象和架构，而非抽象过度。另有评论认为，这篇文章应是初级程序员入职时首先阅读的材料之一。

<details><summary>参考链接</summary>
<ul>
<li>The Grug Brained Developer (grugbrain.dev) | Tech Bytes</li>
<li>Blog: Grug Brained Developer Make Sense – Observations from Uppsala</li>

</ul>
</details>

**标签**: `#software complexity`, `#software engineering`, `#programming practices`, `#developer culture`

---

<a id="item-tech-news-7"></a>
### [NixOS 论坛用户报告伪装成更新服务的后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 6.0/10

NixOS 官方论坛上的一位用户发帖称，在一台 NixOS 笔记本上发现了伪装成 Nix 更新服务的后门；这是一则个人报告，现有材料尚不足以确认其来源、感染途径、影响范围，或是否与 NixOS 本身有关。评论者提到该样本可能是静态链接的 Go 二进制，并讨论恶意安装脚本、恶意 npm/PyPI 包或可疑 agent 代理工具等可能途径。多位评论者强调，目前没有证据显示攻击针对官方 Nix 通道，类似手法也可能影响其他 Linux 发行版。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「事件背景」** NixOS 的软件通常通过声明式配置从 Nix store 安装；不过，NixOS Discourse 上的原帖报告，可疑文件位于用户目录下的 ~/.local/share/nix/nix-update，是一个约 12 MB 的 Go 二进制文件，并不在 Nix store 中。原帖作者根据个人判断称，该程序通过重新加载 fwupd 服务来隐藏自己；但帖子本身没有说明它经由什么渠道进入系统。

**「影响」** 对依赖 Home Manager 配置来审计 NixOS 系统的用户而言，报告中的后门对应一个 systemd 用户服务和定时器：它们被放入 Nix store，却不由用户的 Home Manager 配置管理，因此仅检查声明式配置可能无法发现这类持久化机制。受影响的用户应额外核查已加载的 systemd 单元以及 Nix store 中来源不明的二进制。

**「社区讨论」** 有评论者将这类风险归因于普遍流行的 \`curl ... \| sh\` 安装方式，认为用户和软件厂商已习惯绕开发行版仓库；也有人追问能否只允许执行来自 Nix store 的二进制。另有评论称 ClamAV 似乎未能检出该样本，并疑惑恶意软件是否正更多来自所谓 agent 代理工具，而非传统包仓库。

<details><summary>参考链接</summary>
<ul>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>
<li>The Update Channel Is the Attack Surface: Inside Two Linux Supply-Chain Backdoors - DEV Community</li>

</ul>
</details>

**标签**: `#NixOS`, `#Linux security`, `#backdoor`, `#supply-chain attacks`, `#package management`

---

<a id="item-tech-news-8"></a>
### [用模板与 GitHub Actions 构建并发布 Datasette 插件](https://simonwillison.net/2026/Dec/25/building-datasette-plugins/) ⭐️ 6.0/10

Simon Willison 在 Datasette Advent 第 25 天的视频中演示了他构建并发布新 Datasette 插件的完整流程：使用 datasette-plugin cookiecutter 模板、GitHub Actions，以及少量 Claude Code 辅助。视频中实际构建的插件是 datasette-sparklines，它能把数字组成的 JSON 数组渲染成行内小图表。该插件已发布到 PyPI，并可在 Datasette Lite 中直接试用。

rss · Simon Willison · 12月25日 11:31

**「背景」** Datasette 插件安装在运行 Datasette 的同一环境中，用于为实例增加功能。Simon Willison 维护的 datasette-plugin cookiecutter 模板则为新插件提供项目骨架，本次演示的 datasette-sparklines 就是按这一模板创建并发布的。

**「影响」** 对 Datasette 插件开发者而言，这条视频给出了一个可复用的发布路径：从模板起步、由 GitHub Actions 负责发布流程。普通用户则无需本地安装，可直接在 Datasette Lite 中试用 datasette-sparklines 查看其行内图表效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pypi.org/project/datasette-sparklines/">datasette-sparklines · PyPI</a></li>

</ul>
</details>

**标签**: `#datasette`, `#plugin-development`, `#github-actions`, `#claude-code`, `#python-packaging`

---

<a id="item-tech-news-9"></a>
### [Ruby 4.1.0 发布：降低内存占用并新增后量子密码支持](https://lwn.net/Articles/1116502/) ⭐️ 6.0/10

Ruby 项目于 2026 年 12 月 25 日发布 4.1.0 版，延续其年度圣诞发布惯例，该版本现已可供获取。公告列出的主要变化包括降低内存占用、加入后量子密码（PQC）支持、改进并行执行，以及提升 ZJIT 的性能；ZJIT 是 Ruby 4.0 引入、作为 YJIT 下一代方案的即时编译器。公告未提供具体性能数字或兼容性细节，完整变更需查阅 NEWS 文件。

rss · LWN.net · 12月25日 17:25

**「背景」** ZJIT 是 Ruby 4.0 引入的新一代即时编译器，被定位为 YJIT 的后续方案，因此 4.1.0 中的 ZJIT 改进是在这条新编译管线上的持续优化。此次并行执行方面的改进指向 Ractor，后量子密码学支持则覆盖 OpenSSL、RubyGems 以及相关的默认和捆绑 gem。

**「升级评估」** 对于内存受限或使用 ZJIT 的 Ruby 部署，4.1 的内存占用下降和性能改进目前只是项目方在发布公告中的说明，升级前应针对实际工作负载做基准测试。需要使用后量子密码能力的团队应先查阅 NEWS 文件，确认 PQC 接口和兼容范围后再采用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/">Ruby 4 . 1 . 0 Released | Ruby</a></li>
<li><a href="https://www.phoronix.com/news/Ruby-4.1-Released">Ruby 4 . 1 Released With Faster ZJIT , Lower RAM Use... - Phoronix</a></li>

</ul>
</details>

**标签**: `#Ruby`, `#programming languages`, `#JIT compilation`, `#post-quantum cryptography`, `#software releases`

---

<a id="item-tech-news-10"></a>
### [博睿康 NEO 完成浙江首例植入](https://finance.sina.com.cn/wm/2026-12-25/doc-inkfikuw0941552.shtml) ⭐️ 6.0/10

西湖大学医学院附属杭州市第一人民医院近日为一名高位脊髓损伤患者完成植入式脑机接口手术，并开出浙江省首张脑机接口处方。这是博睿康手部运动功能代偿系统 NEO 获批上市后在浙江的首次临床应用，院方表示患者术后生命体征平稳。该系统适用于 18 至 60 岁、病程一年以上且上肢仍保留一定功能的高位颈髓损伤四肢瘫患者，预期辅助重建部分手部抓握功能；医院下一步将开展解码调试、康复训练和长期随访。

telegram · zaihuapd · 12月25日 07:55

**「背景」** 博睿康 NEO（植入式脑机接口手部运动功能代偿系统）由清华大学团队与博睿康联合研发，2026 年 3 月获国家药品监督管理局批准上市，据媒体报道，这是全球首款走出临床试验并获准进入更广泛应用的植入式脑机接口医疗器械。该系统采用硬脑膜外植入与全无线传输的半侵入式设计，包含植入体、植入式脑电电极套件、脑电信号收发器、气动手套及配套脑电解码软件，适用人群为 18 至 60 岁颈髓损伤四肢瘫患者；据新华网报道，国家医保局已为该产品完成医保编码赋码。

**「影响」** 浙江省医保局已于 2025 年 5 月新增侵入式脑机接口置入费、取出费和非侵入式脑机接口适配费等医疗服务价格项目，因此这项植入手术在浙江已有对应的医疗服务价格项目作为收费依据；不过，这些价格项目是否纳入医保支付、实际自付费用如何，仍需以医院及当地医保部门核定为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260318A043Z000">世界首款！国产脑机接口获批上市，帮助完全瘫痪者恢复手部运动</a></li>
<li><a href="https://www.sohu.com/a/996131576_329768">中国首款侵入式脑机接口获批，博睿康NEO全球首发</a></li>
<li><a href="https://www.xinhuanet.com/politics/20260327/6f3a82630377465581223ea4af3aec45/c.html">新华网科技观察丨脑机接口NEO系统上市，如何让“意志”控制成真？-新华...</a></li>
<li><a href="https://ybj.zj.gov.cn/art/2025/5/16/art_1229113757_2555205.html">浙江省医疗保障局关于公布脑机接口相关医疗服务价格项目的通知</a></li>
<li><a href="http://ybj.zj.gov.cn/art/2025/5/16/art_1229667819_2555208.html">《关于公布脑机接口相关医疗服务价格项目的通知》政策解读</a></li>
<li><a href="https://www.hangzhou.gov.cn/art/2025/5/30/art_1229063383_1851672.html">杭州市医疗保障局关于公布脑机接口相关医疗服务价格项目的通知</a></li>

</ul>
</details>

**标签**: `#脑机接口`, `#神经工程`, `#医疗器械`, `#临床转化`, `#神经科技`

---

<a id="item-tech-news-11"></a>
### [八家 AI 开发商承诺年底前接受外部安全评估，逾期无罚则](https://www.siliconreport.com/trump-asked-frontier-model-forum-to-hire-lawyers-the-information-reports) ⭐️ 6.0/10

前沿模型论坛周三发布的更新显示，OpenAI、谷歌、Meta、英伟达等八家 AI 开发商承诺在 12 月 31 日前让外部机构评估其安全控制。该协议由特朗普于 9 月发起，属自愿性质，且未对逾期设定任何罚则。据 The Information 报道，特朗普政府还要求该论坛聘请外部律师协调合规。

telegram · zaihuapd · 12月25日 16:00

**「背景」** Horizon 2026 年 10 月 1 日日报曾报道，特朗普于 9 月 29 日与谷歌、Anthropic、Meta、OpenAI、xAI 和英伟达负责人签署一页纸的 AI 安全协议，协议只具“道德约束力”，并要求对 AI 治理系统进行独立外部审计、设立董事会级监督委员会等。该协议属于非约束性自愿框架，本次前沿模型论坛的更新正是围绕其中的外部评估安排设定期限，但没有加入逾期罚则。

**「影响」** 由于协议属自愿且没有逾期罚则，相关开发商即便未在 12 月 31 日前完成外部评估，也不会因该协议受到正式处罚；同时，公开报道未披露评估范围和方法，外界难以据此比较各家安全状况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zaobao.com.sg/news/world/story20260930-9758185">2026-10-01 — Trump signs non-binding AI safety deal with six tech companies</a></li>

</ul>
</details>

**标签**: `#AI 安全`, `#AI 治理`, `#前沿模型`, `#科技政策`, `#行业动态`

---

## AI 开源项目

<a id="item-ai-projects-1"></a>
### [vLLM v0.36.0：FP8/FP4 KV Cache、新注意力后端与 NVIDIA 性能大幅提升](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 10.0/10

vLLM v0.36.0 是一次大型核心推理发布（包含 1,055 个提交、427 位贡献者，其中 107 位为新贡献者），新增 FP8/FP4 KV cache、多种注意力后端、投机解码能力，广泛覆盖新模型与 NVIDIA／ROCm／XPU／CPU 硬件，并带来多项 NVIDIA E2E 吞吐优化。

github · khluu · 12月25日 10:21

**「解决的痛点」** 核心是三处推理瓶颈：一是 KV cache 的显存占用与带宽压力，本版引入 Hopper SM90 上基于 FlashAttention 4 的原生 FP8-KV 注意力、全注意力层的 NVFP4 KV cache（滑窗层仍用 FP8）以及 Qwen4Exp NVFP4 KV cache；二是注意力内核的选择与适配，新增 FlashInfer Cake FMHA 的 \`--attention-backend CAKE\` 和 Intel XPU 的 \`XPU\_ATTN\` 后端；三是解码与计算效率，通过投机解码（自投机、DSpark draft、分层 LM head、ReplaySSM 等）、专用 decode 路径、约 3 倍更快的精确 Triton top-k/top-p 采样器，以及用 Humming WNA16 线性层取代每次前向时的量化反量化（1.1–3.4x E2E 吞吐）来降低延迟。同时通过统一各平台的 wheel 索引与镜像标签，缓解跨硬件部署碎片化的问题。

**「背景与影响」** 这是 vLLM 作为主流开源 LLM 推理与服务引擎的常规大版本迭代，本次更新的技术重心是生产环境下的推理效率和硬件广度。除性能外，发布还扩展了模型与多模态覆盖（Qwen4 MoE 跨 CUDA／XPU／ROCm、Amazon-FMR Ergo、Molmo3、SigLIP2 NaFlex、Cohere Transcribe 2.0 等），完善了 LoRA 支持（MoE LoRA 数据并行、Kimi K2.5/K2.6 等），并在 Rust 前端加入 Anthropic \`/v1/messages\`、\`/v1/responses/render\`、beam search 与 gRPC KV cache 事件流等接口能力。ROCm 侧将 10.1 镜像升级到 PyTorch 2.14、AITER v0.1.31.post1 和 amd-kernels v20261201.00；打包侧采用 \`cp311-abi3\` wheel 标签、同步锁定 CUDA 运行时依赖、修复 NCCL 2.32.3 的多段 VMM IPC 问题。发布产物包含 PyPI（CUDA 13.2）、ROCm 10.1、XPU 的 Python wheel 以及 CUDA／ROCm／CPU／XPU 的 Docker 镜像。

**标签**: `#vLLM`, `#LLM inference`, `#serving`, `#KV cache`, `#attention`, `#speculative decoding`, `#CUDA`, `#ROCm`, `#Intel XPU`, `#FP8`, `#NVFP4`, `#performance`

---

<a id="item-ai-projects-2"></a>
### [LMCache/LMCache released nightly-xpu](https://github.com/LMCache/LMCache/releases/tag/nightly-xpu) ⭐️ 7.0/10

Nightly LMCache Intel XPU wheels are published for use inside the vLLM XPU runtime image.

github · github-actions\[bot\] · 12月25日 08:56

**标签**: `#LMCache`, `#KV cache`, `#Intel XPU`, `#vLLM`, `#LLM inference`, `#nightly release`, `#wheels`

---

<a id="item-ai-projects-3"></a>
### [LMCache 发布 ROCm 7.2 nightly 版 wheel，适配 AMD Instinct 与 vLLM ROCm 容器](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

LMCache 从 dev 分支构建并发布 ROCm 7.2 nightly wheel，覆盖 AMD Instinct gfx942/gfx950，ABI 与上游 vLLM ROCm 镜像（torch 2.13、cp312）对齐，可在容器内直接 pip 安装。

github · github-actions\[bot\] · 12月25日 07:44

**「解决的痛点」** 在 AMD Instinct 上运行 vLLM 的用户此前需要在 ROCm 容器中自行从源码编译 LMCache，还需处理 torch 版本、Python ABI 与算子架构的匹配问题；商业软件的版本组合稍有出入，就会带来兼容性风险。此次直接提供预编译 wheel，并声明与 \`vllm/vllm-openai-rocm\` 镜像的 torch 2.13、cp312 ABI 一致，安装时只需 \`--no-deps\` 指向 release 资源即可，省去编译流程与依赖版本冲突排查。

**「背景与生态定位」** LMCache 定位于 LLM 推理的 KV 缓存管理层，围绕缓存复用、卸载、压缩与推理服务优化构建（tool-1-1），目标是把 KV 缓存变成可存储、压缩、检索并跨集群复用的 AI 原生内存（tool-1-2）。此次 nightly-rocm 发布将这套缓存能力带到 AMD Instinct gfx942/gfx950 平台，并以与上游 vllm/vllm-openai-rocm 镜像 ABI 匹配的 wheel 形式交付。官方 vLLM ROCm 镜像已迁移至上游 Docker Hub，旧 rocm/vllm 镜像被弃用（tool-3-2），因此 LMCache 直接对齐上游镜像，有助于降低容器环境中的版本与 ABI 错配风险。LMCache 也提供面向同一 gfx942/gfx950 的 v0.6.0rc2 ROCm 7.2 wheel（tool-2-2），显示其 ROCm 平台支持已有持续构建；当前项则是 dev 分支上的 nightly 打包更新，属于平台支持与分发层面的迭代。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li>Release Release v0.6.0rc2 · ROCm (gfx942, gfx950) · LMCache/LMCache · GitHub</li>
<li><a href="https://builderai.tools/blog/running-llms-on-amd-and-apple-silicon-2026">Running LLMs Without Nvidia: ROCm and Apple Silicon in 2026</a></li>

</ul>
</details>

**标签**: `#LMCache`, `#ROCm`, `#AMD Instinct`, `#vLLM`, `#nightly build`, `#LLM inference`, `#GPU support`

---

<a id="item-ai-projects-4"></a>
### [LMCache 发布 nightly-rbln 预构建包（面向 Rebellions RBLN NPU）](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

该发布是 LMCache 针对 Rebellions RBLN NPU 环境的每日构建（nightly）wheel 包；该包于 2026-12-25 基于 dev 分支构建，依赖 torch-rbln 0.12.0（torch 2.13.0+cpu），并且不打包宿主机侧的依赖。

github · github-actions\[bot\] · 12月25日 07:35

**「解决的痛点」** 对于使用 RBLN NPU 的训练或推理环境，自行从源码编译 LMCache 时，需要匹配特定版本的 torch、torch-rbln 和编译器，环境配置较复杂。该包在预先匹配好版本依赖的环境中提供可直接安装的预构建包，用户只需确保宿主机已安装 torch-rbln 与 rebel-compiler 即可使用；对于轮子包未包含的依赖，可避免重复安装或产生版本冲突。

**「背景与影响」** LMCache 面向 LLM 推理，提供 KV 缓存复用能力。此次发布是面向 NPU 后端的常规 nightly 分发：torch-rbln、rebel-compiler 与 RBLN 驱动仍由宿主机管理，未打包进 wheel，这说明该集成仍主要依赖外部运行时。从发布说明来看，除平台打包外，没有涉及架构调整、性能提升或新功能方面的内容，因此它主要便于在 RBLN 环境中快速试用和集成 LMCache，而并非关键能力更新。

**标签**: `#LMCache`, `#LLM inference`, `#KV cache`, `#nightly build`, `#packaging`, `#RBLN NPU`, `#torch-rbln`

---

## 推特新闻

<a id="item-twitter-news-1"></a>
### [Open Artifacts：可自行部署到 Cloudflare Worker 的开源实时协作画板平台](https://x.com/dotey/status/2136421321659523536) ⭐️ 7.0/10

宝玉（@dotey）在 X 上分享了一个名为 Open Artifacts 的开源项目。据帖子描述，该平台用于承载“实时工件（live artifacts）”，涵盖白板、文档、幻灯片、表格和仪表盘等形式；用户可将它部署到自己的 Cloudflare Worker 上，从而自行掌控安全与成本。

帖子给出的架构组合为：1 个 Worker、D1、SQLite 持久对象（Durable Objects），以及休眠式 WebSocket（Hibernating WS），用于实现人与人之间以及人与 AI 智能体（agent）之间的实时协作。帖子附带了指向该项目 GitHub 仓库文档 \`docs/hosting-cloudflare.md\` 的链接，作为自托管部署说明的入口。

需要说明的是，这条内容只是一则简短的链接分享，帖子本身并未展开性能、价格或具体部署步骤等细节；相关技术组合与项目定位均来自作者在帖子中的自述，尚无外部材料可供独立核实。帖子发布时没有附带可见的社区评论。

twitter · 宝玉 · 12月25日 11:18

**「背景」** Open Artifacts 是宝玉在帖文中分享的一个开源平台，用于承载“live artifacts”——白板、文档、幻灯片、表格与仪表盘。帖文强调它可以部署到使用者自己的 Cloudflare Worker 上，从而自己掌握安全与成本；在架构上则用“1 个 Worker + D1 + SQLite Durable Objects + 休眠（hibernating）WebSocket”来实现人类之间以及人类与 agent 之间 human↔agent 的实时协作，并附上了仓库里的 Cloudflare 托管文档链接（docs/hosting-cloudflare.md）。

外部资料为该帖的定位提供了更多细节。仓库描述称，Open Artifacts 的目标是让任何编码 agent 产出人们可以打开、编辑和评论的东西，而不只是产出文件：用户向 agent 索要幻灯片、UI 设计、设计系统、白板、电子表格、数据仪表盘、文档或短动画，agent 则写入一个普通的文件夹（tool-2-1）。托管文档则说明了部署后的形态：站点运行在 Cloudflare 上，应用位于 \*.workers.dev，每个 artifact 位于形如 art-….example.com 的子域，使用者不必自己维护服务器；agent 向该站点发布内容，人登录后打开分享给自己的内容（tool-2-2）。该部署文档还记录，这条部署路径曾在 2026-11-22 对一个真实 Cloudflare 账号完整走过一次：配置一个 zone 并把应用放在 workers.dev，其中包括创建 D1、进行两次部署、配置密钥（secrets）、通配记录、关联 computer，以及发布、分享与访客流程（tool-2-3）——这属于文档自述，目前没有看到独立验证。

帖文本身是一则简短的项目推介，缺少社区讨论：可获得的评论为空，因此关于该平台的实际使用体验与评价暂无社区信息可参考。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openartifactsai/open-artifacts">GitHub - openartifactsai/open-artifacts: Open, agent- and ...</a></li>
<li><a href="https://open-artifacts.ai/docs/hosting-cloudflare/">A site on Cloudflare - Open Artifacts</a></li>
<li><a href="https://github.com/openartifactsai/open-artifacts/tree/main/deploy/cloudflare">open-artifacts/deploy/cloudflare at main · openartifactsai ...</a></li>

</ul>
</details>

**标签**: `#open-source`, `#cloudflare-workers`, `#durable-objects`, `#real-time-collaboration`, `#ai-agents`, `#self-hosting`, `#developer-tools`

---

<a id="item-twitter-news-2"></a>
### [Deedy 谈 CLAT 2027 的 AI 生成试题争议](https://x.com/deedydas/status/2136433594147242325) ⭐️ 6.0/10

2026 年 12 月 25 日，Deedy（@deedydas）在 X 上发帖称，印度规模最大的法律入学考试 CLAT 2027（约有 10 万名考生）的 23 篇材料中有 22 篇由 AI 完全生成。他称，这导致分数严重膨胀：得分 100+/120 的学生人数比上年多出 50 倍以上；同时还无意中造成了一种明显偏差：选择题里最长的选项更可能成为正确答案。他认为，虽然使用 AI 设计大型标准化考试是否本身就有问题并不明显，但此案是考试设计敷衍会带来实际后果的案例；他表示这对学生极不公平，会削弱人们对相关机构的信任，并称国家因此未能选出最有才华的下一代律师。上述数字和因果判断均出自该帖，所提供的内容没有给出数据来源或独立核验。

twitter · Deedy · 12月25日 12:07

**「事件背景」** Deedy 在帖文中称，印度规模最大的法学院入学考试 CLAT 2027 约有 10 万名考生，23 篇阅读材料中有 22 篇完全由 AI 生成；他认为这导致严重分数膨胀，120 分中得分超过 100 分的人数比上年多 50 倍以上，并造成最长选项更容易成为正确答案的偏差。上述具体统计在帖文所附材料中未获独立核实。

不过，公开报道显示，围绕 CLAT 2027 确有一轮质疑：有 500 多人签署请愿，指控试卷由 AI 生成、错误较多，并存在参考答案错误及录取分数线与排名异常偏高的问题；成绩公布后，有关方面成立了申诉小组，报道还提到有 8,500 人得分超过 100 分，考生对分数虚高、排名变化和题目错误表达了担忧。

Deedy 据此认为，考试设计中的草率做法会对考生产生实际影响，并损害人们对相关机构的信任。目前没有可用的社区评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/city/bengaluru/bengaluru-students-allege-common-law-admission-test-2027-ai-generated-cut-offs-very-high/articleshow/136861782.cms">Bengaluru students allege Common Law Admission Test 2027 ‘AI ...</a></li>
<li><a href="https://www.ndtv.com/education/clat-2027-result-grievance-panel-set-up-ai-generated-paper-claims-8-500-score-above-100-12488129">CLAT 2027 Result: Grievance Panel Set Up; AI-Generated Paper ...</a></li>
<li><a href="https://indianexpress.com/article/education/clat-2027-results-raise-rank-discrepancy-concerns-aspirants-allege-ai-generated-paper-consortium-response-11012407/">CLAT 2027 scores rise as ranks take a plunge; students say ...</a></li>

</ul>
</details>

**标签**: `#AI in education`, `#exam integrity`, `#generative AI`, `#standardized testing`, `#bias`

---