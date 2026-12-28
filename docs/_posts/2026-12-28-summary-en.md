---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 66 items, 18 important content pieces were selected

---

**Technology News**
1. [JSON Huang: GPU JSON Parsing via Prefix Sums](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI claims its AI proved a stronger form of the BSD conjecture](#item-tech-news-2) ⭐️ 8.0/10
3. [Nvidia AI Chips Use 6–9% of Global EUV Capacity](#item-tech-news-3) ⭐️ 7.0/10
4. [Asahi Linux 7.4 report details Apple trackpad and Taptic Engine work](#item-tech-news-4) ⭐️ 7.0/10
5. [Dav1d 1.6.0 “Concorde” targets threading and performance](#item-tech-news-5) ⭐️ 7.0/10
6. [SK Hynix Starts Early HBM4E Mass Production With 8-Layer 32GB Stacks](#item-tech-news-6) ⭐️ 7.0/10
7. [New Collision Attack Reaches 38 Steps on Reduced-Round SHA-512](#item-tech-news-7) ⭐️ 6.0/10
8. [40th Chaos Communication Congress discussion highlights talks and livestreams](#item-tech-news-8) ⭐️ 6.0/10
9. [AI-related debt insurance costs reach record highs](#item-tech-news-9) ⭐️ 6.0/10
10. [Alex Chan publishes read-only Git repos via static hosting](#item-tech-news-10) ⭐️ 6.0/10
11. [Simon Willison Highlights Armin Ronacher&\#x27;s Year-End Agentic Engineering Review](#item-tech-news-11) ⭐️ 6.0/10
12. [Xiaohongshu ships redminitool v0.2.2 CLI with MCP Server for AI-agent mini-tool development](#item-tech-news-12) ⭐️ 6.0/10
13. [Antigravity opens direct Google Cloud deployment from remote agents](#item-tech-news-13) ⭐️ 6.0/10
14. [Seoul National University professor stops using Claude, alleging research idea leak](#item-tech-news-14) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](#item-ai-projects-1) ⭐️ 6.0/10
2. [LMCache nightly RBLN build](#item-ai-projects-2) ⭐️ 5.0/10
3. [LMCache Nightly Release: CUDA 13.0 Wheels](#item-ai-projects-3) ⭐️ 5.0/10

**Financial News**
1. [China&\#x27;s Industrial Profits Rise 14.8% in First 11 Months as Electronics Profits Double](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [JSON Huang: GPU JSON Parsing via Prefix Sums](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

A technical write-up, “JSON Huang,” explains an algorithm for parsing JSON on GPUs using prefix sums and a state-machine approach to parallel computation. The author says the series is meant to share the underlying algorithm and demonstrate the linked \`pleasant\` project, and that he is working locally toward making the parser outperform simdjson in raw throughput and energy efficiency, guided by \`graph.profile\(\)\` GPU-time measurements. The supplied material does not report measured GPU parsing results.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** JSON parsing performance on CPUs has largely been defined by SIMD-based parsers: simdjson reported surpassing 2 GB/s on a 3.4 GHz Skylake processor and reaching 3 GB/s in its GSoC-2018 work, and its documentation cites over 3 GB/s for NDJSON using multithreaded parsing functions. The GPU approach described in this post tackles the same problem through parallel scan \(prefix-sum\) computation over a state machine instead of CPU SIMD instructions, a technique readers in the discussion noted is a useful general tool for parallel computation.

**「Practical Impact」** Developers evaluating the approach should account for data-transfer overhead and document size; a commenter argues that small documents are unlikely to benefit and that gains depend on large files or batches, especially when results remain on the GPU.

**「Community Discussion」** Commenters described the explanation as a clear introduction to prefix sums and their use in a parallel state machine, but argued that practical comparisons require measurements that include data transfer and account for small-document overhead. Others reported related GPU work: one described StringZilla v6&\#x27;s SIMD CPU and GPU backends for NVIDIA, AMD, and Apple, while another reported a Metal ripgrep prototype was 3.4–3.8× faster than stock ripgrep in a selective search over a 256 MiB synthetic access log.

<details><summary>References</summary>
<ul>
<li>GitHub - simdjson/simdjson: Parsing gigabytes of JSON per second : used by Facebook/Meta Velox, the Node.js runtime, ClickHouse, WatermelonDB, Apache Doris, Milvus, StarRocks · GitHub</li>
<li>Parsing Gigabytes of JSON per Second</li>

</ul>
</details>

**Tags**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance engineering`

---

<a id="item-tech-news-2"></a>
### [OpenAI claims its AI proved a stronger form of the BSD conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI says an internal AI system has proved a stronger form of the Birch and Swinnerton-Dyer conjecture, one of the seven Millennium Prize Problems. The result was posted on GitHub six days after OpenAI claimed a proof of a weaker form on December 19. Both proofs still await independent review and verification. According to the report, the model proposed two new mathematical theories, one of which spans four accompanying long papers, and London mathematician Abhishek Saha said this shows signs resembling recursive self-improvement.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The BSD conjecture is one of the seven Millennium Prize Problems; OpenAI&\#x27;s stronger-form claim comes six days after its December 19 GitHub posting of a claimed weaker-form proof. Mathematician Abhishek Saha has said the new argument depends on a “synthetic arithmetic cohomology theory” developed across four companion papers.

**「Verification status」** Researchers and reviewers should treat the stronger BSD claim as unverified pending independent review, even though external Lean checks have been reported: an MIT mathematician reportedly machine-checked the Lean proof, and two independent people, including Andrew Sutherland of MIT, reported that the code compiles and passes several checks, with no peer review yet.

<details><summary>References</summary>
<ul>
<li>Abhishek Saha on X: &quot;It only took 6 days for OpenAI to prove the stronger BSD formula. The increasing speed of these breakthroughs is truly astonishing. The proof relies on a &quot;synthetic arithmetic cohomology theory&quot; that they develop over four giant companion papers. https://t.co/k16Ay9W7mJ&quot; / X</li>
<li>OpenAI BSD Proof: Rank Claim, 0 Independent Checks</li>
<li>OpenAI Claims AI Proof of BSD Rank Conjecture — CASRAI</li>
<li>Birch and Swinnerton-Dyer rank conjecture: OpenAI proof and Lean</li>

</ul>
</details>

**Tags**: `#AI for math`, `#BSD conjecture`, `#OpenAI`, `#proof verification`, `#research claims`

---

<a id="item-tech-news-3"></a>
### [Nvidia AI Chips Use 6–9% of Global EUV Capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Nvidia&\#x27;s AI chips now account for 6–9% of global extreme-ultraviolet \(EUV\) lithography capacity, up from 1% in 2023, according to an Epoch AI estimate. The figure measures use of a specific lithography resource rather than Nvidia&\#x27;s share of all chip production. Epoch AI frames the increase as evidence of AI hardware&\#x27;s growing manufacturing footprint.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Context」** Extreme ultraviolet \(EUV\) lithography is the patterning step required for leading-edge logic, and ASML is effectively the sole supplier of EUV scanners; Horizon&\#x27;s November 27 digest reported ASML CEO Christophe Fouquet arguing that export controls should protect the most advanced tooling without fully cutting off China, a position premised on China&\#x27;s dependence on that equipment. Because scanner capacity is fixed in the short term, a rising share taken by one company&\#x27;s accelerators necessarily displaces other leading-edge production, which is why the 1%-to-6–9% shift matters. Epoch AI&\#x27;s figures are its own estimates rather than disclosed capacity bookings from Nvidia or ASML.

**「Impact」** For semiconductor supply-chain planners, the higher share means more of a finite EUV budget is tied to Nvidia AI processors, potentially leaving less capacity for other leading-edge products unless total EUV capacity expands.

**「Community Discussion」** Commenters pressed on what uses the remaining majority of EUV capacity if AI chips account for only 6–9%, with one pointing to CPUs, GPUs and bitcoin miners as leading-edge users. Others characterized the concentration of EUV lithography capability in a single Dutch company as a supply-chain vulnerability.

<details><summary>References</summary>
<ul>
<li><a href="https://www.semafor.com/article/11/25/2026/asml-makes-the-case-for-selling-chips-to-china">2026-11-27 — ASML CEO warns full China cutoff would spur self-built tools</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#AI hardware`, `#EUV lithography`, `#supply chain`, `#Nvidia`

---

<a id="item-tech-news-4"></a>
### [Asahi Linux 7.4 report details Apple trackpad and Taptic Engine work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux&\#x27;s 7.4 progress report covers ongoing work on Linux support for Apple Silicon, including a detailed examination of Apple trackpad and Taptic Engine behavior. The supplied analysis characterizes the report as an incremental technical update for OS and hardware engineers, not a major breakthrough. Available material does not specify new kernel versions, completed end-user features, or distribution timelines.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is a community project that reverse-engineers Apple Silicon hardware so Linux can run on Macs. Horizon’s November 8 digest reported that the preceding 7.3 progress report focused on Fedora Asahi Remix shipping alongside Fedora Linux 45 on the same day, described as the first same-day upstream release. The 7.4 report continues that release-series reporting with work on Apple hardware support, including the trackpad and Taptic Engine.

**「Community discussion」** Commenters broadly praised the report&\#x27;s reverse-engineering detail, especially its explanation of how the Taptic Engine uses timed vibrations to create localized feedback, while one asked how Asahi compares with newer, more AI-assisted alternatives in hardware support and licensing. Another user reported preferring Asahi to Aurora Silicon for NixOS on an M1 Pro and said Touch ID support remains a condition for adoption.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/11/progress-report-7-3/">2026-11-08 — Asahi Linux Progress Report 7.3: Fedora Asahi Remix Same-Day Release</a></li>

</ul>
</details>

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Linux`, `#hardware reverse engineering`, `#Taptic Engine`

---

<a id="item-tech-news-5"></a>
### [Dav1d 1.6.0 “Concorde” targets threading and performance](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

Dav1d 1.6.0, codenamed “Concorde,” is an incremental release of the widely used open-source AV1 decoder focused on threading and performance improvements. The release is characterized as technically substantive rather than a major architectural shift, with the write-up covering optimization work in the decoder.

hackernews · ksec · Dec 27, 06:48 · [Discussion](https://news.ycombinator.com/item?id=51071146)

**「Background」** dav1d is VideoLAN’s open-source AV1 decoder, used by media players and libraries including VLC, FFmpeg, and MPV.

**「Impact」** Builds that decode AV1 through dav1d—including FFmpeg-based pipelines, as one commenter notes—get the 1.6.0 threading work as a library update targeting idle-thread wakeup overhead, with the benefit showing up in multi-threaded playback rather than in new format support. Teams planning for AV2 should note that VideoLAN&\#x27;s AV2 decoder is a separate project, dav2d, described as the follow-up to dav1d, so this release does not add AV2 support.

**「Community discussion」** Commenters responded with technical analogies and questions rather than reported benchmarks. JoelJacobson compared the thread wake-up pattern to PostgreSQL’s LISTEN/NOTIFY before PostgreSQL 19, while others asked how close the decoder is to a theoretical speed ceiling and whether AV2 support is planned.

<details><summary>References</summary>
<ul>
<li>VideoLAN&#x27;s dav1d 1.6.0 speeds 64-thread AV1 decoding by 40% | MLQ.ai</li>
<li>Dav1d 1.6.0 Released with Improved Performance &amp; Reduced Memory Usage – Linux Consultant</li>
<li><a href="https://en.wikipedia.org/wiki/AV1">AV 1 - Wikipedia</a></li>
<li><a href="https://www.free-codecs.com/download/dav2d.htm">dav2d 0.0.1-947 Free Download - AV2 Decoder for Windows</a></li>

</ul>
</details>

**Tags**: `#dav1d`, `#AV1`, `#video decoding`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-6"></a>
### [SK Hynix Starts Early HBM4E Mass Production With 8-Layer 32GB Stacks](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.0/10

SK Hynix said on December 27 that it has completed development of HBM4E and begun mass production ahead of its original schedule, starting with an 8-layer, 32GB stack built from eight 32Gb DRAM dies. The company says the product uses sixth-generation 10nm-class DRAM, a 12nm base die and Advanced MR-MUF packaging, with per-pin speeds above 16 Gbps and more than 20% better energy efficiency than HBM4. A 12-layer, 48GB version has been sampling since June, and Bloomberg reported the move amid intensifying competition with Samsung Electronics.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** HBM4E is SK Hynix&\#x27;s successor to HBM4, the generation against which the company is measuring its claimed 20%+ energy-efficiency improvement. SK Hynix had already begun shipping samples of a 12-layer 48 GB HBM4E stack in June, so the latest announcement moves the part from sampling into mass production, starting with the 8-layer 32 GB configuration.

**「Impact」** The initial production output is limited to 8-layer 32GB stacks, while the higher-capacity 12-layer 48GB HBM4E remains at the sampling stage, so customers requiring that configuration must wait for it to move into production.

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#semiconductor manufacturing`, `#Samsung`

---

<a id="item-tech-news-7"></a>
### [New Collision Attack Reaches 38 Steps on Reduced-Round SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 6.0/10

A new research paper advances collision attacks on reduced-round SHA-512 to 38 steps at a substantially lower cost, according to the analysis summary. The work does not break full 80-step SHA-512 and is described as having no immediate practical impact. It is therefore a cryptanalysis advance relevant to specialists rather than a threat to deployed SHA-512.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Reduced-round collision attacks」** A collision attack finds two distinct inputs that produce the same hash digest; for iterated designs like SHA-2, researchers gauge how much security margin remains by counting how many of the 80 compression steps an attack can reach. Before this paper, practical collisions on standard-IV SHA-512 reached 36 steps, while attacks on 37-, 38-, and 39-step SHA-512 remained theoretical, at costs of roughly 2^75.2 and 2^99.0 for the intermediate steps.

**「Practical impact」** Users and operators relying on full 80-step SHA-512 have no immediate action to take on the basis of this result; the concern is limited to reduced-round variants used in cryptanalysis. Security teams should not conflate the reduced-round result with a break of standard SHA-512.

**「Community discussion」** Commenters largely framed the result as progress on a weakened variant rather than a break: one noted that SHA-512 has 80 steps and another said attacks on 57 rounds are already known, while a third claimed that reduced-round collisions became practical at 38 steps, compared with 28 in 2024, and that the estimated cost fell from 2^99 to 2^53.58, or about 1,479 V100-hours. Another commenter argued that the pace of improvement justifies favoring larger security margins, an opinion rather than a finding of the paper.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#reduced-round cryptanalysis`, `#security`

---

<a id="item-tech-news-8"></a>
### [40th Chaos Communication Congress discussion highlights talks and livestreams](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 6.0/10

The Hacker News submission links to the 40th Chaos Communication Congress&\#x27;s central hub rather than to a single talk or paper, so the linked page offers little standalone technical depth. Commenters point to a direct livestream page and single out sessions on routing without a CPU, fuzzing, and formal verification in Lean. For engineers following security, networking, and formal-methods topics, the value is in the program and the discussion around it.

hackernews · sebastian\_z · Dec 27, 15:05 · [Discussion](https://news.ycombinator.com/item?id=51074580)

**「Background」** 40C3 is the 2026 edition of the Chaos Computer Club&\#x27;s annual four-day conference on technology, society, and utopia, taking place in Hamburg on Dec. 27–30 \[tool-2-2\]. Horizon&\#x27;s Dec. 21 digest had already reported that the official schedule was published and noted reader interest in Filip Pizlo&\#x27;s Fil-C memory-safety session \[tool-1-1\]; this item points to the congress&\#x27;s general information page rather than announcing a new talk.

**「Community discussion」** Commenters shared the direct livestream link and named “Routing ohne CPU,” “Fuzzing is not dead,” and “Formal verification in Lean” as sessions they were looking forward to. Opinions on the program were mixed: one commenter said the selection of interesting talks gets slimmer each year, while another asked NewPipie to improve discovery beyond an unordered list of CCC events.

<details><summary>References</summary>
<ul>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/">2026-12-21 — 40C3 Schedule Posted, With Fil-C Memory Safety Session Highlighted</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/">40 th Chaos Communication Congress Infos</a></li>

</ul>
</details>

**Tags**: `#Chaos Communication Congress`, `#conferences`, `#fuzzing`, `#formal verification`, `#networking`

---

<a id="item-tech-news-9"></a>
### [AI-related debt insurance costs reach record highs](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 6.0/10

The Financial Times reports that credit default swap costs for insuring AI-related corporate debt have climbed to record levels, signaling growing market concern about the financing behind AI infrastructure. The measure covers credit risk on debt tied to AI buildouts, not insurance against harm caused by AI systems. The report does not specify a particular issuer or spread level.

hackernews · cs702 · Dec 27, 19:28 · [Discussion](https://news.ycombinator.com/item?id=51077249)

**「Background」** A credit default swap is insurance on a company&\#x27;s debt: the buyer pays a premium, and the seller covers losses if the borrower defaults, with spreads widening when the market sees default as more likely. As an earlier marker of stress, Horizon&\#x27;s Nov. 7 digest reported that CoreWeave&\#x27;s 2032 bond yielded above 16% and its five-year CDS had spiked above 1,289 basis points before easing to about 1,155, according to Deutsche Bank.

**「Rising funding costs for AI data-center operators」** CoreWeave&\#x27;s five-year credit default swaps had already widened above 1,289 basis points by November 2026, exceeding their October peak, while its bond yields topped 16% — meaning AI data-center operators face materially higher borrowing costs for financing GPU capacity. Higher credit protection costs and yields on that debt feed directly into the expense of funding new AI infrastructure, and CoreWeave is being treated as the benchmark for the sector&\#x27;s credit risk.

**「Community discussion」** Commenters compared the levels with past financial stress: one cited a chart showing bank CDS peaking at a little over 400 basis points during the global financial crisis, while another said CoreWeave was at 1,400 basis points, figures supplied by commenters rather than verified by the report. Several readers said they had initially read the headline as referring to insurance for AI-caused liabilities, and one described an umbrella-policy addendum excluding cyber incidents.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.lexx.in/news/ai-credit-default-swaps-record-oracle-coreweave-oct-2026/">AI Credit Default Swaps Hit Record as Oracle, CoreWeave Spreads...</a></li>
<li><a href="https://www.cnbc.com/2026/11/06/coreweave-bond-yield-tops-16percent-as-ai-credit-stress-rises.html">2026-11-07 — CoreWeave bond yield tops 16% as AI data center credit stress rises</a></li>
<li>CoreWeave credit default swaps hit distress levels as investors sour on AI debt</li>
<li>CoreWeave bond yield tops 16% as AI credit stress rises</li>
<li>CoreWeave Bond Yield Tops 16%, Sounding Alarm on AI Data Center Debt Risk — BigGo Finance</li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#credit risk`, `#financial markets`, `#tech industry`, `#CoreWeave`

---

<a id="item-tech-news-10"></a>
### [Alex Chan publishes read-only Git repos via static hosting](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 6.0/10

Alex Chan has migrated their public projects from GitHub to their own static hosting by using Git&\#x27;s dumb protocol, which serves a read-only repository as ordinary static files over HTTP. Simon Willison highlighted the technique in a short link post pointing to Chan&\#x27;s write-up and projects page. The approach is aimed at self-hosted, read-only distribution rather than a full Git server.

rss · Simon Willison · Dec 27, 12:25

**「Background」** Git&\#x27;s dumb protocol is the prerequisite: rather than relying on Git-specific server code, it exposes the repository&\#x27;s .git directory as ordinary files over HTTP, so a static host can serve a read-only copy for cloning. In the linked write-up, Alex Chan notes that publishing that .git directory as a static asset is what allows the repository to be served without any Git-aware server component.

**「Impact」** Developers can clone or fetch these repositories over HTTP from static hosting, but because the dumb protocol serves a read-only copy, the setup does not support pushing changes back.

<details><summary>References</summary>
<ul>
<li><a href="https://alexwlchan.net/2026/static-git/">Publishing Git repos with a static site generator – alexwlchan</a></li>

</ul>
</details>

**Tags**: `#git`, `#static-site-generators`, `#self-hosting`, `#open-source`

---

<a id="item-tech-news-11"></a>
### [Simon Willison Highlights Armin Ronacher&\#x27;s Year-End Agentic Engineering Review](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 6.0/10

Simon Willison published a short link post pointing to Armin Ronacher&\#x27;s &quot;Endings and Beginnings,&quot; a year-end review of the current state of agentic engineering and what needs to come next. Willison says he shares Ronacher&\#x27;s concern that the people who have opted out of AI-assisted software development are the ones whose voices and experience are most needed to guide its direction. In the excerpts Willison quotes, Ronacher writes that the shift will affect the Python, Rust, and JavaScript communities alike, and argues that open-source communities&\#x27; fight for freely available software now faces a different environment in which large language models are trained on open information while the companies that came first are closing the doors behind them. The post itself offers commentary rather than technical details, directing readers to Ronacher&\#x27;s full essay.

rss · Simon Willison · Dec 27, 11:54

**「Background」** Armin Ronacher’s year-end review is also a self-correction: in the post he writes that in January he was convinced models had peaked and that he had been very wrong. That reversal frames his argument that the coming changes will affect the Python, Rust, and JavaScript communities alike.

<details><summary>References</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>

</ul>
</details>

**Tags**: `#agentic engineering`, `#AI`, `#open source`, `#software development`, `#industry commentary`

---

<a id="item-tech-news-12"></a>
### [Xiaohongshu ships redminitool v0.2.2 CLI with MCP Server for AI-agent mini-tool development](https://miniapp-sandbox.xiaohongshu.com/minitool/guide/docs/agent-setup) ⭐️ 6.0/10

Xiaohongshu has released an official mini-tool CLI, redminitool v0.2.2, alongside an open-source Skill and an MCP Server intended for AI-agent-assisted development. The tooling covers QR-code login, a local simulator, real-device preview, and package submission for review, and individual real-name accounts can apply to enable paid usage and tipping features. The mini-tool container includes interfaces to models such as DeepSeek that need no API key and carry no developer token fee, but that model access is still in closed beta behind a whitelist. Testing described in the source found the CLI handles only mini-tool development, preview, and listing management, not in-app search or note-text scraping.

telegram · zaihuapd · Dec 27, 02:23

**「Background」** Xiaohongshu&\#x27;s mini-tools run inside a container within its app that ships built-in LLM interfaces such as DeepSeek, which developers can call without their own API key, though access is still in a closed whitelist beta. The redminitool CLI packages the development-to-publishing steps — scan-code login, a local simulator, on-device preview, and package submission for review — into one tool, and the accompanying open-source Skill and MCP Server expose those same steps to AI agents.

**「Impact」** Developers adopting the CLI should settle their monetization choice before their first release: once free or paid mode is selected at first publication, the source reports it cannot be switched after going live. Access to the built-in model interfaces also depends on whitelist approval, so agents cannot count on them in the closed beta.

**Tags**: `#Xiaohongshu`, `#redminitool`, `#MCP Server`, `#AI agents`, `#mini-tools`

---

<a id="item-tech-news-13"></a>
### [Antigravity opens direct Google Cloud deployment from remote agents](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 6.0/10

Google DeepMind&\#x27;s Varun Mohan announced that all Antigravity users can deploy apps directly from remote agents to Google Cloud without setting up cloud tooling locally. The system automatically provisions Cloud Run, Firestore, and Google sign-in, then generates a shareable HTTPS link. Qualifying Google AI Pro or Ultra personal accounts can host up to 10 online apps for free without a credit card, according to the announcement; the supplied account provides no technical detail or independent verification.

telegram · zaihuapd · Dec 27, 03:00

**「Background」** Antigravity&\#x27;s remote agents run in Google&\#x27;s cloud rather than on a local machine, and Horizon&\#x27;s December 22 digest reported that Google had opened them to all users, including free tiers, over the preceding weekend. Publishing from those agents builds on the Antigravity Apps documentation, which lists up to 10 no-cost live apps with no credit card required for eligible personal Google AI Pro or Ultra accounts; the change now makes cloud deployment available to all Antigravity users, with the free hosted-app allowance still limited to those qualifying accounts.

**「Impact」** Antigravity users can publish agent-built apps from a conversation instead of configuring cloud services themselves, but free hosting is limited to qualifying AI Pro or Ultra personal accounts and a maximum of 10 apps. Developers outside those conditions would need to check the linked documentation for eligibility and hosting terms.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5google.com/2026/12/21/google-antigravity-android-iphone/">2026-12-22 — Google Antigravity reportedly launches Android and iOS apps</a></li>
<li><a href="https://antigravity.google/docs/apps/">Deploy and host apps | Google Antigravity Docs</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#Google Antigravity`, `#cloud deployment`, `#Google Cloud`, `#developer tooling`

---

<a id="item-tech-news-14"></a>
### [Seoul National University professor stops using Claude, alleging research idea leak](https://www.yna.co.kr/view/AKR20261224165100017) ⭐️ 6.0/10

Martin Steinegger, a computational biologist and Seoul National University professor, announced he has stopped using Anthropic&\#x27;s Claude after saying that unpublished research ideas he had discussed with the model showed &quot;clear overlap&quot; with an email he later received from an Anthropic employee. Steinegger acknowledged he cannot prove a causal link between the two. He also criticized Anthropic&\#x27;s safety guardrails, saying they frequently interfere with legitimate computational biology research. The account rests on the professor&\#x27;s own statements and has not been independently confirmed.

telegram · zaihuapd · Dec 27, 08:45

**「Background: Claude&\#x27;s research guardrails」** The complaint about Claude&\#x27;s safety guardrails blocking legitimate computational biology work fits a broader pattern: scientists have recently pushed back against Anthropic&\#x27;s restrictions on Claude, with reports that researchers find the model&\#x27;s safety constraints hinder their work, even as Anthropic publishes Claude-generated research. Critics also note that restrictions that the companies apply to their own research use may limit academic access to the same tools.

**「Impact」** Steinegger&\#x27;s response was to stop using the service entirely, which highlights a concrete trade-off for researchers who enter unpublished work into hosted AI tools: they must weigh the value of the model against the possibility that confidential inputs could be disclosed or surface elsewhere. He separately reported that safety guardrails blocked or disrupted legitimate computational biology work, an issue that could affect academic users whose research involves sensitive topics.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/why-scientists-are-pushing-back-against-anthropics-claude-ai-restrictions/">Why scientists are pushing back against Anthropic ’s Claude AI...</a></li>
<li><a href="https://gazeteoksijen.com/bilim-ve-teknoloji/bilim-insanlari-neden-claudedan-vazgeciyor-300626">Bilim insanları neden Claude &#x27;dan vazgeçiyor? | Gazete Oksijen</a></li>

</ul>
</details>

**Tags**: `#AI 隐私`, `#Claude`, `#Anthropic`, `#科研数据安全`, `#AI 安全护栏`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

LMCache published nightly ROCm 7.2 wheels built from the \`dev\` branch on 2026-12-27 for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\).

github · github-actions\[bot\] · Dec 27, 07:43

**「Problem Solved」** Running LMCache on AMD Instinct GPUs previously meant building from source against a specific ROCm and PyTorch toolchain. These prebuilt wheels target a fixed ABI \(ROCm 7.2, torch 2.13, cp312\) matching the upstream vLLM ROCm container, so users can install with \`pip --no-deps --find-links\` and avoid version-mismatch and compilation friction.

**「Background &amp; Impact」** LMCache is a KV cache management layer for LLM serving that builds on work in cache reuse, offloading, compression, and serving optimization \(tool-1-2\). In practice it extends beyond vLLM&\#x27;s built-in prefix caching: rather than holding KV cache only in GPU memory for one session, it offloads cache to CPU RAM or local disk and keeps it across requests and restarts, which can cut time-to-first-token on shared-prefix prompts \(tool-1-1, tool-1-3\).

This nightly tag is a packaging and distribution release, not a core algorithmic change. It ships ROCm 7.2 wheels built from \`dev\` for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\), so users can install LMCache into an existing ROCm vLLM container. The same two GPU families correspond to AMD&\#x27;s CDNA3 \(gfx942\) and CDNA4 \(gfx950\) Instinct architectures \(tool-2-3\).

Why it matters: LMCache has largely been associated with NVIDIA-based vLLM deployments, and serving-side KV cache offloading is where GPU memory pressure and long-prefix latency hit hardest. Publishing ABI-matched ROCm wheels lowers the integration cost for AMD Instinct users, letting them pair vLLM&\#x27;s ROCm container with external KV cache offloading without building from source. Caveats: this is a nightly build from a development branch, explicitly tied to a specific upstream vLLM container image and Python/torch combination, so it should be treated as a moving target rather than a stable supported release.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/leeroopedia/workflow-lmcache-lmcache-kv-cache-offloading">GitHub - leeroopedia/workflow- lmcache - lmcache - kv - cache - offloading</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://www.linkedin.com/posts/junchen-jiang-13b8581a_github-umiantalmcache-vllm-scripts-and-activity-7472562095172276225-sNGC">GitHub - umianta/ lmcache - vllm : Scripts and benchmarks for running...</a></li>
<li><a href="https://www.servnetuk.com/insights/amd-instinct-vs-nvidia-2026">AMD Instinct vs Nvidia 2026: A Real Alternative Yet? | Servnet UK</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD Instinct`, `#vLLM`, `#nightly build`

---

<a id="item-ai-projects-2"></a>
### [LMCache nightly RBLN build](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

This nightly release packages LMCache for Rebellions RBLN NPU environments, built from \`dev\` on 2026-12-27 against torch-rbln 0.12.0 and torch 2.13.0+cpu, with vendor dependencies kept host-owned.

github · github-actions\[bot\] · Dec 27, 07:34

**「Problem solved」** It reduces setup friction for running LMCache on Rebellions&\#x27; NPU stack: users can install a prebuilt nightly wheel \(\`lmcache==0.5.10.dev228+rbln\`\) via find-links into an environment that already provides torch-rbln, rebel-compiler, and the RBLN driver. The release describes no feature or performance changes, so its main value is packaging and version compatibility rather than a new inference capability.

**「Background」** LMCache is a KV cache management layer for LLM inference that persists otherwise temporary caches for reuse, with work spanning cache reuse, offloading, compression, and serving optimization \(tool-1-1, tool-1-2\). This item, however, is a packaging artifact rather than a feature release: a nightly wheel built from \`dev\` against torch-rbln 0.12.0 \(torch 2.13.0+cpu\) for Rebellions RBLN NPU environments, with torch-rbln, rebel-compiler, and the RBLN driver kept host-owned. A prior nightly-rbln \(2026-12-01\) used the same torch-rbln 0.12.0 base, suggesting a routine rebuild rather than a platform change \(tool-2-3\). For context, LMCache&\#x27;s rbln backend documentation states worker registration requires torch-rbln 0.12.1a0 or later, logging a warning on older releases \(tool-2-2\), which is relevant to users of this 0.12.0-based wheel.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://docs.lmcache.ai/platform/devices/rbln/index.html">Rebellions NPU | LMCache</a></li>
<li><a href="https://newreleases.io/project/github/LMCache/LMCache/release/nightly-rbln">LMCache/LMCache nightly- rbln on GitHub</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#RBLN`, `#nightly build`, `#packaging`

---

<a id="item-ai-projects-3"></a>
### [LMCache Nightly Release: CUDA 13.0 Wheels](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

An automated nightly LMCache build from the \`dev\` branch, publishing prebuilt CUDA 13.0 wheels for linux/amd64 and linux/arm64. The source indicates no feature, performance, or code changes beyond nightly packaging.

github · github-actions\[bot\] · Dec 27, 09:47

**「Problem Solved」** It provides prebuilt LMCache wheels for CUDA 13.0 on both linux/amd64 and linux/arm64, giving users on that toolkit a packaged installation path rather than relying on a source build. This is a routine nightly artifact, not a feature release.

**「Background and significance」** LMCache is a KV cache management layer for LLM inference, designed to make KV cache reusable beyond GPU memory and across workers, engines, and deployment modes in distributed inference \(tool-1-1, tool-1-2\). Its broader role is to turn KV cache into reusable inference memory rather than a GPU-local artifact \(tool-1-1\).

This nightly release is an automated packaging build from the \`dev\` branch: it publishes prebuilt CUDA 13.0 wheels for linux/amd64 and linux/arm64, installed through \`uv\` with PyTorch’s CUDA 13.0 wheel index. That fits the PyTorch packaging pattern where CUDA backends are distributed through separate indexes and selected by backend tag \(tool-2-1, tool-2-3\). The practical effect is toolchain availability for newer CUDA environments, not a feature or performance release; as a nightly, it remains a pre-release channel rather than a stable release.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://michaelbommarito.com/wiki/programming/languages/python/pytorch-setup/">pytorch setup with uv | mike bommarito</a></li>
<li><a href="https://docs.astral.sh/uv/guides/integration/pytorch/">Using uv with PyTorch | uv</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM`, `#inference`, `#CUDA`, `#nightly release`, `#packaging`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s Industrial Profits Rise 14.8% in First 11 Months as Electronics Profits Double](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

China&\#x27;s National Bureau of Statistics reported that industrial enterprise profits rose 14.8% year-on-year in January–November to 7.45 trillion yuan, while profits at electronics equipment manufacturers more than doubled, up 103.1% year-on-year. The bureau attributed the growth to continued demand for AI-related equipment, and November industrial profits alone rose 4.9% from a year earlier.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The National Bureau of Statistics releases this gauge monthly as a year-to-date cumulative comparison with the same period a year earlier, covering China&\#x27;s industrial firms above a designated size rather than all businesses.

<details><summary>References</summary>
<ul>
<li>Profits of China&#x27;s major industrial firms up 14.8% in first 11 months - Chinadaily.com.cn</li>

</ul>
</details>

**Tags**: `#China industrial profits`, `#macroeconomic data`, `#electronics manufacturing`, `#AI hardware demand`, `#National Bureau of Statistics`

---