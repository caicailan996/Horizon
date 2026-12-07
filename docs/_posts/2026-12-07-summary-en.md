---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 60 items, 12 important content pieces were selected

---

**Technology News**
1. [Tencent reports 65 of 140 math problems solved by open-source Hy4, HyProver](#item-tech-news-1) ⭐️ 8.0/10
2. [Datasette Apps plugin builds sandboxed HTML+JS dashboards inside Datasette](#item-tech-news-2) ⭐️ 6.5/10
3. [ecdlp.live demo ranks elliptic-curve discrete-log attacks on model curves](#item-tech-news-3) ⭐️ 6.0/10
4. [Gist Catalogs UI Anti-Patterns in LLM-Generated Interfaces](#item-tech-news-4) ⭐️ 6.0/10
5. [Blog argues local LLMs are good enough; Hacker News stresses context](#item-tech-news-5) ⭐️ 6.0/10
6. [Anthropic and OpenAI Cite Encryption Weaknesses, Advance Post-Quantum Migration](#item-tech-news-6) ⭐️ 6.0/10
7. [China police: over 60% of registered AI model firms had training-data compliance gaps](#item-tech-news-7) ⭐️ 6.0/10
8. [MiniMax M4 called China&\#x27;s best, but internal score is 50](#item-tech-news-8) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache Nightly ROCm 7.2 Wheels](#item-ai-projects-1) ⭐️ 7.0/10
2. [LMCache nightly RBLN NPU wheel](#item-ai-projects-2) ⭐️ 5.0/10

**Financial News**
1. [Mercedes-Benz, labor reps reach preliminary deal to keep all German plants](#item-finance-news-1) ⭐️ 8.0/10

**Twitter News**
1. [Paul Graham: Product Usage as a Startup Heuristic](#item-twitter-news-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Tencent reports 65 of 140 math problems solved by open-source Hy4, HyProver](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent says its open-source Hy4 model and HyProver multi-agent theorem-proving system solved 65 of 140 open mathematical benchmark problems. Hy4 solved 52 directly, and pairing it with HyProver added 13 more. The figures are a vendor-reported benchmark result; the available material does not identify the benchmark, evaluation harness, compute budget, or release terms, so independent comparison is not yet possible.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Context」** Horizon&\#x27;s November 5 digest reported that Tencent released Hy4 as an open-weight foundation model adapted for game development, with Tencent acknowledging a gap to top proprietary models on research-level mathematics \(tool-2-3\). For this evaluation, Tencent assembled HYM140, a set of 140 open problems drawn from research papers in areas including geometry, analysis, and number theory \(tool-1-2\). Lean, the proof assistant used in the workflow, mechanically checks formal proof steps, allowing a prover to use failed checks as feedback and retry rather than relying on an unverified single output.

**「Impact」** Because the supplied account omits the benchmark identity, evaluation harness, and compute budget, teams considering Hy4 for Lean-based proof work should treat 65/140 as a claimed result rather than a reproducible baseline.

**「Community discussion」** Commenters disagreed over what the result demonstrates: one argued the models rely on Lean as a trial-and-error feedback loop and that the real star is Lean, with success a function of time and tokens, while another called the outcome impressive for an 800B-parameter model with 50B active parameters and a score of 35 on the Artificial Analysis Intelligence index. A separate commenter reported that Hy4-Flash scored 32% on a 74-question subset of AutoFormBench, a Lean formalization benchmark, behind Astra 6.2 and 6.0 but ahead of several other models.

<details><summary>References</summary>
<ul>
<li><a href="https://trashexpert.ru/news/software-news/tencent-hy4-math-trajectories-hyprover">Tencent открыла записи рассуждений Hy 4 и код HyProver</a></li>
<li><a href="https://hy.tencent.ai/research/hy4">2026-11-05 — Tencent Hy4 Open-Weight Model Targets Game Development</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#theorem proving`, `#Lean`, `#open-source LLMs`, `#multi-agent systems`

---

<a id="item-tech-news-2"></a>
### [Datasette Apps plugin builds sandboxed HTML+JS dashboards inside Datasette](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 6.5/10

Simon Willison introduced Datasette Apps, a plugin that lets HTML+JavaScript applications live inside Datasette and run queries against attached databases from within a sandbox that limits their access. In a video published for Datasette Advent Day 6, he uses the plugin to build a custom dashboard app against iNaturalist pelican sightings data. The post points readers to the datasette-apps README on GitHub for details; it gives no version number, release notes, or compatibility statement, so it reads as a demo announcement rather than a documented stable release.

rss · Simon Willison · Dec 6, 21:40

**「Prior context: plugins and the Advent series」** Datasette is Simon Willison&\#x27;s open-source tool for publishing and exploring SQLite databases, with functionality extended through plugins. Horizon&\#x27;s December 3 digest covered Datasette Charts, an earlier entry in the same Datasette Advent series that generated suggested visualizations from the shape of iNaturalist pelican-sighting data rather than letting a user build an interface. Datasette Apps, day six of that series, instead packages a custom HTML+JavaScript application inside Datasette and gives it sandboxed query access to attached databases.

**「Impact」** For people already running Datasette, the plugin offers a route to bespoke dashboards over attached data while queries stay inside Datasette&\#x27;s controlled query access rather than an unrelated application stack. Anyone planning to try it should check the README for installation and sandbox query-permission configuration, since the announcement itself does not describe either.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/2/datasette-charts/">2026-12-03 — Datasette Charts plugin suggests charts based on data shape</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#datasette-apps`, `#HTML/JavaScript apps`, `#data dashboards`, `#sandboxed database access`

---

<a id="item-tech-news-3"></a>
### [ecdlp.live demo ranks elliptic-curve discrete-log attacks on model curves](https://ecdlp.live/) ⭐️ 6.0/10

The ecdlp.live site is a demonstration and leaderboard for elliptic-curve discrete-log attacks, and the available evidence points to toy or model curves rather than deployed cryptography such as P-256. No supplied source content confirms a new attack on a production curve, and the item analysis frames the interest as discussion of attack cost and security margins rather than a verified breakthrough.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**「Background」** Elliptic-curve cryptography rests on the assumed hardness of the elliptic-curve discrete logarithm problem \(ECDLP\): recovering a secret scalar from a public base point. Horizon&\#x27;s Dec. 2 digest reported unverified mathematical claims that classical discrete logarithms may be solvable in sub-exponential time, and its Dec. 5 digest summarized speculation that the NSA might know an ECC attack costing roughly 2^\(N/3\) for an N-bit curve—context for a leaderboard focused on attack effort rather than a demonstrated break of a production curve.

**「Concrete fallout on BN254-dependent systems」** The consequence is already concrete for production systems that use BN254 rather than the toy or model curves on such a leaderboard: the Ethereum Foundation&\#x27;s security warning states that BN254 should be treated as insecure, including against classical non-quantum attackers, and Tornado Cash users are being urged to withdraw roughly $490 million over the coming weeks. That means operators of SNARK-based systems relying on BN254 face a migration decision now, rather than waiting for a demonstrated break of a production curve; the leaderboard&\#x27;s value is in costing attack effort across model curves, not in certifying any deployed system as safe.

**「Community discussion」** One commenter speculated that demonstrating an exploit against P-256 at roughly 80 bits of security would still be an eight-figure proposition, or seven figures with AI assistance, and suggested the site&\#x27;s value is showing a cost gradient across model curves. Another commenter cited BN254 being in production at a work factor of 2^100 and linked an Ethereum Foundation post saying it is not safe; that claim was not independently verified in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://lwn.net/Articles/1110270/">2026-12-02 — Recent math findings challenge RSA, elliptic-curve, and lattice assumptions</a></li>
<li><a href="https://an.dywa.ng/ecc.html">2026-12-05 — Speculation Links AI, NSA, and an Elliptic-Curve Attack</a></li>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN 254 curve | Ethereum Foundation ...</a></li>
<li><a href="https://decrypt.co/384656/tornado-cash-users-told-to-calmly-withdraw-as-ethereum-foundation-flags-bn254-flaw">Tornado Cash Users Told to &#x27;Calmly&#x27; Withdraw Funds as Ethereum ...</a></li>
<li><a href="https://www.gncrypto.news/news/ethereum-foundation-urges-tornado-cash-users-to-withdraw-490-million/">Ethereum Foundation Urges Tornado Cash Users to Withdraw $490M</a></li>

</ul>
</details>

**Tags**: `#elliptic-curve-cryptography`, `#cryptanalysis`, `#security`, `#benchmarking`

---

<a id="item-tech-news-4"></a>
### [Gist Catalogs UI Anti-Patterns in LLM-Generated Interfaces](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 6.0/10

A gist cataloging common UI anti-patterns in LLM-generated interfaces was discussed on Hacker News, offering a checklist for developers who prompt coding agents. The author said in comments that the gist was not intended for broad sharing and was written as a quick reference to point an agent at when it produces a &quot;slop UI.&quot; The gist&\#x27;s central argument, as quoted in the thread, is that visual flourish and layout should orient users and reduce cognitive friction rather than serve as decoration.

hackernews · supermatt · Dec 6, 13:36 · [Discussion](https://news.ycombinator.com/item?id=50783703)

**「Background」** LLMs are now routinely asked to write front-end code, so software-engineering vocabulary has been extended to their visual output: a &quot;smell,&quot; in the code-review sense, is a surface pattern that signals a deeper problem rather than a defect in itself. The gist applies that framing to interfaces, describing itself as an outline of why models produce &quot;UI slop,&quot; a catalogue of the loudest smells, and rules for restrained design, and its revision history runs through November 17, 2026, indicating a working reference kept for reuse rather than a formal study.

**「Impact」** Developers using coding agents can treat the gist as an informal prompt-time reference to correct generic UI output, but the author&\#x27;s caveat means it should not be read as a vetted design standard.

**「Community Discussion」** Commenters debated whether AI alone causes generic UI design; bonplan23 compared prompting an agent to landing on the &quot;average&quot; embedding vector and argued developers must iterate to push toward unique, useful designs, while sunrunner noted that Apple has presumably pursued similar aesthetic choices under human direction. The gist&\#x27;s author, taylorfinley, stressed the document was an informal agent reference rather than a broadly intended article.

<details><summary>References</summary>
<ul>
<li><a href="https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb">LLM UI Smells . GitHub Gist : instantly share code, notes, and snippets.</a></li>

</ul>
</details>

**Tags**: `#LLM-generated UI`, `#UI/UX design`, `#AI coding agents`, `#design anti-patterns`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Blog argues local LLMs are good enough; Hacker News stresses context](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 6.0/10

A blog post argues that locally run open-weight LLMs have become good enough for practical use, naming Qwen3.8-27B as a turning point. The case is presented as experience-based rather than an independently measured benchmark result, and it is aimed at users considering local deployment over hosted models. The Hacker News discussion pushes back on treating that conclusion as general, with commenters saying &quot;good enough&quot; depends on the workload and on privacy, cost, and control requirements.

hackernews · potluri · Dec 6, 12:32 · [Discussion](https://news.ycombinator.com/item?id=50783316)

**「Background」** “Local LLMs” here means open-weight models run on the user’s own hardware instead of through a hosted API, and the models at the center of the argument are 27B-class releases such as Qwen3.8-27B — which third-party listings describe as fitting in roughly 24 GB of memory — and Gemma 4 26B-A4B. The surrounding debate over whether such models are viable alternatives to closed APIs has run before: Horizon’s November 20 digest covered a Hacker News thread on Pete Warden’s claim that open-weight models “will ultimately prevail,” where commenters questioned the commercial incentives for publishing weights at all.

**「Impact」** For developers considering local models, the practical takeaway is to test a specific open-weight model against their own tasks and total hardware cost before switching; the thread treats privacy and control as the strongest reasons to pay the local-hardware premium.

**「Community Discussion」** Commenters disputed the generality of the claim: Aurornis called the experience atypical and said Qwen3.8-27B only traded blows with Haiku in their use, while alexhans argued teams should define &quot;good enough&quot; with their own benchmark or eval covering privacy, cost, and control. PaulKeeble added that local hardware economics remain unfavorable for most users unless sustained usage or privacy needs justify a GPU.

<details><summary>References</summary>
<ul>
<li><a href="https://thedataexchange.media/pete-warden-moonshine/">2026-11-20 — Pete Warden says open-weight models will prevail; HN debates the economics</a></li>
<li><a href="https://www.promptquorum.com/local-llms/best-local-llms-2026">Best Local LLMs 2026: Qwen3.8-27B, Gemma 4, Phi-4-mini</a></li>

</ul>
</details>

**Tags**: `#local LLMs`, `#open-weight models`, `#model evaluation`, `#AI community debate`

---

<a id="item-tech-news-6"></a>
### [Anthropic and OpenAI Cite Encryption Weaknesses, Advance Post-Quantum Migration](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 6.0/10

Anthropic and OpenAI said researchers found mathematical weaknesses in some encryption protecting the internet while testing unreleased models, according to a December 5 joint statement reported by a Telegram channel. The companies said the weaknesses are pre-existing, do not affect NIST post-quantum standards, and are not an imminent public threat; they reported the findings to the U.S. government. They also said they are moving their own post-quantum migration to the first half of 2027, with critical systems earlier, and are not disclosing their methods or timeline. No affected algorithms, products, or technical details were named, and the claim has not been independently verified.

telegram · zaihuapd · Dec 6, 01:12

**「Background」** Post-quantum migration means replacing current public-key encryption with NIST-standardized algorithms intended to resist future quantum attacks. Horizon&\#x27;s Dec. 3 digest reported the NSA advising organizations to begin migrating immediately, and its Dec. 4 digest reported that Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle had endorsed an accelerated NIST transition; the new joint statement narrows that push to Anthropic&\#x27;s and OpenAI&\#x27;s own systems and sets a first-half-2027 deadline after the newly reported weaknesses.

**「Impact」** Because the statement does not identify the affected encryption, developers and organizations cannot yet determine whether their systems are exposed; the first-half 2027 deadline applies to Anthropic&\#x27;s and OpenAI&\#x27;s own migrations, not to a published industry standard.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">2026-12-04 — Tech giants back accelerated NIST post-quantum migration</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">2026-12-03 — NSA urges immediate migration to post-quantum cryptography</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#encryption`, `#AI labs`, `#security`, `#Anthropic/OpenAI`

---

<a id="item-tech-news-7"></a>
### [China police: over 60% of registered AI model firms had training-data compliance gaps](https://mp.weixin.qq.com/s/fdZUBgsiKn0VWarOst-XnA) ⭐️ 6.0/10

China&\#x27;s Ministry of Public Security Cybersecurity Bureau said it organized local police cybersecurity units to inspect registered AI large-model services during 2026 and found that more than 60% of enterprises had problems in the sourcing, annotation, and use of training data. The inspections also found over 200 AI services that had not implemented the national Multi-Level Protection Scheme \(网络安全等级保护制度\) for network security. The bureau stated that filing a base model does not exempt parties that call it: providers offering services to the public at the application layer must complete their own registration and security assessment independently.

telegram · zaihuapd · Dec 6, 08:43

**「Background」** China’s AIGC compliance regime requires public-facing services to supply filing information and security-assessment proof. Horizon’s Nov. 18 digest reported that Apple added AIGC service declaration, filing details, and security-assessment proof as required App Store Connect fields for mainland China, with existing apps given until Jan. 31, 2027, to submit them; apps using third-party technology also had to provide an authorization agreement and algorithm filing number. That requirement shows how filing and assessment obligations can attach to the service distributed to users, not only to the underlying model.

**「Who must act」** Application-layer providers that build on an already-filed base model cannot rely on that filing and, per the bureau, must register and pass a security assessment in their own right, while enterprises training or fine-tuning models should expect scrutiny of training-data provenance, labeling, and usage records. The 200-plus services flagged for missing Multi-Level Protection Scheme measures face remediation under that framework.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/028/158.htm">2026-11-18 — 苹果中国区 App Store 新增 AIGC 备案入口，2027 年 1 月底前须补齐</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China`, `#data governance`, `#LLM compliance`, `#security assessment`

---

<a id="item-tech-news-8"></a>
### [MiniMax M4 called China&\#x27;s best, but internal score is 50](https://www.chinastarmarket.cn/detail/2554088) ⭐️ 6.0/10

At MiniMax&\#x27;s 2026 partner day, founder Yan Junjie said the newly released M4 large model &quot;should be the best model in China right now,&quot; while noting that it scored only 50 points in internal evaluation and still has room to improve. He also described AI-native infrastructure that MiniMax built over the past year, including clusters, sandbox systems, and storage systems, to train its largest models under China&\#x27;s limited compute conditions. To reduce dependence on HBM, MiniMax developed MSA sparse attention and moved KV computation to SSDs; it has also run heterogeneous compute, with different expert models running on different hardware.

telegram · zaihuapd · Dec 6, 12:31

**「Background」** MiniMax released M4 on Dec. 3, days before the partner event; reports describe a 2.74 trillion-parameter model with 66 billion parameters activated per token, a million-token context and native multimodal capabilities. At the same event, Yan said the earlier M3 had fallen short of expectations, framing M4 as an improvement that still has substantial room to iterate.

**「Inference stack compatibility」** Because MiniMax&\#x27;s infrastructure work leans on MSA sparse attention and offloading KV computation to SSD to cope with limited HBM, teams deploying MiniMax models should verify that their inference stack supports MSA-aware attention and KV offload. A third-party llama.cpp build already includes MSA, a quantized KV cache with Flash Attention, and DSpark integration, while MSA&\#x27;s block-selection scheme lets each query group attend to different long-range keys.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sohu.com/a/1111122365_122014422">MiniMax 伙伴日：闫俊杰复盘M3得失，M4内部仅打50分</a></li>
<li><a href="https://news.qq.com/rain/a/20261206A0CMKX00">直击MiniMax伙伴日：闫俊杰坦言M3模型不及预期 内部给M4“打50分”</a></li>
<li><a href="https://huggingface.co/smalinin/MiniMax-M3.1-Flash-Q2_K-GGUF">smalinin/ MiniMax -M3.1-Flash-Q2_K-GGUF · Hugging Face</a></li>
<li><a href="https://ai.satyajit.si/articles/minimax-sparse-attention">MiniMax Sparse Attention : let each query pick its own blocks</a></li>

</ul>
</details>

**Tags**: `#MiniMax`, `#large language models`, `#sparse attention`, `#AI infrastructure`, `#heterogeneous compute`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache Nightly ROCm 7.2 Wheels](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 7.0/10

Nightly ROCm 7.2 wheels of LMCache built from \`dev\`, targeting AMD Instinct gfx942 and gfx950 GPUs and ABI-matched to the vLLM ROCm container \(torch 2.13, cp312\).

github · github-actions\[bot\] · Dec 6, 07:52

**「Problem Solved」** LLM serving uses KV cache management, but AMD ROCm deployments need packages compatible with the upstream vLLM ROCm container. These nightly builds provide ABI-matched wheels for the listed Instinct GPUs, giving that environment an installable LMCache package rather than requiring a source build.

**「Background and impact」** LMCache is a KV-cache management layer for LLM inference, with cache reuse, offloading, compression, and serving optimization in its scope \(tool-1-3\). In the vLLM ecosystem, it is positioned as a way to improve serving efficiency; external LMCache/AMD material reports 3–10x improvements on AMD Instinct MI300X across Qwen3, Llama3, and Qwen-VL when integrated with vLLM \(tool-1-1\). This nightly release matters because it packages that stack for ROCm 7.2 on gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), ABI-matched to the upstream vllm/vllm-openai-rocm image \(torch 2.13, cp312\). It is a platform-support build artifact—not a core architecture change or a documented performance improvement—so its impact is mainly easier installation and compatibility for AMD-based inference deployments.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.lmcache.ai/en/2026/01/09/amd-x-lmcache-amd-gpu-acceleration-with-lmcache/">AMD × LMcache : AMD GPU Acceleration with LMcache – LMCache ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#vLLM`, `#KV cache`, `#AMD Instinct`, `#inference serving`

---

<a id="item-ai-projects-2"></a>
### [LMCache nightly RBLN NPU wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

LMCache published a nightly Rebellions RBLN NPU wheel built from dev, targeting torch-rbln 0.12.0 with torch 2.13.0+cpu. The wheel leaves torch-rbln, rebel-compiler, and the RBLN driver host-owned rather than bundling them.

github · github-actions\[bot\] · Dec 6, 07:34

**「Problem solved」** It provides platform-specific packaging for running LMCache on RBLN NPUs, while relying on an environment that already has the required torch-rbln and rebel-compiler. The release gives no substantive feature, performance, or architectural details.

**「Background」** LMCache positions itself as a KV-cache management layer for LLM inference, covering cache reuse, offloading, compression, and serving optimization, with the goal of making KV cache transferable across workers and engines \[tool-1-1\]\[tool-1-2\]. This \`nightly-rbln\` artifact extends LMCache packaging to Rebellions&\#x27; RBLN NPU: it is a wheel built from \`dev\` as \`lmcache==0.5.10.dev51+rbln\` against torch-rbln 0.12.0 \(torch 2.13.0+cpu\), while torch-rbln, rebel-compiler, and the RBLN driver remain host-owned rather than bundled. torch-rbln is PyTorch&\#x27;s out-of-tree extension for Rebellions NPU, exposing the \`rbln\` device and \`torch.compile\` integration \[tool-2-1\]\[tool-2-2\]. The release is therefore a distribution and compatibility milestone for NPU backend support rather than a feature release; the source provides no substantive performance or architecture details beyond packaging and dependency expectations.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln/tree/main">GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#RBLN NPU`, `#nightly build`, `#packaging`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz, labor reps reach preliminary deal to keep all German plants](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 8.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to keep all German plants, with the company pledging more than €7 billion \(about $7.6 billion\) in investment in German vehicle assembly and component sites, according to a joint statement. Under the deal, employees give up the 35-hour week and work 2.5 additional hours per week without extra pay.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** Mercedes had warned since summer 2026 that its German manufacturing was losing competitiveness and in November froze new investment in the country, with management putting the closure of two German plants on the table. The 35-hour week that workers are now giving up had underpinned German carmaking pay and conditions for decades, and the deal followed weeks of tense negotiations and strikes.

**「Impact」** The agreement gives Mercedes’ German plants and their local supply chain a five-year transition buffer, backed by more than €7 billion in investment, after the company had frozen new German investment in November.

<details><summary>References</summary>
<ul>
<li><a href="https://www.usatoday.com/story/business/autos/foreign/2026/12/05/mercedes-benz-reaches-labor-deal-in-germany-after-strikes/93102504007/">Mercedes-Benz reaches labor deal in Germany after strikes</a></li>
<li><a href="https://www.reuters.com/world/mercedes-benz-halts-german-investments-plant-closures-loom-2026-11-12/">Mercedes-Benz halts German investments as plant closures loom</a></li>

</ul>
</details>

**Tags**: `#Mercedes-Benz`, `#labor agreement`, `#German auto industry`, `#factory investment`, `#working time`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [Paul Graham: Product Usage as a Startup Heuristic](https://x.com/paulg/status/2129639297162621152) ⭐️ 6.0/10

In a post on X, Paul Graham says Pershing Square liked Legora enough to invest in its latest round. He argues that being an actual user of a product is probably the best heuristic for predicting which startup will win, and that it is also a good way to decide which startup to work for. The post presents this as a general opinion rather than offering supporting data or further details about the investment.

twitter · Paul Graham · Dec 6, 18:09

**「Legora&\#x27;s funding run and the Pershing Square remark」** Legora is a legal AI company. In its Series D announcement it described itself as a &quot;collaborative AI platform for lawyers&quot;; by its Series E it was calling itself &quot;the agentic operating system for legal professionals.&quot; It announced a $550 million Series D at a $5.55 billion valuation on March 10, 2026, then a further $550 million Series E at an $8.8 billion valuation on October 21, 2026, with the latter round led by Atreides alongside &quot;established long-term and strategic investors.&quot; Tracxn tallies total funding at $1.42 billion across nine rounds from 41 investors, listing the most recent round as $550 million on October 20, 2026.

Graham&\#x27;s post, published December 6, 2026, states that Pershing Square &quot;liked Legora so much that they invested in their latest round.&quot; The supplied sources establish the funding timeline but do not name Pershing Square among the investors in either the Series D or Series E announcements, so the specific round and size of that firm&\#x27;s participation are not confirmed here. Given the post&\#x27;s December date, &quot;latest round&quot; most plausibly points to the October Series E — an inference from timing rather than a verified detail.

The investment serves mainly as a lead-in to Graham&\#x27;s broader point: that using a product yourself is a strong signal for judging which startup will succeed, and a useful filter for deciding where to work. No community comments were available on the post.

<details><summary>References</summary>
<ul>
<li><a href="https://legora.com/blog/series-d">Legora raises $550 million Series d to fuel US growth</a></li>
<li><a href="https://legora.com/blog/series-e">Legora raises $550 million Series E at $8.8 billion valuation ...</a></li>
<li><a href="https://tracxn.com/d/companies/legora/__juHzepRwgdvzHYcHLPFyBBeftwIAYiCwhSQTy4a-BmY/funding-and-investors">Legora - 2026 Funding Rounds &amp; List of Investors - Tracxn</a></li>

</ul>
</details>

**Tags**: `#startups`, `#venture-capital`, `#product-usage`, `#career-advice`, `#Paul Graham`

---