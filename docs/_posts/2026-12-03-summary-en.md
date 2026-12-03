---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 73 items, 27 important content pieces were selected

---

**Technology News**
1. [WireGuard list discusses post-quantum support and v2](#item-tech-news-1) ⭐️ 8.0/10
2. [NSA urges immediate migration to post-quantum cryptography](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepMind publishes CellGemma model page for cancer therapy discovery](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenSSH documents post-quantum key exchange and signatures](#item-tech-news-4) ⭐️ 7.0/10
5. [Mastodon 5.0 released with UI and moderation changes](#item-tech-news-5) ⭐️ 7.0/10
6. [Microsoft: November Outlook Outage May Cut Microsoft 365 Growth by 1–2 Points](#item-tech-news-6) ⭐️ 7.0/10
7. [CAS institute reports 1 Tbps laser downlink in domestic record demo](#item-tech-news-7) ⭐️ 7.0/10
8. [Xiaomi releases embodied multi-view generation and editing model U1](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI models can run in customer data centers via AWS](#item-tech-news-9) ⭐️ 7.0/10
10. [Dwarkesh Patel Urges Anthropic and OpenAI to Release Internal Models](#item-tech-news-10) ⭐️ 6.0/10
11. [Amber Eye: a Slay the Spire engine approaching top-level play](#item-tech-news-11) ⭐️ 6.0/10
12. [Nvidia and SpaceX reportedly partner on orbital datacenters](#item-tech-news-12) ⭐️ 6.0/10
13. [GameMaker adopts Godot&\#x27;s AI contribution policy](#item-tech-news-13) ⭐️ 6.0/10
14. [Datasette Charts plugin suggests charts based on data shape](#item-tech-news-14) ⭐️ 6.0/10
15. [House Republicans Release Five Takeaways From Closed-Door Huang Interview](#item-tech-news-15) ⭐️ 6.0/10
16. [OpenAI expands Dots to ChatGPT Plus, defaults it on for enterprise](#item-tech-news-16) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache v0.5.9: gRPC Default and KV-Cache Scaling Updates](#item-ai-projects-1) ⭐️ 8.0/10
2. [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct and vLLM](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache Nightly RBLN Wheel](#item-ai-projects-3) ⭐️ 6.0/10
4. [LMCache v0.5.9-xpu: Intel XPU/SYCL Wheel for KV-Cache Serving](#item-ai-projects-4) ⭐️ 6.0/10
5. [LMCache v0.5.9 ROCm 7.2 Wheel](#item-ai-projects-5) ⭐️ 6.0/10
6. [LMCache v0.5.9-rbln: KV Cache for Rebellions RBLN NPUs](#item-ai-projects-6) ⭐️ 6.0/10
7. [LMCache v0.5.9 ROCm Wheel \(PyTorch 2.10\)](#item-ai-projects-7) ⭐️ 5.0/10

**Financial News**
1. [Tencent May Shift Up to Half of RMB 30 Billion Nvidia Chip Budget to Domestic Suppliers, Reuters Reports](#item-finance-news-1) ⭐️ 8.0/10

**Twitter News**
1. [OpenAI and SpaceX Strike Deal to Bring OpenAI Models, Including Astra, to Build \(Formerly Cursor\)](#item-twitter-news-1) ⭐️ 7.0/10
2. [OpenAI Expands Salesforce Partnership to Bring Sales Workflows to ChatGPT and dots](#item-twitter-news-2) ⭐️ 7.0/10
3. [Coordinating Claude Code and Codex on one repo without stepping on each other](#item-twitter-news-3) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [WireGuard list discusses post-quantum support and v2](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) ⭐️ 8.0/10

A WireGuard mailing-list post discusses post-quantum WireGuard and a WireGuard v2 effort, according to the available item summary. The excerpt does not provide a protocol specification, implementation details, release timeline, or confirmation that either capability has shipped. The thread drew substantial community attention, including interest from VPN providers.

hackernews · cpach · Dec 2, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50736464)

**「Background」** WireGuard uses one fixed recipe of modern ciphers instead of a negotiable menu, a design choice that makes the protocol small and easier to audit. That fixed-suite design is why post-quantum support and a WireGuard v2 effort are protocol-level changes: new cryptography cannot simply be enabled as an option in the existing handshake.

**「Near-term path is configuration, not v2」** Near-term post-quantum protection does not have to wait for a v2 protocol: external coverage notes that WireGuard becomes post-quantum resistant when a post-quantum key is loaded into its existing pre-shared-key slot, making adoption a configuration choice rather than a protocol upgrade. Provider-side work is already the practical route — an IVPN staffer in the thread linked the company&\#x27;s quantum-resistant WireGuard documentation and said it is being revised for improvements. Because the supplied excerpt carries no protocol detail, whether a v2 effort would keep or replace that pre-shared-key mechanism, and how it would interact with operators who already use the slot for conventional hardening, remains unanswered.

**「Community discussion」** Commenters thanked Jason and described the statement as even-keeled, while one said WireGuard pre-shared keys give them confidence in exposing the service publicly. An IVPN employee linked the provider&\#x27;s earlier quantum-resistant work and asked for review and feedback, and another commenter said Tailscale needs to get onboard.

<details><summary>References</summary>
<ul>
<li><a href="https://encryptioncodex.org/algorithms/wireguard">WireGuard : A small, modern VPN with one fixed set of ciphers</a></li>
<li>Post-quantum VPN: what it is and what it protects - Secria</li>

</ul>
</details>

**Tags**: `#WireGuard`, `#post-quantum cryptography`, `#VPN`, `#network security`, `#open source`

---

<a id="item-tech-news-2"></a>
### [NSA urges immediate migration to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA is advising organizations to begin migrating to post-quantum cryptography immediately, framing the transition as necessary to protect national security and encrypted data. The supplied summary of the guidance does not specify a migration deadline or algorithm requirements, and it does not claim that current RSA/ECDSA deployments are already broken.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** CNSA 2.0 is the algorithm suite referenced in the NSA advisory materials; an appendix to the new guidance summarizes CNSA 2.0 and CNSA 1.0 algorithms, functions, standards, and parameters. Horizon&\#x27;s Dec. 1 digest reported that Anthropic&\#x27;s lattice-cryptography papers found no practical threat to ML-KEM or ML-DSA, the post-quantum standards whose underlying mathematics the papers examined, because the described quantum advantage appeared only at key sizes far beyond practical use.

**「Impact」** Organizations following the UK NCSC’s post-quantum migration timeline face staged deadlines: by 2028 they are to identify cryptographic vulnerabilities and produce migration plans, and by 2031 they are to complete migration for high-assurance and long-lifespan systems. For those organizations, the immediate work is cryptographic inventory and planning, with the highest-priority replacements scheduled for completion by 2031.

**「Community discussion」** Commenters debated the urgency: RobinL highlighted a same-day release saying recent SI advances do not present an immediate and widespread threat, while 6thbit read the NSA&\#x27;s language as &quot;transition&quot; and &quot;must prioritize implementation&quot; rather than an RSA/ECDSA break announcement. bux93 contrasted the UK NCSC&\#x27;s less urgent statement, which points to completing highest-priority actions by 1 January 2031, and adrian\_b noted the NSA-promoted CNSA 2.0 suite.

<details><summary>References</summary>
<ul>
<li><a href="https://cirg.org/statements/1/">2026-12-01 — Anthropic releases four lattice-cryptography papers, flags no practical PQC threat</a></li>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post - Quantum</a></li>
<li><a href="https://leonidasgorgo.medium.com/global-roadmap-for-quantum-computing-quantum-encryption-implementation-2025-2035-e3700b25d877">Global Roadmap for Quantum Computing &amp; Quantum ... | Medium</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#cryptography policy`, `#NSA`, `#software infrastructure`

---

<a id="item-tech-news-3"></a>
### [DeepMind publishes CellGemma model page for cancer therapy discovery](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind has published a page for CellGemma, which it describes as a model built to help accelerate discovery of new cancer therapies. The supplied material does not establish the model&\#x27;s release status, training data, benchmark performance, licensing, or access terms, so the claimed capability is not independently verified here.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「Background」** Google DeepMind describes CellGemma as a next-generation biological foundation model built to help accelerate discovery of new cancer therapies. Its stated task is to predict how human cells respond to candidate treatments, so researchers can prioritize cancer-therapy strategies.

**「Community Discussion」** The most substantive disagreement is methodological: LarsDu88 argues that several compared models fail to beat a mean-shift baseline and that CellGemma can produce context-specific mean expression, raising questions about how much of any advantage comes from baseline setup. brunohaid and awongh question whether high-level token prediction can capture cellular mechanisms, while ray\_\_ argues the model&\#x27;s practical value is in distinguishing known biology or pathway effects from novel experimental signals.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>

</ul>
</details>

**Tags**: `#AI for biology`, `#cancer research`, `#foundation models`, `#model evaluation`, `#DeepMind`

---

<a id="item-tech-news-4"></a>
### [OpenSSH documents post-quantum key exchange and signatures](https://www.openssh.org/pq.html) ⭐️ 7.0/10

OpenSSH&\#x27;s post-quantum cryptography page documents the project&\#x27;s support for post-quantum key exchange and signature algorithms in SSH. The supplied material does not identify a new release, version, or default change, so it is best read as reference documentation for available PQ mechanisms rather than an announcement of newly shipped behavior. It is aimed at SSH users and administrators assessing migration to quantum-resistant cryptography.

hackernews · pmontra · Dec 2, 19:42 · [Discussion](https://news.ycombinator.com/item?id=50734745)

**「Background」** OpenSSH&\#x27;s post-quantum work builds on the hybrid ssh-mldsa44-ed25519 scheme, which combines ML-DSA 44 with Ed25519 as specified in draft-miller-sshm-mldsa44-ed25519-composite-sigs; the project&\#x27;s release notes describe this as experimental composite post-quantum signature support. Horizon&\#x27;s October 7 digest reported that OpenSSH 10.6 was the release that enabled the hybrid post-quantum ssh-mldsa44-ed25519 signature algorithm alongside other changes. The documentation page now linked is a reference covering PQ key exchange and signature support rather than a new release announcement.

**「Version alignment matters more than defaults」** Because hybrid post-quantum key exchange is already the default — sntrup761x25519-sha512 since OpenSSH 9.0 \(April 2022\) and mlkem768x25519-sha256 since 10.0 \(April 2025\) — servers and clients that simply stay current get PQ confidentiality on long-lived sessions without configuration changes, addressing harvest-now-decrypt-later risk. The harder migration is post-quantum signatures: one commenter reported that an mldsa44-ed25519 key generated with the OpenSSH\_10.5p1 shipped on macOS 27 would not authenticate against servers running 10.6, and only worked after installing 10.6 locally and regenerating the key, so operators should align client and server versions before rolling out ML-DSA keys.

**「Community discussion」** Commenters focused on practical interoperability: djhworld reported that macOS 27&\#x27;s OpenSSH\_10.5p1 can generate an mldsa44-ed25519 key but could not get it working with servers running OpenSSH 10.6 until they installed 10.6 locally and regenerated the key. chasil noted that Tinyssh implements only DJB&\#x27;s post-quantum family \(NTRU Prime\), not Kyber/Dilithium, and that their terminal emulators did not support NTRU Prime.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH: Release Notes</a></li>
<li><a href="https://lwn.net/Articles/1098980/">2026-10-07 — OpenSSH 10.6 adds post-quantum signatures, deprecates scp -R</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>
<li><a href="https://postquantum.wiki/post-quantum-ssh">Post-quantum SSH · postquantum.wiki</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#post-quantum cryptography`, `#SSH`, `#security`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Mastodon 5.0 released with UI and moderation changes](https://lwn.net/Articles/1111126/) ⭐️ 7.0/10

Mastodon 5.0 has been released, bringing user-interface changes, consolidated moderation tools, and a federation performance fix. Moderation tools are moved onto a single page, and account deletion sends fewer notifications to other servers. The LWN item describing the release does not specify the individual UI changes or enumerate the remaining features beyond &quot;and more.&quot;

rss · LWN.net · Dec 2, 17:57

**「Background」** Mastodon is an open-source, federated social platform: independent servers host their own accounts and exchange activity with one another rather than operating under a single central service. That architecture is why deleting an account can generate traffic to other servers, the cross-server notification load that 5.0 addresses. The release also consolidates moderation tooling that was previously spread across separate pages.

**「Impact」** Instance operators who delete accounts in bulk — for example when clearing spam registrations — should see fewer outbound notifications generated toward remote servers, since 5.0 includes a performance fix that cuts the number of notifications sent to other servers during account deletion. Moderators also face a workflow change: moderation tools are now consolidated onto a single page rather than being spread across separate screens, so existing moderation routines will need to be re-learned in the new layout.

**Tags**: `#Mastodon`, `#fediverse`, `#open source`, `#social media`, `#software release`

---

<a id="item-tech-news-6"></a>
### [Microsoft: November Outlook Outage May Cut Microsoft 365 Growth by 1–2 Points](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

Microsoft said the nearly day-long November Outlook outage is expected to reduce year-over-year growth in its Microsoft 365 commercial cloud business by 1–2 percentage points, with users in Europe and Asia more heavily affected. The company said it will bear related costs under its service-level agreements. CNBC estimated the revenue impact at close to $500 million, a figure Microsoft did not state, and Microsoft shares fell 2% on December 1, the day the disclosure was reported.

telegram · zaihuapd · Dec 2, 07:30

**「Background」** Horizon’s November 14 digest reported that Outlook, Teams and Copilot had been down globally for more than 12 hours, disrupting business and government communications, and that Microsoft attributed the failure to a server issue while saying it found no malicious activity. Horizon’s November 17 digest then reported that Microsoft blamed the email outage on a software defect introduced by a July fix, a regression from an earlier update rather than a new, unrelated fault.

**「SLA credit exposure」** Commercial Microsoft 365 customers, especially in Europe and Asia where the outage hit harder, now face the practical step of checking whether the near-day disruption qualifies for service-level-agreement credits. Microsoft said it will bear the corresponding SLA costs, making contract terms and incident timelines the key evidence for affected organizations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/technology/microsoft-365-outlook-down-thousands-us-users-downdetector-shows-2026-11-12/">2026-11-14 — Microsoft Outlook, Teams, Copilot Global Outage Exceeds 12 Hours</a></li>
<li><a href="https://www.theregister.com/saas/2026/11/16/microsoft-blames-monster-email-outage-on-software-defect-introduced-in-july-fix/5310026">2026-11-17 — Microsoft blames email outage on defect from July fix</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html">Microsoft Outlook outage may cost nearly $ 500 million</a></li>

</ul>
</details>

**Tags**: `#Microsoft 365`, `#Outlook outage`, `#cloud reliability`, `#SLA`, `#service disruption`

---

<a id="item-tech-news-7"></a>
### [CAS institute reports 1 Tbps laser downlink in domestic record demo](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Aerospace Information Research Institute of the Chinese Academy of Sciences, working with several partner institutions, demonstrated a free-space laser communication link with a peak downlink rate of 1 Tbps at the Miyun station of China Remote Sensing Satellite Ground Station. The institute described it as a new domestic record for laser communication speed. The experiment ran under relatively strong atmospheric turbulence and sustained hour-level stable, zero-error transmission with efficiency held above 95 percent. The team positions the approach as a Tbps-class communications option for remote-sensing satellites and 6G satellite networks; the report describes an experiment, not an operational service.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Free-space laser communications carry data on optical beams rather than radio waves, and Tbps-class satellite-to-ground laser links still lack mature engineering solutions in China or abroad, according to the report. Horizon&\#x27;s Nov. 18 digest had reported the same institute setting a domestic 27 Gbps record with a Q/V-band radio-frequency link; the new experiment uses laser optics and reports a 1 Tbps downlink.

**「Impact」** For remote-sensing operators, the result indicates a ground-station link that can move data at Tbps-class rates through turbulence rather than only in benign lab conditions, which matters for satellites that generate data faster than conventional radio downlinks can offload it. The claim rests on the institute&\#x27;s own account and is a domestic rather than a global record, so independent measurement and an operational deployment would still be needed before ground segments can plan around it.

<details><summary>References</summary>
<ul>
<li><a href="https://www.news.cn/tech/20261117/d6323540dccf4e2a976c48a762795956/c.html">2026-11-18 — 中国 Q/V 频段双向无线通信验证达 27 Gbps，刷新国内纪录</a></li>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫星网络，我 国 完成 Tbps ...</a></li>

</ul>
</details>

**Tags**: `#laser communication`, `#satellite communications`, `#6G`, `#optical wireless`, `#research milestone`

---

<a id="item-tech-news-8"></a>
### [Xiaomi releases embodied multi-view generation and editing model U1](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

Xiaomi released Xiaomi-Robotics-U1 on December 2, an embodied-intelligence model that unifies multi-view generation and editing and supports five operations: transfer, replace, add, remove, and move. Xiaomi says the model ranked highest on its self-built benchmark for total score, instruction following, and multi-view consistency. It also claims that training Xiaomi-Robotics-1 with edited data, using only 1–8 hours of real demonstrations per task, raised average success on five tasks in unseen environments from 11.1% to 82.2%; the results have not been independently verified and the source gives no technical details.

telegram · zaihuapd · Dec 2, 11:42

**「Model interface」** Xiaomi&\#x27;s project page describes Xiaomi-Robotics-U1 as a unified autoregressive model for controllable embodied multi-view synthesis. Its inputs can combine robot state, scene descriptions, and visual observations, and its output is a set of images indexed by camera view so that generated or edited content can be used by downstream perception and policy components.

**「Impact」** For robotics teams, the claimed 11.1%-to-82.2% gain suggests generated and edited multi-view data could stretch scarce real demonstrations; the practical test is whether the approach generalizes beyond Xiaomi&\#x27;s self-built five-task benchmark and whether the model or pipeline is made available, neither of which the source establishes.

<details><summary>References</summary>
<ul>
<li><a href="https://robotics.xiaomi.com/xiaomi-robotics-u1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**Tags**: `#具身智能`, `#机器人学习`, `#多视角生成`, `#多模态模型`, `#小米`

---

<a id="item-tech-news-9"></a>
### [OpenAI models can run in customer data centers via AWS](https://x.com/OpenAI/status/2128193948124619259) ⭐️ 7.0/10

OpenAI said on December 2 that customers can now run its models through Amazon Bedrock inside their own data centers using AWS AI Factories. AWS builds and operates the dedicated infrastructure, and inference takes place within the customer&\#x27;s security boundary, according to OpenAI. Customers can reuse the Amazon Bedrock API they use in AWS Regions. The announcement did not provide details on model availability, pricing, architecture, or independent validation.

telegram · zaihuapd · Dec 2, 19:49

**「Earlier context」** Horizon&\#x27;s October 22 digest reported that OpenAI planned to make its frontier models and Codex available through Google Cloud&\#x27;s Model Garden, with Microsoft still described as OpenAI&\#x27;s primary cloud partner and the availability announced rather than shipped. The AWS arrangement extends OpenAI&\#x27;s multi-cloud distribution to a dedicated deployment model in which AWS builds and operates infrastructure inside the customer&\#x27;s own data center while preserving the Amazon Bedrock API.

**「Deployment implications」** Customers with data-residency or sovereignty constraints can keep inference inside their own security boundary while continuing to call the same Amazon Bedrock API they already use in AWS regions, so existing Bedrock integrations should not require rework. AWS states that its Nitro System enforces zero operator access on the underlying Trainium and NVIDIA GPUs, restricting AWS operators and model providers alike from reaching customer data, though model availability varies by geography and must be confirmed per site before planning a deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/openai-models-google-cloud/">2026-10-22 — OpenAI brings frontier models and Codex to Google Cloud Model Garden</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://aws.amazon.com/bedrock/openai/">OpenAI frontier models on Amazon Bedrock – AWS</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AWS`, `#Amazon Bedrock`, `#企业AI`, `#数据主权`

---

<a id="item-tech-news-10"></a>
### [Dwarkesh Patel Urges Anthropic and OpenAI to Release Internal Models](https://www.dwarkesh.com/p/no-internal-external-gap) ⭐️ 6.0/10

Dwarkesh Patel published an essay arguing that Anthropic and OpenAI should release their secret internal models. The piece is opinion and policy commentary, not a release announcement: the supplied material contains no new model results, technical methodology, or commitments from either company. It drew a large Hacker News discussion centered on transparency, safety, and the power asymmetry between model builders and the rest of society.

hackernews · jekude · Dec 2, 20:28 · [Discussion](https://news.ycombinator.com/item?id=50735572)

**「Background」** Horizon&\#x27;s November 25 digest relayed an Axios report that staff at Anthropic and OpenAI were internally discussing whether to stop releasing their most capable unreleased models, deploy them only internally, or halt further training; the report cited unnamed sources, and neither company announced a specific release change. That debate is the backdrop for Patel&\#x27;s essay, which argues that keeping the strongest models internal would widen the gap between the systems labs use for recursive self-improvement and those the public can test or govern.

**「What the counter-proposal means for outside researchers」** The alternative proposals on the table would restrict labs&\#x27; internal use of frontier models rather than require releasing them: Dario Amodei has proposed a 60–90 day waiting period during which &quot;a frontier AI model with significantly greater capabilities cannot be used to enhance the capabilities of future frontier AI models,&quot; and TechCrunch reported Anthropic delayed its next model alongside that call. If internal-use limits of this kind are adopted instead of disclosure, researchers and developers outside the labs would still have no access to the strongest models, leaving the benchmarking and comparison concerns raised in the thread unaddressed. These are vendor proposals, not enacted rules.

**「Community discussion」** Commenters largely backed greater disclosure but disagreed on its form: one argued the central risk is the power asymmetry between model builders and society, another said labs should not build models they would not release and have overstated dangers, and a third favored publishing architecture details rather than weights. A separate thread pressed for a precise definition of “recursive self-improvement,” asking whether restrictions would cover autonomous model-building or any human use of internal models for coding assistance.

<details><summary>References</summary>
<ul>
<li><a href="https://www.axios.com/2026/11/24/anthropic-openai-unreleased-ai-safety-risks">2026-11-25 — Anthropic, OpenAI Staff Reportedly Debate Halting Release of Unreleased Models</a></li>
<li><a href="https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/">Anthropic delays its next AI model as Amodei calls for... | TechCrunch</a></li>
<li><a href="https://www.businessinsider.com/dario-amodei-essay-pacing-frontier-part-2-speed-limits-rsi-2026-11">8 Takeaways From Dario Amodei &#x27;s New AI Essay - Business Insider</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#model transparency`, `#open weights`, `#recursive self-improvement`, `#industry analysis`

---

<a id="item-tech-news-11"></a>
### [Amber Eye: a Slay the Spire engine approaching top-level play](https://8e9f.github.io/amber_eye/) ⭐️ 6.0/10

Amber Eye, an engine for Slay the Spire, is reported to approach top-level play, but the supplied item gives no benchmark figures, release or version information, or implementation details. The discussion treats it as a game-AI project aimed at “ideal Spire”—an abstract version with truly random outcomes rather than seeded RNG—and examines its card evaluations, including a disputed low rating for Searing Blow. One commenter says its macro strategy is strong enough to compensate for weaker micro play.

hackernews · gcmeplz · Dec 2, 18:38 · [Discussion](https://news.ycombinator.com/item?id=50733552)

**「Background」** Slay the Spire is a 2019 roguelike deck-building game developed by indie studio Mega Crit. Amber Eye is an engine for that game, so its reported strength is assessed in the context of Slay the Spire&\#x27;s card, relic, and combat decisions.

**「Community discussion」** Commenters dispute the engine’s card rankings: one argues that Searing Blow is undervalued because each upgrade has a larger marginal gain, making upgrade-path planning powerful. Another commenter finds it surprising that macro-strategy strength can compensate for weaker micro play, while a separate thread questions whether “ideal Spire” truly random draws differ from the retail game’s seeded or shuffled randomness.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Slay_the_Spire">Slay the Spire - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#game AI`, `#Slay the Spire`, `#machine learning`, `#strategy games`, `#Hacker News`

---

<a id="item-tech-news-12"></a>
### [Nvidia and SpaceX reportedly partner on orbital datacenters](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) ⭐️ 6.0/10

Nvidia and SpaceX are reported to be partnering to launch datacenters into space, according to a Next Platform article surfaced on Hacker News. The supplied material contains only the headline claim: no architecture, compute capacity, launch schedule, cost estimate, or named customer was disclosed, and neither company&\#x27;s position is quoted. The report describes an announced partnership rather than a demonstrated or independently measured capability, so the feasibility of orbital compute remains unverified.

hackernews · jonbaer · Dec 2, 15:41 · [Discussion](https://news.ycombinator.com/item?id=50730556)

**「Background」** Horizon&\#x27;s Nov. 27 digest reported that the FCC had authorized SpaceX&\#x27;s Starmind constellation—up to 1 million satellites for in-orbit data processing at altitudes of 500 to 1002 kilometers—with conditions covering communications backup, progress filings, and orbital-debris mitigation. Nvidia&\#x27;s orbital effort also follows an earlier, never-released &quot;Vera Rubin Space-1&quot; chip plan; TechCrunch reported on Dec. 1 that the SpaceX co-designed Kyber Galaxy system supplants it.

**「What viability hinges on」** Any evaluation of the Nvidia–SpaceX plan has to clear a bar that outside assessments still treat as open: the U.S. GAO&\#x27;s April 2026 spotlight found that space-based datacenters rely on mature power, cooling and communications technologies but that their deployment and operation at datacenter scale is unproven. BCG&\#x27;s August 2026 analysis frames commercial viability as a sensitivity problem across three variables — launch cost per kilogram, satellite mass per 100 kW of compute capacity, and terrestrial electricity prices — so operators weighing orbital capacity against ground facilities should benchmark against those inputs rather than the partnership announcement itself.

**「Community Discussion」** Commenters focused on physics and economics: one worked through the Stefan–Boltzmann limit, estimating roughly 2.04 km² of radiator surface to reject 1 GW of heat at 40 °C with 0.9 emissivity, plus about 2.45 km² of solar collection at 30% efficiency, and argued the concept does not survive the numbers. Others questioned why orbital datacenters would beat Earth-based facilities on renewable power and closed-loop cooling, and raised orbital-population concerns such as light pollution for optical astronomy and radio interference with radio telescopes; another commenter claimed Nvidia holds 130 million SpaceX shares and would benefit financially either way, a claim not verified in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geekwire.com/2026/fcc-clears-spacex-million-satellites-starmind-data-center/">2026-11-27 — FCC approves SpaceX&#x27;s Starmind constellation of up to 1 million data-center satellites</a></li>
<li><a href="https://techcrunch.com/2026/12/01/spacex-is-planning-to-launch-19-billion-of-chips-into-space-every-year/">SpaceX is planning to launch $19 billion of chips into space every year</a></li>
<li><a href="https://www.gao.gov/products/gao-26-109012">Science &amp; Tech Spotlight: Data Centers in Space | U.S. GAO</a></li>
<li><a href="https://www.bcg.com/publications/2026/space-based-data-centers-cost-outlook">Space-Based Data Centers: Cost and Outlook to 2040 | BCG</a></li>
<li><a href="https://www.gao.gov/assets/gao-26-109012.pdf">GAO-26-109012, SCIENCE &amp; TECH SPOTLIGHT: DATA CENTERS IN SPACE</a></li>

</ul>
</details>

**Tags**: `#space datacenters`, `#Nvidia`, `#SpaceX`, `#data center cooling`, `#orbital infrastructure`

---

<a id="item-tech-news-13"></a>
### [GameMaker adopts Godot&\#x27;s AI contribution policy](https://gamemaker.io/en/blog/gamemaker-ai-contributions) ⭐️ 6.0/10

GameMaker has adopted an AI contribution policy modeled on Godot&\#x27;s, setting expectations for how much AI-generated code its community contributors may submit. The announcement is a governance policy rather than a product or engine release, and the linked blog post was not available in the supplied material, so the specific thresholds are known mainly through community characterization. Commenters describe Godot&\#x27;s version as asking contributors not to submit substantial AI-generated code, allowing only small snippets of roughly 15 lines, and requiring that contributors understand the code they contribute. GameMaker&\#x27;s move extends that framework to its own project.

hackernews · ivorius · Dec 2, 14:48 · [Discussion](https://news.ycombinator.com/item?id=50729675)

**「Background」** Godot updated its contribution policy in June 2026 to address concerns about AI-assisted contributions, establishing guidelines for how AI-generated work is handled. GameMaker, which distributes its engine as a source-available product, said it is formally adopting those Godot guidelines to set clear expectations and manage the added burden of AI-related contributions.

**「Impact for contributors」** GameMaker contributors should expect pull requests dominated by AI-generated code to face rejection or requests for justification, and to be held to understanding whatever they submit. The practical constraint is review capacity: as one commenter working at a company using AI coding agents noted, output volume rose but review and cognitive load remained the bottleneck, and the burden fell on reviewers.

**「Community discussion」** Commenters split between viewing the policy as sound governance and questioning whether AI restrictions address the real problem. mindwok argued that large open-source projects like Godot are not just bundles of functionality but mechanisms for reaching consensus on how things should be built, making contribution rules part of that process, while Ciantic contrasted the approach with Bevy&\#x27;s more permissive stance of tolerating &quot;careful human-driven AI.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://gamemaker.io/en/blog/gamemaker-ai-contributions">AI-Assisted Contributions in GameMaker</a></li>
<li><a href="https://www.gamesindustry.biz/gamemaker-adopts-godot-engine-projects-ai-contribution-guidelines-to-protect-the-ongoing-stability-and-maintainability-of-its-engine">GameMaker adopts Godot Engine Project&#x27;s AI contribution ...</a></li>
<li><a href="https://www.gaming.net/ai-generated-code-faces-new-limits-in-gamemaker-contribution-rules/">AI-Generated Code Faces New Limits in GameMaker Contribution ...</a></li>

</ul>
</details>

**Tags**: `#open-source governance`, `#AI policy`, `#game development`, `#GameMaker`, `#Godot`

---

<a id="item-tech-news-14"></a>
### [Datasette Charts plugin suggests charts based on data shape](https://simonwillison.net/2026/Dec/2/datasette-charts/) ⭐️ 6.0/10

Simon Willison introduced Datasette Charts, a new plugin for Datasette users that automatically suggests charts based on the shape of their data. A video demo for Datasette Advent Day 2 explores iNaturalist brown pelican sightings with maps, line charts, calendar heatmaps and box charts. The post is a brief announcement with a demo and does not specify version requirements or installation steps.

rss · Simon Willison · Dec 2, 23:59

**「Prior context」** Datasette Charts did not appear from nowhere: it was first published as datasette-charts 0.1a0 on November 23, 2026, described at the time as a charting plugin for Datasette that its author had been mulling &quot;for over a year&quot; before building an initial prototype. The December 2 Advent post presents that same plugin to a wider audience, adding a video walkthrough of its automatic chart suggestions. Datasette itself supports extending the application through plugins installed from PyPI, the distribution route the charts plugin uses.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/17/datasette-lite/">2026-11-18 — Datasette Lite rewritten with service workers to run full Datasette in-browser</a></li>
<li><a href="https://simonwillison.net/2026/Nov/23/datasette-charts/">Release: datasette - charts 0.1a0 | Simon Willison’s Weblog</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#data visualization`, `#plugins`, `#open source`

---

<a id="item-tech-news-15"></a>
### [House Republicans Release Five Takeaways From Closed-Door Huang Interview](https://foreignaffairs.house.gov/news/press-releases/top-five-takeaways-from-jensen-huang-s-transcribed-interview-with-the-house-foreign-affairs-committee) ⭐️ 6.0/10

Republicans on the US House Foreign Affairs Committee published five takeaways from a closed-door transcribed interview with Nvidia CEO Jensen Huang, released on December 1. According to the committee&\#x27;s account, Huang said he could not recall how many chips Nvidia sold to Megaspeed or why supply to the company was stopped, did not remember whether he disclosed an extramarital affair as required for his security clearance, and said he is unfamiliar with military uses of chips, leaving such judgments to the US government. He also said he had read reports of AI-chip smuggling and did not deny that smuggling occurs, and attributed export compliance and customer due diligence to Nvidia general counsel Teter. The committee said Teter was scheduled to be interviewed on December 2. The five points are the committee&\#x27;s characterization of Huang&\#x27;s testimony, not a transcript or a response from Nvidia.

telegram · zaihuapd · Dec 2, 06:00

**「Background」** Megaspeed, the Nvidia customer Huang was asked about, was already at the center of U.S. export-control scrutiny: Horizon&\#x27;s Nov. 23 digest summarized an FT report alleging that a Prince Group-linked figure helped move Nvidia chips into China and that a Malaysian Megaspeed subsidiary declared about $4.6 billion in imports between December 2024 and December 2025. Horizon&\#x27;s Nov. 25 digest reported that Singapore&\#x27;s prime minister said the country would not be a conduit for evading U.S. chip controls, after the U.S. Commerce Department added Megaspeed and six other Southeast Asian firms to a trade blacklist.

**「Impact」** The committee&\#x27;s questioning now moves to the executive Huang identified as owning export compliance and customer due diligence, with Teter&\#x27;s interview set for the day after the takeaways were published. Companies selling AI accelerators into regulated markets should expect scrutiny of how sales records, supply cutoffs, and customer vetting are documented, since the committee is pressing on details Huang said he could not recall.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/f3ad8a81-3890-4a8a-8853-ff0a94b08ba9?syn-25a6b1a6=1">2026-11-23 — FT alleges Prince Group-linked figure helped smuggle Nvidia chips to China</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-24/singapore-won-t-be-conduit-to-skirt-us-chip-curbs-wong-says">2026-11-25 — Singapore Will Not Be a Conduit for US Chip Control Evasion, PM Says</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#export controls`, `#AI chips`, `#US policy`, `#chip smuggling`

---

<a id="item-tech-news-16"></a>
### [OpenAI expands Dots to ChatGPT Plus, defaults it on for enterprise](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) ⭐️ 6.0/10

OpenAI announced that its Dots AI agent will be available to $20-per-month ChatGPT Plus subscribers starting Dec 2, after previously being limited to Pro users starting at $100 per month, Business Premium, and enterprise customers. Dots is also launching in the European Economic Area, the UK, and Switzerland, and OpenAI said it will be enabled by default for enterprise. Enterprise teams can use Dots free until Jan 13, 2027, with billing beginning Jan 14.

telegram · zaihuapd · Dec 2, 14:38

**「Earlier launch」** OpenAI introduced dots in late September 2026 as always-on agents powered by GPT-6 Astra. At launch, they were available in ChatGPT to Pro and Business Premium users in eligible markets, while Enterprise, Edu, and Healthcare workspaces could try the beta only after an administrator enabled it, as Horizon&\#x27;s September 30 digest reported.

**「Impact」** ChatGPT Plus subscribers can use Dots without upgrading to a $100-and-up Pro or Business Premium plan, while enterprise teams need to account for default enablement and for charges that start Jan 14, 2027, after the free trial ends.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/OpenAI/status/2104984504133918973">2026-09-30 — OpenAI Introduces “dots,” Powered by GPT-6 Astra</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT`, `#AI agents`, `#product rollout`, `#pricing`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache v0.5.9: gRPC Default and KV-Cache Scaling Updates](https://github.com/LMCache/LMCache/releases/tag/v0.5.9) ⭐️ 8.0/10

LMCache v0.5.9 makes gRPC the default multiprocess transport, carries multi-chunk-size support through KV registration and vLLM integration, reorganizes CI, and improves cache transfer and prefetch performance.

github · travisVux · Dec 2, 12:05

**「Problem Solved」** KV-cache serving across processes and model-specific chunk sizes can suffer from transport complexity and inefficient cache movement. This release standardizes multiprocess communication on gRPC, threads effective chunk size through registration and vLLM paths, and reduces transfer/prefetch overhead by cutting padded-I/O copies, overlapping peer lookups, paging large inline transfers, and waking queued prefetches when L1 capacity frees up.

**「Background」** LMCache sits in the KV-cache layer of LLM serving: in multiprocess mode it can run as a standalone cache server that one or more vLLM instances connect to, separating cache storage from inference replicas \[tool-1-2\]. That makes transport, chunk handling, and cache-transfer efficiency infrastructure concerns rather than model changes. v0.5.9 is therefore a consolidation release: gRPC becomes the default multiprocess transport after CI validation, with ZMQ deprecated; multi-chunk-size support reaches KV registration and vLLM integration; and transfer/prefetch paths receive targeted latency and copy reductions. The broader effect is to make distributed KV-cache reuse more deployable and scalable for production LLM serving, though the release is an incremental serving-stack improvement rather than a new model or architecture.

<details><summary>References</summary>
<ul>
<li>LMCache 示例 - vLLM 文档</li>

</ul>
</details>

**Tags**: `#LLM`, `#inference`, `#serving`, `#KV cache`, `#gRPC`, `#performance`, `#CI`

---

<a id="item-ai-projects-2"></a>
### [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct and vLLM](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 7.0/10

LMCache published nightly ROCm 7.2 wheels built from its \`dev\` branch for AMD Instinct gfx942 and gfx950 GPUs, ABI-matched to the upstream vLLM ROCm image \(torch 2.13, cp312\). The build is installable into a vLLM ROCm container via pip.

github · github-actions\[bot\] · Dec 2, 08:52

**「Problem Solved」** KV caching for LLM inference on AMD Instinct depends on a compatible binary stack. This nightly provides ROCm 7.2 wheels explicitly ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image, reducing the need to build LMCache from source or reconcile torch/cp312 mismatches inside that container.

**「Background」** LMCache is a KV cache layer for LLM inference, and this build targets vLLM&\#x27;s ROCm container rather than the CUDA stack. It is a nightly from \`dev\`, not a stable release, scoped to AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\). Its significance is platform coverage: it lets users add LMCache to an upstream vLLM ROCm deployment with a pip install, though nightly builds may change without stability guarantees.

**Tags**: `#LLM`, `#inference`, `#KV cache`, `#ROCm`, `#vLLM`, `#AMD`, `#nightly`

---

<a id="item-ai-projects-3"></a>
### [LMCache Nightly RBLN Wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 6.0/10

LMCache published a nightly wheel for Rebellions RBLN NPUs, built from the dev branch on 2026-12-02 against torch-rbln 0.12.0 and torch 2.13.0+cpu. The wheel leaves torch-rbln, rebel-compiler, and the RBLN driver host-owned.

github · github-actions\[bot\] · Dec 2, 08:28

**「Problem Solved」** It gives RBLN NPU users a packaged LMCache installation path instead of requiring them to assemble the KV-cache stack themselves. By keeping torch-rbln, rebel-compiler, and the driver host-owned, the wheel avoids bundling hardware-specific dependencies and targets environments already set up for RBLN. The release provides no feature or performance details.

**「Background」** LMCache is a KV-cache management layer for LLM inference that stores and reuses cache across serving engines and memory/backends, reducing time-to-first-token and improving throughput for long prompts and reused context \(tool-1-1, tool-1-3\). The nightly-rbln wheel extends that stack to Rebellions RBLN NPUs: it is built from \`dev\` against torch-rbln 0.12.0 \(torch 2.13.0+cpu\), while torch-rbln, rebel-compiler, and the RBLN driver remain host-owned rather than bundled. In ecosystem terms, this adds a hardware-backend packaging path for LMCache beyond its existing GPU/CPU/backend coverage; RBLN&\#x27;s SDK is compiler-oriented, including bucketing for multiple input shapes \(tool-2-1\). Because the item is a nightly build artifact with no feature details or performance claims, it is a modest integration update, not a major LMCache release.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://lmcache.ai/en/">Building the Foundation of AI Memory Tensor with KV Cache ...</a></li>
<li>Bucketing - - RBLN SDK USER GUIDE -</li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#RBLN`, `#nightly build`, `#packaging`

---

<a id="item-ai-projects-4"></a>
### [LMCache v0.5.9-xpu: Intel XPU/SYCL Wheel for KV-Cache Serving](https://github.com/LMCache/LMCache/releases/tag/v0.5.9-xpu) ⭐️ 6.0/10

LMCache v0.5.9-xpu is an Intel XPU/SYCL build of the KV-cache system, packaged as a wheel built against pinned torch-xpu and oneAPI, with install steps for Intel vLLM XPU containers.

github · github-actions\[bot\] · Dec 2, 14:28

**「Problem Solved」** It addresses deployment friction for running LMCache on Intel XPU: users need a compatible wheel tied to the torch-xpu/oneAPI toolchain and host SYCL libraries. The release supplies that platform-specific package and container install guidance for this environment.

**「Background」** LMCache sits in the LLM serving stack as a KV-cache layer; vLLM’s documentation shows it used for disaggregated prefilling, CPU offloading, and KV cache sharing \[tool-1-1\]. The v0.5.9-xpu release is a platform-specific build: an Intel XPU/SYCL wheel built against a pinned torch-xpu + oneAPI toolchain, with runtime binding to host oneAPI/SYCL libraries and installation into an upstream Intel vLLM XPU container \[tool-1-3\]. Its main significance is broadening LMCache deployment to Intel XPU environments; it does not appear to be a core architectural or performance change to LMCache itself.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/v0.9.2/examples/others/lmcache.html">LMCache - vLLM</a></li>
<li><a href="https://github.com/LMCache/LMCache/releases">Releases · LMCache/LMCache · GitHub</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#Intel XPU`, `#SYCL`, `#LLM inference`, `#serving`, `#wheel`

---

<a id="item-ai-projects-5"></a>
### [LMCache v0.5.9 ROCm 7.2 Wheel](https://github.com/LMCache/LMCache/releases/tag/v0.5.9-rocm) ⭐️ 6.0/10

A prebuilt ROCm 7.2 wheel of LMCache v0.5.9 for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), ABI-matched to the upstream vLLM ROCm image \(torch 2.13, cp312\).

github · github-actions\[bot\] · Dec 2, 15:35

**「Problem solved」** Deploying LMCache&\#x27;s KV-cache offloading on AMD often requires building from source and matching the exact ROCm, PyTorch, Python, and vLLM ABI. This wheel provides an installable artifact for the upstream vLLM ROCm container, reducing build steps and binary-compatibility failures—without claiming new performance gains.

**「Background」** LMCache is a KV-cache offloading layer used with vLLM: it can move KV cache from GPU memory to CPU memory and other destinations, and vLLM/Ray Serve documentation describes LMCache as an integration for KV-cache offloading and KV-aware routing across tiers \(tool-1-1, tool-1-3\). vLLM is positioned as a fast, memory-efficient LLM inference and serving library, with ROCm documentation covering prebuilt containers for AMD GPUs; ROCm&\#x27;s vLLM container integrates ROCm, PyTorch, and vLLM with optimizations for AMD Instinct data center GPUs \(tool-2-1, tool-2-3\). Against that backdrop, v0.5.9-rocm is a platform-specific packaging release rather than a new feature: it provides a ROCm 7.2 wheel for AMD Instinct gfx942/gfx950 that is ABI-matched to the upstream vllm/vllm-openai-rocm image \(torch 2.13, cp312\), giving teams a prebuilt artifact for running LMCache inside that AMD vLLM container. The release notes do not describe performance data, new capabilities, or architectural changes.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.lmcache.ai/getting_started/quickstart/offload_kv_cache.html">Example: Offload KV cache to CPU | LMCache</a></li>
<li><a href="https://docs.ray.io/en/latest/serve/llm/user-guides/kv-cache-offloading.html">KV cache offloading — Ray 2.60.0</a></li>
<li><a href="https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/inference/vllm.html">vLLM inference and serving on ROCm — AMD ROCm AI Ecosystem</a></li>
<li><a href="https://rocm.docs.amd.com/en/docs-7.2.4/how-to/rocm-for-ai/inference/benchmark-docker/vllm.html">vLLM inference — ROCm Documentation</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#ROCm`, `#AMD`, `#vLLM`, `#inference`, `#release`, `#packaging`

---

<a id="item-ai-projects-6"></a>
### [LMCache v0.5.9-rbln: KV Cache for Rebellions RBLN NPUs](https://github.com/LMCache/LMCache/releases/tag/v0.5.9-rbln) ⭐️ 6.0/10

LMCache v0.5.9-rbln is a Rebellions RBLN NPU wheel of the LMCache KV-cache library, built against torch-rbln 0.12.0 \(torch 2.13.0+cpu\). It packages the existing v0.5.9 release for RBLN hardware; torch-rbln, rebel-compiler, and the RBLN driver remain host-owned and are not bundled.

github · github-actions\[bot\] · Dec 2, 15:18

**「Problem Solved」** KV-cache tooling for LLM inference has largely shipped as GPU-oriented packages, leaving NPU users to assemble builds themselves. This release provides a prebuilt wheel matching a specific torch-rbln version, so RBLN users can install LMCache without compiling it from source. The tradeoff is explicit dependency ownership: the wheel installs only into an environment that already has torch-rbln and rebel-compiler, and the RBLN driver must also be supplied by the host, so setup still requires a matching software stack rather than a single self-contained install.

**「Ecosystem context」** LMCache is a KV-cache management layer for LLM inference, focused on reuse, offloading, compression, and serving optimization; its project materials frame KV cache as AI-native memory that can be moved across workers and engines for distributed inference, and its vLLM integration can look up and inject cached KV chunks for reused input content. Rebellions&\#x27; RBLN stack supplies an NPU SDK with compiler, runtime, model zoo, and serving frameworks, while torch-rbln is a PyTorch extension for using RBLN NPU compute; rebel-compiler must be available in the same environment and is distributed through an RBLN package index that requires a portal account. In that context, v0.5.9-rbln is primarily a hardware-specific distribution of the existing v0.5.9 release: it extends LMCache packaging to Rebellions RBLN NPU hosts built against torch-rbln 0.12.0, but does not bundle the vendor driver, compiler, or torch-rbln, so its ecosystem impact is broader hardware reach rather than a new core LMCache feature or architecture change.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://www.cloudspress.com/what-is-lmcache-and-how-does-it-fit-into-an-llm-inference-stack/">What Is LMCache ? KV Cache Reuse in an LLM Inference Stack</a></li>
<li><a href="https://rebellions.ai/developers/">Developers - Rebellions</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#Rebellions RBLN`, `#release`, `#hardware backend`, `#packaging`

---

<a id="item-ai-projects-7"></a>
### [LMCache v0.5.9 ROCm Wheel \(PyTorch 2.10\)](https://github.com/LMCache/LMCache/releases/tag/v0.5.9-rocm-torch210) ⭐️ 5.0/10

LMCache published a platform-specific ROCm wheel for v0.5.9, built and tested inside the pinned AMD PyTorch container rocm7.2.4\_ubuntu24.04\_py3.12\_pytorch\_release\_2.10.0. It ships gfx942/gfx950 GPU code objects and all integrations from the corresponding LMCache release, with an exact ABI match required for installation.

github · github-actions\[bot\] · Dec 2, 15:34

**「Problem Solved」** Building LMCache&\#x27;s KV-cache extensions against AMD&\#x27;s PyTorch stack is fragile: the wheel must match a specific torch build, ROCm/HIP runtime, Python ABI, and C++ ABI \(\_GLIBCXX\_USE\_CXX11\_ABI=1\), or it will not load. This release removes that compilation burden by providing a prebuilt binary pinned to torch 2.10.0+rocm7.2.4.git3d3aa833, ROCm 7.2.4 \(HIP 7.2.53211\), and cp312 manylinux\_2\_39 x86\_64, so AMD GPU users can install with a single pip command instead of building from source.

**「Background &amp; Impact」** This is a distribution milestone, not a feature release. LMCache itself is a KV cache management layer for LLM inference that turns KV cache from temporary state into reusable, persistently stored knowledge — shareable across serving engines, observable via a monitoring stack, and aimed at reducing time-to-first-token and improving throughput, especially for long-context workloads \(tool-1-1, tool-1-2\). Operationally, a single LMCache server per node can serve multiple vLLM pods, providing process isolation, shared caching and independent resource scaling \(tool-1-3\).

Against that backdrop, \`v0.5.9-rocm-torch210\` re-publishes the existing v0.5.9 functionality as a prebuilt wheel for a pinned AMD stack: torch \`2.10.0+rocm7.2.4.git3d3aa833\`, ROCm \`7.2.4\` \(HIP \`7.2.53211\`\), \`cp312-cp312-manylinux\_2\_39\_x86\_64\`, \`\_GLIBCXX\_USE\_CXX11\_ABI=1\`, built and tested in \`rocm/pytorch:rocm7.2.4\_ubuntu24.04\_py3.12\_pytorch\_release\_2.10.0\`. It carries gfx942/gfx950 GPU code objects — architectures AMD documents among its CDNA generations \(tool-2-3\) — plus all integrations shipped by the corresponding LMCache release. The strict pinning is the substance here: ROCm wheels must match the exact torch/HIP ABI, so the artifact is usable only inside that matching container.

The impact is availability rather than capability. AMD GPU users on that exact image get an install path \(\`pip install lmcache==0.5.9+rocm7.2.4.torch2.10.git3d3aa833.cxx11abi1 --no-deps\`\) instead of building from source, which broadens where the same LMCache caching behavior can run without touching the core code. It introduces no new features, performance improvements or architectural changes, and no community discussion accompanied the release.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://docs.lmcache.ai/mp/index.html">Overview | LMCache</a></li>
<li>architectures.md - ROCm/hrx-system - GitHub</li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#KV cache`, `#LLM inference`, `#AMD GPU`, `#PyTorch`, `#release wheel`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Tencent May Shift Up to Half of RMB 30 Billion Nvidia Chip Budget to Domestic Suppliers, Reuters Reports](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

Tencent plans to redirect up to half of its at least RMB 30 billion budget for Nvidia chips next year to domestic suppliers, according to a Reuters report, which said Alibaba and ByteDance are also moving part of their 2027 Nvidia budgets to Chinese chips as tighter US restrictions limit access to high-end computing abroad. The figures describe company plans reported by Reuters, not confirmed purchases.

telegram · zaihuapd · Dec 2, 05:34

**「Background」** The shift follows a November 2026 U.S. Commerce Department move to close a route that had let Chinese companies, including ByteDance, rent advanced Nvidia computing power through Southeast Asian data centers, according to POLITICO and CNBC.

**「Who is affected」** Chinese cloud operators redirecting budgets to Huawei, Cambricon and other domestic suppliers face a supply bottleneck, since domestic advanced-chip manufacturing capacity remains limited, so the redirected money may not quickly become delivered computing power — and Tencent&\#x27;s total spending is expected to fall next year.

<details><summary>References</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/11/16/commerce-closes-chinas-backdoor-to-nvidia-chips-after-white-house-steps-in-01167199">Commerce closes China’s backdoor to Nvidia chips ... - POLITICO</a></li>
<li><a href="https://www.cnbc.com/2026/11/18/nvidia-us-ai-chip-export-controls-data-centers-.html">New U.S. chip curbs put Southeast Asia&#x27;s data center ... - CNBC</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/cambricon-targets-500000-ai-chips-in-2026-as-china-accelerates-domestic-hardware-push">Cambricon targets 500,000 AI chips in 2026 as China accelerates...</a></li>
<li><a href="https://www.hoverparts.com/article-5701890370352571.html">SMIC Accelerates 7nm and &quot;5nm-Like&quot; Chip Capacity Expansion to...</a></li>

</ul>
</details>

**Tags**: `#US export controls`, `#Nvidia`, `#domestic chips`, `#Tencent`, `#Alibaba/ByteDance`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [OpenAI and SpaceX Strike Deal to Bring OpenAI Models, Including Astra, to Build \(Formerly Cursor\)](https://x.com/OpenAI/status/2128275305320399293) ⭐️ 7.0/10

In a post published on 2 December 2026, OpenAI&\#x27;s official account announced that OpenAI and SpaceX &quot;have worked hard to reach a new agreement that brings OpenAI models, including Astra, to @Build \(formerly Cursor\).&quot;

The announcement frames the deal around engineering work rather than commercial terms: OpenAI says the two teams &quot;made important technical progress that will allow us to keep our models available in a tool developers use everyday.&quot; The wording points to continued availability of OpenAI models inside the developer tool rather than a first-time launch, though the post does not state this explicitly.

Key details are not disclosed in the source. There is no information on which specific models beyond Astra are covered, what the agreement&\#x27;s duration or financial terms are, when the integration takes effect, or how the technical work was carried out. Astra is named as an OpenAI model but is not otherwise described in the post.

The item is an official company announcement aimed at developers \(&quot;builders&quot;\), and it presents the agreement positively without addressing prior circumstances that may have prompted it. No independent confirmation, technical documentation, or third-party reporting accompanies the post in the material available here.

twitter · OpenAI · Dec 2, 23:49

**「Background」** Build is the developer tool formerly known as Cursor. OpenAI’s December 2 post says the OpenAI and SpaceX teams reached a new agreement to keep OpenAI models, including Astra, available in Build, citing unspecified “important technical progress.” The post does not disclose contract terms, duration, the full model list, or whether the agreement supersedes earlier wind-down notices.

The announcement follows a disputed contract transition. An archived Horizon summary says that on August 28 OpenAI told SpaceX it would wind down the agreement supplying OpenAI models to Cursor, with a proposed November 12, 2026 shutoff and no Astra access at all \[tool-2-2\]. A separate archived report described the move as OpenAI using a limited cancellation window after a change of control and said both sides were still talking, making November 12 a notice date rather than a settled outcome \[tool-2-3\]. A December 1 archived aggregator post claimed Cursor had been renamed Grok Build on November 30 and rewritten; those claims come from the archived summary and are not independently confirmed here \[tool-1-1\]. For ownership context, a Wikipedia entry lists Cursor among software assets operated through subsidiaries of SpaceX Super Intelligence \[tool-2-1\].

Astra is not a new name in OpenAI’s lineup: earlier archived OpenAI announcements referenced Astra Ultrafast and GPT-6 Astra Pro \[tool-1-2\] \[tool-1-3\]. The current post provides no technical detail about the “technical progress” it mentions and no community comments were supplied with the item.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/build/status/2127470300136964424">2026-12-01 — Post claims Cursor renamed Grok Build in full rewrite</a></li>
<li><a href="https://openai.com/zh-Hant/index/devday-2026-recap/">2026-09-30 — OpenAI DevDay: Dots always-on agent, GPT-6.1 Sol, and Astra Ultrafast</a></li>
<li><a href="https://x.com/OpenAI/status/2111192259073094035">2026-10-17 — OpenAI Announces GPT-6 Astra Pro Upgrade with Parallel Multi-Agent Tasks</a></li>
<li><a href="https://en.wikipedia.org/wiki/SpaceXAI">SpaceXAI - Wikipedia</a></li>
<li><a href="https://thinkreview.dev/blog/openai-decision-on-cursor-spacex">OpenAI is winding down Cursor . Here&#x27;s what ... | ThinkReview</a></li>
<li><a href="https://techpresso.co/blog/openai-winds-down-cursor-model-contract">OpenAI winds down Cursor model contract | Techpresso</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#partnership`, `#developer-tools`, `#Cursor`, `#AI-models`, `#announcement`

---

<a id="item-twitter-news-2"></a>
### [OpenAI Expands Salesforce Partnership to Bring Sales Workflows to ChatGPT and dots](https://x.com/OpenAI/status/2128235894683648028) ⭐️ 7.0/10

OpenAI announced an expansion of its partnership with Salesforce. The enhanced Salesforce plugin brings sales, marketing, and revenue operations workflows into ChatGPT and dots, OpenAI’s proactive agents. According to the announcement, teams can delegate work to ChatGPT and dots, respond to customers faster, and move deals forward while operating within existing Salesforce permissions and approval processes.

Salesforce will also make ChatGPT Enterprise and Codex available to all of its developers and knowledge workers. OpenAI said its GPT-Live models will power Slack Voice, and Salesforce will join the Daybreak program as both a partner and a customer to help strengthen the security of its products. The post is an official corporate partnership announcement and does not include pricing, rollout timing, or further implementation details.

twitter · OpenAI · Dec 2, 21:12

**「Background」** The announcement describes an expansion of OpenAI’s existing Salesforce integration: an enhanced Salesforce plugin is intended to bring sales, marketing, and revenue-operations workflows into ChatGPT and dots, OpenAI’s proactive agents, while respecting existing Salesforce permissions and approval processes. Salesforce also plans to make ChatGPT Enterprise and Codex available to all its developers and knowledge workers, and OpenAI’s GPT-Live models will power Slack Voice.

The security component centers on Daybreak, OpenAI’s program that combines its models, Codex, and security partners to accelerate cyber defense and help secure software \[tool-2-2\]. Daybreak Red supports advanced exploit development and authorized security testing, while Daybreak Blue lets verified defenders investigate vulnerabilities and validate fixes \[tool-2-3\]. Salesforce is joining Daybreak as both partner and customer, and its Professional Services teams will use Daybreak to help customers strengthen the security of their Salesforce implementations \[tool-2-1\].

No community comments were available in the supplied item, so this background relies on the announcement and the supporting OpenAI materials.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/expanding-our-salesforce-partnership/">OpenAI and Salesforce expand partnership to bring... | OpenAI</a></li>
<li><a href="https://doomers.ai/launches/openai-daybreak">OpenAI Daybreak launch: 5.6M views on X from 5.5M followers</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/openais-new-gpt-6-cyber-ai-finds-81-firefox-flaws-948-linux-bugs/">OpenAI &#x27;s new GPT-6 Cyber AI finds 81 Firefox flaws, 948 Linux bugs</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Salesforce`, `#enterprise AI`, `#partnership`, `#ChatGPT Enterprise`, `#Codex`, `#AI agents`, `#product announcement`

---

<a id="item-twitter-news-3"></a>
### [Coordinating Claude Code and Codex on one repo without stepping on each other](https://x.com/dotey/status/2128218433359606181) ⭐️ 6.0/10

In a post on X, 宝玉 \(dotey\) lays out a practical problem for multi-agent coding: run Claude Code on the backend and Codex on the frontend against the same repository, and the two agents compete for the same files or the same ports. Each agent&\#x27;s changes can be locally correct, yet the combined result fails to run. The post frames this as the gap between a demo and a real workspace — the orchestrator built in a previous installment was, in the author&\#x27;s metaphor, only a showroom.

The post summarizes a second article by Erwin that tries to turn that orchestrator into something usable for real work. It divides the problem into four stages: how the orchestrator directs the agents, how much isolation is actually sufficient, how rigid the workflow should be, and how tightly permissions should be constrained.

Erwin&\#x27;s conclusion, as relayed in the post, is to split responsibilities between deterministic code and model judgment: let programs handle the code-level mechanics and let the models decide how to do the work. The recommended starting point is ACP-driven orchestration, git worktree isolation, and workflow gates, with sandboxing deferred until the team grows. The post does not expand the ACP acronym or detail the individual stages, so the specifics remain in the linked article rather than in the tweet itself.

Background: the scenario reflects a common pattern as coding agents become more capable — teams want to parallelize work across different tools rather than commit to a single agent. That raises coordination questions that are only partly about model quality: shared working trees, port allocation, merge conflicts, and the permissions each agent holds. The post&\#x27;s contribution is a staged checklist for those operational concerns rather than a new tool or benchmark.

twitter · 宝玉 · Dec 2, 20:03

**「Background」** Claude Code and Codex are terminal-based coding agents from Anthropic and OpenAI respectively, and developers increasingly run them against the same repository rather than choosing one. External coverage reflects this: Russian-language guides describe &quot;parallel Claude Code agents&quot; built around git worktrees and subagents \[tool-1-3\], and other videos frame Claude Code and Codex as tools used &quot;in one window&quot; \[tool-1-1\].

The tweet by 宝玉 \(dotey\) is a short pointer to the second article in a series by Erwin, and it assumes familiarity with the first installment. That earlier piece produced an orchestrator that the tweet describes as a 样板间 — a showroom or model unit: a demonstration setup that looks complete but is not yet a working shop floor. The problem it left unaddressed is what happens when two agents work concurrently on one codebase. They collide on the same files or compete for the same port, and each agent&\#x27;s changes can be individually correct while the merged result fails to run.

The second article, per the tweet, converts that demo into something usable in production by addressing four gates: how the orchestrator actually directs the agents, how much isolation is sufficient \(the tweet names worktree isolation\), how rigid the workflow should be \(process gates\), and how tightly permissions should be constrained. The stated conclusion is a division of labor — hand code to programs and judgment about how to proceed to the models — with a recommended sequencing of ACP-driven orchestration, worktree isolation and workflow gates first, and sandboxing deferred until a team grows large enough to need it.

The tweet does not link the article directly, spell out what ACP refers to, or give implementation detail; it is a summary and framing device rather than a technical deep dive. No community comments were available alongside the item, so there is no recorded discussion to weigh against the author&\#x27;s recommendations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=AiMIFgymJKY">GPT-6 Astra 30 функций | Переезжаю с Claude Code на Codex</a></li>
<li><a href="https://blog.edgelab.space/guides/claude-code-commands/">Команды Claude Code 2026, которые экономят... — EdgeLab Space</a></li>

</ul>
</details>

**Tags**: `#multi-agent`, `#Claude Code`, `#Codex`, `#orchestration`, `#worktree`, `#developer-tools`

---