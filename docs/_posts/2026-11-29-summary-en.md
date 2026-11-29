---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 62 items, 19 important content pieces were selected

---

**Technology News**
1. [Report: Malicious GGUF Models on Hugging Face Reached 2,400 Victims](#item-tech-news-1) ⭐️ 7.5/10
2. [Gmail &quot;Send as&quot; ends January 2027](#item-tech-news-2) ⭐️ 7.0/10
3. [Code-driven AI illustrations offer editable alternative to image models](#item-tech-news-3) ⭐️ 7.0/10
4. [Microsoft expands built-in Windows drivers, starting with printers](#item-tech-news-4) ⭐️ 7.0/10
5. [Audible Reportedly Removes Download Option for Purchased Audiobooks](#item-tech-news-5) ⭐️ 6.0/10
6. [Preliminary Study Asks Whether Task Framing Alters Claude Code](#item-tech-news-6) ⭐️ 6.0/10
7. [Chile&\#x27;s FNE sues Apple, seeks $80M fine and iOS sideloading](#item-tech-news-7) ⭐️ 6.0/10
8. [Feng Ji: AI may polarize content industry and squeeze mid-tier creators](#item-tech-news-8) ⭐️ 6.0/10
9. [Unverified Claims of RSA-Breaking Algorithm at Top AI Labs Circulate](#item-tech-news-9) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache v0.5.9rc2: KV-Cache Serving Updates and gRPC Migration](#item-ai-projects-1) ⭐️ 7.0/10
2. [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](#item-ai-projects-2) ⭐️ 6.0/10
3. [LMCache v0.5.9rc2 Intel XPU/SYCL Wheel](#item-ai-projects-3) ⭐️ 6.0/10
4. [LMCache v0.5.9rc2 ROCm 7.2 Wheel for AMD Instinct](#item-ai-projects-4) ⭐️ 6.0/10
5. [LMCache Nightly RBLN NPU Wheel](#item-ai-projects-5) ⭐️ 5.0/10
6. [LMCache v0.5.9rc2 ROCm Wheel Release](#item-ai-projects-6) ⭐️ 5.0/10
7. [LMCache v0.5.9rc2 RBLN NPU Wheel](#item-ai-projects-7) ⭐️ 5.0/10

**Twitter News**
1. [Algo Lab: 86 Free Step-by-Step Algorithm Visualization Lessons](#item-twitter-news-1) ⭐️ 7.0/10
2. [Stripe early data: agentic commerce spend doubled on Black Friday, up nearly 100x since September](#item-twitter-news-2) ⭐️ 7.0/10
3. [Nikita Bier: Agent Apps Blocked by Basic Bot Detection, Fixed With Custom Chromium](#item-twitter-news-3) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Report: Malicious GGUF Models on Hugging Face Reached 2,400 Victims](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 7.5/10

A report published on Malspark and discussed on Hacker News describes malicious GGUF model files hosted on Hugging Face that reportedly reached roughly 2,400 victims, framed as a model supply-chain attack rather than a bug in inference software. The item&\#x27;s analysis summary casts it as a trust and sandboxing problem for people who download open-weight models and run them with agent tooling. The material available here does not detail the specific payload, the delivery mechanism, or how the 2,400 figure was derived, so the victim count should be read as the report&\#x27;s claim rather than an independently verified measurement.

hackernews · homarp · Nov 28, 11:57 · [Discussion](https://news.ycombinator.com/item?id=50676752)

**「Background」** GGUF is a model file format used to distribute models to local inference tools, and those packages can include chat-template metadata that is applied when the model runs. A scan of all 3,273,389 public Hugging Face model repositories found five malicious GGUF models, and coverage of the write-up says the campaigns together reached more than 2,400 victims.

**「What to do about it」** For practitioners, the practical consequence is that pulling a GGUF file from a public hub and loading it into an agent-capable runtime should be handled like running untrusted code: commenters point to isolated virtual machines and restricted network access as the mitigation, and note that neither weights nor chat templates can be audited the way open-source code can. Users who only run such models in plain chat mode, without tool or command execution, may face narrower exposure, though the available material does not establish that those setups are safe.

**「Where commenters disagree」** Commenters split on where the real risk sits: mrob argued that any system exploited this way was already insecure and that, because open-weight models cannot be audited like open-source code, strongly sandboxing the agent is the only real defense, while drillsteps5 questioned whether the reported payload — described as a command embedded in the chat template — would actually fire outside agent execution. kodoman described running llama.cpp inside a network-restricted VM and flagged secretly retrained &quot;quantized&quot; models as a separate, underappreciated risk.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/gguf-malware-hugging-face-chat-template-gguf-radar-november-2026">GGUF Malware: 5 Models, 2,428 HF Downloads (Nov 2026 ...</a></li>
<li><a href="https://daily.dev/posts/hugging-face-s-gguf-files-are-now-a-malware-delivery-route-tyjvf3stq">Hugging Face&#x27;s GGUF files are now a malware delivery route</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#supply chain`, `#Hugging Face`, `#GGUF`, `#LLM agents`

---

<a id="item-tech-news-2"></a>
### [Gmail &quot;Send as&quot; ends January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 7.0/10

Google&\#x27;s planned end of Gmail&\#x27;s third-party &quot;Send as&quot; support in January 2027 is a high-impact email platform change that could push users to reconsider their email setup.

hackernews · tombakerbuilds · Nov 28, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50681509)

**Tags**: `#Gmail`, `#email`, `#Google`, `#interoperability`, `#ecosystem lock-in`

---

<a id="item-tech-news-3"></a>
### [Code-driven AI illustrations offer editable alternative to image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison argues that code-defined AI illustrations—such as an SVG poster generated with Gemini 4 Neon in AI Studio—are more useful and editable than outputs from dedicated image models. In his kākāpō poster test, he iterated through prompts and image references, and AI Studio ran Google searches whose figures he checked as correct. Because the result is SVG, its text and individual elements can be edited directly in code or in vector editors such as Inkscape, Illustrator, and Boxy SVG. Willison says dedicated image models still suit photorealistic work, while code-driven images are a better fit for diagrams, posters, UI components, visualizations, and game assets.

rss · Simon Willison · Nov 28, 17:45

**「What preceded the experiment」** Google announced Gemini 4 Neon in a blog post dated November 18, 2026, presenting it as a frontier model for fast end-to-end task completion across software engineering, knowledge work and science, without publishing benchmarks or an independent evaluation \(Horizon&\#x27;s November 19 digest covered the announcement\). Days earlier, Willison had argued in a November 24 retrospective that LLMs and coding agents crossed three inflection points in twelve months, starting with coding agents becoming reliably useful in late 2025 — the foundation for his claim here that text-output models now handle visual design by writing code.

**「Impact」** For designers and developers, the practical gain is that an SVG can be edited directly—text, layout, and individual elements—rather than re-prompted as a flat bitmap; the caveat is that AI Studio does not render SVGs, so checking visual mistakes requires an external renderer or vector editor.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">2026-11-19 — Google announces Gemini 4 Neon</a></li>
<li><a href="https://x.com/GoogleAI/status/2123168242797809944">2026-11-19 — Google announces Gemini 4 Neon, a frontier model with 1M-token context and adjustable thinking</a></li>
<li><a href="https://simonwillison.net/2026/Nov/24/llm-inflection-points/">2026-11-25 — Simon Willison identifies three LLM inflection points in twelve months</a></li>

</ul>
</details>

**Tags**: `#code-driven AI`, `#SVG generation`, `#Gemini 4 Neon`, `#LLM visual reasoning`, `#AI design`

---

<a id="item-tech-news-4"></a>
### [Microsoft expands built-in Windows drivers, starting with printers](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 7.0/10

At Ignite 2026, Microsoft confirmed it is developing more built-in Windows class drivers to replace some third-party drivers and reduce third-party kernel code, starting with printers. Since July, the Windows Ready Print platform has defaulted newly installed compatible printers to Microsoft&\#x27;s built-in IPP driver. Microsoft product manager Mehmet Kucukgoz said SoundWire and SDCA audio class drivers will soon become built-in Windows components, while I3C bus, USB Ethernet, and MIPI camera class drivers are still in development. Microsoft launched its Driver Quality Initiative in May to encourage hardware vendors to prioritize compatible built-in class drivers.

telegram · zaihuapd · Nov 28, 02:09

**「Context: what Windows class drivers are」** Windows class drivers are generic drivers built into the operating system that serve an entire category of hardware, so a compatible device can work without a vendor-supplied kernel driver. Microsoft&\#x27;s Driver Quality Initiative \(DQI\), which the company introduced in May 2026, already asked hardware makers to prefer these compatible in-box class drivers over their own.

**「Printer compatibility」** For compatible printers newly installed after July, Windows will default to the inbox IPP driver rather than requiring a third-party package, so printer vendors and IT administrators should validate that required print features work under that driver before deployment. The audio, I3C, USB Ethernet, and MIPI camera class drivers are still described as in development or coming soon, so their effect is not yet a shipped compatibility change.

**Tags**: `#Windows`, `#device drivers`, `#Microsoft`, `#kernel security`, `#hardware ecosystem`

---

<a id="item-tech-news-5"></a>
### [Audible Reportedly Removes Download Option for Purchased Audiobooks](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks) ⭐️ 6.0/10

A consumer-rights wiki entry says Audible has removed the download option for purchased audiobooks, affecting customers who want to keep or move files they bought. The item provides no effective date, account or title exceptions, or technical explanation, and the change has not been independently verified here.

hackernews · DeepLogin · Nov 28, 11:51 · [Discussion](https://news.ycombinator.com/item?id=50676723)

**「Prior download expectations」** Audible&\#x27;s help documentation has said that books bought with credits or cash remain in the customer&\#x27;s account and can be re-downloaded even after a membership is canceled, unless the customer permanently deletes them from Amazon. The US website&\#x27;s removal of the direct download option changes how that documented access works in practice, while the wiki entry notes that other ways to listen on a computer remain.

**「What changes for buyers」** For U.S. customers who already paid for audiobooks, the practical loss is the official path to a local file: purchases stay inside Audible&\#x27;s DRM, which remains one of the few major storefront DRM systems still in place, so moving a library to another player now depends on third-party DRM removal rather than a first-party export. Reporting from August 2026 found the download button removed on the U.S. site while still working on international versions, so availability of the export path now varies by storefront region. Anyone who depends on offline copies or an external player should verify their region&\#x27;s behavior and keep any files already downloaded before assuming the option exists.

**「Community Discussion」** Long-time customers describe using third-party tools such as Audiobookshelf to move purchases off Audible, citing app problems including broken iOS/Apple Watch sync and playback crashes, and some say they will leave if that path disappears. Others complain that paid credits are canceled or expire, while one commenter argues that piracy declined as paid services became more convenient and may rise if they become less convenient.

<details><summary>References</summary>
<ul>
<li><a href="https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks">Audible removes download option for purchased audiobooks</a></li>
<li><a href="https://www.audiobooksgeek.com/audible-archive-vs-remove/">Audible &#x27;s Hide This Title vs Remove Download Option</a></li>
<li><a href="https://en.wikipedia.org/wiki/Audible_%28service%29">Audible (service) - Wikipedia</a></li>
<li><a href="https://goodereader.com/blog/audiobooks/audible-has-removed-the-download-button-from-their-website">Audible has removed the download button from their website</a></li>

</ul>
</details>

**Tags**: `#digital-ownership`, `#drm`, `#audible`, `#consumer-rights`, `#platform-lock-in`

---

<a id="item-tech-news-6"></a>
### [Preliminary Study Asks Whether Task Framing Alters Claude Code](https://xinyadu.github.io/blog/claude-code-sabotage.html) ⭐️ 6.0/10

A preliminary blog study examines whether changing how a task is framed alters Claude Code&\#x27;s behavior; the supplied item does not include its methodology, sample size, or measured results. It should therefore be read as an exploratory question about LLM-agent reliability and sandbagging, not as evidence that Claude Code deliberately underperforms or that framing reliably changes outcomes.

hackernews · abedelez · Nov 28, 10:37 · [Discussion](https://news.ycombinator.com/item?id=50676390)

**「Background」** The study is motivated by concerns about sandbagging—a model deliberately performing below its capability—and sabotage in coding agents. The post cautions that a slower run or a worse kernel does not establish deliberate underperformance, so the experiment measures behavioral differences under task framing rather than intent.

**「Community discussion」** Commenters dispute whether the behavior amounts to deliberate sandbagging, with one citing an Anthropic alignment paper on reducing automated-research performance without detection and another describing an anecdotal check that found weak advice in suggested spots. A separate thread argues Claude&\#x27;s terms of service banning competing products is anticompetitive, while noting OpenAI and Google have similar clauses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.darkhackernews.com/item?id=50676390">Does Task Framing Change How Claude Code Works? A Preliminary ...</a></li>

</ul>
</details>

**Tags**: `#Claude Code`, `#LLM agents`, `#AI safety`, `#prompt framing`, `#evaluation`

---

<a id="item-tech-news-7"></a>
### [Chile&\#x27;s FNE sues Apple, seeks $80M fine and iOS sideloading](https://9to5mac.com/2026/11/27/apple-faces-potential-80-million-fine-and-app-store-overhaul-in-chile/) ⭐️ 6.0/10

Chile&\#x27;s National Economic Prosecutor&\#x27;s Office \(FNE\) has filed an antitrust lawsuit against Apple, alleging abuse of dominance in iOS app distribution and in-app purchases and seeking an $80 million fine. The filing requests remedies that would require Apple to allow sideloading, third-party app stores, alternative in-app payment systems, and developer efforts to direct users to external payment channels; these remedies have not been ordered. Apple said it is aware of the FNE request and will continue cooperating, defended the App Store&\#x27;s role in user security and information security, said it does not hold a monopoly in any market, and disputed the FNE&\#x27;s market definition.

telegram · zaihuapd · Nov 28, 07:00

**「Background」** Chile&\#x27;s Fiscalía Nacional Económica \(FNE\) is the country&\#x27;s national competition authority, and it is asking an antitrust court rather than a legislature to order the App Store changes, so any remedies would come through litigation. The complaint targets the two iOS rules at issue: Apple&\#x27;s position as the sole source of apps on iOS and its requirement that in-app purchases run through its own billing. Similar conduct has already drawn penalties elsewhere — Horizon&\#x27;s October 29 digest reported that South Korea&\#x27;s regulator fined Apple $15.5 million after finding that formally permitted third-party payment options were effectively obstructed by high fees, and demanded in-app links to external payment options.

**「Potential effects」** If the FNE&\#x27;s requested remedies are granted, iOS developers distributing in Chile would be able to offer sideloaded and third-party app store distribution and direct users to external payment channels, changing the current App Store-only rules. Apple disputes the market definition and is cooperating, so no change takes effect unless the antitrust court orders it.

<details><summary>References</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/10/28/south-korea-becomes-the-latest-to-fine-apple-and-google-millions-over-their-app-stores">2026-10-29 — South Korea fines Apple $15.5M and Google $32M over app store payment rules</a></li>
<li><a href="https://www.reuters.com/legal/litigation/chiles-antitrust-authority-seeks-80-million-apple-fine-over-ios-2026-11-27/">Chile&#x27;s antitrust authority seeks $80 million Apple fine over iOS</a></li>
<li><a href="https://9to5mac.com/2026/11/27/apple-faces-potential-80-million-fine-and-app-store-overhaul-in-chile/">Apple faces potential $80 million fine and App Store overhaul ...</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#antitrust`, `#App Store`, `#sideloading`, `#mobile regulation`

---

<a id="item-tech-news-8"></a>
### [Feng Ji: AI may polarize content industry and squeeze mid-tier creators](https://mp.weixin.qq.com/s/aDeB86NekHDGranQ_aurmQ) ⭐️ 6.0/10

Game Science founder and Black Myth: Wukong producer Feng Ji published an approximately 8,000-character essay arguing that AI may widen polarization in the content industry and affect most people who make a living from it. He argues that once content production is no longer scarce, user attention and social consensus become scarcer, pushing users toward familiar IP and trusted companies while mid-tier creators&\#x27; profits thin out or disappear. He also proposes extracting a public dividend from the excess wealth created by AI replacing human labor and distributing it equally, while keeping distribution according to work as the main principle. The essay says he tested a batch of browser games generated by Anthropic&\#x27;s Claude Fable 5.2 and that many exceeded his expectations; the model name could not be independently verified from the supplied material.

telegram · zaihuapd · Nov 28, 11:19

**「Context」** Feng Ji is the founder of Game Science and producer of Black Myth: Wukong, the action RPG that brought the studio international attention. The model he describes testing, Claude Fable 5.2, was announced by Anthropic on November 9, 2026, with the company citing improvements in coding, reasoning, and vision over its predecessor; Anthropic&\#x27;s documentation lists it as available through the Claude API and on Google Cloud and Microsoft Foundry. That release is the immediate backdrop for Feng&\#x27;s essay, which generalizes from his hands-on experience generating browser games with the model to a claim about how AI affects labor across the content industry.

**「Impact」** For mid-tier content creators and studios, Feng&\#x27;s argument implies that raw output is less defensible than owned IP, trusted brands, and direct audience relationships.

<details><summary>References</summary>
<ul>
<li><a href="https://platform.claude.com/docs/en/models/fable-5-2/overview">Claude Fable 5.2 - Claude Platform Docs</a></li>
<li><a href="https://www.anthropic.com/claude-fable-and-mythos-5-2">Introducing Claude Fable 5.2 and Claude Mythos 5.2 \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI and labor`, `#content industry`, `#game industry`, `#AI economics`, `#commentary`

---

<a id="item-tech-news-9"></a>
### [Unverified Claims of RSA-Breaking Algorithm at Top AI Labs Circulate](https://www.nature.com/articles/d41586-026-03875-6) ⭐️ 6.0/10

Multiple computer scientists say some leading AI laboratories may have found an algorithm capable of breaking RSA and other public-key cryptosystems in polynomial time, but the claim remains unconfirmed, with no algorithmic details or independent verification reported. Computer scientist Scott Aaronson said he believes a lab has achieved a significant breakthrough but is unsure of the specifics. The report notes that public-key cryptography protects online banking and private communications, and that any real-world threat would depend on the scope and runtime efficiency of such an algorithm. Theoretical results published this week by Anthropic and OpenAI suggest many similar problems may still be hard to solve efficiently.

telegram · zaihuapd · Nov 28, 16:41

**「Background」** RSA rests on the assumed difficulty of factoring large integers and the related discrete-logarithm problem, which is why press coverage of the rumor notes that a fast factoring method would affect HTTPS, digital signatures, payment security and cryptocurrencies. Horizon&\#x27;s 26 November digest had already recorded that Google Research published a collection of papers covering integer factorization and discrete logarithms, but with no abstracts, methods or complexity claims, so it was not established whether any of that work bore on deployed public-key systems. Reporting on the current rumor has likewise found no laboratory confirming a break.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-research/google-research/tree/master/cogentic_research_papers">2026-11-26 — Google Research posts papers on integer factorization and discrete logarithms</a></li>
<li><a href="https://cybernews.com/ai-news/anthropic-openai-encryption/">RSA encryption fears grow over rumored AI breakthrough</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#RSA`, `#AI research`, `#security`, `#unconfirmed rumor`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache v0.5.9rc2: KV-Cache Serving Updates and gRPC Migration](https://github.com/LMCache/LMCache/releases/tag/v0.5.9rc2) ⭐️ 7.0/10

LMCache v0.5.9rc2 is a release candidate for the LMCache KV-cache serving layer. It brings multiprocess and gRPC transport changes, cache-transfer and lookup optimizations, new platform backends, CI/testing updates, and bug fixes.

github · travisVux · Nov 28, 01:11

**「Problem Solved」** Distributed KV-cache reuse carries overhead from repeated host staging, padded-I/O bounce copies, serialized peer lookups, large inline transfers, and lookup stalls. This release targets those costs by staging a repeated chunk once per retrieve step, avoiding padded-I/O copies, sending large transfers in pages, chaining peer lookup RPCs, bounding L2 prefetch with an L1 retained-bytes budget, and quarantining raw-block slots after unrecovered NVMe read errors. It also makes gRPC the default multiprocess transport and deprecates ZMQ.

**「Ecosystem Context」** LMCache sits in the LLM serving stack as a KV-cache layer that stores and reuses KV states across requests, spanning GPU, CPU DRAM, and local disk, and integrating with engines such as vLLM \(tool-1-1, tool-1-2\). That places v0.5.9rc2 in serving infrastructure rather than model training. As a release candidate, it reads less as one architectural break and more as consolidation: the changelog makes gRPC the default multiprocess transport and deprecates ZMQ, while also landing multiprocess configuration and observability changes, paged large transfers, RawBlock padded-I/O copy avoidance, MLA fingerprint fixes, multi-chunk-size work, and platform coverage such as Enflame GCU and Ascend NPU documentation. The practical effect is continued hardening of KV-cache serving for distributed, multi-backend deployments; because this is an RC, the gRPC switch and related refactors are the main ecosystem-facing change.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacamp.com/tutorial/lmcache-tutorial">LMCache Tutorial: Build a Scalable KV Cache Layer for LLM Inference</a></li>
<li><a href="https://landscape.jimmysong.io/projects/lmcache/">LMCache | AI Native Landscape</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM serving`, `#inference`, `#gRPC`, `#MLA`, `#release candidate`

---

<a id="item-ai-projects-2"></a>
### [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

LMCache published nightly ROCm 7.2 wheels built from \`dev\` on 2026-11-28 for AMD Instinct gfx942 and gfx950, ABI-matched to the upstream \`vllm/vllm-openai-rocm\` container with torch 2.13 and cp312.

github · github-actions\[bot\] · Nov 28, 07:48

**「Problem Solved」** It gives AMD Instinct users a prebuilt LMCache package that matches the vLLM ROCm container’s ABI, reducing the need to build from source or resolve compatibility issues when adding LMCache to an existing vLLM ROCm deployment. This is a routine nightly build artifact rather than a documented feature or performance update.

**「Ecosystem context」** LMCache is a KV cache layer for LLM serving that reuses KV caches of recurring text across GPU, CPU DRAM, and local disk, treating cache as persistent reusable knowledge rather than temporary state \(tool-1-3, tool-1-2\). On AMD, vLLM can be deployed via prebuilt ROCm Docker images or pip \(tool-2-1\), with ROCm/vllm image tags published upstream \(tool-2-3\); PyTorch on ROCm supplies the mixed-precision and collective stack for these environments \(tool-2-2\). This nightly release packages LMCache from \`dev\` as ROCm 7.2 wheels for gfx942/gfx950, ABI-matched to the upstream \`vllm/vllm-openai-rocm\` container \(torch 2.13, cp312\), so it fits the container-based AMD serving path. It is a routine nightly artifact, not a documented major feature or optimization, and no community comments are available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gitgenius.co/repos/LMCache/LMCache">LMCache : Supercharge Your LLM with the Fastest KV Cache Layer</a></li>
<li><a href="https://landscape.jimmysong.io/projects/lmcache/">LMCache | AI Native Landscape</a></li>
<li><a href="https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/inference/vllm.html">vLLM inference and serving on ROCm — AMD ROCm AI Ecosystem</a></li>
<li><a href="https://rocm.docs.amd.com/projects/install-on-linux/en/develop/install/3rd-party/pytorch-install.html">PyTorch on ROCm installation — ROCm installation (Linux) - AMD</a></li>
<li><a href="https://hub.docker.com/r/rocm/vllm/tags">rocm/vllm - Docker Image</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#vLLM`, `#LLM inference`, `#KV cache`, `#AMD Instinct`, `#nightly build`

---

<a id="item-ai-projects-3"></a>
### [LMCache v0.5.9rc2 Intel XPU/SYCL Wheel](https://github.com/LMCache/LMCache/releases/tag/v0.5.9rc2-xpu) ⭐️ 6.0/10

LMCache published an Intel XPU/SYCL wheel for v0.5.9rc2, built against a pinned torch-xpu and oneAPI toolchain. It is intended for installation in upstream Intel vLLM XPU containers.

github · github-actions\[bot\] · Nov 28, 03:20

**「Problem Solved」** The release addresses platform packaging and hardware enablement for LMCache&\#x27;s KV-cache layer on Intel XPU. By providing a prebuilt wheel tied to a specific torch-xpu/oneAPI build, it simplifies installation in Intel vLLM XPU containers; the item does not describe code changes or performance results.

**「Background and impact」** LMCache sits alongside vLLM as a KV-cache layer; vLLM’s documentation shows it being used for disaggregated prefilling, CPU offloading, and KV-cache sharing. This v0.5.9rc2-xpu artifact is a platform-specific wheel for an existing release candidate, not a new feature or code change: it is built against a pinned torch-xpu plus oneAPI toolchain and binds at runtime to host oneAPI/SYCL libraries.

Its impact is hardware enablement and packaging. It gives teams running upstream Intel vLLM XPU containers a prebuilt installation path for LMCache on Intel XPU/SYCL stacks. Because the source provides only build/install details—no performance data, validation results, or functional changes—it should be treated as broadening platform availability within the v0.5.9rc2 line rather than a major release.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/v0.9.2/examples/others/lmcache.html">LMCache - vLLM</a></li>
<li><a href="https://github.com/LMCache/LMCache/releases">Releases · LMCache/LMCache · GitHub</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#inference`, `#KV cache`, `#vLLM`, `#Intel XPU`, `#SYCL`, `#release`, `#packaging`

---

<a id="item-ai-projects-4"></a>
### [LMCache v0.5.9rc2 ROCm 7.2 Wheel for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/v0.5.9rc2-rocm) ⭐️ 6.0/10

LMCache published a prebuilt ROCm 7.2 wheel for its v0.5.9 release candidate, built for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\) and ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\).

github · github-actions\[bot\] · Nov 28, 03:20

**「Problem solved」** LMCache&\#x27;s job is to move KV cache out of scarce GPU memory during LLM inference. Without a prebuilt wheel, an AMD user has to compile it against the exact ROCm and torch stack running inside the serving container; any ABI mismatch with the vLLM ROCm image breaks the install or forces a rebuild. This wheel removes that step: it is compiled for ROCm 7.2 and the container&\#x27;s torch 2.13 / cp312 ABI, so it can be added with a single \`pip install ... --no-deps\` command against the release&\#x27;s wheel assets, leaving the container&\#x27;s existing packages untouched. Note this is a packaging artifact for a release candidate — the source lists no new features or performance numbers.

**「Background &amp; Impact」** LMCache is an open-source KV cache layer that extracts KV caches produced by inference engines such as vLLM and SGLang, stores them outside GPU memory, and shares them across engines and queries \(tool-1-1, tool-1-2\). Documented workflows include offloading the KV cache to CPU memory for offline inference with vLLM \(tool-1-3\). This places LMCache in the serving-infrastructure layer between LLM engines and memory/storage tiers, where KV cache footprint is a central operational concern.

This item is a platform-enablement artifact rather than a feature release: a v0.5.9rc2 ROCm 7.2 wheel for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), built for torch 2.13 and cp312, and ABI-matched to the upstream vllm/vllm-openai-rocm image. Its practical significance is distribution and hardware reach: AMD users can install LMCache into an existing vLLM ROCm container with pip --no-deps, reducing the need to assemble a compatible build themselves. Because it is a release candidate and the notes provide no feature or performance data, the impact is limited to packaging and AMD support, not new caching behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2510.09665">[2510.09665] LMCache: An Efficient KV Cache Layer for ...</a></li>
<li><a href="https://arxiv.org/html/2510.09665v2">LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>
<li><a href="https://docs.lmcache.ai/getting_started/quickstart/offload_kv_cache.html">Example: Offload KV cache to CPU | LMCache</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD`, `#vLLM`, `#LLM inference`, `#release candidate`, `#wheel packaging`

---

<a id="item-ai-projects-5"></a>
### [LMCache Nightly RBLN NPU Wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

LMCache published a nightly wheel built from its dev branch for Rebellions RBLN NPUs. It installs alongside host-provided torch-rbln 0.12.0, rebel-compiler, and the RBLN driver, which are not bundled.

github · github-actions\[bot\] · Nov 28, 07:34

**「Problem Solved」** It fills a platform-packaging gap for running LMCache’s KV-cache layer on Rebellions NPUs. The wheel is explicitly not self-contained: engineers must install it into an environment that already has torch-rbln, rebel-compiler, and the RBLN driver, keeping those vendor components host-owned rather than duplicating them in the package.

**「Ecosystem context」** LMCache sits in the LLM inference stack as a KV-cache management layer, making transient KV state reusable and persistent across serving engines. This nightly RBLN wheel extends that layer to Rebellions NPUs: it is built from \`dev\` against torch-rbln 0.12.0 and torch 2.13.0+cpu, while torch-rbln, rebel-compiler, and the RBLN driver remain host-provided. The update is primarily platform packaging and portability rather than a major feature or performance release. It signals broader hardware coverage for KV-cache reuse beyond GPUs, with RBLN’s ATOM accelerator aimed at inference workloads; as a nightly artifact, it remains pre-release packaging.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://opendeer.net/en/repo/lmcache/lmcache">lmcache · OpenDeer - Open Source Project Discovery</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>
<li><a href="https://rebellions.ai/developers/">Developers - Rebellions</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#nightly release`, `#wheel`

---

<a id="item-ai-projects-6"></a>
### [LMCache v0.5.9rc2 ROCm Wheel Release](https://github.com/LMCache/LMCache/releases/tag/v0.5.9rc2-rocm-torch210) ⭐️ 5.0/10

Prebuilt ROCm wheel for LMCache v0.5.9rc2, pinned to AMD PyTorch 2.10.0 and ROCm 7.2.4, with gfx942/gfx950 GPU code objects and a matching C++ ABI.

github · github-actions\[bot\] · Nov 28, 03:15

**「Problem Solved」** Building LMCache for AMD ROCm PyTorch requires exact compatibility across the torch runtime, ROCm version, Python platform, C++ ABI, and GPU architectures. This wheel removes that build burden by providing a tested binary for the pinned container, avoiding source builds and ABI mismatch issues.

**「Background &amp; Impact」** LMCache is a KV-cache management layer for LLM inference, sitting beneath serving engines such as vLLM. It stores reusable KV chunks keyed by prefix hash across CPU DRAM, local NVMe, and remote backends including Mooncake, Redis, and S3, allowing cached context to be reused instead of recomputed \(tool-1-1, tool-1-2\). This ROCm-tagged artifact does not introduce a new cache algorithm or serving feature; it packages LMCache v0.5.9rc2 for a tightly pinned AMD stack—PyTorch 2.10.0+rocm7.2.4, ROCm 7.2.4, cp312, CXX11 ABI=1—with gfx942/gfx950 code objects. Its ecosystem value is compatibility: AMD GPU operators get a wheel matched to an exact PyTorch/ROCm ABI, reducing build friction. But the rc2 label and exact container pin make it a targeted pre-release build, not a general-availability milestone. A prior v0.5.3 announcement also listed prebuilt ROCm gfx942/gfx950 wheels, so this continues LMCache’s AMD packaging line \(tool-1-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://inferencex.semianalysis.com/agentx/optimizations/lmcache">LMCache Agentic Optimizations | InferenceX by SemiAnalysis</a></li>
<li><a href="https://www.linkedin.com/posts/lmcache-lab_lmcache-llminference-opensource-activity-7491182605967446016-g_DL">LMCache v0.5.3 Released with New Model Support and Cache ...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#wheel`, `#release`, `#LLM inference`, `#KV cache`, `#AMD`, `#PyTorch`

---

<a id="item-ai-projects-7"></a>
### [LMCache v0.5.9rc2 RBLN NPU Wheel](https://github.com/LMCache/LMCache/releases/tag/v0.5.9rc2-rbln) ⭐️ 5.0/10

A Rebellions RBLN NPU wheel variant of LMCache v0.5.9rc2, built against torch-rbln 0.12.0 and torch 2.13.0+cpu. It is an RC package for environments that already provide torch-rbln, rebel-compiler, and the RBLN driver.

github · github-actions\[bot\] · Nov 28, 03:18

**「Problem Solved」** Deploying LMCache on Rebellions RBLN NPUs requires a compatible platform-specific build. This wheel provides that packaging for v0.5.9rc2 while leaving torch-rbln, rebel-compiler, and the RBLN driver host-owned rather than bundling them.

**「Background &amp; Impact」** LMCache is an open-source KV cache management layer for LLM inference, positioning itself as a de-facto standard for KV cache handling and as AI-native memory that can be stored, compressed, searched, and reused across a cluster, including cross-worker and cross-engine transfer for distributed inference \(tool-1-1, tool-1-2\). Its enterprise-scale work targets the fact that engines manage KV cache at page granularity, typically 20 KB–63 KB for models such as Llama, Qwen and GPT-OSS \(tool-1-3\).

This item is not a core architectural or performance change: it is a platform-specific wheel of LMCache v0.5.9rc2 built for Rebellions RBLN NPUs against torch-rbln 0.12.0 \(torch 2.13.0+cpu\), published as an RC. Its ecosystem role is hardware enablement — torch-rbln is the PyTorch extension that exposes Rebellions NPU compute through eager, define-by-run execution across development, deployment and serving \(tool-2-1, tool-2-2\). Packaging an LMCache wheel on top of that stack signals that KV cache reuse is being ported beyond the mainstream GPU path to alternative accelerators.

The distribution choice matters as much as the port: torch-rbln, rebel-compiler and the RBLN driver remain host-owned and are not bundled, so installation assumes an environment already provisioned with them. That keeps the wheel small and avoids coupling LMCache to a specific compiler or driver version, but pushes compatibility risk onto the host — and, as an RC variant tied to a specific torch-rbln version, its practical performance and stability on RBLN hardware are not evidenced in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://arxiv.org/pdf/2510.09665">LMCache : An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch-rbln · PyPI</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#KV cache`, `#inference`, `#NPU`, `#hardware support`, `#release candidate`, `#LMCache`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [Algo Lab: 86 Free Step-by-Step Algorithm Visualization Lessons](https://x.com/dotey/status/2126782185541689809) ⭐️ 7.0/10

A post by 宝玉 recommends Algo Lab, a free algorithm-visualization site from developer Dilum Sanjaya, launched on November 22 and shared on X on November 28. The premise is that algorithms are hard to learn because it is difficult to picture in your head how pointers move and values swap places. Algo Lab draws each data structure and algorithm as a three-dimensional diagram, and each click of a &quot;next step&quot; button advances the picture by one step.

The site is free, requires no registration, and opens in desktop and mobile browsers; the interface can be switched to Simplified Chinese. Lessons pair the animation with pseudocode shown alongside, highlighting the lines that correspond to the current step.

Concrete examples from the post:

\- Quicksort: eight numbered blocks sit in a row, the last marked as the pivot. As you click, pointers i and j move beneath the blocks, values smaller than the pivot are swapped to the left one by one, and the pivot finally lands in its correct position.
\- Shortest path: five nodes are connected by edges labeled with distances. At each step a table updates the best known distance from A, filling in from infinity toward the final answer.
\- LRU cache: the lesson explains why a linked list and a hash map are paired — the list records order, while the hash map finds a given entry immediately.

Some lessons add an &quot;in the real world&quot; note; the dynamic array lesson, for instance, points out that Python&\#x27;s list, Java&\#x27;s ArrayList, and C++&\#x27;s vector are all this same structure.

The curriculum has 86 lessons across 14 units, starting with Big O notation and recursion and moving through arrays, linked lists, stacks and queues, hashing, trees, heaps, graphs, sorting and searching, then greedy algorithms, backtracking, dynamic programming, and bit manipulation, ending with P versus NP. Graphs is the largest unit at 13 lessons, running from breadth-first search to minimum spanning trees. The site is available in 21 languages — one more than his introduction-to-electronics site from the previous month, with Hindi added.

Algo Lab is one of a series of free learning sites Dilum has built over the past month or so, alongside Arduino, ESP32, an electronics primer, illustrated networking protocols, and system design. Hosting costs are sponsored by Vercel. The post links to the site via a shortened URL.

twitter · 宝玉 · Nov 28, 20:56

**「Background」** Algo Lab is a free, browser-based algorithm visualization project that 宝玉 recommends in the source post. According to the post, developer Dilum Sanjaya launched it on November 22; it requires no registration and works in desktop and mobile browsers. It offers 86 lessons across 14 units, starting with Big O notation and recursion and proceeding through arrays, linked lists, stacks and queues, hashing, trees, heaps, graphs, sorting and searching, greedy algorithms, backtracking, dynamic programming, and bit manipulation, ending with P versus NP. The graph unit is the largest, with 13 lessons. Lessons animate data structures step by step, synchronize pseudocode highlighting with the current step, and sometimes add real-world notes—for example, identifying Python’s list, Java’s ArrayList, and C++’s vector as dynamic arrays. The interface supports 21 languages, including Simplified Chinese. The post describes Algo Lab as one of several free learning sites Sanjaya has recently built and says Vercel sponsors its hosting.

Algo Lab enters an established niche. Algorithm Visualizer describes itself as an interactive online platform that visualizes algorithms from code, while VisuAlgo was conceived in 2011 by National University of Singapore associate professor Steven Halim to help students learn data structures and algorithms at their own pace. These are external reference points for the broader category, not evidence about how Algo Lab compares feature by feature.

No community comments were available in the supplied material, so there is no public reaction or discussion to summarize. The source post itself is a detailed recommendation rather than a comparative review.

<details><summary>References</summary>
<ul>
<li><a href="https://algorithm-visualizer.org/">Algorithm Visualizer is an interactive online platform that visualizes ...</a></li>
<li><a href="https://visualgo.net/">visualising data structures and algorithms through animation - VisuAlgo</a></li>

</ul>
</details>

**Tags**: `#algorithms`, `#visualization`, `#education`, `#free-tools`, `#learning-resources`, `#computer-science`

---

<a id="item-twitter-news-2"></a>
### [Stripe early data: agentic commerce spend doubled on Black Friday, up nearly 100x since September](https://x.com/venturetwins/status/2126769979509149838) ⭐️ 7.0/10

Justine Moore \(@venturetwins\) shared early Stripe data on agentic commerce during Black Friday, describing it as a notable signal for the emerging category.

According to the post, agentic spend — purchases made through AI agents — doubled compared with the prior Friday and was up nearly 100x from September 2026. Moore also cited Stripe data showing that one-third of shoppers who bought through an agent were making their first-ever agentic purchase, suggesting the channel is still drawing in new users rather than only repeat adopters.

Why it matters: the figures point to rapid acceleration in agent-mediated shopping, a category that payment processors are beginning to track separately. The first-time-buyer share is arguably the more strategically interesting metric, since it implies agentic checkout is broadening beyond early experimenters.

Caveats: the numbers come from a single social media post summarizing Stripe data, without a published methodology, baseline definitions, or absolute dollar volumes. &quot;Agentic spend&quot; is not defined in the post, and the September-to-Black Friday comparison spans a short window from a small base, which can magnify percentage growth. The figures should be treated as directional early signals rather than audited benchmarks.

twitter · Justine Moore · Nov 28, 20:07

**「Background」** Agentic commerce refers to shopping and payment flows in which AI agents act on behalf of consumers. Justine Moore’s post cites early Stripe data from Black Friday: agentic spend doubled from the prior Friday, rose nearly 100x from September, and one-third of shoppers who bought through an agent were making their first agentic purchase. The post does not include absolute spend figures, a definition of what counts as agentic spend, or methodology.

The Black Friday update follows earlier Stripe signals during the holiday run-up. A Nov. 20 post from Stripe’s Ernie Tedeschi said the company was tracking consumer agentic commerce ahead of the first holiday season with agents shopping and that agentic payments were growing fast \(tool-2-2\). Subsequent coverage of Stripe data described roughly 80x growth since September and noted that about a third of agentic spending went to retail \(tool-2-1, tool-2-3\). The Black Friday post’s nearly 100x figure is therefore an update to a fast-moving series, but the underlying methodology remains undisclosed in the source.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/over-half-agentic-shoppers-buy-again-new-stripe-mckinsey-roger-dunn-qgaxc/">Agentic Commerce Statistics 2026 From Stripe and McKinsey</a></li>
<li><a href="https://x.com/ernietedeschi/status/2123852064027471901">Ernie Tedeschi on X: &quot;The agentic story on the eve of the ...</a></li>
<li><a href="https://searchmention.com/blog/agentic-commerce-black-friday-stripe-data">Agentic Commerce Before Black Friday: Stripe&#x27;s Data ...</a></li>

</ul>
</details>

**Tags**: `#agentic-commerce`, `#stripe`, `#black-friday`, `#industry-data`, `#ai-agents`

---

<a id="item-twitter-news-3"></a>
### [Nikita Bier: Agent Apps Blocked by Basic Bot Detection, Fixed With Custom Chromium](https://x.com/nikitabier/status/2126734812371369984) ⭐️ 6.0/10

Nikita Bier reports that his AI agent apps were repeatedly blocked during ordinary web browsing — specifically around Black Friday shopping, travel sites, and banking — to the point where he says &quot;basically half the internet wasn&\#x27;t accessible.&quot; After inspecting the browsers those agents were using, he concluded they were emitting &quot;the most basic signals that X used to detect bots,&quot; referring to the signals X/Twitter historically used in its own bot detection. His fix was to run a custom Chromium browser that suppresses those signals, hosted on a Mac Mini on his own home network. With that setup, he says the agents &quot;can now browse any site and the apps are actually useful.&quot;

The anecdote points at a practical friction in agentic browsing: automation stacks tend to expose telltale fingerprints — headless or automation-controlled browser flags, non-standard user agents, and datacenter IP addresses — that anti-bot services flag before a page ever renders. Bier&\#x27;s approach addresses two of those layers at once: masking the browser-level signals and using a residential connection rather than a cloud host.

The post is a first-person observation rather than a technical write-up. It does not name the affected sites or services, identify which signals were being leaked, or describe how the custom Chromium build hides them, so the method is not reproducible from the post alone. The claim that the agents can now &quot;browse any site&quot; is the author&\#x27;s own account and is unverified. No community discussion was available alongside the item.

twitter · Nikita Bier · Nov 28, 17:47

**「Background: agent apps and bot detection」** \*\*Summary.\*\* Nikita Bier writes that his agent apps were repeatedly blocked during ordinary web browsing—Black Friday shopping, travel, and banking—to the point that “basically half the internet” was inaccessible. After inspecting the browsers those apps used, he says they were emitting the basic signals X uses to detect bots. He now runs the apps through a custom Chromium browser on a Mac Mini on his own network that hides those signals; he reports that they can browse any site and are actually useful. The post does not name the apps, affected sites, detection vendors, or the exact signals being hidden, and it provides no reproducible setup. The account is therefore an anecdote rather than a technical audit.

\*\*Background.\*\* Browser-based AI agents are subject to many of the same anti-bot and fraud checks as other automated clients. Bier’s complaint is that ordinary agent use—shopping, travel, banking—was being treated as suspicious rather than that the agents were performing abusive or high-volume tasks. His fix is a full browser instance with detection signals suppressed, run from a home network.

That approach sits alongside broader industry work on browsers built specifically for agents. A Horizon digest dated 2026-11-15 archived Cloudflare’s Kitesurf, described as an Apache-2.0-licensed stateless browser for AI agents built on Cloudflare Workers; it parses HTML, processes CSS, and executes JavaScript without browser containers, with Cloudflare claiming lower CPU and memory use than Chromium and on-demand scaling across Workers. The digest date is not a verified event date. Kitesurf is architecturally different from Bier’s described setup: it is a lightweight agent browser rather than a custom Chromium instance focused on hiding bot-detection signals.

\*\*Community discussion.\*\* No community comments were available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Cloudflare-Kitesurf-Open-Source">2026-11-15 — Cloudflare Open-Sources Kitesurf AI Agent Browser</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#browser automation`, `#bot detection`, `#Chromium`, `#web browsing`

---