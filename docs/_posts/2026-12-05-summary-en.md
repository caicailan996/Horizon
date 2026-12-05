---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 76 items, 27 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.0 brings breaking upgrade rules and a Rust router](#item-tech-news-1) ⭐️ 8.0/10
2. [Weavon: Rust Pandoc replacement claims 99.93% compatibility, 15–50x faster](#item-tech-news-2) ⭐️ 8.0/10
3. [Researcher Almost Recovers eMudhra ECDSA Key With d=4](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen open-sources Qwen4-35B-A3B, an Apache 2.0 multimodal MoE with 3B active parameters](#item-tech-news-4) ⭐️ 8.0/10
5. [Chrome to stop trusting ECDSA P-256 CAs in March 2027](#item-tech-news-5) ⭐️ 8.0/10
6. [Speculation Links AI, NSA, and an Elliptic-Curve Attack](#item-tech-news-6) ⭐️ 7.0/10
7. [CleanYourTV guide targets ads and bloat on Android TV and Google TV](#item-tech-news-7) ⭐️ 7.0/10
8. [Noema Essay Examines &\#x27;Intellectual Debt&\#x27; From Generative AI](#item-tech-news-8) ⭐️ 7.0/10
9. [An OS Without Threads: The Actor Model](#item-tech-news-9) ⭐️ 7.0/10
10. [Report: U.S. Banks Send Hashed SSNs to Reddit and X](#item-tech-news-10) ⭐️ 7.0/10
11. [AWS Expands Annapurna Silicon Lineup With Trainium3SR, Trainium4, Graviton5](#item-tech-news-11) ⭐️ 7.0/10
12. [Claude reportedly still falls for known jailbreak exploits](#item-tech-news-12) ⭐️ 6.0/10
13. [Got PQC? Offers a Post-Quantum Readiness Checker for Websites](#item-tech-news-13) ⭐️ 6.0/10
14. [Tarides Introduces Wax, a Friendlier Syntax for WebAssembly Text](#item-tech-news-14) ⭐️ 6.0/10
15. [Pen-Plotting Bitcoin’s secp256k1 Elliptic Curve](#item-tech-news-15) ⭐️ 6.0/10
16. [Datasette Lite demo runs Datasette in-browser via WebAssembly](#item-tech-news-16) ⭐️ 6.0/10
17. [Semianalysis Teaser: Jensen Huang, GPU Smuggling, and New Export Rules](#item-tech-news-17) ⭐️ 6.0/10
18. [dma-buf patch series moves away from scatterlists](#item-tech-news-18) ⭐️ 6.0/10
19. [VAE Rhythm Uses 3D VAE Decoding Rhythm to Boost AI-Video Detectors](#item-tech-news-19) ⭐️ 6.0/10
20. [Musk: Tesla FSD China approval hoped for this month; paid users top 1.7M](#item-tech-news-20) ⭐️ 6.0/10
21. [Anthropic opens public beta of Terraform provider for Claude agents](#item-tech-news-21) ⭐️ 6.0/10
22. [Meta weighs smartphone-like device centered on Muse AI assistant](#item-tech-news-22) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](#item-ai-projects-1) ⭐️ 5.0/10
2. [LMCache Ships Nightly RBLN NPU Wheel](#item-ai-projects-2) ⭐️ 5.0/10

**Financial News**
1. [Trump signs law easing permits for power infrastructure](#item-finance-news-1) ⭐️ 8.0/10

**Twitter News**
1. [Anthropic Shares Kaplan&\#x27;s Pretraining Loss Trend and Loss-as-Metric Tradeoffs](#item-twitter-news-1) ⭐️ 8.0/10
2. [Lenny Rachitsky Highlights Atlassian’s Contrary Junior-Hiring Stance](#item-twitter-news-2) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.0 brings breaking upgrade rules and a Rust router](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang v1.0.0 begins the 1.x line with stricter upgrade behavior: settings that 0.5 adjusted or ignored with a warning now fail at startup or with a 4xx, deprecated flags and environment variables are removed, and admin routes require \`--admin-api-key\` rather than \`--api-key\` alone. The release replaces sgl-model-gateway with sgl-router 0.1.0, available on PyPI and Docker Hub, and adds an experimental Rust frontend server that is off by default and enabled with \`SGLANG\_RUST\_SERVER=1\`. It also adds 12 models including Kimi-K3.1-Pro and ERNIE-5.5-Flash, Cambricon MLU support, and Paged Experts disk paging for DeepSeek-V4-Flash on one 16 GB GPU with 62 GB RAM. The release notes claim up to 59% more throughput per GPU for DeepSeek-V4.1-Flash PD on GB300 and up to 49% faster first tokens with long shared prefixes.

github · Fridge003 · Dec 4, 22:25

**「Background」** Horizon&\#x27;s October 3 digest reported that SGLang v0.5.21 had already moved the prefix cache onto a Rust core by default, and its November 3 digest reported that v0.5.23 continued the 0.5 series with ten new models and serving optimizations. SGLang 1.0 consolidates that 0.5 work and begins the 1.x line, replacing the legacy sgl-model-gateway with sgl-router and introducing stricter compatibility rules.

**「Upgrade impact」** Operators upgrading from 0.5 should audit launch commands and deployment manifests before rolling out: previously tolerated flags now stop startup, and admin clients need the new admin key or their requests will not be authorized. Deployments using sgl-model-gateway also need to move to the sgl-router 0.1.0 package or container, since the legacy gateway is removed from the repository.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/sgl-project/sglang/releases/tag/v0.5.21">2026-10-03 — SGLang v0.5.21 adds new models, on-the-fly PD switching, and Rust-based prefix cache</a></li>
<li><a href="https://github.com/sgl-project/sglang/releases/tag/v0.5.23">2026-11-03 — SGLang v0.5.23 Adds New Models and Serving Optimizations</a></li>

</ul>
</details>

**Tags**: `#SGLang`, `#LLM serving`, `#v1.0.0 release`, `#Rust`, `#performance`

---

<a id="item-tech-news-2"></a>
### [Weavon: Rust Pandoc replacement claims 99.93% compatibility, 15–50x faster](https://github.com/weavon/weavon) ⭐️ 8.0/10

Weavon v0.2.0 is a drop-in replacement for Pandoc 3.13 written in safe Rust, shipping as a single 9.3 MB stripped binary on macOS ARM64 with no runtime dependencies beyond libSystem. The author reports matching 65,891 of 65,937 Pandoc 3.13 baseline test units \(99.93%\), with the remaining 46 differing intentionally, and claims 15.3x to 49.7x faster runs and 5.6x to 19.2x lower peak memory on 1 MB benchmarks on Apple Silicon. The release supports all 52 Pandoc input formats and 77 output formats, including Lua 5.4.8, LPeg, citeproc, and 194 syntax highlighting languages, and adds a pure-Rust embedded PDF engine with Unicode font subsetting, TeX math, SVG rendering, and PDF/A and PDF/UA tagging so TeX Live is not required. It also adds lossless DOCX and PPTX round-trips, sandboxed WebAssembly filters, built-in LSP and MCP servers, live preview, a git diff driver for Office and PDF files, and Python and Node bindings; the speed and compatibility figures are author-reported rather than independently verified.

hackernews · deyvium · Dec 4, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50762625)

**「Background」** Pandoc is the established document converter that Weavon is designed to replace, and its usual PDF path depends on a separate TeX installation—the dependency Weavon&\#x27;s embedded PDF engine is meant to remove. A report on Weavon 0.2.0 says the project ships its own standard templates because Pandoc&\#x27;s templates are GPL-licensed and were excluded from the distribution, which is the context for the thread&\#x27;s clean-room and licensing concerns.

**「What it changes for existing Pandoc pipelines」** Because Weavon runs as \`pandoc\` in Pandoc 3.13 compatibility mode, teams can point existing scripts and Lua filters at the 9.3 MB binary and, for PDF output, drop the multi-gigabyte TeX Live install that Pandoc normally requires. The project ships a known-differences list covering the 46 of 65,937 baseline units it intentionally does not match, so anyone depending on byte-identical output should check that list before switching. The 99.93% match rate, 15–50x speedup, and memory figures are author-reported and have not been independently reproduced.

**「Community discussion」** Commenters focused less on the benchmarks than on licensing, with several describing a clean-room rewrite of GPL-licensed Pandoc as ethically borderline and arguing it exposes how hard copyleft is to enforce in the LLM era. Others expressed mixed feelings about displacing Pandoc and its maintainer, saying they would rather support the original Haskell project, and one asked how the PDF approach compares with Typst for speed and convenience.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/a/axMq8KUzDFREuB1E">Weavon 0.2.0 обогнал Pandoc в тестах до 49,7 раза | Дзен</a></li>
<li><a href="https://github.com/weavon/weavon">GitHub - weavon/weavon: Drop-in Pandoc 3.13 replacement in ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Pandoc`, `#document conversion`, `#PDF generation`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Researcher Almost Recovers eMudhra ECDSA Key With d=4](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 8.0/10

A blog post recounts how the author nearly recovered an eMudhra ECDSA private key whose scalar was d=4, a value small enough to make key guessing feasible. The writeup focuses on the technical path to that near-recovery and the conditions that produce such weak keys, rather than reporting a completed compromise. It is a niche security-research account with implications for key generation and HTTPS/TLS deployments.

hackernews · hannob · Dec 4, 09:15 · [Discussion](https://news.ycombinator.com/item?id=50758376)

**「Background」** Horizon&\#x27;s October 21, 2026 digest reported that the eMudhra intermediate CA compromise involved eight private keys that were single-byte values—one literally &\#x27;4&\#x27;—which eMudhra attributed in a Mozilla bug report to a flaw in the key-generation script used that day. Horizon&\#x27;s October 23 digest then reported that eMudhra announced it would exit its global SSL/TLS certificate business amid the scrutiny, though the exit was an announced plan rather than a completed shutdown.

**「A size threshold is not enough」** For certificate authorities and anyone validating issued certificates, the case points to a gap in proposed fixes: a draft CA/Browser Forum rule would reject ECDSA private scalars below 256, yet a research writeup argues that threshold still accepts keys that are just as cheap to recover, with the eMudhra keys offered as a counterexample. That shifts the practical burden onto testing the entropy of the generated scalar rather than its bit length, and onto validating keys before issuance rather than assuming a large curve implies a strong key.

**「Community discussion」** Commenters discussed whether a crawler could probe all HTTPS IPs or browsers could distribute brute-force attempts against weak keys, and asked whether Baby Step Giant Step is the right algorithm; others questioned why a private key as low as d=4 would ever be chosen.

<details><summary>References</summary>
<ul>
<li><a href="https://emudhra.we-have-a-problem.com/">2026-10-21 — eMudhra Intermediate CA Compromise: Single-Byte Keys and Revocation Gaps</a></li>
<li><a href="https://emudhra.com/en/press-release/emudhra-to-exit-global-ssl-tls-certificate-business">2026-10-23 — eMudhra exits global SSL/TLS certificate business after CA scrutiny</a></li>
<li><a href="https://ffoerg.de/posts/2026-10-25.shtml">Finding Weak ECDSA Keys: A Lesson from the eMudhra Incident</a></li>
<li><a href="https://ba-cybersecurity.com/research/ecdsa-scalar-rule/">ECDSA small-scalar rule (CA/B Forum draft) — Research — ba ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#ECDSA`, `#weak keys`, `#security research`, `#HTTPS/TLS`

---

<a id="item-tech-news-4"></a>
### [Qwen open-sources Qwen4-35B-A3B, an Apache 2.0 multimodal MoE with 3B active parameters](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 8.0/10

The Qwen team published the weights for Qwen4-35B-A3B on ModelScope and Hugging Face on December 4, releasing them under the Apache 2.0 license so developers can download, deploy, and use them commercially at no cost. The model is natively multimodal, uses a mixture-of-experts architecture, supports a context window of one million tokens, and activates 3 billion parameters per inference. The team says a quantized version can run on a single GPU, but the release note supplies no benchmark results, architecture details, or independent evaluation, so the single-GPU claim remains a vendor statement rather than a measured result.

telegram · zaihuapd · Dec 4, 02:50

**「Background」** Qwen4-35B-A3B uses mixture-of-experts naming: 35B is the model’s total parameter count, while A3B indicates that about 3 billion parameters are active during each inference pass. In an MoE model, a routing step sends each token through only a subset of experts, so the active count can be far below the total and is the more relevant figure for inference cost.

**「Deployment impact」** Developers can download the FP8 weights and serve them today in vLLM or SGLang under Apache 2.0, with a native 1,048,576-token context window and text, image, and video input. Because the model carries 35B total parameters across 256 experts — only about 3B active per token — memory and hardware requirements track the full weight set, so the team&\#x27;s single-GPU claim applies to the quantized build rather than the FP8 checkpoint.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/qwen4-35b-a3b-fp8-open-weights-apache-1m-context-december-2026">Qwen4-35B-A3B-FP8: Open Weights, 1M Context, Apache 2.0 ...</a></li>
<li><a href="https://www.orcarouter.ai/blog/qwen4-35b-a3b-release">Qwen4-35B-A3B: Open Weights, 1M Context, No API Price</a></li>
<li><a href="https://daily.dev/posts/qwen4-35b-a3b-an-apache-2-0-multimodal-moe-with-1m-token-context-rdxomvvmr">Qwen4-35B-A3B: an Apache-2.0 multimodal MoE with...</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#multimodal`, `#open-source`, `#MoE`, `#LLM`

---

<a id="item-tech-news-5"></a>
### [Chrome to stop trusting ECDSA P-256 CAs in March 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google&\#x27;s Chrome security team announced that Chrome plans to stop trusting certificate authorities that use ECDSA P-256 keys on March 15, 2027; sites whose certificate chains depend on such CAs must replace their certificates or users will see a full-screen warning page. On the same day, Mozilla said Firefox will change its key-share configuration to prefer P-384 over P-256 when a hybrid post-quantum key exchange is unavailable, citing NSA advice to migrate to post-quantum cryptography immediately. Both are vendor announcements about future behavior rather than shipped browser changes.

telegram · zaihuapd · Dec 4, 06:27

**「Background」** ECDSA P-256 \(secp256r1\) is an elliptic-curve signature algorithm used in TLS certificate chains, where a certification authority&\#x27;s key signs and anchors site certificates. If a browser stops trusting a CA key that uses P-256, any certificate chain rooted in that key fails validation. Chrome&\#x27;s announcement frames the March 15, 2027, distrust date as part of its push to accelerate post-quantum cryptography across the web.

**「Migration requirement」** Operators of HTTPS sites whose certificate chains depend on an ECDSA P-256 CA must reissue certificates through a CA using another trusted key type before March 15, 2027. Otherwise, Chrome will show visitors a full-screen warning instead of the site.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/">Google Chrome to block ECDSA P-256 CA ... - BleepingComputer</a></li>

</ul>
</details>

**Tags**: `#Chrome`, `#ECDSA P-256`, `#TLS certificates`, `#post-quantum cryptography`, `#Firefox`

---

<a id="item-tech-news-6"></a>
### [Speculation Links AI, NSA, and an Elliptic-Curve Attack](https://an.dywa.ng/ecc.html) ⭐️ 7.0/10

A speculative blog post and Hacker News discussion ask whether an AI system independently rediscovered an elliptic-curve cryptanalytic attack that the NSA may have known about since 2015; the supplied material contains no source text or independent verification of that claim. Commenters focus on a linked remark by elliptic-curve expert Alfred Menezes, who offers the plausible supposition that the NSA might possess an algorithm breaking curves with effort proportional to about 2^\(N/3\), which would put 256-bit curves within reach of wealthy countries while leaving 384-bit curves safe. The thread also debates whether the NSA&\#x27;s &quot;secret&quot; and &quot;top secret&quot; curve requirements are simply one step above public industry recommendations, and whether an LLM could reproduce all known mathematical results. None of this establishes that an AI actually rediscovered an attack.

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**「Background」** Elliptic-curve cryptography&\#x27;s security rests on the assumed hardness of the elliptic-curve discrete logarithm, so a faster classical discrete-log algorithm would affect which curve sizes remain safe. Horizon&\#x27;s Dec. 2 digest reported an LWN article on mathematical findings that challenged RSA and elliptic-curve assumptions, including a possible sub-exponential-time classical discrete-log algorithm from Zhejiang University researchers. Alfred Menezes separately noted that recent NSA statements prioritize removing P-256 and Curve25519 but still allow P-384.

**「Deployment exposure」** Curve25519 and P-256 are defaults in Chrome, Firefox, WireGuard, Signal, and WhatsApp, so if the hypothesized 2^\(N/3\) attack is confirmed, those widely deployed 256-bit systems would have far less security than their nominal 128-bit level. Operators would then need to evaluate a move to larger curves, a migration concern that remains contingent on verification of the claim.

**「Community Discussion」** Commenters disagreed over the inference: one argued the NSA&\#x27;s curve-level choices look like a natural &quot;one step up&quot; security posture rather than evidence of a secret break, while another highlighted Menezes&\#x27;s 2^\(N/3\) supposition and said Bernstein and Lange had already published work along those lines. A separate exchange questioned the blog&\#x27;s claim that, as of November 2026, an LLM could produce all mathematics humans have discovered, distinguishing fields with fully public literature from frontier areas.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/1110270/">2026-12-02 — Recent math findings challenge RSA, elliptic-curve, and lattice assumptions</a></li>
<li><a href="https://www.linkedin.com/posts/alfredmenezes_the-recent-nsa-statements-prioritize-the-share-7534562437266681856-ojvW/">The recent NSA statements prioritize the removal of the ...</a></li>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since 2015 ?</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#elliptic curves`, `#AI`, `#NSA`, `#security research`

---

<a id="item-tech-news-7"></a>
### [CleanYourTV guide targets ads and bloat on Android TV and Google TV](https://cleanyour.tv/) ⭐️ 7.0/10

A Hacker News post surfaces CleanYourTV, a guide/tool for removing ads and preinstalled bloat from Android TV and Google TV devices. It is aimed at owners who want to clean up existing TVs or streaming boxes rather than replace them. The available material does not specify supported device models or Android TV/Google TV versions, and it provides no independent verification of the removal steps.

hackernews · kls0e · Dec 4, 15:44 · [Discussion](https://news.ycombinator.com/item?id=50762368)

**「Background」** Debloating an Android TV or Google TV device generally means using Android Debug Bridge \(ADB\) over the local network to disable or remove preinstalled apps and replace the ad-heavy home screen, without rooting the device. CleanYourTV packages that workflow as a guide and GitHub project, advertising no-root operation, Wi-Fi setup, and a one-line restore path.

**「Impact」** For owners of older Android TV or Google TV hardware, the practical benefit is making a sluggish, ad-heavy device more usable without buying new hardware; commenters report that outcome after disabling unwanted apps. The approach does not restore security updates, and it relies on developer-mode/ADB access rather than a vendor-supported patch.

**「Community discussion」** Commenters describe using Claude and plain ADB commands to disable apps and adjust settings, with one warning that asking an AI agent to set up debloating may trigger refusals or bans even when ADB commands do not. Another thread questions keeping a TV on the network after its security updates stopped in 2023, contrasting it with an Apple TV still receiving current software, while others point to WebOS debloating projects such as webOS Homebrew and Glasshouse.

<details><summary>References</summary>
<ul>
<li><a href="https://cleanyour.tv/">CleanYourTV: remove ads and bloat from Android TV and Google TV</a></li>
<li><a href="https://github.com/Gathin23/cleanyourtv">GitHub - Gathin23/cleanyourtv: Debloat any Android or Google ...</a></li>
<li><a href="https://cleanyourtv.site/">CleanYourTV: Debloat Android TV &amp; Remove TV Ads (Guide)</a></li>

</ul>
</details>

**Tags**: `#Android TV`, `#debloating`, `#privacy`, `#ADB`, `#consumer electronics`

---

<a id="item-tech-news-8"></a>
### [Noema Essay Examines &\#x27;Intellectual Debt&\#x27; From Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

A Noema essay argues that substituting generative AI for human understanding and skill creates “intellectual debt”: lost expertise and future maintenance burdens that someone must eventually absorb. The piece is a conceptual argument, not a measured study, and it frames software upkeep as a central place where that debt may come due. It prompted Hacker News debate over expertise, maintenance, and who—humans or AI agents—will pay.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「Background」** The essay extends the familiar notion of technical debt—shortcuts that make a system easier to ship now but cost more to maintain later—to human understanding. It asks what happens when artifacts that traditionally signaled comprehension, such as a student&\#x27;s essay or an analyst&\#x27;s report, no longer reliably imply that the person behind them understands the work.

**「Impact」** For developers and organizations, the essay’s practical warning is that AI-assisted code can become costly to maintain if the team no longer understands why it works or how to change it; preserving human review and design rationale is the implied safeguard.

**「Community Discussion」** Commenters split on the essay’s premise: one praised it as exceptionally insightful and asked whether AI agents rather than humans will service the resulting technical debt, while another disputed the concern from personal experience, saying AI still requires expert piloting and can accelerate learning new expertise. A third commenter reported that their design taste was eroding with heavier LLM use.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | NOEMA - noemamag.com</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#intellectual-debt`, `#software-maintenance`, `#ai-and-expertise`, `#philosophy-of-ai`

---

<a id="item-tech-news-9"></a>
### [An OS Without Threads: The Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) ⭐️ 7.0/10

A technical blog post examines an operating system design that uses the actor model—independent components communicating by messages—instead of threads. The post is a personal technical write-up, not a product announcement, and the supplied material does not include implementation details, benchmarks, or availability information. Hacker News commenters used the piece to debate the non-blocking claim and to trace earlier queue-based actor-like designs.

hackernews · ingve · Dec 4, 09:34 · [Discussion](https://news.ycombinator.com/item?id=50758542)

**「Background」** The actor model dates to a 1973 paper by Carl Hewitt, Peter Bishop, and Richard Steiger, in which the unit of concurrency is an “actor” rather than a thread. The post’s premise of building an operating system around actors instead of threads builds on that model.

**「Community Discussion」** Commenters pushed back on the non-blocking framing: one argued that simple one-way actor messages are non-blocking but limited, so systems often add RPC-like request/response, while another suggested linear-type ownership transfer to avoid copying. A separate comment traced queue-based actor-like patterns to COBOL programs in the 1970s.

<details><summary>References</summary>
<ul>
<li><a href="https://www.timdbg.com/posts/dbgos-actor-model/">An OS with no threads - The Actor Model // TimDbg</a></li>

</ul>
</details>

**Tags**: `#actor model`, `#operating systems`, `#concurrency`, `#non-blocking I/O`, `#software design`

---

<a id="item-tech-news-10"></a>
### [Report: U.S. Banks Send Hashed SSNs to Reddit and X](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) ⭐️ 7.0/10

A report alleges that U.S. banks send hashed Social Security numbers to advertising platforms including Reddit and X from online forms before the user presses Submit. The discussion notes that the roughly one-billion-value SSN space makes such hashes easy to reverse with a precomputed lookup table, especially if no random salt is used. The item is a research PSA, not an independently confirmed bank disclosure, and the supplied material does not identify the banks involved.

hackernews · DeepLogin · Dec 4, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50759957)

**「Background」** Online bank forms can load third-party advertising scripts that transmit hashed field data to platforms such as Reddit and X before a visitor presses Submit, as MELURNA&\#x27;s report and subsequent coverage describe. The privacy risk turns on hash reversibility: commenters note that if no random salt is used, the roughly one billion possible SSNs can be enumerated into a SHA-256 lookup table in minutes, so a hashed SSN should not be treated as anonymized.

**「Exposure for named banks&\#x27; customers」** The consequence falls concretely on customers of the institutions identified: TechCrunch reported that Northwest Bank, a Pennsylvania lender with more than 150 branches, had until recently been sending email addresses, phone numbers, Social Security numbers and driver&\#x27;s license numbers to Reddit. Because a Social Security number is only nine digits, a hash of one is not a durable safeguard once it leaves the bank, so affected customers should treat those identifiers as disclosed and act accordingly, for example by watching for identity-theft attempts or placing a credit freeze.

**「Community discussion」** One commenter questioned why banks would send the data at all, asking how Reddit or X benefits them more than a Google Analytics cookie and whether the platforms pay for it. Others focused on reversibility, noting that hashing all possible SSNs takes about two minutes on a modern CPU, and on identification, with one comment naming CIT Bank and Northwest Bank as alleged offenders and another asking why the report did not clearly name the banks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/">Bank Forms Sent Hashed Email Addresses, SSNs We Never Submitted</a></li>
<li><a href="https://www.digitaltrends.com/computing/you-havent-even-submitted-your-bank-application-but-reddit-and-x-could-already-have-your-personal-data/">You haven&#x27;t even submitted your bank application, but Reddit ...</a></li>
<li><a href="https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/">US banks are sharing Social Security numbers with... | TechCrunch</a></li>
<li><a href="https://www.ssa.gov/number-card/request-number-first-time">Request Social Security number for the first time | SSA</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#web-tracking`, `#banking`, `#data-leakage`

---

<a id="item-tech-news-11"></a>
### [AWS Expands Annapurna Silicon Lineup With Trainium3SR, Trainium4, Graviton5](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis published a Re:Invent 2026 wrap reporting that AWS has expanded its Annapurna Labs custom silicon lineup to include Trainium3SR, Trainium4 and Graviton5, alongside a low-latency offering called Ergo that the newsletter frames as Amazon entering the low-latency arena. The available item is a headline and one-line summary from SemiAnalysis \(author Myron Xie\) that names the four products but gives no specifications, performance benchmarks, pricing or availability dates. Because the source material contains no technical detail beyond the product names, the concrete capabilities of Trainium3SR, Trainium4, Graviton5 and Ergo — and whether they were announced as plans or shipped as available services at the conference — cannot be confirmed from what is supplied here. Readers should treat the lineup as reported by SemiAnalysis rather than as independently verified product disclosures until AWS documentation or benchmarks are available.

rss · Semianalysis · Dec 4, 04:01

**「Prior Trainium coverage」** AWS&\#x27;s custom silicon program, run through its Annapurna Labs unit, originally centered on inference with Trainium; Horizon&\#x27;s October 24 digest reported SemiAnalysis&\#x27; assessment that native PyTorch support, TorchTitan integration and improved tooling had made Trainium viable for training workloads, though those were the publication&\#x27;s assessments rather than independently measured benchmarks. A November 28 digest then covered SemiAnalysis&\#x27; Trainium3 inference analysis, which claimed better performance TCO than Nvidia&\#x27;s GB300 but did not supply the measurements, workload configurations or pricing assumptions needed to verify the comparison. The Re:Invent 2026 wrap extends that same line of coverage to a wider Annapurna roadmap, adding Trainium3SR, a next-generation Trainium4, Graviton5 and a low-latency offering the source calls Ergo.

**「What the roadmap means for AWS AI workloads」** For teams serving models on AWS, the SRAM-based Trainium3SR companion chip is claimed to lift Amazon&\#x27;s Ergo model to up to 2,200 output tokens per second — nearly 5x its standard speed — so capacity planning should treat Trainium3 plus the decode chip as a paired configuration rather than a drop-in replacement. Trainium4&\#x27;s claimed 10x compute over Trainium3 is only a preview for the second half of 2027, leaving Trainium3/3SR, Nitro v7, and the six new Graviton5 instances as the near-term options for workloads that need the gain sooner.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/amazons-trainium-takes-a-strike-at">2026-10-24 — Amazon Trainium Takes on GPU Training With Native PyTorch Support</a></li>
<li><a href="https://newsletter.semianalysis.com/p/trainium3-inferencex">2026-11-28 — SemiAnalysis Analyzes Trainium3 Inference, Claims Better TCO Than GB300</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip">Amazon’s Trainium3SR, Trainium4, Graviton5, and Nitro v7 ...</a></li>
<li><a href="https://ds.gtgroup.dev/blog/aws-unveils-trainium3sr-sram-inference-chip-trainium4-graviton5-december-2026">AWS re:Invent 2026: Trainium3SR (2,200 Tok/s), 10x Trainium4 ...</a></li>

</ul>
</details>

**Tags**: `#AWS`, `#custom silicon`, `#AI accelerators`, `#cloud infrastructure`, `#semiconductors`

---

<a id="item-tech-news-12"></a>
### [Claude reportedly still falls for known jailbreak exploits](https://spectrum.ieee.org/anthropic-ipo-security) ⭐️ 6.0/10

An IEEE Spectrum discussion says Anthropic&\#x27;s Claude remains susceptible to previously known jailbreak exploits, keeping focus on whether refusal training can reliably prevent misuse. The available item gives no exploit names, Claude model versions, or measured success rates, so the extent of the vulnerability is reported but not quantified.

hackernews · speckx · Dec 4, 18:03 · [Discussion](https://news.ycombinator.com/item?id=50764475)

**「Background」** Jailbreaks are prompts crafted to get a model to produce content its refusal training is meant to block, and Anthropic describes Claude as trained with Constitutional AI to be “safe, accurate, and secure.” Horizon&\#x27;s October 13 digest reported that Anthropic had announced significant progress reducing the effectiveness of distillation attacks against Claude—a model-extraction attack, not the prompt-level bypasses at issue here.

**「Impact」** For teams deploying Claude, the reported persistence of known jailbreaks means model-level refusal training should not be treated as a sufficient security boundary; deployments that depend on the model to block misuse may need external filtering or approval controls.

**「Community discussion」** Commenters broadly doubt that refusal training can ever fully prevent jailbreaks: one argues that open-weight uncensored models make the information accessible anyway, while others propose external session filters or approval gates instead of relying on the model. A separate commenter reports the opposite failure mode, saying Claude refuses mundane negotiation-brainstorming tasks on ethical grounds.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/AnthropicAI/status/2109795898909950247">2026-10-13 — Anthropic announces progress against distillation attacks on Claude</a></li>
<li><a href="https://claude.com/">Claude by Anthropic | The AI for problem solvers</a></li>

</ul>
</details>

**Tags**: `#LLM security`, `#jailbreaking`, `#AI safety`, `#Anthropic`, `#model alignment`

---

<a id="item-tech-news-13"></a>
### [Got PQC? Offers a Post-Quantum Readiness Checker for Websites](https://www.gotpqc.com/) ⭐️ 6.0/10

Got PQC? is a website tool for checking whether a site is ready for post-quantum cryptography, posted to Hacker News. The item provides no implementation details, supported algorithms, or test methodology, so the checker&\#x27;s coverage and accuracy cannot be assessed from the supplied material. Discussion frames it around broader PQC migration and concerns that the immediate problem may be ECC-specific rather than a quantum-computing breakthrough.

hackernews · owenthejumper · Dec 4, 11:50 · [Discussion](https://news.ycombinator.com/item?id=50759568)

**「PQC migration context」** Got PQC? is a web-facing readiness checker, so its context is the move from classical public-key cryptography to algorithms intended to resist quantum attacks. Horizon&\#x27;s December 3 digest reported that the NSA was advising organizations to begin migrating to post-quantum cryptography immediately, but the supplied guidance did not specify a deadline or algorithm requirements and did not claim that current RSA/ECDSA deployments were already broken.

**「Existing checks」** For web operators, basic PQC readiness checks do not require a dedicated service: commenters note that Qualys SSL Labs&\#x27; server test and Firefox&\#x27;s Developer Tools Network &gt; Security panel already report whether a connection uses post-quantum key exchange, so a separate checker is optional for routine audits.

**「Community Discussion」** Commenters debated the urgency and framing: mosura argued that web operators have it easier than IoT deployments, where tiny CPUs and hardware accelerators may become obsolete, and suggested very frequent ECC key rotation; sanderjd cautioned that unless there is a quantum-computing breakthrough, the current push may confuse a narrower ECC-specific problem with PQC migration. Others noted existing checks in Qualys SSL Labs and Firefox&\#x27;s developer tools, plus a separate checker site posted by \_ache\_.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">2026-12-03 — NSA urges immediate migration to post-quantum cryptography</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#TLS`, `#web security`, `#developer tools`, `#quantum-safe migration`

---

<a id="item-tech-news-14"></a>
### [Tarides Introduces Wax, a Friendlier Syntax for WebAssembly Text](https://tarides.com/blog/2026-11-26-wax/) ⭐️ 6.0/10

Tarides has published a blog post introducing Wax, a user-friendly alternative syntax for WebAssembly&\#x27;s text format \(WAT\). The post frames Wax as a more readable way to write Wasm text and raises the possibility of bidirectional transpilation, but the supplied material gives no version, release date, or implementation-status details. It should therefore be read as a design presentation, not evidence of a shipped or widely adopted replacement for WAT.

hackernews · theanonymousone · Dec 4, 15:12 · [Discussion](https://news.ycombinator.com/item?id=50761885)

**「Why WebAssembly text syntax matters」** WebAssembly modules are distributed in a binary format, but the specification also defines a parallel text format, WAT, which tooling converts into that binary — WABT&\#x27;s wat2wasm demo is a common example of such a text-to-binary conversion. In practice WAT is an assembly-like intermediate representation that compilers emit rather than something developers hand-author, and its parenthesis-based s-expression notation is the layer Wax proposes to replace with a more conventional syntax.

**「Impact」** Developers who read or write WAT can assess whether Wax&\#x27;s more familiar syntax lowers the cost of inspecting Wasm, but the absence of compatibility and tooling details means teams should not assume it can replace existing WAT workflows yet.

**「Community Discussion」** Commenters debated whether Wax offers much over high-level languages that already target Wasm: gavinray called it essentially Rust compiled to Wasm and argued WAT is an IR not meant for human authorship, while pcwalton compared the approach to GCC&\#x27;s GIMPLE and saw value in an IR that resembles a high-level language. pyrolistical asked whether Wax could transpile back to Zig, and julesrms welcomed an alternative to WAT&\#x27;s parenthesis-heavy syntax.

<details><summary>References</summary>
<ul>
<li><a href="https://webassembly.github.io/wabt/demo/wat2wasm/">wat 2wasm demo</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#WAT`, `#compiler tooling`, `#language design`, `#developer tooling`

---

<a id="item-tech-news-15"></a>
### [Pen-Plotting Bitcoin’s secp256k1 Elliptic Curve](https://harmonique.one/posts/i-pen-plotted-secp256k1-bitcoin-s-elliptic-curve) ⭐️ 6.0/10

futurecat’s blog post “I pen plotted secp256k1” presents pen-plotter renderings of secp256k1, the elliptic curve used in Bitcoin. The Hacker News submission prompted discussion of the mathematics behind the images, the visualization choices, and common misconceptions about elliptic-curve cryptography.

hackernews · futurecat · Dec 4, 16:47 · [Discussion](https://news.ycombinator.com/item?id=50763308)

**「Background」** secp256k1 is the standardized elliptic curve Bitcoin uses for public-key signatures; it is a Koblitz curve with simple, transparent constants. Because the curve is defined over a finite field, a pen plot is necessarily a visualization of an analogous real-valued form or selected points, not a literal rendering of the entire cryptographic curve.

**「Community Discussion」** Commenters welcomed the plots; one noted that a print version is available, and another described making sterling-silver pins from related elliptic-curve art. The main technical correction came from tptacek, who argued that Dual EC is a random-number generator keyed with a public key rather than a “backdoored curve,” that no known backdoored curves exist, and that curve backdoors are not why Bitcoin uses secp256k1.

<details><summary>References</summary>
<ul>
<li><a href="https://gizmodo.com/cloudflare-ceo-sparks-massive-crypto-sell-off-with-encryption-warning-2000848670">Cloudflare CEO&#x27;s Encryption Warning Sparks Bitcoin Crash</a></li>

</ul>
</details>

**Tags**: `#elliptic curves`, `#cryptography`, `#Bitcoin`, `#data visualization`, `#pen plotting`

---

<a id="item-tech-news-16"></a>
### [Datasette Lite demo runs Datasette in-browser via WebAssembly](https://simonwillison.net/2026/Dec/4/datasette-lite/) ⭐️ 6.0/10

Simon Willison published a video introduction to Datasette Lite \(lite.datasette.io\), which runs the server-side Datasette Python web application entirely in the browser using WebAssembly and Pyodide. The post is an explainer of an existing tool rather than a new release, demonstrated with data from the 2019 Squirrel Census loaded from a remote CSV. The linked demo also installs the datasette-maplibre plugin and applies facets on fur color and eating behavior, showing that plugins and query features work client-side. Full documentation of the tool&\#x27;s supported options is in the datasette-lite README on GitHub.

rss · Simon Willison · Dec 4, 23:34

**「What Datasette Lite Is」** Datasette is a Python web application for publishing and exploring SQLite databases, and Datasette Lite runs that same application entirely in the browser through WebAssembly and Pyodide, at lite.datasette.io. Horizon&\#x27;s November 18 digest reported that Datasette Lite had been rewritten to run the full Datasette application in-browser using service workers instead of the earlier innerHTML injection, with URLs able to load databases, CSVs, JSON, or SQL scripts and pull specific Datasette, SQLite, or plugin versions from PyPI and GitHub. This Advent Day 4 entry is a video introduction and squirrel-census demo of that existing capability rather than a new release.

**「Why it matters」** Because the database work happens in the browser, a Datasette instance can be shared as a URL that loads a CSV plus optional plugins, with no server to deploy or maintain. The squirrel demo illustrates the pattern: a \`csv=\` parameter points at a hosted file and \`install=datasette-maplibre\` adds mapping, so readers can explore data directly from a link.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/17/datasette-lite/">2026-11-18 — Datasette Lite rewritten with service workers to run full Datasette in-browser</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#WebAssembly`, `#Pyodide`, `#open source`, `#data exploration`

---

<a id="item-tech-news-17"></a>
### [Semianalysis Teaser: Jensen Huang, GPU Smuggling, and New Export Rules](https://newsletter.semianalysis.com/p/no-red-flags-jensen-is-back-but-things) ⭐️ 6.0/10

A Semianalysis newsletter teaser says the issue covers Nvidia CEO Jensen Huang facing Washington scrutiny over GPU export controls, describes GPU smuggling as &quot;undeniable,&quot; and examines the implications of a BIS interim final rule. It also flags forthcoming legislation identified as RASA and MATCH, along with China&\#x27;s response and future predictions. The supplied item contains only the teaser, so the specific enforcement evidence, legislative provisions, and conclusions of the full analysis cannot be assessed or verified from the available text.

rss · Semianalysis · Dec 4, 22:19

**「Earlier U.S. enforcement moves」** The newsletter teaser’s references to GPU smuggling and the BIS interim final rule follow recent U.S. enforcement activity. Horizon’s Nov. 12 digest reported that Commerce was finalizing a rule to bar Chinese AI firms from remotely using advanced U.S. chips through overseas data centers and to extend controls to Malaysia, Singapore, and Thailand, while Horizon’s Nov. 30 digest reported four federal cases tracing $974 million in Nvidia hardware to China. The BIS interim final rule itself restricted remote access to advanced U.S. AI chips, and RASA—one of the measures the teaser names—would give BIS express authority to control such remote access.

**「Compliance now follows the compute, not the crate」** Enforcement attention has moved beyond physical shipments: the NYT reported that export controls were bypassed through smuggling or by giving Chinese companies remote access to Nvidia chips housed in data centers in countries not covered by the restrictions, such as those built by Megaspeed. That shifts the practical burden onto operators of offshore GPU capacity to document where compute is actually accessed, not just where hardware is delivered — a question Jensen Huang faced directly in Senate testimony on AI chip export controls on December 3, ahead of the additional legislation the newsletter flags.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theinformation.com/articles/commerce-department-finalizing-long-awaited-ai-remote-access-rule">2026-11-12 — US Readies Rule Barring Remote AI Chip Access for Chinese Firms</a></li>
<li><a href="https://ailately.com/articles/chip-smuggling-route-to-china">2026-11-30 — Four U.S. Cases Reportedly Trace $974M in Nvidia Hardware to China</a></li>
<li><a href="https://www.ashurstperkinscoie.com/en/insights/bis-issues-interim-final-rule-restricting-remote-access-to-advanced-us-ai-chips/">BIS issues Interim Final Rule restricting remote access to advanced...</a></li>
<li><a href="https://www.nytimes.com/2026/12/03/us/politics/nvidia-china-ai-huang.html">How the Nvidia Spy Scandal Revealed the A . I . Arms Race of Our Time</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/nvidia-ceo-jensen-huang-testimony-live-updates.html">Nvidia CEO Jensen Huang Senate testimony recap</a></li>

</ul>
</details>

**Tags**: `#GPU export controls`, `#AI hardware`, `#semiconductor policy`, `#China tech policy`

---

<a id="item-tech-news-18"></a>
### [dma-buf patch series moves away from scatterlists](https://lwn.net/Articles/1111121/) ⭐️ 6.0/10

Alistair Popple has posted a Linux kernel patch series that begins moving the dma-buf subsystem away from scatterlists, the long-standing structures used to describe DMA transfers in both CPU and device address spaces. The series is intended to have applicability beyond dma-buf, according to the LWN report. It is an incremental infrastructure change, not a merged feature or a completed removal; the source gives no timeline or replacement API details.

rss · LWN.net · Dec 4, 14:51

**「Background」** A scatterlist is one of the kernel&\#x27;s oldest DMA abstractions: it describes an I/O transfer in the address spaces seen by both the CPU and the device, allowing drivers to hand a set of memory ranges to hardware for direct memory access. The dma-buf subsystem, which lets drivers and devices share buffers, has continued to build on scatterlists even as other parts of the kernel have been migrating away from them.

**「Impact」** Developers maintaining dma-buf and related drivers should track the proposal because it would change how DMA transfers are described, but existing scatterlist-based code remains the upstream behavior until the patches are accepted.

**Tags**: `#Linux kernel`, `#DMA`, `#dma-buf`, `#scatterlist`, `#memory management`

---

<a id="item-tech-news-19"></a>
### [VAE Rhythm Uses 3D VAE Decoding Rhythm to Boost AI-Video Detectors](http://weixin.sogou.com/weixin?type=2&amp;query=%E6%96%B0%E6%99%BA%E5%85%83+%E7%94%A8%E8%A7%A3%E7%A0%81%E8%8A%82%E5%BE%8B%E8%AF%86%E5%88%ABAI%E7%94%9F%E6%88%90%E8%A7%86%E9%A2%91%EF%BC%9A19%E4%B8%AA%E6%A3%80%E6%B5%8B%E5%99%A8%E5%85%A8%E9%83%A8%E6%B6%A8%E7%82%B9%EF%BC%8C%E5%B9%B3%E5%9D%8710%25) ⭐️ 6.0/10

A team from the National University of Singapore&\#x27;s Show Lab has proposed VAE Rhythm, a detection approach that targets a structural artifact of the video generation pipeline rather than visible image flaws: most latent video generators end by decoding latents into pixels through a 3D causal VAE, which compresses and decodes frames in fixed temporal groups — usually 4 frames, or 8 for models such as LTX — so reconstruction quality fluctuates periodically across group positions, whereas real camera footage has no such group boundaries. The method measures this rhythm zero-shot via a &quot;phase scan&quot; without training against a specific generator, and is used three ways: as a training-free detection score, as a plug-in module for existing detectors, and as a data engine that synthesizes paired training examples for the team&\#x27;s dual-path detector, CaDet. The reported evaluation covers 31 generators and 39 variants, the AIGVDBench and DF26 benchmarks, and three 2026 closed-source models, with the headline claim that 19 detectors all improved by roughly 10% on average. Code, model weights and an online demo have been released, but the gains are the authors&\#x27; own reported results and have not been independently verified here.

rss · 新智元 · Dec 4, 05:47

**「Background」** Latent video generators typically end by decoding their latents through a 3D causal VAE, which groups consecutive frames in time rather than reconstructing each frame independently; the report notes common group sizes of four frames, with LTX using eight. That grouping makes reconstruction fidelity rise and fall periodically with a frame&\#x27;s position in the group, a trace the Show Lab project page and paper call VAE Rhythm and read with a training-free phase scan. The approach shifts away from earlier detectors that relied on visible appearance artifacts, which newer generators increasingly suppress.

**「Impact」** For detection researchers and platform operators, the practical consequence is that VAE Rhythm can be attached to an existing detector as a plug-and-play module rather than requiring a new model trained against each generator. The authors have released code, CaDet weights, and an online demo, so teams can test it against their own pipelines. The compatibility caveat is that the cue depends on the decoder&\#x27;s temporal grouping — typically 4 frames per group, 8 for LTX — so a deployment has to recover that period with the phase scan; the absolute size of reconstruction error is not a reliable discriminator on its own, since the authors report it falls below random guessing on DF26. The evaluation spans 39 variants across 31 generators plus the public AIGVDBench and DF26 benchmarks, which are the same public test sets used to compare commercial detectors.

<details><summary>References</summary>
<ul>
<li><a href="https://showlab.github.io/vae-rhythm/">VAE Rhythm : Temporal Decoding Traces for AI - Generated Video ...</a></li>
<li><a href="https://huggingface.co/papers/2611.21114">Paper page - VAE Rhythm : Temporal Decoding Traces for...</a></li>
<li><a href="https://paperswithcode.co/paper/2611.21114">VAE Rhythm : Temporal Decoding Traces for AI - Generated Video ...</a></li>
<li><a href="https://arxiv.org/pdf/2601.11035">Your One-Stop Solution for AI - Generated Video Detection</a></li>
<li><a href="https://github.com/LongMa-2025/AIGVDBench">GitHub - LongMa-2025/ AIGVDBench · GitHub</a></li>

</ul>
</details>

**Tags**: `#AI-generated video detection`, `#video forensics`, `#deepfake detection`, `#decoding rhythms`, `#detector evaluation`

---

<a id="item-tech-news-20"></a>
### [Musk: Tesla FSD China approval hoped for this month; paid users top 1.7M](https://eletric-vehicles.com/tesla/musk-says-fsd-approval-in-europe-and-china-coming-hopefully-this-month/?hl=zh-CN) ⭐️ 6.0/10

Tesla CEO Elon Musk said at the company’s Austin annual shareholder meeting on Dec. 3 that he hopes FSD \(Supervised\) will receive Chinese regulatory approval this month, while EU-wide approval is also progressing. Musk said global paid FSD users have surpassed 1.7 million. Tesla has run a controlled pilot of FSD Supervised in China this year for HW4 vehicles, but it has not yet received full formal market access, and Musk did not specify the scope or timetable of any Chinese approval.

telegram · zaihuapd · Dec 4, 02:24

**「Background」** Horizon&\#x27;s November 3 digest reported that Tesla&\#x27;s China app had added a localized FSD statistics page, but the features were not yet fully open, displayed mileage was 0 km, and Tesla had not confirmed a launch date. That earlier state explains why the current report frames China approval as a pending regulatory step rather than an already available feature.

**「Impact」** Tesla owners in China with HW4 vehicles still face a gap between the controlled pilot and full FSD access; Musk’s statement is a forward-looking hope, not a regulatory approval, and he did not disclose the approval’s scope or timetable.

<details><summary>References</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/gW4mi-7y6vEN88L4wSiW6A">2026-11-03 — Tesla China App Adds Localized FSD Statistics Page</a></li>

</ul>
</details>

**Tags**: `#Tesla FSD`, `#autonomous driving`, `#regulatory approval`, `#China`, `#Europe`

---

<a id="item-tech-news-21"></a>
### [Anthropic opens public beta of Terraform provider for Claude agents](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 6.0/10

Anthropic&\#x27;s Terraform provider is now in public beta, letting developers create and manage Claude hosted agents, workspaces, and members from a single configuration file, with \`anthropics/anthropic\` set as the provider. Those configurations can be version-controlled alongside other infrastructure, and changes can be previewed and reviewed before they take effect. In the demo, one command created a workspace, a member, and an agent. The announcement did not include benchmarks, architecture details, or stated limitations.

telegram · zaihuapd · Dec 4, 04:35

**「Background: Terraform and declarative management」** Terraform is HashiCorp&\#x27;s infrastructure-as-code tool: teams describe resources in configuration files, keep those files in version control, and preview a plan of pending changes before applying them. Anthropic&\#x27;s provider, referenced in configuration as \`anthropics/anthropic\`, extends that same plan-and-apply workflow to Claude hosted agents, workspaces, and members, so they can be declared in the same configuration as other infrastructure rather than set up separately.

**「Impact」** Teams already using Terraform can put Claude agent, workspace, and membership provisioning into the same plan-and-review pipelines as their other infrastructure, so access changes go through the existing approval workflow rather than a separate console process. Because the provider is labeled public beta, it is not yet a general-availability interface, and users must configure \`anthropics/anthropic\` as the provider before adopting it.

**Tags**: `#Terraform`, `#Anthropic`, `#infrastructure-as-code`, `#Claude`, `#AI agents`

---

<a id="item-tech-news-22"></a>
### [Meta weighs smartphone-like device centered on Muse AI assistant](https://www.sohu.com/a/1110123317_313745) ⭐️ 6.0/10

Meta CTO Andrew Bosworth said on December 3 that the company is considering a larger-screen, smartphone-like device and restarting previously shelved hardware projects, with its Muse AI assistant at the center of the product strategy. Bosworth said Meta plans to build an ecosystem around Muse spanning smart glasses, smartwatches, handheld devices, and home devices. The smartwatch had been shelved because it lacked sufficient differentiation; Meta now says Muse gives it a new positioning. No product specifications, launch timing, or confirmed roadmap were provided.

telegram · zaihuapd · Dec 4, 09:03

**「Background」** Meta&\#x27;s Muse is the AI assistant the company now intends to make the common layer across its device lineup. Horizon&\#x27;s November 21 digest, citing Reuters reporting on internal Meta posts, reported that employees said Muse was mixing conversations between accounts and surfacing other people&\#x27;s private data, an issue raised before any expanded Muse-centered hardware family had been announced.

**「Multi-device dependency」** Meta&\#x27;s existing Muse rollout already puts the assistant on AI glasses, and its Connect 2026 messaging presents Muse as working across devices rather than only on a phone or desktop. That means the practical value of the proposed phone-like device would depend on how well Meta connects inputs across glasses, watch, handheld, and home devices—cameras for visual context, microphones for audio, and the Neural Band for controls—so users would face a multi-device experience rather than a single-screen app model. No compatibility details or timeline for the phone-like device have been announced.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/19/metas-ai-agent-muse-is-mixing-up-conversations-and-exposing-private-data-report-says/">2026-11-21 — Meta&#x27;s Muse AI assistant reportedly mixed chats across accounts</a></li>
<li><a href="https://www.meta.com/blog/meta-connect-2026-everything-we-announced/">Everything We Announced at Meta Connect 2026</a></li>
<li><a href="https://www.business-standard.com/technology/tech-news/meta-new-ai-glasses-hardware-muse-ai-agent-ecosystem-smartphone-126092400765_1.html">Beyond phones: How Meta is building a hardware ecosystem ...</a></li>

</ul>
</details>

**Tags**: `#Meta`, `#AI assistant`, `#consumer hardware`, `#wearables`, `#tech industry`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 5.0/10

LMCache published nightly ROCm 7.2 wheels for AMD Instinct GPUs, built from \`dev\` and ABI-matched to the upstream vLLM ROCm container for installation inside it.

github · github-actions\[bot\] · Dec 4, 10:36

**「Problem Solved」** Deploying LMCache on AMD Instinct inside vLLM ROCm containers requires wheels compatible with specific GPU targets and the container’s torch/Python ABI. These prebuilt, ABI-matched packages reduce the need for source builds or dependency adjustments.

**「Ecosystem context」** This is a nightly packaging/build release, not a core LMCache code update: it publishes ROCm 7.2 wheels built from \`dev\` for gfx942 and gfx950, ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\), so LMCache can be installed into that container. Its significance is platform reach: it makes AMD Instinct deployment of LMCache&\#x27;s KV-cache layer follow the upstream vLLM ROCm container path.

That fits an emerging AMD stack where KV cache is treated as a serving bottleneck. AMD&\#x27;s ROCm Infinity Context describes LMCache as the KV-management component alongside vLLM serving and NIXL transfer \[tool-1-3\], while a July 2026 AMD/TensorMesh workshop frames tiered KV-cache management as a way to improve throughput, reduce TTFT through reuse/offload, and support distributed inference on Instinct GPUs \[tool-1-2\]. Earlier ROCm/vLLM optimization work already covered FP8 KV cache and GEMM tuning on Instinct \[tool-1-1\]. The source itself adds no benchmark or feature detail beyond build/install metadata, so its impact should be read as improved ROCm packaging and compatibility, not a performance claim.

<details><summary>References</summary>
<ul>
<li><a href="https://rocm.blogs.amd.com/artificial-intelligence/vllm-optimize/README.html">Enhancing vLLM Inference on AMD GPUs — ROCm Blogs</a></li>
<li><a href="https://www.amd.com/en/corporate/events/advancing-ai/sessions-catalog/efficient-llm-serving-at-scale-with-unified-caching.html">Efficient LLM Serving at Scale with Unified Caching (vLLM ...</a></li>
<li><a href="https://rocm.blogs.amd.com/software-tools-optimization/amd-infinity-context/README.html">Introducing ROCm™ AMD Infinity Context: A Purpose-Built KV ...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#vLLM`, `#KV cache`, `#AMD Instinct`, `#nightly build`, `#wheels`

---

<a id="item-ai-projects-2"></a>
### [LMCache Ships Nightly RBLN NPU Wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

LMCache published a nightly wheel \(\`0.5.10.dev36+rbln\`\) built from \`dev\` against torch-rbln 0.12.0 on CPU-only torch 2.13.0. It packages LMCache&\#x27;s KV-cache layer for Rebellions RBLN NPUs, extending platform coverage beyond the project&\#x27;s existing hardware targets.

github · github-actions\[bot\] · Dec 4, 10:31

**「Problem Solved」** Running LMCache on RBLN NPUs previously meant building from source against a matching torch-rbln toolchain — slow and error-prone. This wheel gives a \`pip install\` path pinned to torch-rbln 0.12.0. The vendor stack \(torch-rbln, rebel-compiler, RBLN driver\) is intentionally left host-owned rather than bundled, avoiding large, version-locked artifacts and letting users keep their existing driver/compiler installation. Note this is a nightly build, not a stable release, so API and compatibility stability are not guaranteed.

**「Background and impact」** LMCache’s documentation describes it as a KV-cache management layer for LLM inference that makes KV cache persistent and reusable across serving engines, reducing time-to-first-token and improving throughput, especially for long-context workloads \(tool-1-2\). This \`nightly-rbln\` artifact extends that stack to Rebellions RBLN NPUs as a nightly wheel built from \`dev\` against torch-rbln 0.12.0 \(torch 2.13.0+cpu\), published as \`lmcache==0.5.10.dev36+rbln\`. torch-rbln is the PyTorch extension that exposes RBLN NPUs through familiar \`rbln\` tensors and \`torch.compile\`, with execution coordinated by the RBLN compiler and runtime \(tool-2-1, tool-2-2\). The wheel does not bundle torch-rbln, rebel-compiler, or the RBLN driver, so it must be installed into an environment that already provides those host dependencies. In ecosystem terms, this is platform-expansion packaging rather than a core architectural or performance change: it broadens where LMCache’s KV-cache layer can run while leaving the vendor toolchain and driver lifecycle with the host environment.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch-rbln · PyPI</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#nightly build`, `#packaging`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law easing permits for power infrastructure](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

President Trump signed the bipartisan American Affordability and Jobs Act, which shortens environmental review and permitting for power plants, transmission grids and pipelines, in principle bars later government intervention in approved projects, and requires data-center operators to bear all transmission costs. Trump said the law would let the US catch up with China, while environmental groups called it the biggest rollback of environmental protection in 60 years.

telegram · zaihuapd · Dec 4, 01:20

**「Background」** The law is the latest in a years-long congressional push to overhaul federal permitting; the most recent prior attempt, the 2024 Energy Permitting Reform Act, would have gone further on both clean energy and fossil fuels, according to a policy analysis.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noahpinion.blog/p/its-now-or-never-for-permitting-reform">It’s now or never for permitting reform in Congress</a></li>

</ul>
</details>

**Tags**: `#US energy policy`, `#permitting reform`, `#electricity infrastructure`, `#data centers`, `#environmental regulation`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [Anthropic Shares Kaplan&\#x27;s Pretraining Loss Trend and Loss-as-Metric Tradeoffs](https://x.com/AnthropicAI/status/2128932614069444731) ⭐️ 8.0/10

Anthropic&\#x27;s official account posted that OpenAI&\#x27;s @merettm had recently shared OpenAI&\#x27;s pretraining loss trend, and that Anthropic Chief Science Officer Jared Kaplan is now sharing Anthropic&\#x27;s. The post links to Kaplan&\#x27;s discussion of the advantages and drawbacks of using loss as a measure for pacing frontier-model development.

The accompanying commentary compares the two labs&\#x27; curves. It argues that base-model progress slowed at both during the 2024–25 RL era: OpenAI&\#x27;s pretraining loss was described as nearly flat from 2023 to 2025, while Anthropic saw a plateau across Sonnet 3.5, 3.6, and 3.7—the first Anthropic model with extended thinking. The commentary says Anthropic nonetheless continued lowering loss from Claude 3 Opus through 3.5 Sonnet to Opus 4 and Opus 4.5, consistent with Kaplan&\#x27;s pretraining emphasis.

Looking toward 2026, the commentary suggests both labs&\#x27; pretraining is recovering strongly, with nearly simultaneous inflection points, and that OpenAI&\#x27;s steeper-looking curve partly reflects its longer prior stagnation. These are interpretive observations in the post; the provided excerpt does not include the underlying loss values, training methodology, or full Kaplan text.

twitter · Anthropic · Dec 4, 19:21

**「Background」** The post is part of an ongoing exchange between Anthropic and OpenAI over how to measure and pace frontier-model progress. OpenAI chief scientist Jakub Pachocki recently published OpenAI&\#x27;s pretraining loss trend going back to GPT-3.5 and proposed that labs could adopt &quot;common limits&quot; based on loss and other measurements, committing not to cross them \(tool-2-1\). Anthropic co-founder and Chief Science Officer Jared Kaplan responded with Anthropic&\#x27;s own loss trend and a discussion of loss as a frontier-pacing metric; coverage of the post says Kaplan argued pretraining loss alone is insufficient, in part because it is blind to reinforcement-learning gains, and that pacing should rely on multiple capability and safety metrics \(tool-2-3, tool-2-2\).

The thread accompanying the Anthropic post reads the two curves as showing a 2024–25 slowdown in base-model progress during the RL era—OpenAI&\#x27;s base nearly flat from 2023 to 2025 and an Anthropic plateau across Sonnet 3.5–3.7—followed by a strong 2026 recovery in pretraining at both labs, with OpenAI&\#x27;s curve appearing steeper because its base had stalled longer. That curve reading is the source&\#x27;s commentary, not an independent benchmark. The exchange also sits alongside Anthropic&\#x27;s broader frontier-pacing proposals: CEO Dario Amodei has said newly trained frontier models will not be used for successor research during their first 14 days, and next-generation pretraining was delayed from November to January to strengthen safety protections \(tool-1-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">2026-12-01 — Anthropic Sets 14-Day Frontier-Model Limit and Delays Pretraining</a></li>
<li><a href="https://www.anthropic.com/research/measuring-capabilities-pacing-frontier">Measuring model capabilities for pacing the frontier \ Anthropic</a></li>
<li><a href="https://cryptobriefing.com/anthropic-pretraining-loss-curve-ai-pacing/">Anthropic shares pretraining loss curve, argues one metric ...</a></li>
<li><a href="https://aiweekly.co/alerts/anthropic-pushes-back-on-openais-loss-based-pacing-metric">Anthropic pushes back on OpenAI&#x27;s loss-based pacing metric</a></li>

</ul>
</details>

**Tags**: `#AI`, `#pretraining`, `#scaling laws`, `#model evaluation`, `#Anthropic`, `#OpenAI`

---

<a id="item-twitter-news-2"></a>
### [Lenny Rachitsky Highlights Atlassian’s Contrary Junior-Hiring Stance](https://x.com/lennysan/status/2128904252085137545) ⭐️ 6.0/10

Lenny Rachitsky posted that while the common AI-era argument says companies no longer need to hire junior employees, Atlassian is reportedly doing the opposite. The tweet includes a link but does not provide supporting details or evidence in the post itself. The item is framed as a counterpoint to a widespread AI hiring narrative, using Atlassian as a specific example.

twitter · Lenny Rachitsky · Dec 4, 17:28

**「Background」** Lenny Rachitsky’s post contrasts a common claim—that AI removes the need to hire junior employees—with Atlassian, which he says is “doing the opposite.” The post itself does not specify which roles Atlassian is hiring for, how many people, or what the linked material shows, so the claim should be treated as Rachitsky’s characterization rather than a detailed hiring report.

Atlassian’s careers site describes an Early Careers program with summer internships and a graduate program for students and recent graduates, and its engineering pages describe work on enterprise AI. Those pages provide context that Atlassian recruits early-career talent and invests in AI, but they do not independently verify the specific hiring claim in the post.

The post lands in a broader debate over AI’s effect on entry-level technical work. A Business Today report dated Oct. 19, 2026, said Anthropic reported junior technical hiring falling from 27% to 9%, illustrating the narrative Rachitsky is pushing against. Separately, an earlier post by Rachitsky archived on Nov. 25, 2026, relayed an anecdote that Atlassian tested teams without product managers or designers, where everyone acted as an “AI builder”; the teams reportedly moved faster at first but within about a month returned to their old jobs. That archive is a digest summary, not independent verification.

Community discussion: No community comments were available with the item.

<details><summary>References</summary>
<ul>
<li><a href="https://www.atlassian.com/company/careers/earlycareers">Atlassian Internships: Students and New Grads | Atlassian</a></li>
<li><a href="https://www.atlassian.com/company/careers/engineering/ai">AI and Machine Learning at Atlassian | Atlassian</a></li>
<li><a href="https://www.businesstoday.in/technology/news/story/is-ai-squeezing-entry-level-tech-jobs-anthropics-junior-technical-hiring-drops-from-27-to-9-562411-2026-10-19">Is AI squeezing entry level tech jobs? Anthropic’s junior ...</a></li>
<li><a href="https://x.com/lennysan/status/2125350795411685880">2026-11-25 — Atlassian’s AI-only team experiment reportedly reverted to old roles</a></li>

</ul>
</details>

**Tags**: `#AI`, `#hiring`, `#junior talent`, `#Atlassian`, `#industry opinion`

---