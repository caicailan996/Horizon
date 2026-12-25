---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 66 items, 12 important content pieces were selected

---

**Technology News**
1. [Backdoor reported in upstream anacron 2.3-46 through 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Jeff Geerling documents Arm Hackintosh with custom RDNA3 Metal driver](#item-tech-news-2) ⭐️ 8.0/10
3. [Dutch court orders Meta to halt smart glasses sales](#item-tech-news-3) ⭐️ 7.0/10
4. [Jensen Huang says Nvidia will become a frontier AI model company](#item-tech-news-4) ⭐️ 7.0/10
5. [Tencent Hunyuan open-sources Hy4.1 flash, targeting office and computer-use tasks](#item-tech-news-5) ⭐️ 7.0/10
6. [Rust 1.101.0 adds per-function optimization and SyncView](#item-tech-news-6) ⭐️ 6.0/10
7. [Claude Code Projects Can Now Message Each Other to Share Context](#item-tech-news-7) ⭐️ 6.0/10
8. [OpenAI adds sound generation to ChatGPT and Codex for Go-tier subscribers](#item-tech-news-8) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache Publishes Nightly ROCm 7.2 Wheels](#item-ai-projects-1) ⭐️ 6.0/10

**Financial News**
1. [美国宣布中美贸易休战协议延长六个月至2027年7月10日](#item-finance-news-1) ⭐️ 8.0/10
2. [Reuters: Dreame shelves 2027 Hong Kong IPO after state funding stalls, turns to JD.com](#item-finance-news-2) ⭐️ 7.0/10

**Twitter News**
1. [MiniMax’s Bunny and the anatomy of an always-on agent harness](#item-twitter-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor reported in upstream anacron 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

OSS-security reports that a backdoor was introduced into upstream anacron in December 2025 and affects versions 2.3-46 through 2.3-53. Ubuntu 26.10 and Kali Linux shipped the affected package, while Debian stable is unaffected because Debian trixie carries version 2.3-43; Debian testing and sid users are exposed, according to commenters. The reported scope is local privilege escalation, and commenters said Ubuntu 26.10 desktop, Ubuntu 27.04 daily builds, and Debian testing live images include anacron by default. One commenter reported that checking for 4096-byte files in /tmp misses an already-executed payload because anacron adds mail headers, and suggested searching /tmp/anacron-\* for a specific Message-ID marker unless the file was deleted.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a Linux utility that runs periodic maintenance jobs on machines that are not powered on continuously, complementing cron; it is packaged by distributions and, according to a commenter, installed by default on some Ubuntu desktop images. In Linux packaging, &quot;upstream&quot; refers to the original project source from which distributions build packages, so a change there can propagate into any distribution that imports the affected release.

**「Affected deployments and detection」** Ubuntu 26.10 desktop, Ubuntu 27.04 daily images, and Debian testing live images include anacron by default, putting those deployments at risk alongside other systems running affected 2.3-46 through 2.3-53 packages. For detection in /tmp, a commenter reports that anacron adds mail headers to the artifact after execution, growing it from 4,096 bytes to roughly 4,300 bytes, so size-based searches can miss it; searching /tmp/anacron-\* for the reported Message-ID is more reliable unless the file has been deleted.

**「Community discussion」** Commenters questioned how such a large change to an old, stable package was merged and asked what level of machine access an attacker would need to exploit the backdoor. One commenter reported testing a harmless payload in a VM and finding that the size-based check was unreliable because anacron appended mail headers, while also noting that anacron is installed by default on several desktop and live images.

**Tags**: `#security`, `#supply-chain`, `#open-source`, `#linux`, `#backdoor`

---

<a id="item-tech-news-2"></a>
### [Jeff Geerling documents Arm Hackintosh with custom RDNA3 Metal driver](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling has documented an Arm-based Hackintosh on Thelio Astra hardware that uses a custom Metal driver for AMD RDNA3 GPUs. For systems and open-source hardware readers, the write-up covers a niche but technically ambitious combination of Arm hardware and custom GPU driver support. The supplied material does not detail performance, supported macOS versions, or availability.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Project Malum previously demonstrated macOS 27 running on a Raspberry Pi 5, and the Pectin project has contributed to Arm-based macOS work. Geerling&\#x27;s Thelio Astra setup builds on that work and adds Windfall, a Metal driver for AMD graphics cards, to support a bare-metal Arm Hackintosh.

**「Impact」** Developers attempting to reproduce or extend the build face an undocumented driver surface: Metal does not provide specifications for GPU driver authors, so validating the custom RDNA3 driver against a conformance suite is a practical compatibility step.

**「Community discussion」** Commenters welcomed the work as a way to keep Hackintosh efforts alive on Arm after Apple’s move away from Intel, though one noted it may be more expensive than earlier approaches. steelbrain offered the metal2vulkan conformance suite for testing the driver.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://github.com/geerlingguy/macos-on-ampere">GitHub - geerlingguy/macos-on-ampere: macOS on Ampere Arm ...</a></li>

</ul>
</details>

**Tags**: `#Hackintosh`, `#Arm`, `#Metal`, `#AMD RDNA3`, `#GPU drivers`

---

<a id="item-tech-news-3"></a>
### [Dutch court orders Meta to halt smart glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to halt sales of its camera-equipped smart glasses in the Netherlands over concerns about bystander privacy, Reuters reports. The order is limited to the Dutch market rather than a global withdrawal of the product. The case centers on whether wearable cameras create privacy risks that ordinary glasses do not.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** The injunction came out of summary proceedings brought by the Dutch foundations Offlimits and The Firewall, together with Consumentenbond, against Meta and Luxottica over the glasses&\#x27; camera function and the recording of bystanders without consent.

**「Impact」** For consumers in the Netherlands, the court order subjects Meta’s camera-equipped glasses to a sales halt, while availability in other markets is not directly affected by this national ruling. Meta and any Dutch sellers would need to comply with the order within the court’s jurisdiction.

**「Community Discussion」** Commenters disagreed over whether the ruling is justified or enforceable: one praised the judge’s focus on bystanders having to distinguish ordinary glasses from Meta glasses, while another argued the decision sets an unreasonable and unenforceable privacy expectation. Others noted that Dutch criminal law already addresses covert filming in public, citing Articles 139a–b and 441b, and that shops and phones routinely capture video, questioning why smart glasses warrant a separate sales ban.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rechtspraak.nl/organisatie-en-contact/organisatie/rechtbanken/rechtbank-amsterdam/nieuws/2027/12/verkoop-meta-bril-in-nederland-verboden">Verkoop Meta-bril in Nederland verboden | Rechtspraak</a></li>
<li><a href="https://www.rechtspraak.nl/binaries/_rts_1792757115878/content/assets/wamca/2026/stichting-offlimits-en-stichting-firewall-tegen-meta-en-luxottica.pdf">Stichting Offlimits en Stichting Firewall tegen Meta en Luxottica</a></li>
<li><a href="https://www.thefirewall.eu/artikelen/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct">Offlimits en The Firewall winnen kort geding: rechter ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#smart glasses`, `#Meta`, `#technology law`, `#surveillance`

---

<a id="item-tech-news-4"></a>
### [Jensen Huang says Nvidia will become a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

Jensen Huang says Nvidia will become a frontier AI model company, a stated strategic shift that would put it in competition with AI developers that also buy its chips. The supplied item provides only a headline and comment thread: it names no model, timeline, or investment figure and gives no evidence that a frontier model has been released. It also does not clarify whether the effort is a product line, an internal research program, or a broader repositioning.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Horizon&\#x27;s December 12 digest reported that Huang told a closed-door U.S. House hearing on December 10 that Nvidia planned to retain ownership of AI chips delivered to some overseas cloud providers and inspect them periodically to prevent diversion to China—a stated intention rather than a confirmed, shipping policy. The current discussion quotes Huang extending that ownership logic into a rental arrangement, saying Nvidia would &quot;essentially be renting the product&quot; rather than selling chips wherever end-use questions exist.

**「Competition with chip customers」** Nvidia&\#x27;s stated shift into frontier model development places it in potential competition with major chip customers such as OpenAI and Anthropic, which rely on Nvidia hardware for their own models. According to Sify, those customers are responding by trying to build their own chips, including Anthropic hiring a chip expert who led Google&\#x27;s TPU development.

**「Community discussion」** Commenters questioned the risk of Nvidia competing with its own customers, with one comparing the situation to 3dfx and another citing OpenAI and Anthropic as potential chip competitors. Others argued that robotics inference will often need on-premises hardware for latency, safety, and continuity, while another viewed talent rather than capital as the main barrier to becoming a frontier model developer. One commenter also linked Huang&\#x27;s remarks about retaining ownership of chips to a shift toward hardware-as-a-service.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/us-lawmakers-grill-nvidia-ceo-classified-intelligence-briefing-2026-12-10/">2026-12-12 — Nvidia to retain ownership of some overseas AI chips to curb smuggling</a></li>
<li>Coopetition: Why’s NVIDIA Building AI Models to Compete With Customers It Sells Chips To? - Sify</li>
<li>Nvidia Targets Frontier AI Models, Raising Stakes for OpenAI and Anthropic</li>

</ul>
</details>

**Tags**: `#Nvidia`, `#frontier AI models`, `#AI industry competition`, `#hardware-as-a-service`, `#AI strategy`

---

<a id="item-tech-news-5"></a>
### [Tencent Hunyuan open-sources Hy4.1 flash, targeting office and computer-use tasks](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167&amp;amp;signature=MaeB1Lm*NsHIONrjx0odosrgFnXSCctkWTL68FPNWgX2w*ZB6aSSiBAEoshe8fzK-BGJpYN90u2r3bWixE25RqcUQiHplk2peY3hsnK6*pIZ7USzto7ei6sFSIaDIsH4&amp;amp;new=1&amp;amp;poc_token=HN3ELGujhgsgIcDa4snq06FfJnSwH8w_cgv5Ho_c) ⭐️ 7.0/10

Tencent&\#x27;s Hy team released and open-sourced Hy4.1 flash on December 24, a multimodal model it positions as its most cost-effective to date, with emphasis on office work, front-end development, and computer-operation tasks. The model has 220 billion total parameters with 12 billion active per token, accepts image and text input, and supports a 1 million token context. Tencent claims a 74.9% success rate on OSWorld 2.1, 6.8 percentage points above Hy4 flash, at unchanged pricing. The flagship Hy4 was also updated to reduce overthinking and use fewer tokens, with no price change. These figures come from Tencent&\#x27;s own announcement and have not been independently verified.

telegram · zaihuapd · Dec 24, 07:34

**「背景」** Horizon 11 月 17 日的日报曾报道，腾讯混元发布 Hy4 flash：一个总参数 224B、每 token 激活 12B 的多模态 MoE 模型，支持 100 万 token 上下文，API 定价为每百万输入 token 0.5 元、输出 token 2 元，并称计划开源。11 月 26 日的日报随后报道，腾讯已通过 AngelSlim 开源该模型的 GGUF 量化权重，最小 IQ2-AH 版本为 125.73GiB，厂商称可在 64 GB Mac mini 上运行。Hy4.1 flash 是这一 Hy4 flash 系列的后续版本。

**「Impact」** Because pricing stays level with Hy4 flash, existing API users can move to the higher reported OSWorld score without a cost change, and the open weights let teams self-host — though serving 220 billion total parameters requires substantially more hardware than the 12 billion active per token suggests. The OSWorld result is a vendor-reported benchmark figure, so teams should validate it against their own computer-use workloads before replacing an existing model.

<details><summary>References</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/5yBbf-ctYziM5r0i6Y17lA">2026-11-17 — 腾讯混元发布 Hy4 flash：224B MoE、1M 上下文并大幅降价</a></li>
<li><a href="https://mp.weixin.qq.com/s/o0xxShVQX6g2UllrrEv1WQ">2026-11-26 — 腾讯开源 Hy4 flash GGUF 量化权重，最小版可在 64 GB Mac mini 运行</a></li>

</ul>
</details>

**Tags**: `#open-source models`, `#LLMs`, `#multimodal AI`, `#computer-use agents`, `#Tencent Hunyuan`

---

<a id="item-tech-news-6"></a>
### [Rust 1.101.0 adds per-function optimization and SyncView](https://lwn.net/Articles/1116414/) ⭐️ 6.0/10

Rust 1.101.0 has been announced with new annotations that let developers change compiler optimization settings on a per-function basis. The release also adds SyncView, a wrapper for data sent to multiple threads that becomes readable only when a single reference to it remains, and updates Cargo to fetch remote repositories using Git&\#x27;s command-line tools so that it respects the user&\#x27;s global Git configuration.

rss · LWN.net · Dec 24, 16:03

**「Background」** rustc has historically offered optimization settings only at the crate level, applied globally across an entire compilation unit. RFC 2412, which proposed an \`\#\[optimize\]\` attribute for controlling the optimization level on a per-item basis, has tracked that limitation since 2018. This release follows Rust 1.100.0, which Horizon&\#x27;s November 13 digest reported stabilized the never type and core parts of the Allocator API, and added Cargo warnings for unused dependencies plus minimum publish age configuration.

**「Impact」** Rust developers can tune optimization for individual functions without applying a setting across an entire build, while Cargo users should expect their global Git configuration to affect how remote repositories are fetched.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/">2026-11-13 — Rust 1.100 stabilizes never type, allocators, Cargo dependency checks</a></li>
<li><a href="https://rust-lang.github.io/rfcs/2412-optimize-attr.html">2412 - optimize -attr - The Rust RFC Book</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#programming languages`, `#compiler optimization`, `#concurrency`, `#Cargo`

---

<a id="item-tech-news-7"></a>
### [Claude Code Projects Can Now Message Each Other to Share Context](http://weixin.sogou.com/weixin?type=2&amp;query=%E6%96%B0%E6%99%BA%E5%85%83+Claude%20Code%E9%A1%B9%E7%9B%AE%E8%83%BD%E4%BA%92%E5%8F%91%E6%B6%88%E6%81%AF%E4%BA%86%EF%BC%9A%E4%BD%A0%E9%97%AE%E4%B8%80%E5%8F%A5%EF%BC%8C%E5%AE%83%E8%B7%91%E5%8E%BB%E8%A6%81%E7%AD%94%E6%A1%88) ⭐️ 6.0/10

Claude Code Projects can now message one another, so a user can ask Claude in one project to query another project and bring the answer back into the original conversation, according to an official @ClaudeDevs post cited by 新智元. The feature applies to Projects in the web app \(claude.ai/code\), the desktop app, and the mobile app; the terminal version does not have it. The first time you message another project, you must grant permission, and the capability is available on Pro, Max, and Ultra plans. The report is based on the official post, a demo video, changelog, and help documentation, but gives no technical detail on how messages are routed or what limits apply.

rss · 新智元 · Dec 24, 11:16

**「Background」** Claude Code&\#x27;s Projects are the persistent workspaces in the web \(claude.ai/code\), desktop, and mobile apps, each maintaining its own separate context; the terminal-based Claude Code does not have Projects. Until now those projects operated in isolation, so a fact defined in one project — such as a publishing date recorded in a newsletter project — had to be retrieved by manually switching to that project and copying the answer back. Anthropic describes the new project-to-project messaging as a beta available on Pro, Max, and Ultra plans.

**「Scope and access constraints」** The feature applies to Projects in the claude.ai/code web app and the desktop and mobile apps, not the terminal, so terminal-only Claude Code workflows cannot use it. The first message to another project also requires the user&\#x27;s authorization, and the announcement lists availability for Pro, Max, and Ultra plans, so teams should confirm both their client and plan before relying on cross-project queries.

<details><summary>References</summary>
<ul>
<li>Projects can now message each other | Claude by Anthropic</li>
<li>Claude Code Projects Can Now Message Each Other</li>

</ul>
</details>

**Tags**: `#Claude Code`, `#AI coding agents`, `#multi-agent systems`, `#Anthropic`, `#developer tools`

---

<a id="item-tech-news-8"></a>
### [OpenAI adds sound generation to ChatGPT and Codex for Go-tier subscribers](https://deploymentsafety.openai.com/sound) ⭐️ 6.0/10

OpenAI has launched sound generation in ChatGPT and Codex, available to subscribers on the Go plan and above. The feature turns text descriptions into sound effects, ambient audio, instrumental music, and speech, and is driven by a newly trained model; it cannot edit existing recordings. OpenAI says the system applies moderation both before and after generation and embeds Google DeepMind&\#x27;s SynthID watermark in the output. The company reports that its combined block rates were lowest for self-harm and sexual content, at 96.3% and 96.6% respectively, indicating those categories are the least consistently intercepted.

telegram · zaihuapd · Dec 24, 04:16

**「Background」** SynthID is Google DeepMind’s imperceptible watermark for AI-generated content. Horizon’s October 8 digest reported that Google had opened the SynthID Detector worldwide and that OpenAI was among the companies supporting the technology; OpenAI’s new audio generation feature applies that watermark to generated sound.

**「Who can use it and what it does not cover」** ChatGPT and Codex users on the Go plan and higher can now generate sound effects, ambience, instrumental music, and speech from text prompts for videos, games, and animations. Free-tier users do not have access, and because the feature only creates new audio from text, users cannot edit existing recordings.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/synth-id-ai-content/">2026-10-08 — Google Opens SynthID Detector Worldwide</a></li>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex - OpenAI Help Center</a></li>
<li><a href="https://deploymentsafety.openai.com/sound">Sound System Card - OpenAI Deployment Safety Hub</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#生成式音频`, `#产品发布`, `#AI 安全`, `#水印`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache Publishes Nightly ROCm 7.2 Wheels](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

Nightly ROCm 7.2 wheels of LMCache, built from the dev branch for AMD Instinct gfx942 and gfx950, with ABI alignment to the upstream vLLM ROCm container \(torch 2.13, cp312\).

github · github-actions\[bot\] · Dec 24, 07:44

**「Problem Solved」** Installing LMCache alongside the upstream vLLM ROCm container requires a wheel built for AMD Instinct GPUs and matched to that image&\#x27;s ABI \(torch 2.13, cp312\). This nightly build supplies that wheel, reducing the need for source builds or dependency mismatches.

**「Background and ecosystem fit」** This nightly release fits LMCache&\#x27;s role as a KV-cache layer for LLM serving rather than introducing a new core architecture. It publishes ROCm 7.2 wheels from \`dev\` for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image with torch 2.13 and Python 3.12, so the package can be installed into that container with \`--no-deps\`. Earlier ROCm 7.2 packaging for LMCache v0.5.9rc2 targeted the same gfx942/gfx950 GPUs and upstream-image ABI \[tool-1-1\], while LMCache&\#x27;s release artifacts include GPU code objects for those targets and the integrations shipped with the corresponding release \[tool-1-2\]. The project&\#x27;s installation guidance points users to compatibility information covering vLLM releases, LMCache release channels, and runtimes \[tool-1-3\]. In the broader AI infrastructure stack, this is compatibility and packaging work that reduces friction for AMD-based vLLM deployments, not a major functional redesign.

<details><summary>References</summary>
<ul>
<li><a href="https://starstruk.ai/repository/LMCache/LMCache">LMCache by LMCache 10k+ | Starstruk | Python</a></li>
<li><a href="https://github.com/LMCache/LMCache/releases">Releases · LMCache / LMCache · GitHub</a></li>
<li><a href="https://docs.lmcache.ai/getting_started/installation.html">Installation | LMCache</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD Instinct`, `#vLLM`, `#nightly build`, `#AI infrastructure`

---

## Financial News

<a id="item-finance-news-1"></a>
### [美国宣布中美贸易休战协议延长六个月至2027年7月10日](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 8.0/10

美国财政部长贝森特12月23日表示，美中已同意将2025年10月达成的釜山贸易协议再延长六个月，至2027年7月10日，双方将继续维持较低关税并放宽稀土等出口限制，中方暂未证实这一说法。

telegram · zaihuapd · Dec 24, 01:32

**「Background」** The truce dates to the Busan agreement reached in October 2025, which suspended expanded Chinese rare earth export controls and included tariff concessions; it had already been extended to January 2027 before this latest six-month rollover.

<details><summary>References</summary>
<ul>
<li>One Year After Busan: Has China Kept Its Rare Earth Promises? | CSIS</li>
<li>Trump-Xi Meeting: US and China Agree to Tariff, Rare Earth Concessions</li>

</ul>
</details>

**Tags**: `#US-China trade`, `#tariffs`, `#rare earths`, `#trade policy`, `#export controls`

---

<a id="item-finance-news-2"></a>
### [Reuters: Dreame shelves 2027 Hong Kong IPO after state funding stalls, turns to JD.com](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Reuters, citing about 20 people familiar with the matter, reports that Dreame has shelved its planned 2027 Hong Kong IPO — previously valued at roughly RMB 70 billion — after losing access to about RMB 14.2 billion in local-government funding commitments, and is now seeking a rescue from JD.com. The report says the company wound down its satellite, auto and aviation units and that internal software showed headcount falling by about 10,000 to 13,000 over four months.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame&\#x27;s rapid expansion was financed largely through local-government backing: 23 of the 29 funds tied to its Sky Factory venture arm drew pledges from local governments totaling 14.2 billion yuan \(about $2 billion\), a channel that narrowed after local-fund approvals tightened in June.

**「Who is affected」** A statement cited by Lianhe Zaobao said the company&\#x27;s troubles affect the livelihoods of more than 10,000 employees, repayments owed to thousands of suppliers—mostly small and medium-sized firms—and the local governments that backed it with state capital.

<details><summary>References</summary>
<ul>
<li>Exclusive-How China’s Dreame went from $2 billion in state pledges to bailout - Regional Media News</li>
<li><a href="https://www.zaokanbao.com/news/china/202612/2487745.html">下午察：京东出手相助， 追 觅 能缓过来吗？_ 联合早报网</a></li>

</ul>
</details>

**Tags**: `#追觅 \(Dreame\)`, `#地方政府基金/国资`, `#IPO`, `#裁员`, `#京东纾困`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [MiniMax’s Bunny and the anatomy of an always-on agent harness](https://x.com/dotey/status/2136185308425142331) ⭐️ 8.0/10

Baoyu \(宝玉\) recommends a dense MiniMax technical write-up on the team’s always-on AI work butler, Bunny, and suggests reading it alongside Anthropic’s “Building always-on agents.” In his framing, Anthropic describes general-purpose components while MiniMax reports product-tested numbers. The post organizes the design around four requirements for an always-on agent.

\1. Always available without always spending. “Always-on” means reachable, not continuously running. When idle, the model sleeps at zero token cost; persistent inbox and outbox event queues live in a database. Commands from WeChat or Feishu, scheduled tasks, and background submissions queue up and wake the butler for a processing round, after which it sleeps again. Bunny also uses three notification thresholds: internal rework is handled silently, routine progress stays on the desktop for a quick glance, and only high-risk permission approvals, route forks, or completed work awaiting acceptance trigger a message. Reports are capped at 450 words and lead with the conclusion; if the user is typing, the briefing is deferred so it does not interrupt the input box.

\2. Memory. Anthropic maintains external note files and lets the agent review old sessions to “dream” and organize memory, according to the post. Bunny removes the “new conversation” button entirely and keeps one conversation running for months. Two lessons stand out: do not wait until the context window is nearly full to compact—Bunny compacts quietly in the background at around 60% usage so the user can keep sending messages, and total cost including background overhead is still 23% lower. The timing of compaction matters little for recall: across four compaction timings the score differs by at most 0.04, while disabling raw-text retrieval drops the score by 0.18. Bunny therefore retains full chat transcripts permanently and retrieves whole stretches of original dialogue when checking details, so it does not find an earlier proposal but miss the immediate rejection that followed. Project-scoped “rule ledgers” raise cross-cycle memory accuracy from 51.5% to 78.8%.

\3. Intelligence and delegation. Bunny avoids a “telephone game”: in a cited test, multi-hop collaboration reduced success by 30%. Code enforces a single delegation layer, and the user’s original words, constraints, and project brief are concatenated verbatim into the task header rather than paraphrased by a model. The flagship model acts only as the butler—understanding intent, prioritizing, and accepting work—and consumes about 10% of full-chain usage; heavier work is delegated. MiniMax also warns against using the butler for everything: with one urgent task and the user watching the screen, the extra layer costs 31%–41% more tokens than opening a normal session. The butler pays off when three or more workstreams are active or the user plans to leave the computer unattended.

\4. Reliability. Both designs assume that trust-critical guarantees should not depend on model self-discipline. MiniMax focuses on preventing false completion reports; a cited statistic says the execution model’s verbal completion report covers only 9.4% of what it actually did. Bunny separates “finished” from “qualified”: a zero-token local program first checks whether target files exist and contain no placeholders, then the butler or an independent read-only verifier checks the real files against the user’s original words. Failures are silently returned for rework. When plan quota falls below 20%, background inspection stops so it does not compete with primary work. Anthropic’s section emphasizes unattended permissions: keys sit in an external proxy layer the agent cannot reach, classifiers review high-risk operations and block dangerous ones, and operations requiring human judgment save the session, suspend it, and send an approval card; once approved, work resumes, and the agent can handle other tasks while waiting.

Baoyu’s synthesis is that a useful always-on agent in 2027 should sleep without spending tokens, remember what the user said, use a strong model to manage the whole while subagents do the labor, and rely on programs—not model goodwill—for safety and acceptance. MiniMax’s closing point, as quoted, is that as models grow stronger, less effort should go into worrying about their reasoning and more into what the model cannot do for the user: how humans and agents cooperate.

twitter · 宝玉 · Dec 24, 19:40

**「Context」** 宝玉’s post recommends and condenses a MiniMax team technical write-up about Bunny, an always-on agent “butler.” It presents the MiniMax article alongside Anthropic’s “Building always-on agents” as complementary: Anthropic covers general components, while MiniMax reports measurements from a product implementation. The visible post discusses four design goals—event-driven sleep/wake with restrained notifications, memory retention and compaction, routing work to subagents, and programmatic safety and verification—but the excerpt is truncated, so the full thread and original MiniMax article are not available in the supplied item. Supporting context: a MiniMax Code repository listing mentions in-process session, queue, turn, compaction, memory, and Bunny coordinator services, alongside harness and agent-core packages. No community comments are available.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/minimax-code">GitHub - MiniMax -AI/ minimax -code: MiniMax Code: Delivering...</a></li>

</ul>
</details>

**Tags**: `#agents`, `#LLM`, `#agent-harness`, `#MiniMax`, `#Anthropic`, `#memory`, `#context-compaction`, `#always-on-agents`, `#twitter`

---