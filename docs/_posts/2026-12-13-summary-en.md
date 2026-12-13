---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 57 items, 20 important content pieces were selected

---

**Technology News**
1. [OpenAI math preprint claims abc conjecture proof with Lean formalization](#item-tech-news-1) ⭐️ 8.0/10
2. [MediaTek AP driver flaws: WPA2/WPA3 bypass, SAE key recovery, pre-auth DoS](#item-tech-news-2) ⭐️ 8.0/10
3. [GPU image matching finds reused figures across Alzheimer&\#x27;s papers](#item-tech-news-3) ⭐️ 7.0/10
4. [SemiAnalysis Asks Whether Electrician Labor Bottlenecks US Datacenter Builds](#item-tech-news-4) ⭐️ 7.0/10
5. [Analysis traces how US and Chinese LLMs borrowed architecture ideas](#item-tech-news-5) ⭐️ 7.0/10
6. [Researcher Publishes Hotd0g iOS Sandbox Escape Claimed Unpatched](#item-tech-news-6) ⭐️ 7.0/10
7. [Japan&\#x27;s SECOM Trust issued 1.01 million certificates with predictable serials](#item-tech-news-7) ⭐️ 7.0/10
8. [Open-source TableTop-Beamer overlays AR on board games](#item-tech-news-8) ⭐️ 6.0/10
9. [Show HN: pwb pitches a peer-to-peer &quot;internet&quot;](#item-tech-news-9) ⭐️ 6.0/10
10. [Datasette adds Sign in with Bluesky through AT Protocol plugin](#item-tech-news-10) ⭐️ 6.0/10
11. [OpenFreeMap Says GitHub Sponsors Inverted Fee Split, Cutting Payouts](#item-tech-news-11) ⭐️ 6.0/10
12. [Kimi and Huawei Ascend adapt K3.1 Pro for supernode training and inference](#item-tech-news-12) ⭐️ 6.0/10
13. [Ex-Nadella adviser accuses Microsoft of using AI safety plan to contain open-weight models](#item-tech-news-13) ⭐️ 6.0/10

**Technology Blog**
1. [Software Bugs Are Socially Constructed](#item-tech-blog-1) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](#item-ai-projects-1) ⭐️ 7.0/10
2. [LMCache nightly RBLN wheel](#item-ai-projects-2) ⭐️ 6.0/10
3. [LMCache Nightly Build: CUDA 13.0 Wheels for linux/amd64 and linux/arm64](#item-ai-projects-3) ⭐️ 5.0/10

**Financial News**
1. [Huawei&\#x27;s Xu Zhijun Says 2026 Revenue May Top 1 Trillion Yuan as Ascend Shipments Pass One Million](#item-finance-news-1) ⭐️ 7.0/10

**Twitter News**
1. [A reference-first prompt workflow for ChatGPT short videos](#item-twitter-news-1) ⭐️ 6.0/10
2. [Estimate Claims Chinese Operators Can Access ~126,000 Blackwell GPUs](#item-twitter-news-2) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI math preprint claims abc conjecture proof with Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 8.0/10

A preprint posted in OpenAI&\#x27;s math GitHub repository on December 11, 2026, claims a proof of the abc conjecture; Hacker News commenters point to a large Lean formalization and say the same release also claims a proof of the Extended Riemann Hypothesis. Commenters report the Lean development is roughly 100,000 lines total—about 27,000 for abc and 70,000 for transcendence, excluding mathlib. The claims have not been independently validated in the supplied material, so this is a preprint and community report rather than a confirmed proof.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The abc conjecture is a Diophantine statement about coprime positive integers a, b, and c with a + b = c, bounding c relative to rad\(abc\)^\(1+ε\); the repository’s December 11, 2026 edition says it gives an explicit upper bound and, for rational ε, an algorithm to compute the least such bound. Horizon’s October 28 digest reported that OpenAI had already announced AI-produced proofs and Lean formalizations as raw research data and invited external experts to verify them, a relevant precedent for assessing this preprint’s status.

**「Impact」** The practical consequence for number theorists and formal-verification groups is that the abc conjecture remains unestablished pending independent checking; the reported ~100,000-line Lean development gives reviewers a concrete artifact to audit, but its size makes that audit substantial.

**「Community discussion」** Commenters focused on scope and provenance: Tiberium reported the Lean proof is about 100,000 lines total \(27,000 for abc, 70,000 for transcendence, excluding mathlib\), while pelican0 highlighted an accompanying Extended Riemann Hypothesis claim said to be independent of Levent Alpöge&\#x27;s earlier GRH proof. bhouston questioned why Alpöge pre-announced a solution without releasing results.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/building-scientific-understanding-with-academic-communities/">2026-10-28 — OpenAI Announces Unverified AI Proofs, Including ETH Refutation</a></li>
<li><a href="https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/README.md">math /preprints /The-abc-conjecture-December-11-2026</a></li>

</ul>
</details>

**Tags**: `#abc-conjecture`, `#Lean`, `#formal-verification`, `#number-theory`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [MediaTek AP driver flaws: WPA2/WPA3 bypass, SAE key recovery, pre-auth DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

A security researcher disclosed flaws in MediaTek&\#x27;s mt\_wifi access-point driver that allow WPA2/WPA3 authentication bypass, recovery of WPA3 SAE session keys, and pre-authentication denial of service. In testing on a GL.iNet GL-MT6000 router, Mohammed al-Ramadany reported joining WPA2 or WPA3 networks without a password, recovering WPA3 session keys, and triggering a router reboot before authentication. He said every firmware he checked remained unpatched, and the supplied item does not establish the full list of affected MediaTek chipsets or router models.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Context」** The affected code is MediaTek&\#x27;s proprietary \`mt\_wifi\` driver, which the researcher says is shipped by GL.iNet, ASUS, Xiaomi, TP-Link, Cudy, and others in some of their routers. WPA3&\#x27;s SAE authentication is intended to strengthen Wi-Fi login beyond WPA2-Personal, while mixed WPA2/WPA3 compatibility modes remain common.

**「Mitigation for affected routers」** Owners of routers whose stock firmware includes MediaTek’s proprietary mt\_wifi driver—identified in the disclosure as including some GL.iNet, ASUS, Xiaomi, TP-Link and Cudy models—cannot rely on WPA2/WPA3 passwords for access control until a vendor fix is available, and the researcher reported unpatched devices and published exploit code. The practical mitigation cited by the disclosure is to move to OpenWrt with the open-source mt76 driver, but users should first confirm their exact model and chipset because the full affected hardware list is not established.

**「Community discussion」** Commenters noted MediaTek&\#x27;s ubiquity in routers and access points and asked whether prosumer gear from Ubiquiti, TP-Link Omada, Firewalla, or MikroTik is affected. Another commenter described an older WPS authentication bypass that worked even when WPS was disabled.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access">Wi - Fi Protected Access - Wikipedia</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://github.com/openwrt/openwrt/issues/21486">[25.12.0-rc1/2/3/4/5] mediatek /filogic: wifi security: ` sae -mixed` or ...</a></li>
<li><a href="https://www.notebookcheck.net/Wi-Fi-password-may-not-protect-some-MediaTek-powered-ASUS-TP-Link-and-Xiaomi-routers.1476091.0.html">Wi-Fi password may not protect some MediaTek-powered Asus, TP ...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1132">oss-sec: MediaTek mt_wifi AP driver: WPA2/WPA3 authentication ...</a></li>

</ul>
</details>

**Tags**: `#WiFi security`, `#MediaTek`, `#WPA3`, `#vulnerability disclosure`, `#embedded networking`

---

<a id="item-tech-news-3"></a>
### [GPU image matching finds reused figures across Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

A computational investigation described on Casey Handmer&\#x27;s site reports that a GPU-based image-matching pipeline found reused image regions across Alzheimer&\#x27;s research papers. According to the post, the GPU compared every image region against every other image region from the same researcher, allowing for cropping, rescaling, rotation, mirroring, recolouring, and contrast inversion. The result raises questions about research integrity and automated misconduct detection, but the evidence is limited to the linked analysis and discussion rather than an independent audit.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Why automated image screening matters」** Reusing the same figure panel, band, or micrograph under a different label is a recurring integrity problem in biomedical publishing, and Alzheimer&\#x27;s research has a documented record of prominent papers retracted or investigated over duplicated or manipulated images, including work tied to the field&\#x27;s leading theory and to a drug that reached Phase 3. Manual reading rarely catches such duplication: the post reports that a general model found image problems in only 1 of 46 retracted papers, while GPU-based detectors found a repeated panel in 59% of random papers.

**「Impact」** For research-integrity reviewers, the practical consequence is a transform-tolerant, GPU-based screen that can compare a researcher&\#x27;s figures across papers without manual alignment. The method as described is scoped to within-researcher comparisons, so it does not establish cross-author or field-wide detection on its own.

**「Community discussion」** Commenters welcomed the work but disputed its broader implications: an Alzheimer&\#x27;s researcher argued that the amyloid hypothesis rests on extensively replicated evidence and was not set back by a few falsified papers, while another commenter predicted that AI-driven integrity reviews will eventually expose more misconduct. Others asked whether the matching could be run across all images rather than only within one author&\#x27;s papers, and noted that retracted papers and some NIH manuscripts may lack figure files.

<details><summary>References</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>
<li><a href="https://blog.caseyhandmer.com/2026/12/10/i-found-dozens-of-re-used-images-in-alzheimers-papers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>

</ul>
</details>

**Tags**: `#research integrity`, `#computer vision`, `#GPU image matching`, `#Alzheimer&\#x27;s research`, `#scientific misconduct`

---

<a id="item-tech-news-4"></a>
### [SemiAnalysis Asks Whether Electrician Labor Bottlenecks US Datacenter Builds](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 7.0/10

SemiAnalysis published an analysis examining whether US datacenter construction is limited less by capital or equipment than by the availability of skilled labor. The piece is organized around the question &quot;The Labor Is There, Can You Get It On Site?&quot; and covers how many electricians a build requires, wage premiums for those workers \(including a &quot;million-dollar electrician&quot; case\), and capex per megawatt broken out by state. The supplied excerpt gives only the article&\#x27;s framing and topic list, not its figures, state-level rankings, or the author&\#x27;s conclusion, so the size of any electrician shortfall or wage effect is not established here; the claims are a newsletter analysis rather than an independently measured dataset.

rss · Semianalysis · Dec 12, 08:22

**「Background」** Datacenter construction depends heavily on electrical trades to install and connect power distribution equipment, so electrician supply and wage rates can affect project schedules and costs. Horizon&\#x27;s November 2 digest had already summarized a SemiAnalysis report finding that US datacenter construction for 2027 was largely locked in while 2028 was less secure, with a prolonged Texas permit freeze the biggest single risk and bipartisan pressure for tighter rules. The current analysis extends that buildout discussion to labor, focusing on electrician demand, wage premiums, and capex per MW by state.

**「Schedule and cost risk」** Datacenter developers should plan for electrician mobilization, not just headcount: trade estimates put 2026 construction demand at 349,000–499,000 additional workers, with journeyman electricians the hardest role to fill, project backlogs beyond 11 months, and a 60 MW delay costing about $14.2 million per month in lost revenue.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/the-datacenter-backlash-goes-bipartisan">2026-11-02 — Datacenter Backlash Goes Bipartisan, Threatening 2028 Buildout</a></li>
<li><a href="https://www.sourcebyspec.com/news/data-center-electrician-shortage-2026-numbers-pay-and-fix-paths.html">Data center electrician shortage: 2026 numbers, pay, and fix ...</a></li>

</ul>
</details>

**Tags**: `#datacenter construction`, `#labor market`, `#infrastructure`, `#capex`, `#electricians`

---

<a id="item-tech-news-5"></a>
### [Analysis traces how US and Chinese LLMs borrowed architecture ideas](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on) ⭐️ 7.0/10

Sebastian Raschka published an analysis piece on December 12, 2026, examining where the components of modern large language model architectures originated and how those ideas traveled between US and Chinese research labs. The article is framed as a technical history of cross-lab influence rather than a report of a new model release or benchmark result. The available excerpt contains only the title and subtitle, so the specific architectural components discussed, the labs credited, and any claims about direction or timing of influence cannot be verified from the supplied material.

rss · Ahead of AI · Dec 12, 12:21

**「Context」** Sebastian Raschka writes the Ahead of AI newsletter and maintains curated indexes of his large-language-model writing that cover architecture, attention, tokenization, finetuning and evaluation, so this piece sits within an ongoing series of in-depth LLM explainers rather than a one-off commentary. The article&\#x27;s stated premise is that modern LLM architectures can be broken down into identifiable components whose origins, and whose movement between research labs, can be traced.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD</a></li>
<li><a href="https://sebastianraschka.com/topics/large-language-models/">Large Language Model Articles | Sebastian Raschka, PhD</a></li>
<li><a href="https://magazine.sebastianraschka.com/">Ahead of AI | Sebastian Raschka, PhD | Substack</a></li>

</ul>
</details>

**Tags**: `#LLM architectures`, `#AI research`, `#US-China tech`, `#model design`, `#technical analysis`

---

<a id="item-tech-news-6"></a>
### [Researcher Publishes Hotd0g iOS Sandbox Escape Claimed Unpatched](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

On December 11, security researcher lostfnm published Hotd0g on GitHub, describing it as an iOS sandbox escape that lets an app read and write some data belonging to other apps. The researcher says the flaw affects iOS 15.0 through the 27.3 release candidate and was reported to Apple on July 24, 2026, remaining unfixed at the time of disclosure. The claim rests on a single researcher&\#x27;s account with no independent verification or technical detail in the supplied material, so both the affected version range and the actual extent of cross-app data access remain unconfirmed.

telegram · zaihuapd · Dec 12, 01:13

**「Sandbox context」** iOS normally confines each app to its own container and entitlements, so reading another app&\#x27;s files requires a sandbox flaw plus a way past code signing. Horizon&\#x27;s November 17 digest reported that iPadOS 27.3 beta 2 and macOS 27.3 beta 2 fixed a file-access sandbox-escape vulnerability, but the disclosure does not say whether Hotd0g is the same issue or a separate one. lostfnm says Apple was notified on July 24, 2026, roughly five months before the December 11 publication.

**「Unpatched window leaves users reliant on App Store review」** Because lostfnm says the flaw was reported to Apple on 24 July 2026 and remained unfixed at publication, devices running any version from iOS 15.0 through 27.3 RC have no vendor patch to close the cross-app data access path described. That shifts the practical burden onto Apple&\#x27;s app-review process and onto users&\#x27; judgement about which apps they install, since the disclosure claims an installed app could read and write some data belonging to other apps without additional detail on the required attack conditions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/tech/1034581/apple-intelligence-siri-ai-daily-usage-limits-icloud-subscription">2026-11-17 — Apple Intelligence enters beta on China-market iPad and Mac with Siri usage caps</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#mobile security`

---

<a id="item-tech-news-7"></a>
### [Japan&\#x27;s SECOM Trust issued 1.01 million certificates with predictable serials](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla has disclosed that Japan-based certificate authority SECOM Trust Systems generated certificate serial numbers using a random-number generator seeded by startup time, making the serials insufficiently random and reproducible. A third-party researcher found the flaw, and Mozilla reported it in Bugzilla on October 30, 2026. SECOM replaced the generator and removed the time-dependent seed on November 5, so certificates issued afterward are unaffected. As of November 30, 2026, 143,179 affected certificates were still valid, according to the Mozilla report.

telegram · zaihuapd · Dec 12, 13:39

**「Background」** Certificate serial numbers are an X.509 field assigned by the CA at issuance; if the generator is seeded only with startup time, the sequence can be replicated rather than remaining unpredictable.

**「Impact」** The 143,179 still-valid affected certificates mean the generator fix did not immediately clear the affected population; operators should determine which certificates remain in use and whether they have been revoked or replaced. The report describes predictable serial numbers, not a demonstrated compromise of private keys.

**Tags**: `#CA security`, `#certificate issuance`, `#random number generation`, `#Mozilla`, `#security incident`

---

<a id="item-tech-news-8"></a>
### [Open-source TableTop-Beamer overlays AR on board games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 6.0/10

TableTop-Beamer is an open-source GitHub project that uses projection mapping to add augmented-reality overlays to tabletop board games. Its Hacker News post drew 250 points and 54 comments, where commenters compared the projector-based approach with DynamicLand/Realtalk and Tilt Five’s AR goggles. The supplied material does not include the repository README, supported hardware or games, pricing, or a release schedule, so those details remain unverified.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**「Prior tabletop projection work」** TableTop-Beamer builds on projection mapping, in which a calibrated projector aimed at a physical surface draws images aligned with real objects. Its GitHub description says the setup uses a short-throw ceiling projector and lets a phone trigger animations room by room in real time. Commenters on the Hacker News thread compared the approach to DynamicLand/Realtalk, which paired a projector and camera aimed at a table, and to Tilt Five&\#x27;s AR goggles, both earlier attempts to merge computation with a shared physical play surface.

**「Community discussion」** Commenters praised the concept but debated its practical cost: one argued that requiring game masters to buy or build assets and design scenes could add hours of prep and detract from &quot;theatre of the mind,&quot; while another said projection-guided hints would help new players learn complex games during the first round. Animats described the hardware pattern as similar to DynamicLand/Realtalk and noted that Tilt Five’s AR-goggle approach worked but did not take off.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/McFredward/TableTop-Beamer">GitHub - McFredward/TableTop-Beamer: Atmospheric projection ...</a></li>

</ul>
</details>

**Tags**: `#projection mapping`, `#augmented reality`, `#board games`, `#open source`, `#interactive installations`

---

<a id="item-tech-news-9"></a>
### [Show HN: pwb pitches a peer-to-peer &quot;internet&quot;](https://github.com/plainprince/pwb) ⭐️ 6.0/10

A GitHub project named pwb was presented on Show HN as a peer-to-peer &quot;internet&quot;, but the supplied item gives no protocol description, version, supported platforms, or measured capability. The discussion consequently compared the idea with existing systems such as I2P, Freenet and ZeroNet and focused on abuse and trust models rather than demonstrated technical novelty. Nothing in the available material establishes that pwb is shipped, independently tested, or compatible with existing P2P networks.

hackernews · plainprince · Dec 12, 10:35 · [Discussion](https://news.ycombinator.com/item?id=50864434)

**「Background」** Peer-to-peer networking distributes resources such as storage and network capacity among participants instead of relying on a central server. The Show HN links to PlainWeb, a Rust-based decentralized, serverless web stack whose repository describes onion-routed domains, a peer-attested credit economy, blind-signature privacy, CRDT-based gossip network merging, and a browser for compressed .pwb bundles.

**「Impact」** Developers considering pwb cannot yet assess its security, compatibility or whether it improves on I2P, Freenet or ZeroNet from the supplied material; the thread treats abuse resistance and cryptographic agility as design questions to resolve.

**「Community discussion」** Commenters argued that an open, anonymous P2P network tends to fill with illegal or immoral activity, with one suggesting small closed, overlapping VPNs over a web of trust as a more plausible direction; others cited I2P, Freenet and ZeroNet as existing P2P internets, and one said they intend to layer pwb on Reticulum. Another commenter recommended adding a signature-type field alongside signature data so the cryptographic scheme can be upgraded.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Peer-to-peer">Peer-to-peer - Wikipedia</a></li>
<li><a href="https://github.com/plainprince/pwb">GitHub - plainprince/pwb: PlainWeb: a Rust-based ...</a></li>

</ul>
</details>

**Tags**: `#peer-to-peer`, `#decentralized-web`, `#networking`, `#open-source`

---

<a id="item-tech-news-10"></a>
### [Datasette adds Sign in with Bluesky through AT Protocol plugin](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison introduced datasette-auth-atproto, a new plugin that adds &quot;Sign in with Bluesky&quot; and other AT Protocol identity sign-in to Datasette instances. Unlike datasette-auth-github, the plugin does not require configuring an OAuth provider with a third-party service; Willison says installing it will start working straight away. The announcement is an Advent Day 12 video that also introduces Datasette&\#x27;s authentication and permissions model. Willison links to the plugin&\#x27;s GitHub repository and Datasette&\#x27;s full authentication documentation.

rss · Simon Willison · Dec 12, 23:54

**「Background」** Datasette&\#x27;s authentication and permissions system lets plugins add sign-in providers and control access to data. The earlier datasette-auth-github plugin required configuring an OAuth provider with a third-party service before sign-in worked; datasette-auth-atproto instead accepts Bluesky or other AT Protocol identities directly.

**Tags**: `#Datasette`, `#AT Protocol`, `#Bluesky`, `#authentication`, `#open source`

---

<a id="item-tech-news-11"></a>
### [OpenFreeMap Says GitHub Sponsors Inverted Fee Split, Cutting Payouts](https://hyperknot.com/blog/github-sponsors-fee-bug/) ⭐️ 6.0/10

OpenFreeMap says GitHub Sponsors has inverted its fee split since its first one-time sponsorship in September 2024, causing about $5,400 in sponsorship funds to be counted as fees. It reports that more than $4,200 in individual sponsorships paid nothing because a supposed 0% fee was applied as 100%, while a $1,000 organizational sponsorship paid only $60, exactly the 6% fee that should have been charged. OpenFreeMap says it has filed a support ticket and advises supporters to use monthly sponsorships until the issue is resolved. These are OpenFreeMap&\#x27;s reported figures and claims, not an independently verified GitHub statement.

telegram · zaihuapd · Dec 12, 02:04

**「Background」** GitHub Sponsors&\#x27; published terms state that sponsorships from personal accounts carry no fee, so 100% goes to the sponsored developer or organization, while organization sponsorships carry a fee of up to 6%, split into 3% for credit-card processing and 3% for GitHub&\#x27;s service. That documented structure is the baseline against which OpenFreeMap&\#x27;s report of a 100% deduction on personal sponsorships and a 6% deduction on an organizational sponsorship appears inverted.

**「Impact」** Maintainers and donors relying on one-time GitHub Sponsors payments may need to check payout amounts and fee deductions; OpenFreeMap is directing supporters to monthly sponsorships while its support ticket remains unresolved.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-sponsorships-fees-and-taxes">About sponsorships, fees, and taxes - GitHub Docs</a></li>
<li><a href="https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/about-github-sponsors-for-open-source-contributors">About GitHub Sponsors for open source contributors</a></li>

</ul>
</details>

**Tags**: `#GitHub Sponsors`, `#open source funding`, `#platform bug`, `#payout issue`, `#OpenFreeMap`

---

<a id="item-tech-news-12"></a>
### [Kimi and Huawei Ascend adapt K3.1 Pro for supernode training and inference](https://www.chinastarmarket.cn/detail/2560416) ⭐️ 6.0/10

Kimi and Huawei Ascend have completed training and inference adaptation and co-optimization of the K3.1 Pro model on Ascend supernodes, according to a December 12 report from the 2026 Ascend Open Source Software Conference. The companies also reported first-day inference adaptation and completed LoRA fine-tuning validation on a 128-card Atlas 950 SuperPOD. The report did not disclose benchmark results, performance figures, or a public availability date, leaving operational performance and production readiness unverified.

telegram · zaihuapd · Dec 12, 09:07

**「Background」** Kimi K3.1 Pro is the open-weight flagship that Horizon&\#x27;s November 5 digest reported Moonshot had published, with 2.8 trillion total parameters and 104 billion active parameters. Because a model of that scale must be distributed across many accelerators, supernode-level training and inference support is a prerequisite for running it on Ascend; Horizon&\#x27;s October 1 digest also reported Ascend-related work on a 128-card 950 supernode design.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">2026-11-05 — 月之暗面发布 Kimi K3.1 Pro 开放权重</a></li>
<li><a href="https://mp.weixin.qq.com/s/X41mKH4Ds-VXUAnK6M8Eww">2026-10-01 — DeepSeek 开源华为升腾基础组件，涵盖编译与通信库</a></li>

</ul>
</details>

**Tags**: `#Kimi`, `#Huawei Ascend`, `#LLM training`, `#inference optimization`, `#AI hardware`

---

<a id="item-tech-news-13"></a>
### [Ex-Nadella adviser accuses Microsoft of using AI safety plan to contain open-weight models](https://www.windowslatest.com/2026/12/12/as-long-as-they-never-get-powerful-enough-to-compete-satya-nadellas-ex-adviser-says-thats-microsofts-real-intention-for-open-ai-models-25-years-after-ballmer-called-linux-a-cancer/) ⭐️ 6.0/10

Mat Velloso, a former adviser to Microsoft CEO Satya Nadella and now Docker&\#x27;s chief product officer, accused Microsoft of backing AI safety rules that would keep open-weight models permanently behind closed ones, saying the company welcomes such models only as long as they &quot;never get powerful enough to compete.&quot; The accusation responds to a December 8 post in which Microsoft President Brad Smith urged the US Congress to pass AI safety legislation in the first half of 2027, including a requirement that cloud providers verify the identity of model users. Smith said non-frontier open-weight models would not be subject to the new requirements for now. Velloso&\#x27;s claim about Microsoft&\#x27;s intent is his own characterization, not a documented company position.

telegram · zaihuapd · Dec 12, 10:29

**「Earlier Microsoft proposal」** The accusation follows Microsoft President Brad Smith&\#x27;s Dec. 8, 2026 policy proposal, which Horizon&\#x27;s Dec. 9 digest reported as a five-point plan for U.S. legislation in the first half of 2027; it included verification of model users&\#x27; identities and regulation of the most advanced models. The current dispute is over how that framework treats open-weight models relative to closed ones.

**「Impact」** Under Smith&\#x27;s proposal, the exemption for open-weight models is tied to their being non-frontier, so developers releasing increasingly capable open models would eventually fall under the cloud-provider identity-verification regime rather than a fixed carve-out. That makes the boundary between &quot;frontier&quot; and &quot;non-frontier&quot; the key uncertainty for anyone distributing open-weight models through US cloud services.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnn.com/2026/12/08/tech/microsoft-ai-law">2026-12-09 — Microsoft Urges U.S. Law to Curb Dangerous AI Releases</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI regulation`, `#Microsoft`, `#open source AI`, `#AI policy`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs Are Socially Constructed](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Sean Goedecke argues that software bugs are not brute facts like speed or memory usage, but socially constructed relationships between a program and the people who use, maintain, or own it. This framing matters because it changes who gets to define a bug and why bug-free code may be conceptually impossible.

**「Solution」** Goedecke illustrates the idea with an onboarding flow he made “smart” by hiding settings users could not interact with; users disliked it and filed reports about a “weird intermittent visual bug,” so the change was reverted and the “bug” was fixed. He argues that a missing feature can also count as a bug, since users care that something does not work rather than whether it was attempted, and that professional software like Linux has “you’re holding it wrong” cases where only skilled users get to decide. Even obvious failures such as crashes, 500 errors, or a compiler rejecting valid code remain at the obvious end of a socially constructed spectrum: people agree they are bugs because humans are doing the agreeing. The relevant humans shift with scale—from the developer on small projects, to users on larger ones, to owners and managers at large companies, where enterprise customers may outweigh free users. From this, Goedecke concludes that bug-free code would require perfect alignment among developers, bosses, and users, which is impossible because human agreement is not a property of the program. He still considers minimizing obvious bugs worthwhile, while noting that even highly capable engineers and AI agents will keep receiving bug reports.

**「Takeaway」** The author’s core thesis is that bugs are stakeholder-relative mismatches rather than intrinsic defects, so eliminating obvious failures is worthwhile but bug-free software is conceptually impossible. Understanding this should keep expectations reasonable and soften self-blame when bugs inevitably appear.

**Tags**: `#software engineering`, `#bug reports`, `#user expectations`, `#stakeholder alignment`, `#software quality`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 7.0/10

LMCache released nightly ROCm 7.2 wheels built from its dev branch for AMD Instinct MI300X/MI325X and MI350X/MI355X, ABI-matched to the upstream vLLM ROCm OpenAI container \(torch 2.13, Python 3.12\).

github · github-actions\[bot\] · Dec 12, 07:46

**「Problem Solved」** On AMD Instinct with vLLM&\#x27;s ROCm container, installing LMCache can require matching the container&\#x27;s ABI and Python/torch versions. These wheels provide a prebuilt, ABI-compatible option for the upstream vLLM ROCm image, reducing build-from-source work and dependency-conflict risk for KV-cache-enabled LLM serving.

**「Ecosystem Context」** This is a build-channel update rather than a code change: LMCache published nightly ROCm 7.2 wheels compiled from its \`dev\` branch on 2026-12-12, targeting AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\) and ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\). The install line uses \`--no-deps\` against the release&\#x27;s \`expanded\_assets\` index, which means the wheels are meant to slot into an existing vLLM ROCm container rather than pull their own dependency stack.

That matters because LMCache is a KV-cache layer for LLM serving, and its value depends on sitting directly in the inference path next to the serving engine. LMCache&\#x27;s own reporting describes 3–10x improvements on AMD Instinct MI300X when integrated with vLLM across community models including Qwen3, Llama3 and Qwen-VL \(tool-1-1\). AMD&\#x27;s ROCm Infinity Context stack likewise positions LMCache as the KV management component alongside vLLM for serving and NIXL for KV transfer \(tool-1-3\).

Nightly wheels reduce the friction of matching LMCache builds to a specific ROCm, torch and Python ABI, making it easier for AMD users to test KV caching and offloading inside the standard vLLM container. The trade-off is stability: this is an untagged development build, not a promoted release.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.lmcache.ai/en/2026/01/09/amd-x-lmcache-amd-gpu-acceleration-with-lmcache/">AMD × LMcache: AMD GPU Acceleration with LMcache</a></li>
<li><a href="https://rocm.blogs.amd.com/software-tools-optimization/amd-infinity-context/README.html">Introducing ROCm™ AMD Infinity Context: A Purpose-Built KV ...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#vLLM`, `#LLM serving`, `#KV cache`, `#AMD Instinct`, `#nightly release`

---

<a id="item-ai-projects-2"></a>
### [LMCache nightly RBLN wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 6.0/10

LMCache released a nightly Rebellions RBLN NPU wheel built from dev against torch-rbln 0.12.0 \(torch 2.13.0+cpu\). torch-rbln, rebel-compiler, and the RBLN driver remain host-owned and are not bundled in the wheel.

github · github-actions\[bot\] · Dec 12, 07:39

**「Problem solved」** It provides an installable LMCache package for RBLN NPU environments, reducing packaging friction for users who already have the required host-owned RBLN stack. Because the wheel does not bundle torch-rbln, rebel-compiler, or the driver, installation must target an environment that already has torch-rbln and rebel-compiler.

**「Background」** LMCache is a KV-cache management layer for LLM inference, intended to store, search, and reuse KV cache across workers, engines, and deployment modes; its design also includes layer-wise pipelining to overlap cache transfers with computation \(tool-1-1, tool-1-2, tool-1-3\). The nightly-rbln release extends that stack to Rebellions RBLN NPUs by publishing a wheel built from \`dev\` against torch-rbln 0.12.0 \(torch 2.13.0+cpu\). In the RBLN ecosystem, torch-rbln is the PyTorch extension for using Rebellions NPU compute, while rebel-compiler is a required separate component not installed with torch-rbln \(tool-2-1, tool-2-2, tool-2-3\). Accordingly, the release keeps torch-rbln, rebel-compiler, and the RBLN driver host-owned rather than bundling them. This is a hardware-backend enablement for LMCache, but it is a nightly build and the notes provide packaging details rather than substantive feature, performance, or architectural claims.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://www.cloudspress.com/what-is-lmcache-and-how-does-it-fit-into-an-llm-inference-stack/">What Is LMCache ? KV Cache Reuse in an LLM Inference Stack</a></li>
<li><a href="https://arxiv.org/pdf/2510.09665">LMCache : An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>
<li><a href="https://rebellions.ai/developers/">Developers - Rebellions</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#RBLN`, `#nightly release`, `#packaging`

---

<a id="item-ai-projects-3"></a>
### [LMCache Nightly Build: CUDA 13.0 Wheels for linux/amd64 and linux/arm64](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

LMCache published nightly CUDA 13.0 wheels built from the \`dev\` branch on 2026-12-12 for linux/amd64 and linux/arm64. The release is a packaging artifact only: it carries no changelog, feature notes, or performance data, and is installed via \`uv pip install lmcache --pre\` against PyTorch&\#x27;s cu130 index.

github · github-actions\[bot\] · Dec 12, 09:04

**「Problem solved」** LMCache sits in the LLM inference stack as a KV-cache layer \(per the item&\#x27;s tags\), a component whose usefulness depends on dropping into an existing serving setup without a source build. The practical bottleneck this nightly removes is build and ABI friction: matching a prebuilt wheel to CUDA 13.0 and to either x86 or ARM Linux hosts, instead of compiling from source and reconciling toolchain versions. The install snippet&\#x27;s \`--extra-index-url\` to the PyTorch cu130 index and \`--index-strategy unsafe-best-match\` show the intended path is resolving LMCache alongside a CUDA 13.0 PyTorch build.

Caveat: the source gives no evidence of code changes, fixes, or speedups in this build. Treat it as a distribution and toolchain-alignment update, not a functional one — whether the \`dev\` snapshot contains anything new is not established by the release notes.

**「Background」** LMCache is an open-source KV-cache management layer for LLM inference. It is designed to store, reuse, compress, search, move, and observe KV cache across GPU memory, CPU memory, and external backends, especially for workloads that reuse long prompts, conversation history, or retrieved content; the project also says the cache can be reused across serving engines. Its maintainers describe it as becoming a de facto standard for KV-cache management in LLM inference, with support from Tensormesh.

This item is a nightly packaging release rather than a feature announcement. It provides CUDA 13.0 wheels built from the \`dev\` branch for linux/amd64 and linux/arm64. The install command points to PyTorch&\#x27;s CUDA 13.0 wheel index, so the practical change is that users in CUDA 13.0 PyTorch environments have a prebuilt LMCache package to test. Nightly builds are development snapshots; because this release has no changelog, feature list, or performance data, its ecosystem impact should be read as build and platform coverage plus CI validation, not as evidence of new inference performance.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://lmcache.ai/en/">Building the Foundation of AI Memory Tensor with KV Cache ...</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#CUDA`, `#nightly release`, `#wheels`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Huawei&\#x27;s Xu Zhijun Says 2026 Revenue May Top 1 Trillion Yuan as Ascend Shipments Pass One Million](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

Huawei rotating chairman Xu Zhijun said at the company&\#x27;s 2026 global core supply partner conference that Huawei&\#x27;s 2026 revenue is expected to exceed 1 trillion yuan for the first time, with overall performance better than expected, according to Huawei&\#x27;s Xinsheng Community. He also said 2026 Ascend chip shipments have surpassed one million units, above the company&\#x27;s early-year expectations, and forecast that Ascend could grow tenfold over the next five years, with chips updated roughly every year and each generation doubling computing power.

telegram · zaihuapd · Dec 12, 06:17

**「Background」** Ascend is Huawei&\#x27;s own AI chip line, so its shipment figures are a company gauge of its position in AI computing hardware; Xu&\#x27;s five-year 10x growth view is a forecast, not a reported result.

**「Who is affected」** Chinese AI developers and cloud providers using Ascend are the directly affected group: higher shipments and planned annual chip updates would expand the domestic AI computing capacity available to them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.globaltimes.cn/page/202612/1376100.shtml">Huawei eyes tenfold Ascend AI growth in five years as shipments top...</a></li>

</ul>
</details>

**Tags**: `#Huawei`, `#corporate revenue`, `#Ascend AI chips`, `#China tech`, `#AI computing`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [A reference-first prompt workflow for ChatGPT short videos](https://x.com/venturetwins/status/2131874344767000895) ⭐️ 6.0/10

Justine Moore shares a prompt strategy for making short videos with ChatGPT, saying the key is to provide reference material. If ChatGPT has browser access with logged-in TikTok or Instagram, she suggests letting it search there with guidance such as “high energy hype video” or a specific song like “Thunder.” Otherwise, she recommends uploading a few videos in the preferred style. The user then asks for a similar video about a chosen person or topic. Moore says she told it to search the internet broadly, including YouTube, and to use whatever browser-based tools it needed to download clips. Audio can be supplied directly, or the user can give a duration—such as 30 seconds—and let it cut the audio.

twitter · Justine Moore · Dec 12, 22:10

**「Background」** The post is framed as an answer to repeated questions about the prompt Moore used. It presents a lightweight, practical workflow rather than a detailed technical guide or product announcement. The approach depends on giving ChatGPT examples or guided search access so it can infer a desired video style, then asking it to produce something similar for a new subject.

**Tags**: `#AI video`, `#prompting`, `#ChatGPT`, `#workflow`, `#content creation`

---

<a id="item-twitter-news-2"></a>
### [Estimate Claims Chinese Operators Can Access ~126,000 Blackwell GPUs](https://x.com/deedydas/status/2131873029315825947) ⭐️ 6.0/10

A post by Deedy estimates that Chinese operators can access roughly 126,000 mixed datacenter Blackwell GPUs across Chinese labs and offshore Asian clouds. The author&\#x27;s model places approximately 27,000 to 40,000 of those GPUs on mainland China. The post characterizes this as &quot;pretty damning evidence&quot; that B300s are present in China and that there are explicit efforts to hide them. The figures are presented as estimates, and the post does not provide methodology, sourcing, or verification for the numbers or for the assertion about concealment.

twitter · Deedy · Dec 12, 22:05

**「Background」** The post by Deedy offers a quantitative estimate rather than a documented finding: it says Chinese operators can access roughly 126,000 mixed datacenter Blackwell GPUs across Chinese labs and offshore Asian clouds, with about 27,000 to 40,000 of those on mainland soil. The post characterizes this as “pretty damning evidence” that B300s are in China and that there are explicit efforts to hide them, but it does not present the model, sourcing, or assumptions behind the figures.

The estimate lands in an active export-control debate. Top-tier Blackwell parts such as Nvidia’s B300 are effectively barred from China under US rules, so Chinese access is generally discussed through two channels: offshore cloud rental and gray-market or smuggling pathways \(tool-1-2\). An earlier Horizon digest reported allegations that a Chinese state-controlled leasing firm financed 32 ASUS servers carrying banned B300 accelerators for a Chinese AI company, part of a larger planned deployment, and that the filing was later resubmitted with the hardware description redacted \(tool-1-2\). That report is directly relevant to the post’s concealment claim but does not verify its 126,000 or 27,000–40,000 figures. Separately, Moonshot AI was reportedly in talks to rent more than 8,000 Blackwell GPUs in Europe at a 30–50% prepayment premium, a concrete example of the offshore-workaround model the post references; the deal had not been announced as completed \(tool-1-1\).

External tracking has also fed the broader debate: Tom’s Hardware cited SemiAnalysis’ Accelerator Model as finding that over 1.5 GW of export-restricted Nvidia hardware ultimately reached China \(tool-2-1\), while ZeroHedge reported B300 servers trading in China’s gray market at around $3 million for an eight-chip system \(tool-2-2\). Those reports support the plausibility of some B300 presence in China, but they are not independent confirmation of the post’s aggregate estimate. No community comments were available, so there is no public reaction thread to summarize.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/05/moonshot-ai-nvidia-chips-europe-china.html">2026-11-07 — Moonshot AI in Talks to Rent Over 8,000 Nvidia Blackwell GPUs in Europe</a></li>
<li><a href="https://theinference.org/article/china-s-state-money-bought-banned-nvidia-b300-servers-then-redacted-the-receipts">2026-10-23 — Report: Banned Nvidia B300 Servers Reached China Via State-Backed Lease</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/mass-smuggling-of-nvidia-ai-gpus-could-be-the-underlying-cause-of-jensen-huangs-departure-analysts-claim-more-than-1-5-gigawatts-of-banned-chips-tracked-to-china-despite-export-controls">Mass smuggling of up to 1.5 million Nvidia AI GPUs ... | Tom&#x27;s Hardware</a></li>
<li><a href="https://www.zerohedge.com/markets/nvidia-b300-servers-hit-3-million-chinas-grey-market-same-chips-go-sale-everywhere-else">Nvidia B 300 Servers Hit $3 Million In China &#x27;s Grey Market... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#export controls`, `#China`, `#Blackwell GPUs`, `#supply chain`

---