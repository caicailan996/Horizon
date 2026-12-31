---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 71 items, 25 important content pieces were selected

---

**Technology News**
1. [Open-Source UEFI Tool Unlocks Disabled RTX 40-Series GPU Cores](#item-tech-news-1) ⭐️ 8.0/10
2. [NIST Crypto Transition Page Prompts Debate Over Post-Quantum Timelines](#item-tech-news-2) ⭐️ 7.0/10
3. [Ladybird releases Windows alpha for its from-scratch browser engine](#item-tech-news-3) ⭐️ 7.0/10
4. [USB-C Charging Interoperability and Cable Diagnostics Explained](#item-tech-news-4) ⭐️ 7.0/10
5. [Holiday Website Shutdown List Prompts Security and Disclosure Debate](#item-tech-news-5) ⭐️ 7.0/10
6. [Unverified claim of 26-year-old glibc local root flaw](#item-tech-news-6) ⭐️ 7.0/10
7. [Alibaba Releases Qwen-Audio-4 Speech Models, Claims Top TTS Rankings](#item-tech-news-7) ⭐️ 7.0/10
8. [An illustrated guide to how LLMs work](#item-tech-news-8) ⭐️ 6.0/10
9. [NYT report alleges SpaceX used Anthropic AI to train Grok](#item-tech-news-9) ⭐️ 6.0/10
10. [LWN reviews Paperless-ngx, an open-source document manager](#item-tech-news-10) ⭐️ 6.0/10
11. [Qwen releases Qwen-Image-3.5 for image generation and editing](#item-tech-news-11) ⭐️ 6.0/10
12. [Xiaomi Announces Xiaomi-Robotics-2, Claims 20-Hour Factory Operation](#item-tech-news-12) ⭐️ 6.0/10
13. [Google app 17.88 code hints at Gemini Live real-time Android app control](#item-tech-news-13) ⭐️ 6.0/10
14. [China Issues First Mandatory National Standard for L2 Driver Assistance, Effective 2027](#item-tech-news-14) ⭐️ 6.0/10
15. [Greece to Ban Under-15s From Social Media on January 1](#item-tech-news-15) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache v0.6.0: gRPC-Only Transport and Wider Hardware/Storage Support](#item-ai-projects-1) ⭐️ 8.0/10
2. [LMCache v0.6.0-rocm](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache v0.6.0-xpu: Intel XPU/SYCL Wheel Build](#item-ai-projects-3) ⭐️ 6.0/10
4. [LMCache v0.6.0 ROCm/PyTorch 2.10 Wheel Release](#item-ai-projects-4) ⭐️ 6.0/10
5. [LMCache v0.6.0-rbln: KV-Cache Offloading Wheel for Rebellions RBLN NPUs](#item-ai-projects-5) ⭐️ 6.0/10
6. [LMCache Releases Nightly ROCm 7.2 Wheels](#item-ai-projects-6) ⭐️ 5.0/10
7. [LMCache Publishes Nightly RBLN NPU Wheel \(torch-rbln 0.12.0\)](#item-ai-projects-7) ⭐️ 5.0/10

**Financial News**
1. [China&\#x27;s Market Regulator Issues Ten Rules on Food-Delivery Subsidies](#item-finance-news-1) ⭐️ 8.0/10
2. [甲骨文据报向博通借款至多157亿美元采购OpenAI定制芯片](#item-finance-news-2) ⭐️ 7.0/10
3. [中国监管机构赴比亚迪、赛力斯等企业督导优化供应商账期](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Open-Source UEFI Tool Unlocks Disabled RTX 40-Series GPU Cores](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

An open-source GitHub tool, nv-uefi-unlocker, reportedly activates compute units that NVIDIA ships disabled on several RTX 40-series cards by modifying temporary registers during the UEFI boot stage, without card modification or VBIOS flashing; power-cycling returns the GPU to its factory configuration. Community testing cited by Tom&\#x27;s Hardware claims an RTX 4050 mobile part gains 20% more cores, reaching 3,072 approaching RTX 4060 levels with a 13% benchmark increase, while an RTX 4080 is reported to match an RTX 4080 Super and an RTX 4090 reaches 16,896 cores. The tool cannot circumvent physical fuses and does not change memory specifications, and it requires adjusting Secure Boot settings, so it is recommended only for experienced users. These results come from community testing rather than independent verification.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** The nv-uefi-unlocker project is an existing UEFI pre-driver GPU unlocker; Tom&\#x27;s Hardware notes that it previously lifted certain half-speed AI-math limits on select Nvidia cards. Its RTX 40-series use extends that firmware-level approach to disabled compute units, targeting restrictions that can be temporarily overridden rather than only irreversible fuse limits.

**「Impact」** Users attempting the unlock must change Secure Boot settings, and because the change lasts only until the next power cycle it cannot be treated as a permanent upgrade. Gains are also capped by unchanged memory specifications and by physically fused-off units, so owners should expect partial rather than full tier-jumping performance.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/ nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX ... | Tom &#x27; s Hardware</a></li>

</ul>
</details>

**Tags**: `#GPU modding`, `#NVIDIA RTX 40`, `#UEFI`, `#open-source tool`, `#hardware hacking`

---

<a id="item-tech-news-2"></a>
### [NIST Crypto Transition Page Prompts Debate Over Post-Quantum Timelines](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

The submission links to NIST&\#x27;s cryptographic algorithm transition page, but no page text was supplied, leaving the concrete details to commenter excerpts. One commenter quoted the page as deprecating RSA and elliptic-curve cryptography on P-384 and larger curves after December 31, 2028, while another described the notable change as aggressive timelines for becoming fully post-quantum rather than merely using larger curves. One commenter&\#x27;s reading was that a 2032 timeline remains tied to the quantum threat rather than an expected AI-induced break of RSA or P-384/521. These are community readings of the page, not confirmed NIST statements in the provided material.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Earlier NIST acceleration notice」** Horizon’s December 6, 2026 digest reported that NIST had said it would soon publish a revised schedule to accelerate retirement of quantum-vulnerable encryption standards, but gave no release date or details of the new timeline. That earlier statement followed NIST’s assessment of research reported by Anthropic and left open how quickly RSA and elliptic-curve cryptography would be deprecated, which is the issue the current transition page and discussion are trying to clarify.

**「Impact」** Security teams that still depend on RSA or P-384 and larger elliptic-curve cryptography have a concrete planning marker in the quoted post-2028 deprecation date, but because the primary page text is absent here, they should verify the exact scope and dates with NIST before changing migration roadmaps.

**「Community Discussion」** Commenters debated whether the timeline is realistic: one argued that deprecating RSA and P-384 and larger ECC only after 2028 is far too slow for the current fast-moving risk environment, while another treated the dates as consistent with earlier quantum-focused recommendations. Others speculated, without evidence, that NIST might announce something more concrete in mid-January and that real-world Diffie-Hellman attacks could appear in the first half of 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">2026-12-06 — NIST to accelerate retirement of quantum-vulnerable encryption standards</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#cryptographic transitions`, `#RSA/ECC`, `#security engineering`

---

<a id="item-tech-news-3"></a>
### [Ladybird releases Windows alpha for its from-scratch browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird has released an alpha build of its from-scratch, non-Chromium browser engine for Windows. The supplied announcement does not list a version number, system requirements, or performance benchmarks, so the Windows build should be treated as early-stage.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independent browser engine written from scratch rather than forked from Chromium, Gecko or WebKit, according to the project. Horizon&\#x27;s 24 November 2026 digest reported that Ladybird had released its first alpha, the first public milestone for the engine, but noted that the supplied material did not specify supported platforms.

**「Impact」** For Windows users and developers, the alpha provides a native build for testing Ladybird and reporting broken sites from within the browser, expanding the pool of crash and compatibility feedback. The project warns that some websites will not work and that crashes are expected, so Windows testing should be treated as experimental rather than a mainstream-browser replacement.

**「Community discussion」** Commenters welcomed the progress and argued that Ladybird&\#x27;s small runtime, embedding APIs, and license could make it a viable non-Chromium option for embedded web content; one reported using it as a render backend in a terminal graphics framework. Others reported that intensive canvas and WebAssembly sites were somewhat slower than Chrome on macOS, that memory use rose from 112 MB when started empty to about 1.5 GB with several heavy sites open before dropping to 180 MB, and that uBlock Origin could be loaded as an extension.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/posts/alpha/">2026-11-24 — Ladybird browser engine enters alpha</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**Tags**: `#browsers`, `#web-engines`, `#open-source`, `#Ladybird`, `#Windows`

---

<a id="item-tech-news-4"></a>
### [USB-C Charging Interoperability and Cable Diagnostics Explained](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical write-up, “Down the USB-C rabbit hole,” examines the complexity of USB-C charging and power-delivery interoperability. The accompanying Hacker News discussion focuses on noncompliant devices, tools for identifying cable capabilities, and charging negotiation behavior in multi-port chargers. Commenters also describe the practical appeal of standardizing on USB-C while noting that compatibility still varies by device and charger.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Background」** USB-C charging relies on Power Delivery negotiation between the device, charger, and cable, so hardware that does not implement the expected behavior can fail to charge or force renegotiation of other attached devices. The EU&\#x27;s Common Charger Directive has required USB-C charging on new mobile phones and other covered devices since 28 December 2024, with the requirement extending to laptops on 28 April 2026, making interoperability across chargers and cables more relevant in practice.

**「Impact」** For users trying to standardize on USB-C, charger and cable compatibility cannot be assumed per device: commenters report USB-C devices that fail on PD-compliant chargers and multi-port chargers that renegotiate all ports when one device is unplugged. Practical mitigations include checking cable capabilities with diagnostic tools and keeping a fallback USB-A-to-USB-C cable for devices that do not negotiate correctly.

**「Community discussion」** Commenters reported that some inexpensive USB-C devices will not charge from compliant PD chargers—one attributed the issue to two resistors—and suggested carrying a USB-A-to-USB-C cable as a workaround. Others shared diagnostic tools such as whatcable on macOS and usbeehive/usbee on Linux, and described a multi-port Anker charger that caused an attached HomePod mini to reboot whenever a MacBook was unplugged because all ports were renegotiated.

<details><summary>References</summary>
<ul>
<li>power all your devices with a single USB-C charger : r/hardware - Reddit</li>
<li>The EU&#x27;s Universal USB-C Mandate: The April 2026 Laptop Deadline</li>

</ul>
</details>

**Tags**: `#USB-C`, `#power delivery`, `#hardware standards`, `#interoperability`, `#consumer electronics`

---

<a id="item-tech-news-5"></a>
### [Holiday Website Shutdown List Prompts Security and Disclosure Debate](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 7.0/10

A curated list of websites that shut down over the holidays drew a Hacker News thread in which commenters debated service shutdowns and disclosure during cyber incidents. Commenters cited DigitalOcean Paperspace being offline since Dec. 22 to investigate “suspicious activity,” Hanseatic Bank disclosing a cyber incident nine days after a Dec. 21 outage attributed to maintenance, and Australian government sites choosing security over availability. One commenter also reported automated vulnerability probing of small websites beginning Dec. 25.

hackernews · hubraumhugo · Dec 30, 10:37 · [Discussion](https://news.ycombinator.com/item?id=51117176)

**「Background」** Several closures in the list follow earlier incident disclosures: Erie Indemnity disclosed on Dec. 21 that an unauthorized third party had accessed and removed policy and claims data, then took online accounts and the mobile app offline while the scope remained unknown, and Hanseatic Bank kept its online banking and app offline over Christmas, citing security updates. Taking customer-facing systems offline during an investigation is a recognized containment step that trades availability for security.

**「Impact」** Customers of services that choose voluntary platform-wide shutdowns can lose console and API access even when data centers remain operational, as reported for DigitalOcean Paperspace, making availability a deliberate trade-off during incident response.

**「Community Discussion」** Commenters questioned whether an eight-day platform shutdown was justified for a “suspicious activity” investigation, and criticized Hanseatic Bank for describing a cyber incident as maintenance for nine days. Another commenter endorsed prioritizing security over availability for government sites, while others reported automated vulnerability scanning and slow communication from affected organizations.

<details><summary>References</summary>
<ul>
<li><a href="https://geopoliticsandempire.com/2026/12/28/cyber-christmas-pandemic-solution/">Cyber Christmas: The Cyber Pandemic is Here &amp; the Solution is...</a></li>
<li><a href="https://dfirwire.com/articles/erie-insurance-customers-lose-online-access-after-data-breach">Erie Insurance Data Breach Disrupts Online Services — DFIR Wire</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#incident-response`, `#service-outages`, `#threat-intelligence`, `#hacker-news`

---

<a id="item-tech-news-6"></a>
### [Unverified claim of 26-year-old glibc local root flaw](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 7.0/10

A social-media claim relayed on Telegram says a 26-year-old flaw in Linux&\#x27;s glibc library can let an ordinary user gain root without a password by changing a language setting, using UTF-7-related error messages to write memory with root privileges. The post credits an AI agent from Wakefield with discovering the issue while testing German error messages, and says the agent obtained root on Ubuntu, Debian, and Fedora. It also says the flaw was fixed on December 8 and urges users to update, but the item provides no CVE identifier, official advisory, affected versions, or reproduction details, so the claim remains unconfirmed.

telegram · zaihuapd · Dec 30, 05:37

**「Background」** glibc is the GNU C Library and handles locale- and charset-dependent rendering of program error messages. Wakefield&\#x27;s published research says its agents set \`LANGUAGE=de\` and \`OUTPUT\_CHARSET=UTF-7\` on Debian 12 and invoked \`su\` with invalid arguments, reaching root before any password prompt; BleepingComputer characterizes the underlying defect as a 26-year-old local privilege-escalation issue affecting default installations of major Linux distributions.

**「Impact」** Administrators of Debian, Ubuntu, RHEL, Fedora, Amazon Linux and Arch systems should prioritize updating the glibc package rather than treating this as a configuration issue: research traced to the bug identifies it as CVE-2026-136270 and notes that most systems remained vulnerable before patching. The trigger is an untrusted LANGUAGE environment variable entry containing &\#x27;/&\#x27;, which should make auditing setuid programs and restricting user-controlled locale environment variables part of incident response.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/">26-year-old Linux glibc flaw gives hackers root on most distros</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE- 2026 -136270 · Wakefield</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26-year-old glibc bug gives you root without a password</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc -cve- 2026 -136270: Read-only check for the glibc ...</a></li>

</ul>
</details>

**Tags**: `#Linux安全`, `#glibc漏洞`, `#本地提权`, `#漏洞修复`, `#AI辅助安全研究`

---

<a id="item-tech-news-7"></a>
### [Alibaba Releases Qwen-Audio-4 Speech Models, Claims Top TTS Rankings](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

Alibaba released the Qwen-Audio-4 family of speech models, covering real-time interaction \(Live\), text-to-speech \(TTS\) and speech recognition \(ASR\), and said part of the post-training ran on its in-house Pingtouge Zhenwu 810 chips. The TTS model is claimed to rank first globally on the Artificial Analysis leaderboard in both speech synthesis and voice cloning, though these positions are asserted by the company rather than independently verified in the report. Alibaba says the TTS model supports 138 languages and 24 dialects with a 2.16% Chinese error rate, and that all three models are available through APIs on the Qwen AI platform, with Live priced as low as 0.18 yuan per minute.

telegram · zaihuapd · Dec 30, 07:04

**「Background」** The Qwen-Audio-4 launch follows the earlier Qwen-Audio-3.1-TTS-Plus, which a third-party OrcaRouter comparison listed on Artificial Analysis&\#x27;s TTS arena at an Elo of 1,210, based on a December 1, 2026 reading.

**「API access and verification needs」** Developers can test the three models through the Qianwen AI Platform API, with Live priced from ¥0.18 per minute, so multilingual voice applications do not require self-hosting the models. However, the claimed No.1 TTS and voice-cloning rankings are Alibaba-reported and were not independently verified in the supplied material, so teams should validate quality on their own workloads before procurement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.orcarouter.ai/blog/qwen-audio-3-1-tts-plus-vs-fish-audio-drama-3">Qwen - Audio -3.1- TTS -Plus vs Fish Audio Drama 3: 138 Elo</a></li>

</ul>
</details>

**Tags**: `#speech synthesis`, `#speech recognition`, `#Qwen/Alibaba`, `#AI benchmarks`, `#AI hardware`

---

<a id="item-tech-news-8"></a>
### [An illustrated guide to how LLMs work](https://www.jonathanlhuang.com/llms/) ⭐️ 6.0/10

Jonathan Huang has published a visual guide explaining how large language models work. The guide is an educational overview rather than a new technical result: Hacker News readers praised its presentation, while some argued that it describes what happens step by step without explaining why LLMs are designed that way or how their parameters are learned.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**「Background」** Explanatory guides of large language models generally address a common question: how a system that predicts text token by token — the mechanism behind answers like completing &quot;The capital of France is ...&quot; — ends up producing fluent, seemingly reasoned responses. Visual walkthroughs typically aim to make that pipeline legible to non-specialists, though as the comment thread notes, describing the sequence of steps is different from explaining why the architecture is designed that way or how its parameters are learned.

**「Impact」** For learners, the guide is best treated as an illustrated orientation to LLM mechanics rather than a standalone explanation of model training or design; readers seeking those topics would need supplementary material.

**「Community discussion」** One commenter argued that the guide”s step-by-step framing omits how the model”s numbers are learned, making the process seem like magic, while another questioned how LLMs handle quantitative prompts rather than simple factual recall. A further commenter contended that the guide”s advice to repeat instructions at the end of a prompt may no longer hold for reasoning models, because reasoning tokens can serve a similar purpose, and suggested tool calls and reasoning as follow-up topics.

**Tags**: `#LLM education`, `#visual explainer`, `#machine learning`, `#technical communication`, `#Hacker News discussion`

---

<a id="item-tech-news-9"></a>
### [NYT report alleges SpaceX used Anthropic AI to train Grok](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 6.0/10

The New York Times reported on December 30, 2026 that SpaceX used Anthropic&\#x27;s Claude AI for work and coding and in connection with training Grok, a report Reuters summarized. Commenters reading the paywalled article said it defines model distillation but does not directly state that SpaceX distilled Claude, and that Anthropic complained to SpaceX, which then cut off access. The available account is an allegation and does not establish that distillation occurred.

hackernews · mraniki · Dec 30, 18:09 · [Discussion](https://news.ycombinator.com/item?id=51121955)

**「Background」** The report follows earlier signs that SpaceX&\#x27;s AI work already leaned on Anthropic&\#x27;s models: Horizon&\#x27;s October 9 digest reported that Elon Musk said Grok Bot would route each task to whichever backend model performs best, explicitly naming Claude Opus 5.5, and that Grok Bot could already use it. Separately, the New York Times had already filed suit against SpaceX over Grok&\#x27;s training and answers, according to external coverage, so the new allegation concerns whether Anthropic&\#x27;s models were also used to train Grok rather than merely called alongside it.

**「Contractual and access risk」** Anthropic&\#x27;s commercial terms prohibit using Claude outputs to train competing models, making API access the enforcement lever; Anthropic has previously banned 24,000 accounts over alleged distillation. For organizations building on Claude, output-based training is therefore a contractual and account-loss risk, not merely a technical question.

**「Community discussion」** Commenters disputed the &quot;covert&quot; framing, with one citing Musk&\#x27;s testimony during his litigation with OpenAI that xAI distilled frontier models and that &quot;generally all the AI companies&quot; do so, while another argued that training on outputs a customer owns is not inherently wrongful. A separate thread questioned why the Times is suing OpenAI and SpaceX but not Anthropic, and several readers said the article&\#x27;s wording leaves unclear whether distillation was actually alleged.

<details><summary>References</summary>
<ul>
<li><a href="http://weixin.sogou.com/weixin?type=2&amp;query=%E6%96%B0%E6%99%BA%E5%85%83+%E9%A9%AC%E6%96%AF%E5%85%8B%E8%AE%A9Grok%20Bot%E6%8E%A5%E5%85%A5Claude%EF%BC%81%E8%B0%81%E5%A5%BD%E7%94%A8%EF%BC%8C%E5%B0%B1%E7%94%A8%E8%B0%81">2026-10-09 — Musk&#x27;s Grok Bot Will Use Claude Opus 5.5 When It Works Best</a></li>
<li><a href="https://en.cryptonomist.ch/2026/12/08/new-york-times-lawsuit-spacex/">New York Times Lawsuit SpaceX Over Grok AI Copyright Use</a></li>
<li><a href="https://agenticaifootball.com/ai/news/c07213d1e13e0e64">New York Times sues SpaceXAI over alleged copyrighted training ...</a></li>
<li><a href="https://wokey.ai/blog/claude-request-blocked-reverse-engineering-tos">Fix &quot;violate Anthropic &#x27;s Terms of Service restrictions on reverse...&amp;q...</a></li>
<li><a href="https://xhinker.medium.com/do-you-really-agree-the-terms-of-service-that-rule-your-life-29d914e5e3f5">Do You Really “Agree”? The Terms of Service That Rule... | Medium</a></li>

</ul>
</details>

**Tags**: `#AI industry`, `#model distillation`, `#xAI/Grok`, `#Anthropic`, `#AI litigation`

---

<a id="item-tech-news-10"></a>
### [LWN reviews Paperless-ngx, an open-source document manager](https://lwn.net/Articles/1107829/) ⭐️ 6.0/10

LWN has published a review of Paperless-ngx, an open-source, self-hosted document-management system that evolved from the earlier Paperless and Paperless-ng projects. According to the available excerpt, it provides OCR, tagging, full-text search, and event-driven workflows for document updates, and is suited to bulk ingestion with minimal user intervention. The excerpt is introductory and does not specify a version, deployment requirements, or measured performance.

rss · LWN.net · Dec 30, 14:55

**「From Paperless to Paperless-ngx」** Paperless-ngx evolved from two earlier projects, Paperless and Paperless-ng, which it lists as its parent projects. LWN notes that it previously covered the paperless office topic a decade ago, when a complete solution was not yet available; the review argues Paperless-ngx has moved the effort forward with OCR, tagging, full-text search, and workflow automation.

**Tags**: `#open source`, `#document management`, `#OCR`, `#self-hosting`, `#LWN`

---

<a id="item-tech-news-11"></a>
### [Qwen releases Qwen-Image-3.5 for image generation and editing](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 6.0/10

Qwen announced Qwen-Image-3.5, an image generation and editing model with text-to-image, image-to-image, and multi-turn editing. According to the announcement, the model can retain pixel-level consistency through more than 100 editing rounds, reference up to 10 images, output native RGBA transparent images, and render text in dozens of languages. Pricing is $0.008 per input image, with 1K and 2K at the same input price; output is $0.012 per 1K image and $0.024 per 2K image. The item is a short Telegram summary of Qwen&\#x27;s social-media announcement and provides no benchmarks, technical specifications, API availability details, or independent verification.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** Alibaba Cloud&\#x27;s documentation positions Qwen-Image-3.5 as a unified model for image generation and editing, covering text-to-image and image-to-image workflows in one model. The same documentation says the release improves inference speed and visual consistency over its predecessor.

**「Impact」** Developers evaluating the model should treat the consistency, multilingual, and RGBA claims as vendor assertions until benchmarks or independent tests are available, while budgeting for output images costing twice as much at 2K \($0.024\) as at 1K \($0.012\).

<details><summary>References</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen - image - 3 . 5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#image generation`, `#image editing`, `#multimodal AI`, `#model pricing`

---

<a id="item-tech-news-12"></a>
### [Xiaomi Announces Xiaomi-Robotics-2, Claims 20-Hour Factory Operation](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 6.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied model it describes as China&\#x27;s first &quot;out-of-the-box&quot; model for real-world scenarios. Xiaomi claims the model achieved 78.1% average task progress and 54.2% success across 48 open tasks. In a Xiaomi EV factory pilot, it says the model drove two robots for 20 continuous hours and folded 3,294 bins, while matching the previous generation&\#x27;s performance with one-fifth of the fine-tuning data. Xiaomi also plans to open-source the model and offer an API, but all figures are vendor claims reported by a financial-news aggregator, with no benchmark identification, technical report, or independent verification provided.

telegram · zaihuapd · Dec 30, 11:40

**「Predecessors in Xiaomi&\#x27;s robotics line」** Xiaomi&\#x27;s earlier robotics work includes Xiaomi-Robotics-1, a base embodied model the company said it open-sourced, and Xiaomi-Robotics-U1, an embodied multi-view generation and editing model that Horizon&\#x27;s December 3 digest reported could train Robotics-1 using only 1–8 hours of real demonstrations per task. Xiaomi-Robotics-2 follows that line, with the vendor claiming it matches the previous generation&\#x27;s performance using one-fifth the fine-tuning data and stating that open-sourcing and an API are planned rather than available.

**「Impact」** For robotics developers, the planned open-source release and API are the concrete items to watch, but without model details, benchmark identification, or independent evaluation, the claimed task performance should not yet be treated as a validated baseline.

<details><summary>References</summary>
<ul>
<li><a href="https://card.weibo.com/article/m/show/id/2309405371737000247323">2026-12-03 — Xiaomi releases embodied multi-view generation and editing model U1</a></li>
<li><a href="https://www.zhixungeo.com/reports/xiaomi-robotics-1-open-source/">小米 具 身 基座 模 型 Xiaomi - Robotics -1正式 开 源</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#robot learning`, `#open source`

---

<a id="item-tech-news-13"></a>
### [Google app 17.88 code hints at Gemini Live real-time Android app control](https://www.androidauthority.com/gemini-live-real-time-android-app-voice-control-3750849/) ⭐️ 6.0/10

Android Authority found code in version 17.88 of the Google Android app suggesting that Gemini Live may eventually control the foreground Android app during a conversation. The code includes references to foreground-screen control and a new cursor button next to the Gemini Live shortcut, whose long-press label reads “Start Real Time Computer Use”; tapping it currently has no effect. The report also says the code suggests a foreground session may allow launching only some apps. Since this comes from in-development code and Google has not confirmed the feature, it is not established as shipping or available.

telegram · zaihuapd · Dec 30, 12:10

**「Earlier agent controls」** Horizon&\#x27;s December 15 digest reported that Google had introduced a Gemini agent in the Gemini app that could use Gemini Live and call first-party apps such as Gmail, Calendar, and Drive, with one-tap or voice approval required for key actions. The newly found code points toward a further capability: real-time control of whichever Android app is in the foreground, although the button is not yet functional.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5google.com/2026/12/14/gemini-app-agent/">2026-12-15 — 谷歌 Gemini 应用上线智能体与持续对话</a></li>

</ul>
</details>

**Tags**: `#Gemini Live`, `#Android`, `#AI 智能体`, `#应用控制`, `#APK 代码分析`

---

<a id="item-tech-news-14"></a>
### [China Issues First Mandatory National Standard for L2 Driver Assistance, Effective 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 6.0/10

China&\#x27;s State Administration for Market Regulation announced on December 30 the mandatory national standard GB 47955—2026, &quot;Safety Requirements for Combined Driving Assistance Systems of Intelligent Connected Vehicles,&quot; which takes effect January 1, 2027. It is the country&\#x27;s first mandatory national standard for L2-level combined driving assistance, dividing systems into three categories: basic single-lane, basic multi-lane, and navigation-assisted driving. The standard sets explicit requirements for driver state monitoring and human-machine interaction, defines the boundary of responsibility between driver and system, adds test scenarios drawn from typical domestic road conditions such as construction-zone identification and response and roundabout passage, and specifies data-recording requirements. The announcement describes the standard&\#x27;s scope and effective date but gives no details on the specific thresholds, penalties, or certification procedures.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** The standard at issue, GB 47955—2026 《智能网联汽车 组合驾驶辅助系统安全要求》, was drafted and administered by the Ministry of Industry and Information Technology and formally released earlier in 2026 by the State Administration for Market Regulation and the Standardization Administration; MIIT published a plain-language explainer of its contents. The December 30 announcement reported here supplies the implementation date, moving the standard from publication to a fixed compliance deadline.

**「Impact」** Automakers and suppliers offering L2 combined driving assistance in China will need to bring affected systems into compliance with GB 47955—2026 by January 1, 2027, which in practice means adding or verifying driver state detection, human-machine interaction, and event data recording, and testing against scenarios including construction zones and roundabouts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.miit.gov.cn/zwgk/zcjd/art/2026/art_43dcb370f6a4459cb6dea8cfe5564abf.html">一图读懂 强 制 性 国 家 标 准 GB 47955 — 2026 ...</a></li>
<li><a href="https://jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml">jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml</a></li>

</ul>
</details>

**Tags**: `# intelligent connected vehicles`, `#L2 driver assistance`, `#automotive safety standards`, `#China regulation`, `#ADAS`

---

<a id="item-tech-news-15"></a>
### [Greece to Ban Under-15s From Social Media on January 1](https://thenextweb.com/news/greece-social-media-ban-under-15-starts-1-january) ⭐️ 6.0/10

Greece is set to become the first EU country to bar children under 15 from social media, with the nationwide ban taking effect on January 1. The measure covers Facebook, Instagram, TikTok and LinkedIn, while YouTube and Snapchat are restricted only in their social features. The law, passed in October, uses birth year as the cutoff: children born in 2012 may still use the services, while those born in 2013 must wait until January 1, 2028. Platforms that violate the rules face fines of up to 6% of global annual revenue, and Meta and TikTok have pledged to deactivate underage accounts.

telegram · zaihuapd · Dec 30, 15:23

**「Background」** Greece outlined the plan in April 2026, when reports indicated that Facebook, Instagram, TikTok and Snapchat would fall under the restriction while messaging and video services such as WhatsApp, Viber, Messenger and YouTube would not. Coverage of the plan has framed it as among the first national bans of its kind in Europe, with Greek officials urging the EU to adopt a similar approach.

**「Compliance Impact」** Covered platforms must implement age verification and deactivate accounts for users born in 2013 or later before January 1, or face fines of up to 6% of global annual revenue; the birth-year cutoff also means platforms have to distinguish 2012-born users, who keep access, from 2013-born users, who must wait until January 1, 2028. The Greek law is the first national ban of its kind in the EU, and other member states are weighing similar rules, so platform age-verification systems built for Greece may become reusable across the bloc.

<details><summary>References</summary>
<ul>
<li><a href="https://nordictimes.com/europe/greece-bans-social-media-for-children-under-15/">Greece bans social media for children under 15 - The Nordic Times</a></li>
<li><a href="https://www.keeptalkinggreece.com/2026/04/08/greece-social-media-ban/">Greece bans certain social media access to under 15 years old</a></li>
<li><a href="https://www.ntd.com/social-media-ban-for-children-under-15-goes-into-effect-in-greece-on-new-years-day_1194082.html">Social Media Ban for Children Under 15 Goes Into Effect in Greece ...</a></li>
<li><a href="https://www.globalbankingandfinance.com/factbox-from-australia-europe-countries-move-curb-childrens/">Countries Move to Curb Children&#x27;s Social Media Access</a></li>

</ul>
</details>

**Tags**: `#social media regulation`, `#child safety`, `#EU tech policy`, `#platform compliance`, `#Greece`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache v0.6.0: gRPC-Only Transport and Wider Hardware/Storage Support](https://github.com/LMCache/LMCache/releases/tag/v0.6.0) ⭐️ 8.0/10

LMCache v0.6.0 consolidates multiprocess transport on gRPC, gives unfull chunks dedicated L1 storage, adds direct-storage backends and broader hardware support, and strengthens SGLang MP integration. It includes breaking changes for ZMQ users and \`save\_unfull\_chunk\` deployments.

github · travisVux · Dec 30, 01:59

**「Problems Addressed」** The release removes the dual ZMQ/gRPC multiprocess transport path, reducing configuration and compatibility surface. Unfull chunks—previously dependent on shared handling and unable to work with speculative decoding—now get separate L1 capacity and direct copying; with the default \`--unfull-chunk-l1-size-gb=0\`, no unfull chunks are stored. New L1 backends for OpenDS, Ascend NPU-Direct-Storage, XPU via cuFile, SPDK raw-block zero-copy DMA, and Mooncake NVMe-oF SSD pools broaden direct-storage options. SGLang MP gains packed token-prefix handling, batched readiness checks, and worker-registration recovery, while Intel XPU, Ascend, ROCm, RBLN, and Apple Silicon CPU support are expanded or adjusted.

**「Background and impact」** LMCache positions itself as a KV-cache management layer for LLM inference, focused on cache reuse, offloading, compression, and serving optimization \(tool-1-2\); its project materials describe turning KV cache into AI-native memory that can be stored, searched, and reused across a cluster \(tool-1-1\). It sits alongside serving engines such as vLLM, where cached KV chunks can be looked up and injected for reused input content \(tool-1-3\).

v0.6.0 is a substantial serving and storage release rather than a single feature: gRPC becomes the only MP transport, removing ZMQ and requiring coordinated client/server upgrades; unfull chunks now need an explicit L1 allocation; direct-storage backends expand to OpenDS, Ascend NPU-Direct-Storage, XPU via cuFile, SPDK raw-block DMA, and Mooncake NVMe-oF; and SGLang MP support gains packed token prefixes and batched readiness checks. The upgrade broadens hardware and storage coverage but carries migration actions for ZMQ and \`save\_unfull\_chunk\` users.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://www.cloudspress.com/what-is-lmcache-and-how-does-it-fit-into-an-llm-inference-stack/">What Is LMCache ? KV Cache Reuse in an LLM Inference Stack</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#gRPC`, `#direct storage`, `#GPU`, `#Ascend NPU`, `#Intel XPU`, `#SGLang`, `#release`

---

<a id="item-ai-projects-2"></a>
### [LMCache v0.6.0-rocm](https://github.com/LMCache/LMCache/releases/tag/v0.6.0-rocm) ⭐️ 7.0/10

ROCm 7.2 wheel for LMCache v0.6.0, built for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\) and ABI-matched to the upstream vllm/vllm-openai-rocm image \(torch 2.13, cp312\). It installs into an upstream vLLM ROCm container via pip with --no-deps.

github · github-actions\[bot\] · Dec 30, 04:07

**「Problem Solved」** AMD GPU users previously had to build or patch LMCache themselves for ROCm environments, risking ABI mismatches with the vLLM ROCm container&\#x27;s torch version and Python version. This release ships a prebuilt wheel matching that image, so KV-cache offloading can be enabled on AMD Instinct hardware with a single pip install instead of a custom build.

**「Background and impact」** LMCache sits in the LLM serving stack as a KV-cache offloading layer integrated with vLLM, copying conversation caches out of GPU memory and restoring them on reuse; it can extend beyond vLLM&\#x27;s native CPU offload with additional disk and shared tiers. This release is primarily a platform-enablement packaging step for LMCache v0.6.0: a ROCm 7.2 wheel for AMD Instinct gfx942/gfx950, ABI-matched to the upstream vLLM ROCm image so it can be installed into that container without rebuilding. It follows the earlier v0.5.6rc1-rocm wheel, which also targeted ROCm 7.2 and the same AMD Instinct GPU families. The significance is broader AMD serving coverage for KV-cache offloading rather than a core architectural change.

<details><summary>References</summary>
<ul>
<li><a href="https://www.systemdesign.academy/lmcache">LMCache Explained: KV Cache Offloading to CPU Memory in vLLM</a></li>
<li><a href="https://docs.lmcache.ai/getting_started/quickstart/offload_kv_cache.html">Example: Offload KV cache to CPU | LMCache</a></li>
<li><a href="https://starstruk.ai/repository/LMCache/LMCache/release/v0.5.6rc1-rocm">LMCache v0.5.6rc1- rocm Release Notes | Starstruk</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#AMD Instinct`, `#KV cache`, `#vLLM`, `#LLM serving`, `#inference`

---

<a id="item-ai-projects-3"></a>
### [LMCache v0.6.0-xpu: Intel XPU/SYCL Wheel Build](https://github.com/LMCache/LMCache/releases/tag/v0.6.0-xpu) ⭐️ 6.0/10

An Intel XPU/SYCL wheel of LMCache v0.6.0, packaged for installation into upstream Intel vLLM XPU containers. It delivers the existing v0.6.0 KV-cache offloading functionality to Intel hardware via a pinned torch-xpu and oneAPI toolchain, with no new core features announced.

github · github-actions\[bot\] · Dec 30, 04:07

**「Problem Solved」** LMCache&\#x27;s KV-cache offloading normally depends on a hardware-specific runtime stack. On Intel accelerators, that means matching a SYCL/oneAPI build to the host&\#x27;s oneAPI libraries and a pinned torch-xpu version, which is easy to get wrong when installing from generic wheels. This release ships a prebuilt, version-pinned XPU wheel \(\`lmcache==0.6.0+xpu\`\) that binds to host oneAPI/SYCL libraries at runtime and can be installed offline \(\`--no-deps --no-index\` with \`--find-links\`\) directly into an Intel vLLM XPU container, removing the need to compile or chase dependency conflicts.

**「Ecosystem context」** LMCache sits in the LLM serving stack around KV-cache offloading, a technique for storing and reusing intermediate key/value tensors to reduce accelerator memory use and, when cache reads beat recomputation, lower serving cost \[tool-1-1\]\[tool-1-3\]\[tool-1-2\]. This \`v0.6.0-xpu\` release extends that stack to Intel GPUs as a platform-specific wheel: it is built against a pinned torch-xpu and oneAPI toolchain, binds to host oneAPI/SYCL libraries at runtime, and is intended for installation into an upstream Intel vLLM XPU container. PyTorch&\#x27;s XPU backend similarly relies on SYCL and oneAPI to support Intel GPUs \[tool-2-3\].

The release appears to be a packaging/portability milestone rather than a new core LMCache feature; the supplied source lists no new functionality, benchmarks, or performance claims. It follows an earlier \`v0.5.7-xpu\` wheel with the same torch-xpu/oneAPI and Intel vLLM XPU container targeting \[tool-2-2\], indicating continued maintenance of an Intel-specific distribution path.

<details><summary>References</summary>
<ul>
<li><a href="https://handbook.modular.com/inference-optimization/kv-cache-offloading/">KV cache offloading | LLM Inference Handbook</a></li>
<li><a href="https://www.backend.ai/blog/engineering/2026-04-how-to-save-gpu-memory-in-llm-serving-kv-cache-offloading">How to save GPU memory in LLM serving: Principles and operating...</a></li>
<li><a href="https://kserve.github.io/website/docs/model-serving/generative-inference/kvcache-offloading">KV Cache Offloading | KServe</a></li>
<li><a href="https://starstruk.ai/repository/LMCache/LMCache/release/v0.5.7-xpu">LMCache v0.5.7- xpu Release Notes | Starstruk</a></li>
<li><a href="https://deepwiki.com/pytorch/pytorch/3.4-xpu-backend-%28intel-gpu%29">XPU Backend ( Intel GPU) | pytorch/pytorch | DeepWiki</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM serving`, `#Intel XPU`, `#SYCL`, `#vLLM`, `#release`, `#packaging`

---

<a id="item-ai-projects-4"></a>
### [LMCache v0.6.0 ROCm/PyTorch 2.10 Wheel Release](https://github.com/LMCache/LMCache/releases/tag/v0.6.0-rocm-torch210) ⭐️ 6.0/10

LMCache shipped a ROCm-specific wheel for v0.6.0, built against ROCm 7.2.4 and PyTorch 2.10.0 on Python 3.12. It provides AMD GPU code objects for gfx942 and gfx950 with exact ABI pinning and install instructions; no new features or fixes beyond v0.6.0.

github · github-actions\[bot\] · Dec 30, 04:07

**「Problem Solved」** KV-cache layers for LLM serving rely on native extensions that must match the exact PyTorch, C++ ABI, Python, and ROCm/HIP versions. A mismatch can prevent the wheel from loading on AMD GPUs. This release provides a prebuilt, ABI-pinned wheel with gfx942/gfx950 code objects so users can install directly into the specified ROCm PyTorch container.

**「Ecosystem Context」** LMCache is a KV cache management layer for LLM inference, building on cache reuse, offloading, compression, and serving optimization. It can run as a standalone daemon that stores KV cache outside the inference engine across tiers such as CPU RAM, local disk, and remote backends, helping servers reuse intermediate key/value tensors rather than recomputing them.

This release is a platform-specific packaging update rather than a feature release: the v0.6.0 wheel is built and tested in a ROCm 7.2.4 / PyTorch 2.10.0 container, pins exact PyTorch, ROCm, Python, platform, and C++ ABI details, and includes gfx942/gfx950 GPU code objects. That tight pinning reflects a common constraint for compiled PyTorch extensions, where the wheel must match the host runtime and ABI. In the broader ecosystem, it extends LMCache deployment to AMD GPU environments configured with that specific ROCm/PyTorch stack, while adding no new features, optimizations, or fixes beyond the corresponding v0.6.0 release.

<details><summary>References</summary>
<ul>
<li><a href="https://archestack.com/best-of-ai/projects/lmcache/">lmcache : KV cache offloading and reuse layer for LLM serving ...</a></li>
<li><a href="https://kserve.github.io/website/docs/model-serving/generative-inference/kvcache-offloading">KV Cache Offloading | KServe</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD`, `#wheel`, `#release packaging`, `#LLM inference`, `#serving`

---

<a id="item-ai-projects-5"></a>
### [LMCache v0.6.0-rbln: KV-Cache Offloading Wheel for Rebellions RBLN NPUs](https://github.com/LMCache/LMCache/releases/tag/v0.6.0-rbln) ⭐️ 6.0/10

LMCache released a hardware-specific wheel, lmcache 0.6.0+rbln, packaging its v0.6.0 KV-cache offloading layer for Rebellions RBLN NPUs. It is built against torch-rbln 0.12.0 \(torch 2.13.0+cpu\), while torch-rbln, rebel-compiler, and the RBLN driver remain host-owned and unbundled.

github · github-actions\[bot\] · Dec 30, 04:07

**「Problem Solved」** LMCache&\#x27;s KV-cache offloading previously targeted mainstream accelerator stacks; running it on Rebellions RBLN NPUs meant users had to bridge an unfilled compatibility gap between the framework and the vendor toolchain. This wheel supplies a pre-built, matching binary so the caching layer installs directly into an environment that already contains torch-rbln and rebel-compiler, avoiding hand-built extensions or version-matching guesswork. By keeping the vendor stack \(torch-rbln, rebel-compiler, driver\) host-owned, the package stays thin and lets users update the NPU stack independently of LMCache.

**「Background and Impact」** This is a hardware-specific build of the already-released LMCache v0.6.0 rather than a new feature version: the note frames it as a port/packaging effort for one vendor, built against torch-rbln 0.12.0 \(torch 2.13.0+cpu\). Installation is via pip with the lmcache==0.6.0+rbln pin and a --find-links pointer to the v0.6.0-rbln release assets, in an environment that already has torch-rbln and rebel-compiler installed. In the broader ecosystem, KV-cache offloading has become a standard lever for cutting memory pressure and improving serving efficiency; shipping per-accelerator wheels lowers the barrier for non-NVIDIA hardware to adopt that layer, though the release signals breadth of platform support rather than an architectural change. No community reaction was available in the source.

**Tags**: `#LMCache`, `#KV cache`, `#NPU`, `#RBLN`, `#release`, `#wheel packaging`, `#PyTorch`

---

<a id="item-ai-projects-6"></a>
### [LMCache Releases Nightly ROCm 7.2 Wheels](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 5.0/10

LMCache published nightly ROCm 7.2 wheels built from \`dev\` on 2026-12-30 for AMD Instinct gfx942 and gfx950. The wheels are ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\) and install into that container via pip.

github · github-actions\[bot\] · Dec 30, 07:47

**「Problem Solved」** Deploying a KV-cache layer for vLLM on AMD Instinct previously required matching ROCm, PyTorch, Python, and vLLM container ABIs, or building from source. These prebuilt wheels target gfx942/gfx950 and the upstream ROCm vLLM image directly, reducing packaging and compatibility friction.

**「Background &amp; Impact」** LMCache is a KV-cache layer used with vLLM, and this release extends its nightly packaging to ROCm 7.2 on AMD Instinct hardware. It is a routine nightly build artifact rather than a feature, optimization, or architectural change, but it makes ROCm-based vLLM deployments easier to reproduce. No community comments were provided.

**Tags**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD Instinct`, `#vLLM`, `#nightly build`, `#packaging`

---

<a id="item-ai-projects-7"></a>
### [LMCache Publishes Nightly RBLN NPU Wheel \(torch-rbln 0.12.0\)](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

A CI-generated nightly wheel of LMCache for Rebellions RBLN NPUs, built from the \`dev\` branch on 2026-12-30 against torch-rbln 0.12.0 \(torch 2.13.0+cpu\). Published as a GitHub release asset \(\`lmcache==0.6.1.dev70+rbln\`\); the RBLN runtime, compiler, and driver remain host-owned.

github · github-actions\[bot\] · Dec 30, 07:34

**「Problem Solved」** The release addresses a packaging and distribution bottleneck rather than a runtime one: teams wanting LMCache&\#x27;s KV-cache layer available on RBLN NPUs previously had no prebuilt wheel for that accelerator, so they would have had to build from the \`dev\` branch themselves. By shipping a prebuilt wheel that deliberately excludes \`torch-rbln\`, \`rebel-compiler\`, and the RBLN driver, the project avoids bundling vendor-specific runtime components and lets users install on top of a host environment where those dependencies are already managed, using a single \`pip install\` with \`--find-links\` pointed at the release assets. The item carries no changelog, benchmarks, or feature notes, so the presence of an RBLN backend suggests accelerator coverage is being added to the KV-cache layer, but the evidence here does not confirm any architectural change — it reads as routine nightly packaging for a new hardware target.

**「Context and Ecosystem Fit」** LMCache is a KV-cache management layer for LLM inference: it extracts KV caches from accelerator memory, stores them across tiers, and reuses them across requests, sessions, and engines \(tool-1-3\). This release adds no new feature surface — it is a CI-generated nightly wheel built from \`dev\` for Rebellions RBLN NPUs against torch-rbln 0.12.0 \(torch 2.13.0+cpu\), with torch-rbln, rebel-compiler, and the RBLN driver kept host-owned and not bundled.

The RBLN path itself is already documented: LMCache detects \`torch.rbln\` and selects the \`rbln\` backend automatically when an NPU can be opened, can be pinned via \`LMCACHE\_DEVICE\_BACKEND=rbln\`, and supports the per-layer KV-cache layouts allocated by vLLM-RBLN \(tool-1-1\). Comparable RBLN wheels have appeared in the release list before \(e.g., a v0.5.9rc3 build against the same torch-rbln version\) \(tool-1-2\), so this reads as routine nightly packaging for non-NVIDIA accelerator support rather than a substantive release. Because the item carries no changelog, benchmarks, or feature detail, the practical effect is limited to exposing the current \`dev\` state of the RBLN backend \(version now 0.6.1.dev70+rbln\) to users who already run the host RBLN stack.

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#RBLN`, `#nightly build`, `#wheel distribution`, `#hardware backend`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s Market Regulator Issues Ten Rules on Food-Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China&\#x27;s State Administration for Market Regulation issued ten rules on December 30 barring food-delivery platforms from forcing merchants or riders to bear subsidy costs and prohibiting long-term, large-scale subsidies aimed at excluding or restricting competition. Platforms must publish subsidy terms—including amount, type, and start and end dates—at least seven days in advance.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The rules target China&\#x27;s food-delivery subsidy wars, which the regulator says harm merchants, riders, and consumers and intensify irrational competition.

**「Impact」** Platforms will need to adjust promotion design and disclose terms in advance, while merchants and riders gain explicit protection from being compelled to participate in or fund discounts.

**Tags**: `#platform economy regulation`, `#food delivery`, `#competition policy`, `#merchant and rider protections`, `#subsidies`

---

<a id="item-finance-news-2"></a>
### [甲骨文据报向博通借款至多157亿美元采购OpenAI定制芯片](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引两名知情人士报道，甲骨文已安排向博通借款至多157亿美元，用于购买OpenAI的Jalapeño芯片，并可能将这些芯片出租给OpenAI。两家公司在监管文件中披露的条款一致，但未点名对方公司或芯片。

telegram · zaihuapd · Dec 30, 07:31

**「Background」** OpenAI and Broadcom unveiled Jalapeño on June 24, 2026, describing it as OpenAI&\#x27;s first custom-designed chip, an &quot;Intelligence Processor&quot; built specifically for large language model inference—the step of running AI models rather than training them.

**「Impact」** The arrangement makes Broadcom an lender as well as chip supplier, with up to $15.7 billion of its own credit behind the Jalapeño chips it designed with OpenAI, while Oracle takes ownership and can lease the hardware back to OpenAI rather than having OpenAI buy it outright.

<details><summary>References</summary>
<ul>
<li><a href="https://rits.shanghai.nyu.edu/ai/openai-and-broadcom-unveil-jalapeno-a-custom-llm-inference-chip/">OpenAI and Broadcom Unveil Jalapeño , a Custom LLM Inference...</a></li>
<li><a href="https://www.zerohedge.com/markets/oracle-borrows-157-billion-broadcom-buy-broadcoms-own-chips">Oracle Borrows $ 15 . 7 Billion From Broadcom To Buy... | ZeroHedge</a></li>
<li><a href="https://finance.yahoo.com/technology/article/broadcom-not-nvidia-is-financing-oracles-157-billion-ai-chip-deal-report-125958447.html">Broadcom , not Nvidia, is financing Oracle &#x27;s $ 15 . 7 billion AI chip deal...</a></li>

</ul>
</details>

**Tags**: `#Oracle`, `#Broadcom`, `#OpenAI`, `#AI chips`, `#debt financing`

---

<a id="item-finance-news-3"></a>
### [中国监管机构赴比亚迪、赛力斯等企业督导优化供应商账期](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

中国工业和信息化部会同市场监管总局近期赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场督导优化账期管理，检查货款支付方式、管理机制和实际付款周期，并督促落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将会同有关部门建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路，常态化开展汽车、动力电池企业账款支付情况调研评估。

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The on-site checks enforce the Regulations on Ensuring Payments to Small and Medium-Sized Enterprises \(State Council Order No. 802, issued in 2025\), which require large companies to agree payment deadlines with SME suppliers and bar them from making payment conditional on receiving payments from third parties \[tool-1-3\]\[tool-1-2\].

**「Who is affected」** Small and medium-sized suppliers to automakers and battery makers stand to collect their receivables sooner, easing the cash-flow squeeze from long payment cycles.

<details><summary>References</summary>
<ul>
<li><a href="https://credit.hlj.gov.cn/zcfg/gjzcfghb/2024_756/202504/t20250421_79466.html">保 障 中 小 企 业 款 项 支 付 条 例 - 2025 - 信 用 中 国（黑龙江）</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保 障 中 小 企 业 款 项 支 付 条 例 _国务院文件_ 中 国政府网</a></li>

</ul>
</details>

**Tags**: `#China regulation`, `#automotive supply chain`, `#payments/accounts payable`, `#battery industry`, `#SME policy`

---