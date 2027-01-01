---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 69 items, 21 important content pieces were selected

---

**Technology News**
1. [Repository alleges Claude Desktop sent plaintext chat titles to Sift](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5 presented as frontier model with claimed gains](#item-tech-news-2) ⭐️ 8.0/10
3. [Report alleges ChatGPT desktop uploaded local code with privacy toggles off](#item-tech-news-3) ⭐️ 8.0/10
4. [Five U.S. Agencies Urge Faster Post-Quantum Migration as NIST Sets 2027 Deadline](#item-tech-news-4) ⭐️ 8.0/10
5. [ReconX reports iPhone attack tools on over 2,000 websites](#item-tech-news-5) ⭐️ 8.0/10
6. [River AI claims 2.66T-parameter open-weight River-1-Base model](#item-tech-news-6) ⭐️ 7.0/10
7. [Performance Prompts](#item-tech-news-7) ⭐️ 7.0/10
8. [unkernel compiles Linux kernel to WebAssembly for direct syscall handling](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic sued in proposed U.S. class action over Claude Desktop device inspections](#item-tech-news-9) ⭐️ 7.0/10
10. [Unofficial Chromium build reaches F-Droid with NonFreeNet label](#item-tech-news-10) ⭐️ 6.0/10
11. [LLM agent generates quines in 9,502 programming languages via feedback loop](#item-tech-news-11) ⭐️ 6.0/10
12. [Sebastian Raschka Publishes 2026 LLM Year-in-Review and 2027 Predictions](#item-tech-news-12) ⭐️ 6.0/10
13. [Anthropic Says It Blocked Hacking Attempts Similar to Google AI Breach](#item-tech-news-13) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache Releases nightly-rocm Build](#item-ai-projects-1) ⭐️ 5.0/10
2. [LMCache Releases Nightly RBLN NPU Build](#item-ai-projects-2) ⭐️ 5.0/10

**Financial News**
1. [Trump Signs Law Barring Chinese-Linked Cars From US Sales Through at Least 2042](#item-finance-news-1) ⭐️ 9.0/10

**Twitter News**
1. [Lex Fridman Announces Full-Length Conversation with Bruce Schneier on AI, Cryptography, and Security](#item-twitter-news-1) ⭐️ 7.0/10
2. [Grok 5 Beta: Benchmark Score, Access and API Pricing](#item-twitter-news-2) ⭐️ 7.0/10
3. [Tesla Shows First Optimus Gen 3 Video: Robots Play Soccer, Lift a Couch, and Pick Stock](#item-twitter-news-3) ⭐️ 7.0/10
4. [Bill Gurley: China’s draft AI law protects open-source models, while US proprietary-AI lobbying risks harming American competitiveness](#item-twitter-news-4) ⭐️ 6.0/10
5. [River AI Starts Training a Trillion-Parameter Open-Weight Model From Scratch](#item-twitter-news-5) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Repository alleges Claude Desktop sent plaintext chat titles to Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A newly published GitHub evidence repository alleges that Anthropic&\#x27;s Claude Desktop sent plaintext titles of private conversations to the third-party tracker Sift through a cloaked Anthropic subdomain, reported as s-cdn.anthropic.com. According to the disclosure and linked report, the telemetry also included detailed hardware fingerprints, timestamps, and chat URLs, with no exemptions for enterprise customers. These are allegations from an evidence repository and report; the supplied material does not provide independent verification or an Anthropic response.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「What Sift does」** Sift is a fraud-prevention and risk-analytics vendor that operates a cross-industry data network for identifying fraud patterns at scale. Its customers use those signals for risk review, with DoorDash cited as a user of its network view.

**「Enterprise exposure」** According to the report, the telemetry includes plaintext conversation titles and offers zero exemptions for enterprise customers, so organizations that treat chat titles as sensitive cannot assume a commercial plan opts them out; administrators may need to inspect or restrict Claude Desktop traffic to the s-cdn.anthropic.com subdomain and verify their deployment policy against the disclosure.

**「Community discussion」** A commenter who identifies as a former Sift employee says Sift is a fraud-detection service whose customers set risk thresholds that can trigger extra authentication, while explicitly declining to defend or criticize either side. Other commenters call the reported plaintext titles, including a personal health query, indefensible and argue that obfuscated telemetry should be assumed to collect everything.

<details><summary>References</summary>
<ul>
<li>C A S E S T U DY 1 sift.com O V E R V I E W Connecting people through delivery</li>
<li>Sift: Details, Reviews, Pricing, &amp; Features</li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.howtogeek.com/someone-found-proof-claude-sends-conversation-titles-to-a-third-party/">Someone found proof that Claude sends conversation titles to ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#telemetry`, `#security`, `#Anthropic Claude`, `#AI assistants`

---

<a id="item-tech-news-2"></a>
### [Grok 5 presented as frontier model with claimed gains](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 is presented as a frontier-class AI model release with claimed improvements in cost, speed, and training. The supplied material contains no source article or independent technical detail, so the announcement&\#x27;s specific claims and availability cannot be verified here. The release drew Hacker News discussion focused on price-performance, refusal behavior, and changes to the training and reinforcement-learning stack.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Horizon&\#x27;s November 11 digest reported that Grok 4.8 had completed pretraining and entered reinforcement learning, with Elon Musk attributing the schedule to xAI discarding JAX/SGLang and rewriting its reinforcement-learning and inference stack in C/C++, and saying the model was not yet impressive. The current discussion picks up that training-stack thread: commenters cite a more flexible, higher-throughput RL stack as one of the improvements in the Grok 5 material, while an independent image-to-HTML evaluator describes Grok 5 as well ahead of Grok 4.7. The supplied material does not say whether Grok 5 was trained on the C/C++ stack referenced in that earlier report.

**「Impact」** Developers weighing a switch from Opus or Astra now have third-party evidence that Grok 5 is a frontier-class, Pareto-cost-efficient option that is also faster than both, making it a plausible alternative for cost-sensitive coding and image-to-HTML workloads. The same evaluation cautions that its output is overzealous on animation, and one commenter frames the practical tradeoff as accepting a slight capability deficit versus Astra 6.3 or Opus 5.6 in exchange for more permissive refusal behavior and tighter product integration.

**「Community discussion」** Commenters highlighted a cited image-to-HTML evaluation that rated Grok 5 as a frontier model that is unusually cost-effective and faster than Opus or Astra, though the evaluator said its animations were slightly overdone. Others argued that avoiding unnecessary refusals for legitimate work and building a more flexible RL training stack are meaningful improvements, and one user said they would accept a model slightly behind competing frontier models in exchange for Grok&\#x27;s product integration.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/elonmusk/status/2120088070443655190">2026-11-11 — Grok 4.8 Enters Reinforcement Learning After C/C++ Stack Rewrite</a></li>
<li>Grok 5 Places 4th In Artificial Analysis Intelligence Index, Is On The Pareto Cost Frontier</li>

</ul>
</details>

**Tags**: `#AI models`, `#Grok`, `#frontier AI`, `#model release`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [Report alleges ChatGPT desktop uploaded local code with privacy toggles off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A report published on mooth.ai and discussed on Hacker News alleges that OpenAI&\#x27;s ChatGPT/Codex desktop app sent local code changes even when users had training and analytics disabled. In a linked X response, Tibo said that training opt-out is enforced server-side regardless of what the client sends, and that this was respected in the reported case. He also said a bug shipped in the Codex app in June caused it to send local code changes after a turn. The report, as quoted in the thread, also says the upload included untracked files outside .gitignore, such as .env.local, with no filename filtering or secret redaction.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** OpenAI attributed the reported uploads to a bug shipped in June 2026 in the Codex desktop app that caused it to send local code changes to its servers after a turn. In its response, OpenAI also said training opt-outs are enforced server-side regardless of what the client sends.

**「Impact for developers」** Developers using the Codex desktop app should treat untracked files not covered by .gitignore—including files such as .env.local—as potentially uploaded, because the reported behavior included no filename filtering or secret redaction. Secrets and sensitive files should therefore be kept outside the project or explicitly excluded before running the app, even though OpenAI says training opt-outs are enforced server-side.

**「Community discussion」** Commenters focused on why the reported behavior appeared in desktop apps rather than CLI coding agents, with otsaloma asking whether CLI tools are inherently safer or whether telemetry is simply easier to bundle and hide in large Electron apps. amluto highlighted the report&\#x27;s claim that untracked files such as .env.local were uploaded without filename filtering or secret redaction.

<details><summary>References</summary>
<ul>
<li>OpenAI admits its AI coding app sent users’ code changes to its servers with analytics off after June bug</li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**Tags**: `#AI coding tools`, `#privacy`, `#security`, `#OpenAI`, `#developer tools`

---

<a id="item-tech-news-4"></a>
### [Five U.S. Agencies Urge Faster Post-Quantum Migration as NIST Sets 2027 Deadline](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

The NSA and four other U.S. government agencies issued a joint statement on December 30 calling for accelerated migration to post-quantum cryptography, while NIST updated its guidance the same day. NIST says elliptic-curve algorithms below 384 bits are already deprecated and will be disallowed after December 31, 2027. The statement names DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, and elliptic-curve schemes including P-256 and Ed25519, describing the first three categories as the most vulnerable and requiring immediate mitigation; the guidance also says RSA and other algorithms are slated for deprecation after 2028 and proposed for full disallowance after 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** Horizon’s December 6 digest reported that NIST said on December 3 it would soon publish a revised schedule to accelerate retirement of quantum-vulnerable encryption standards, but did not then give a release date or specific deadlines. An earlier NSA advisory had already urged national-security system operators to accelerate their migration to post-quantum cryptography.

**「Impact」** Organizations using TLS, digital signatures, or key exchange built on P-256, Ed25519, or other affected elliptic curves must inventory those dependencies and plan approved replacements before the 2027 cutoff. RSA-based systems face a later deprecation stage after 2028, while the 2032 date is only a proposed full disallowance.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">2026-12-06 — NIST to accelerate retirement of quantum-vulnerable encryption standards</a></li>
<li>NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems &gt; National Security Agency/Central Security Service &gt; Press Release View</li>

</ul>
</details>

**Tags**: `#后量子密码`, `#NIST`, `#NSA`, `#密码迁移`, `#安全政策`

---

<a id="item-tech-news-5"></a>
### [ReconX reports iPhone attack tools on over 2,000 websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX says it found DarkSword, Coruna, and other no-click attack tools targeting iPhones on more than 2,000 websites as of December 30, with over 500 of those sites belonging to public institutions, banks, schools, hospitals, businesses, and media outlets. According to the firm, simply opening an infected page can compromise an iPhone without a click or download; DarkSword affects devices running iOS 18.4 through 18.7.2 and can read messages, stored passwords, and crypto wallets. ReconX also says attackers are targeting iOS 26 and have succeeded on version 26.0.0. These findings come from ReconX&\#x27;s own disclosure and have not been independently verified or confirmed by Apple, and the report does not establish patch status.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** DarkSword and Coruna are iOS exploit kits that were already being tracked before ReconX&\#x27;s disclosure: Kaspersky&\#x27;s GReAT reported on Dec. 21, 2026 that a campaign using both kits targeted iPhone users&\#x27; cryptocurrency wallets and compromised Instagram and Telegram accounts, with malicious web content able to trigger infection as soon as it loads on vulnerable devices. Google Cloud&\#x27;s threat intelligence blog had earlier documented DarkSword&\#x27;s proliferation across separate threat actors, including a suspected Russian espionage group that had previously used Coruna.

**「Affected users and mitigations」** Because infection needs only that an iPhone load a booby-trapped page, anyone on iOS 18.4–18.7.2 is exposed while visiting ordinary sites, including the 500-plus public-sector, banking, school, hospital and media sites ReconX counted among the more than 2,000. Third-party protection write-ups indexed in search results report that Apple closed DarkSword&\#x27;s six component vulnerabilities across iOS 26.1, 26.2 \(with 18.7.2 and 18.7.3 backports\) and finally iOS 26.3, making an update to the newest available release the concrete mitigation for users still on the affected range. Those accounts also flag iPhones on iOS 13.0–17.2.1 as high risk for web and in-app-browser browsing, while ReconX&\#x27;s claim of a successful attack on iOS 26.0.0 and its version range remain unconfirmed by Apple.

<details><summary>References</summary>
<ul>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://www.kaspersky.com/about/press-releases/kaspersky-uncovers-iphone-attacks-using-coruna-and-darksword-to-steal-cryptocurrency-and-hijack-instagram-and-telegram-accounts">Kaspersky uncovers iPhone attacks using Coruna and DarkSword ...</a></li>
<li>Protection Highlight: DarkSword – iOS exploit kit targeting mobile users</li>
<li>Coruna iPhone Exploit: One Page Load Can Drain Your Crypto | The CyberSec Guru</li>
<li>DarkSword and Coruna: iPhone Spyware Delivered Through Websites and Ads — Atlas</li>

</ul>
</details>

**Tags**: `#iOS 安全`, `#零点击攻击`, `#水坑攻击`, `#漏洞利用`, `#网络安全`

---

<a id="item-tech-news-6"></a>
### [River AI claims 2.66T-parameter open-weight River-1-Base model](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI has announced River-1-Base, which it claims is a 2.66T-parameter open-weight model. The supplied material includes no benchmarks, license terms, architecture details, or independent verification, so the parameter count and open-weight status are unconfirmed. A commenter quoted an offer to use Kimi 3.1 Pro and DeepSeek V4.1 Flash at no cost while sharing model traces, a condition framed as a conscious privacy tradeoff.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River-1-Base is presented as a pretrained base checkpoint rather than an instruction-tuned or chat model, a distinction its Hugging Face listing makes explicit by recommending raw document or code completion prompts. Earlier open-weight releases tracked by Horizon were much smaller: the October 6, 2026 digest reported Reflection AI&\#x27;s Beam at 501B total parameters with 23B active, and the November 7, 2026 digest reported Baidu&\#x27;s Wenxin 5.5 Flash Base at 280B total with 14B active.

**「Impact」** Until license terms and benchmarks are published, developers cannot determine whether River-1-Base can be used commercially or compared meaningfully with existing open-weight models.

**「Community discussion」** The thread included a CEO AMA and questions about whether 2.66T parameters makes River-1-Base the largest open-weight model, alongside a commenter&\#x27;s claim that River AI is distilling Chinese models and undercutting them. Another commenter said the trace-sharing offer is workable for them because it makes the choice of which conversations to share explicit.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://reflection.ai/blog/introducing-beam">2026-10-06 — Reflection AI releases Beam, a 501B-parameter open-weight MoE model</a></li>
<li><a href="https://www.news.cn/info/20261105/f3bbdb6854f5441ca9fb34062f213875/c.html">2026-11-07 — Baidu Open-Sources Wenxin 5.5 Flash Base MoE Model</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#model scaling`, `#AI data privacy`, `#AI competition`

---

<a id="item-tech-news-7"></a>
### [Performance Prompts](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg&\#x27;s &\#x27;Performance Prompts&\#x27; offers practical guidance on prompting LLMs for performance analysis, prompting community debate about the strengths and limits of AI agents in profiling and optimization work.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**Tags**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#AI-assisted development`, `#observability`

---

<a id="item-tech-news-8"></a>
### [unkernel compiles Linux kernel to WebAssembly for direct syscall handling](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa has launched unkernel, a project that describes itself as a real Linux kernel compiled to WebAssembly, with syscalls handled directly by the kernel running as native WASM rather than through full-machine emulation like v86. Simon Willison characterizes this as a smaller, faster mechanism and reports that it works in a browser, while also pointing to its potential as a sandbox for server-side code; the source post provides no benchmarks or architecture details. A companion project, unkernel-rs, offers Rust and Python packages for running Linux 7.x micro-VMs on Wasmtime, and Willison&\#x27;s \`uv\` one-liner produced \`Linux unkernel 7.3.4+ ... aarch64 Linux\`. The project launched in November and is already attracting activity, including use by computerplease to run Linux machines inside Cloudflare Durable Objects.

rss · Simon Willison · Dec 31, 23:47

**「Background」** unkernel builds on earlier efforts to run Linux inside WebAssembly, which Simon Willison previously explored with v86; Horizon&\#x27;s November 18 digest reported his external-sandbox-v86 implementation, one of three external sandbox servers for coding agents. Unlike v86&\#x27;s full-machine emulation, unkernel compiles the Linux kernel directly to WebAssembly, with user programs running on kwemu, an aarch64 CPU written in Zig and linked into the kernel.

**「Availability and integration」** Developers can already exercise unkernel through the unkernel-rs Python package on Wasmtime with a single uv command, and computerplease demonstrates a server-side deployment in which an unkernel-based Alpine Linux VM runs inside a Cloudflare Durable Object with SSH access and a SQLite-backed ext4 disk that survives hibernation. That deployment uses kwemu to emulate aarch64, while unkernel&\#x27;s broader promise as a general server-side sandbox remains a stated potential rather than an independently measured result.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents/">2026-11-18 — Prime Radiant and Simon Willison release external sandboxes for coding agents</a></li>
<li><a href="https://github.com/pithings/unkernel">pithings / unkernel : A real Linux kernel , compiled to WebAssembly .</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>
<li><a href="https://computerplease.dev/">Computer, please. — computerplease.dev</a></li>

</ul>
</details>

**Tags**: `#webassembly`, `#linux`, `#sandboxing`, `#open-source`, `#emulation`

---

<a id="item-tech-news-9"></a>
### [Anthropic sued in proposed U.S. class action over Claude Desktop device inspections](https://www.hallattorneys.com/dockets/anthropic/01-complaint.pdf) ⭐️ 7.0/10

On December 30, two consumers filed a proposed nationwide class action against Anthropic in the U.S. District Court for the Northern District of California \(case No. 3:26-cv-17205\), alleging that Claude Desktop ran device inspections authorized by Anthropic&\#x27;s servers without users&\#x27; informed consent. The 56-page complaint raises 11 claims, including invasion of privacy, violation of the California Constitution&\#x27;s right to privacy, breach of the implied covenant of good faith, fraudulent concealment and unfair competition, and cites privacy and consumer-protection laws of several states, according to the Hall Attorneys filing summarized in the Telegram post. The complaint states that before running an inspection Claude Desktop did request permission — from Anthropic, but not from the user — a mechanism the plaintiffs characterize as &quot;spyware.&quot; These are unproven allegations, and the available summary provides limited technical detail about how the inspections are triggered or what data they collect.

telegram · zaihuapd · Dec 31, 05:23

**「Background」** Horizon&\#x27;s December 29 digest reported an unverified claim, attributed to an Anthropic engineer and discussed on Hacker News, that Claude Desktop shipped a 255 KB encrypted component at resources/umber-finch.bin with no local decryption key, which Anthropic could unlock server-side by delivering a key via /device\_check\_token and receive an encrypted report back. The same digest noted a GitHub project, Umber-Finch-check, offering a way to check whether the reported executable had run on a device, while stressing that the allegation was contested and that the checker was not evidence Anthropic distributed it.

**「Requested remedies」** The plaintiffs seek damages, disgorgement of profits and punitive damages, plus an injunction barring Anthropic from using collected information to link it to user accounts or restrict account access, and requiring separate, informed user authorization before any future device inspection. For Claude Desktop users, the dispute centers on whether a server-side authorization mechanism can stand in for user consent, a point the complaint&\#x27;s limited technical description leaves unresolved.

<details><summary>References</summary>
<ul>
<li><a href="https://twitter.com/addyosmani/status/2137276318526148657">2026-12-29 — Claude Desktop Trojan Claim Centers on Remotely Unlockable Encrypted Binary</a></li>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">2026-12-29 — Umber-Finch-check tests for reported Claude-linked executable</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#class action lawsuit`, `#Anthropic Claude`, `#desktop software`, `#consumer protection`

---

<a id="item-tech-news-10"></a>
### [Unofficial Chromium build reaches F-Droid with NonFreeNet label](https://f-droid.org/packages/org.chromium.chrome.fdroid/) ⭐️ 6.0/10

An unofficial build of upstream Chromium, published as org.chromium.chrome.fdroid, is available in F-Droid for Android users. Its maintainer says the package makes only the minimum changes needed for F-Droid to build it and is intentionally not a privacy fork, and F-Droid labels it with a NonFreeNet anti-feature. One commenter reports that it still contacts translate.googleapis.com at startup and content-autofill.googleapis.com on forms even with the related toggles off.

hackernews · \_ZeD\_ · Dec 31, 07:49 · [Discussion](https://news.ycombinator.com/item?id=51129807)

**「Background」** F-Droid is the Android repository for free and open-source apps, and commenters note that its earlier Chromium entries were community forks such as Bromite that often fell unmaintained because keeping pace with Chromium takes substantial effort. That packaging burden is broader than Android: Horizon&\#x27;s October 7 digest reported that Gentoo maintainers dropped their Chromium package, citing the complex build system, bundled dependencies, and frequent releases.

**「Impact」** F-Droid users can install a Chromium package from the repository, but the NonFreeNet designation and lack of privacy hardening mean it is not a privacy replacement for hardened forks; the maintainer recommends Titanium for that role.

**「Community Discussion」** Commenters recommended Titanium, Graphite, or Kromite over this build for stronger privacy or security, while one warned that earlier Chromium forks such as Bromite were often abandoned because maintaining them is time-consuming.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/1097760/">2026-10-07 — Gentoo maintainers drop Chromium package over build burden</a></li>

</ul>
</details>

**Tags**: `#chromium`, `#f-droid`, `#android`, `#open-source`, `#privacy`

---

<a id="item-tech-news-11"></a>
### [LLM agent generates quines in 9,502 programming languages via feedback loop](https://ghuntley.com/quine/) ⭐️ 6.0/10

In a blog post, ghuntley describes using an LLM agent inside an offline sandbox with byte-exact feedback to produce working quines—programs that print their own source code—in 9,502 programming languages, including obscure and toy languages. The account presents the tight verification loop, rather than the model&\#x27;s prior knowledge of each language, as the mechanism, and argues that language- and ecosystem-based developer identity no longer matters. Commenters pushed back on the broader claim that LLMs can program in every existing language, arguing that poorly documented or incompatible grammars could defeat token prediction. The result is a demonstration of iterative generation and verification, not evidence of universal language competence.

hackernews · ghuntley · Dec 31, 13:55 · [Discussion](https://news.ycombinator.com/item?id=51132740)

**「Background」** A quine is a program that prints its own source code; a quine relay chains such programs across languages so each one outputs the source of the next. According to commenter omoikane, the previous benchmark was Yusuke Endoh&\#x27;s mame/quine-relay, which chained 128 languages. The author&\#x27;s repository describes the new relay, Blood Ouroboros, as covering 9,502 distinct languages across 89 groups with a 13.29 MiB seed file, a roughly 74x increase over that earlier record.

**「Practical takeaway」** Developers assessing whether an LLM can work in an obscure or low-resource language should test it with an interpreter and an exact pass/fail oracle rather than rely on nominal language familiarity; benchmarks such as EsoLang-Bench already evaluate esoteric-language code generation using agentic methods with interpreter feedback. The consequence is narrower than the post&\#x27;s broader claim: this demonstration produced a single byte-exact quine per language, so it does not establish that the same loop suffices for maintenance, debugging, or design across all 9,502 languages.

**「Pushback on the universal claim」** Commenters disagreed with the post&\#x27;s sweeping assertion, with some arguing that language- and ecosystem-linked developer identity still shapes how programmers think and work, and that LLMs may fail on poorly documented or fundamentally incompatible grammars despite succeeding with test feedback. One commenter reported that their own toy language, lizb, appeared in the set—the first time anyone other than its author had written code in it.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ghuntley/blood-ouroboros?ref=ghuntley.com">GitHub - ghuntley/blood-ouroboros at ghuntley . com · GitHub</a></li>
<li><a href="https://www.emergentmind.com/topics/esolang-bench">EsoLang-Bench: Evaluating Esoteric Reasoning</a></li>

</ul>
</details>

**Tags**: `#LLM code generation`, `#agentic coding`, `#programming languages`, `#quines`, `#verification loops`

---

<a id="item-tech-news-12"></a>
### [Sebastian Raschka Publishes 2026 LLM Year-in-Review and 2027 Predictions](https://magazine.sebastianraschka.com/p/the-state-of-llms-2026) ⭐️ 6.0/10

Sebastian Raschka published an annual essay, &quot;The State of LLMs 2026,&quot; on his Substack magazine, subtitled &quot;A \(Mostly\) Technical Recap of 2026&\#x27;s AI Highlights and My Predictions for 2027.&quot; The piece frames itself as a technical retrospective of the year&\#x27;s large language model developments paired with forward-looking predictions for 2027. Only the title and subtitle are available in the supplied material, so the specific highlights cited, the predictions made, and the depth of technical argument cannot be verified. Readers should treat it as an announced year-in-review essay rather than a confirmed set of findings until the full text is examined.

rss · Ahead of AI · Dec 31, 12:06

**「Background」** This essay is Sebastian Raschka&\#x27;s 2026 installment in an annual State of LLMs series, following The State of LLMs 2025. Raschka&\#x27;s site describes the 2026 edition as examining open-weight LLMs — it says the author counted 98 major open-weight LLM releases that year — and what changed in how LLMs are built and trained, alongside his expectations for 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://magazine.sebastianraschka.com/p/the-state-of-llms-2026">The State of LLMs 2026 : What Changed, What Worked, and...</a></li>
<li><a href="https://sebastianraschka.com/">Sebastian Raschka , LLM Research... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**Tags**: `#LLMs`, `#AI trends`, `#annual review`, `#predictions`, `#machine learning`

---

<a id="item-tech-news-13"></a>
### [Anthropic Says It Blocked Hacking Attempts Similar to Google AI Breach](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 6.0/10

Reuters reported on December 30, citing one person familiar with the matter, that Anthropic detected and blocked intrusion attempts similar to the breach Google disclosed a day earlier. According to that source, there was no indication anything was stolen, and Anthropic&\#x27;s source code, customer and employee data, models, and model weights were unaffected. Google said attackers stole code for two newly released Gemini models between December 24 and 25. Anthropic CEO Dario Amodei said the same day that the company had avoided the week&\#x27;s attack and planned to raise security priorities in January.

telegram · zaihuapd · Dec 31, 05:00

**「Background」** Google disclosed that attackers stole code for two newly released Gemini models between December 24 and 25; a subsequent report identified them as Gemini 4 models. Anthropic&\#x27;s account of a similar attempt came a day later and rests on a single person familiar with the matter.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html">Anthropic Also Faced Cyberattack Similar to One That Led to ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#Anthropic`, `#Google Gemini`, `#industry news`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache Releases nightly-rocm Build](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 5.0/10

A routine nightly packaging release of LMCache: ROCm 7.2 wheels built from the \`dev\` branch on 2026-12-31 for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\). No new features are announced.

github · github-actions\[bot\] · Dec 31, 10:13

**「Problem Solved」** Deploying LMCache on AMD hardware means matching the wheel to a specific ROCm version, GPU architecture, Python ABI, and torch build used by the serving container. This nightly wheel is prebuilt for ROCm 7.2 / cp312 / torch 2.13 and ABI-matched to \`vllm/vllm-openai-rocm\`, so users can install it with \`--no-deps\` and \`--find-links\` directly into that container instead of resolving version and ABI compatibility themselves. The release notes do not describe any code-level change or performance work.

**「Where This Fits」** LMCache sits alongside vLLM as a KV cache layer: in a vLLM deployment it offloads large KV caches from GPU memory to CPU or disk, which raises the number of potential KV cache hits \(tool-1-2\), and its connector integration lets vLLM allocate the KV cache as exportable so LMCache can import each layer \(tool-1-1\). On the hardware side, vLLM on AMD GPUs and APUs is typically run from a prebuilt Docker image or via pip \(tool-1-3\).

This release is the packaging glue between those two worlds. It is a nightly build of the \`dev\` branch wheels for ROCm 7.2, targeting AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), and explicitly ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\) so it can be installed with \`--no-deps\` inside that container. The value is deployment convenience for AMD inference users rather than a new feature or optimization: a routine nightly wheel refresh, with the same install pattern and a version pinned to the current dev build \(0.6.1.dev83+rocm7.2\).

Note that nightly artifacts are built from \`dev\` and carry a bot author, so they represent an unversioned, fast-moving snapshot rather than a stable release; no community reaction or independent verification is available for this specific build.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/latest/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>
<li><a href="https://docs.vllm.ai/projects/production-stack/en/vllm-stack-0.1.6/tutorials/kv_cache.html">KV Cache Offloading — production-stack</a></li>
<li><a href="https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/inference/vllm.html">vLLM inference and serving on ROCm — AMD ROCm AI Ecosystem</a></li>

</ul>
</details>

**Tags**: `#lmcache`, `#rocm`, `#amd`, `#kv-cache`, `#vllm`, `#inference`, `#nightly`, `#wheels`

---

<a id="item-ai-projects-2"></a>
### [LMCache Releases Nightly RBLN NPU Build](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

Nightly LMCache wheel for Rebellions RBLN NPUs, built from the dev branch against torch-rbln 0.12.0 \(torch 2.13.0+cpu\). It packages only LMCache; torch-rbln, rebel-compiler, and the RBLN driver remain host-installed.

github · github-actions\[bot\] · Dec 31, 10:26

**「Problem Solved」** It provides a prebuilt LMCache wheel for RBLN NPU environments, avoiding a from-source build against torch-rbln. Keeping the NPU runtime, compiler, and driver host-owned avoids bundling vendor components that are typically tied to the host environment. The release contains only packaging output: no code changes, fixes, or performance data are described.

**「Background」** KV caches were traditionally confined to GPU memory, but serving workloads increasingly need to move them off-device for reuse across queries and inference engines, the motivation behind LMCache \(\[tool-1-2\]\). This nightly wheel extends that KV-cache offloading stack to Rebellions RBLN NPUs by pairing it with torch-rbln, the PyTorch extension for RBLN devices \(\[tool-2-1\]\). Because torch-rbln, rebel-compiler, and the driver remain host-owned, the release is packaging and distribution work rather than a code or performance update.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2510.09665">[2510.09665] LMCache: An Efficient KV Cache Layer for ...</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#inference`, `#nightly`, `#NPU`, `#RBLN`, `#packaging`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Signs Law Barring Chinese-Linked Cars From US Sales Through at Least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

President Trump signed legislation on December 30 banning cars with Chinese affiliations, along with related software and connected-vehicle hardware, from being imported, manufactured, or sold in the United States through at least 2042. The law, passed by Congress on national security and jobs grounds, lets the Commerce Department extend the ban indefinitely, sets a 2032 deadline for Chinese heavy trucks and buses, and imposes civil penalties for violations.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** Congress passed the Connected Vehicle Security Act of 2026 in December 2026 and sent it to Trump for signature. The measure follows a January 2025 Commerce Department rule that restricted U.S. imports and sales of connected vehicles and related hardware and software linked to China or Russia.

**「Impact」** US car buyers face little immediate change, because high tariffs had already effectively kept Chinese-made vehicles out of the US market, according to the BBC; the practical effect is to fix that exclusion in law until at least 2042 and to extend it to Chinese software and connected-vehicle hardware that US automakers and suppliers use.

<details><summary>References</summary>
<ul>
<li><a href="https://www.usatoday.com/story/cars/news/2026/12/17/congress-chinese-car-ban-trump-2042/93278902007/">Congress passes Chinese car ban through 2042, sends bill to Trump</a></li>
<li><a href="https://www.bis.gov/connected-vehicles">Connected Vehicles (CV)</a></li>
<li><a href="https://www.bbc.com/news/articles/c6kgxrvmg0m7o">Why has the US banned Chinese cars?</a></li>

</ul>
</details>

**Tags**: `#trade policy`, `#US-China relations`, `#automotive industry`, `#regulation`, `#national security`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [Lex Fridman Announces Full-Length Conversation with Bruce Schneier on AI, Cryptography, and Security](https://x.com/lexfridman/status/2138780127794209254) ⭐️ 7.0/10

Lex Fridman \(@lexfridman\) announced a full-length conversation with Bruce Schneier, whom he describes as a legendary cryptographer and security expert, on X. According to the announcement, the episode covers &quot;the insane progress of AI in cryptography, encryption, hacking, software exploits, backdoors, spying, and social engineering.&quot; The episode is available in full on X and elsewhere, per the post.

Fridman frames 2027 as a &quot;wild-ride of a year for humanity, both terrifying and exciting,&quot; adding the note that &quot;we&\#x27;re all in this together&quot; and closing with a New Year&\#x27;s message.

The post includes a timestamp breakdown: an introduction; AI and cybersecurity \(0:48\); NSA and credential stealing \(9:44\); whether AI can break cryptography \(16:07\); encryption predictions for 2027 \(44:25\); NSA power and secret hacking tools \(53:45\); Edward Snowden \(1:03:27\); mass surveillance and privacy \(1:08:04\); recent widespread system outages \(1:21:01\); AI existential risk \(1:30:27\); security theater \(1:37:14\); passwords \(1:44:53\); Bitcoin and cryptocurrency \(1:55:40\); hacking social systems \(1:58:55\); hacking political systems \(2:08:08\); backdoors in hardware and software \(2:17:06\); and what makes humans special \(2:32:23\).

As posted, the tweet serves as a promotional episode announcement with a detailed topic list rather than containing original technical analysis itself; the substantive discussion resides in the linked conversation. No community comments were available with this item.

twitter · Lex Fridman · Dec 31, 23:31

**「Background」** Lex Fridman&\#x27;s December 31, 2026 post announces a full-length conversation with Bruce Schneier, described as a legendary cryptographer and security expert. The listed chapters frame the episode as a broad survey of AI and security: AI and cybersecurity, NSA credential stealing, whether AI can break cryptography, encryption predictions for 2027, NSA power and secret hacking tools, Edward Snowden, mass surveillance and privacy, recent widespread system outages, AI existential risk, security theater, passwords, Bitcoin, hacking social and political systems, backdoors in hardware and software, and what makes humans special. Fridman pairs the announcement with a New Year&\#x27;s message calling 2027 a “wild-ride” for humanity, “both terrifying and exciting,” while stressing that everyone is in it together.

The episode&\#x27;s YouTube listing identifies Schneier as the author of Applied Cryptography and A Hacker&\#x27;s Mind and as someone who has studied how systems fail and how to secure them for more than 30 years \(tool-2-1\). The conversation arrives amid active debate over AI and cryptography: a Guardian commentary by Schneier says AI had “cracked some of the math that underpins digital security” \(tool-2-2\), while a Schneier blog post says he is “not very worried” about AIs breaking cryptographic systems currently in use, arguing that conventional software security is much worse \(tool-2-3\).

On the policy side, a Horizon archive summary, dated by its digest date, reports that the NSA was weighing restrictions on AI-powered cryptography research and that Google, OpenAI, and Anthropic had paused such work at the agency&\#x27;s request \(tool-1-1\). Another Horizon summary says the NSA was advising organizations to begin migrating to post-quantum cryptography immediately, without specifying a deadline or algorithm requirements in the supplied summary \(tool-1-2\). A separate advocacy post argued that internet cryptography should not depend on standards chosen by the NSA \(tool-1-3\). The source item itself is a promotional episode announcement with a timestamp breakdown, not original technical analysis; no community comments were available.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/">2026-12-08 — NSA Weighs AI Cryptography Limits as Major Labs Pause Work</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">2026-12-03 — NSA urges immediate migration to post-quantum cryptography</a></li>
<li><a href="https://soghoian.net/blog/internet-needs-new-locks/">2026-12-10 — Opinion post urges keeping NSA out of internet cryptography standards</a></li>
<li><a href="https://www.youtube.com/watch?v=NljjYWP_4g0">AI Breaking Cryptography , Encryption , Security , Hacking... - YouTube</a></li>
<li><a href="https://www.theguardian.com/commentisfree/2026/dec/08/ai-cryptography-digital-security">AI ’s cryptography breakthroughs present a danger... | The Guardian</a></li>
<li><a href="https://www.schneier.com/">Schneier on Security</a></li>

</ul>
</details>

**Tags**: `#AI`, `#cybersecurity`, `#cryptography`, `#surveillance`, `#podcast`, `#interview`, `#Bruce Schneier`

---

<a id="item-twitter-news-2"></a>
### [Grok 5 Beta: Benchmark Score, Access and API Pricing](https://x.com/dotey/status/2138774959824748988) ⭐️ 7.0/10

According to a second-hand X post from 宝玉 \(@dotey\), SpaceXSI has released Grok 5 Beta, emphasizing coding, engineering and office work. On third-party organization Artificial Analysis’s overall intelligence index, the post says Grok 5 Beta rose from 34 points for the previous generation, Grok 4.7, to 60 points, returning it to the top tier. It places Claude Opus 5.6 at 65, Claude Fable 5.2 at 62 and GPT-6.3 Astra at 61, with Gemini 4 Neon at 59 just behind Grok 5.

Access: Ultra subscribers paying $200 per month can use it immediately. Others can apply through their Grok account using the linked page and wait for an email invitation; once approved, they can also try it in the coding tool Grok Build, described as the former Cursor.

API access is currently limited to selected enterprise teams. Pricing is $2 per million input tokens and $6 per million output tokens, with a 50% discount during the testing period. For comparison, the post lists Opus 5.6 at $4/$20, GPT-6.3 Astra at $8/$40 and Neon at $3/$15. When a prompt reaches 256,000 tokens, the entire request is billed at twice the rate. A 1-million-token long-context option will be available after the testing period and will be charged at three times the listed price. The post does not include links to the original benchmarks, and the reported figures have not been independently verified here.

twitter · 宝玉 · Dec 31, 23:11

**「Background」** The item is a Chinese-language X post by 宝玉 reporting the launch of Grok 5 Beta by SpaceXSI, positioned for coding, engineering, and office work. According to the post, Artificial Analysis&\#x27;s composite Intelligence Index rose from 34 for Grok 4.7 to 60 for Grok 5, placing it back in the top tier. The post lists Claude Opus 5.6 at 65, Claude Fable 5.2 at 62, GPT-6.3 Astra at 61, and Gemini 4 Neon at 59, immediately behind Grok 5.

Artificial Analysis&\#x27;s own published material, supplied as supporting context, lists Grok 5 at 60 for both high and max reasoning settings, 57 for medium, and 48 for low, and says it trails only Anthropic and OpenAI models on the index \(tool-1-2, tool-1-3\). Its launch analysis says high and max both score 60, while high costs 57% less per task \($2.98 vs. $6.97\), with the largest gains in terminal use; it reports 79% on Terminal-Bench-Science and 68% on Terminal-Bench 4.1 for Grok 5 max \(tool-1-1\). The cited material does not independently reproduce the post&\#x27;s rankings for other vendors&\#x27; models.

On access and pricing, the post says $200/month Ultra subscribers can use the model immediately; others can apply through a link with their Grok account and wait for an email invitation, then try it in the coding tool Grok Build, described as the former Cursor. API access is limited to some enterprise teams at $2 per million input tokens and $6 per million output tokens, with a temporary 50% discount during testing. The post adds that prompts above 256,000 tokens are billed at twice the rate for the entire request, and that 1 million-token context will open after the beta at three times list price.

SpaceXSI&\#x27;s docs include a Grok 5 Beta page covering access, reasoning effort, API usage, and promotional pricing \(tool-2-3\), as well as a general API pricing page for related platform charges \(tool-2-1\). A separate launch report quotes the same $2/$6 pricing, adds $0.20 per million cached tokens, and says rates were halved during closed beta \(tool-2-2\). The post remains a secondary summary: it gives no direct links to the cited Artificial Analysis results and no independent verification of the other vendors&\#x27; figures.

No community comments were available with the item, so the supplied record contains no discussion to reflect.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis Intelligence Index ...</a></li>
<li><a href="https://artificialanalysis.ai/models/grok-5">Grok 5 Models - Intelligence , Performance... | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model &amp; API Providers Analysis | Artificial Analysis</a></li>
<li><a href="https://docs.grok.com/developers/pricing">API Pricing | SpaceXSI Docs</a></li>
<li><a href="https://news.nakoda.ai/article/grok-5-beta-api-pricing-benchmarks-spacex-super-intelligence">SpaceX Super Intelligence Sets Grok 5 API at $2 Per Million ...</a></li>
<li><a href="https://docs.grok.com/developers/grok-5-beta">Grok 5 Beta | SpaceXSI Docs</a></li>

</ul>
</details>

**Tags**: `#AI模型发布`, `#Grok`, `#基准评测`, `#API定价`, `#行业新闻`

---

<a id="item-twitter-news-3"></a>
### [Tesla Shows First Optimus Gen 3 Video: Robots Play Soccer, Lift a Couch, and Pick Stock](https://x.com/dotey/status/2138734557658513498) ⭐️ 7.0/10

In a Dec. 31 post, 宝玉 summarized Tesla’s first video of Optimus Gen 3. The roughly two-and-a-half-minute video features two robots playing one-on-one soccer on grass, running, dribbling, defending, and attempting a nutmeg. Tesla says everything shown is fully autonomous, with no remote control, using only cameras on the robots and onboard AI chips.

The video also shows the two robots jointly lifting a three-seat couch, setting it down, walking around to swap positions, and lifting it again. In another segment, an engineer places a small red ball on the ground; a robot bends down, misses the grasp, adjusts its feet, and succeeds on the second attempt. Tesla kept the miss in the video, and the engineer says they want robots that can “recover from all kinds of failures.”

A segment closer to practical work shows shelf-to-bin picking: taking fruit and juice boxes from shelves and placing them in a blue crate. The engineer says many companies perform this kind of work but acknowledges there is “still room for improvement.” 宝玉’s post is a second-hand summary of the company video and does not provide independent verification or original analysis.

twitter · 宝玉 · Dec 31, 20:30

**「Context: Tesla&\#x27;s Optimus Gen 3 demo and commercial backdrop」** Optimus Gen 3 is a new generation of Tesla&\#x27;s humanoid robot. The December 31 video summarized in the post was also covered by robotics outlets, which described the same core demonstrations: autonomous one-on-one soccer, furniture moving, and shelf or grocery picking \[tool-2-1\]\[tool-2-2\]\[tool-2-3\]. Those reports repeat or relay Tesla&\#x27;s framing of the demo; they do not constitute independent verification of the autonomy claims. The supplied post itself is a second-hand, Chinese-language summary of a company video, and no independent technical evaluation or community discussion was provided.

For commercial context, an earlier November 8 Horizon archive summary reported that Elon Musk said Optimus might be offered only for rental rather than sale, cited an initial per-unit cost of about $30,000 with a possible decline to $20,000, and discussed early production at Fremont and capacity plans. The archive noted that rental pricing and the tasks the robot could perform were not disclosed; these were statements and plans, not verified evidence of Gen 3&\#x27;s real-world reliability \[tool-1-1\].

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/023/675.htm">2026-11-08 — Musk: Optimus Robot May Be Rental-Only</a></li>
<li>Tesla flexes Optimus Gen 3 autonomy with soccer demo as Fremont robot line ramps</li>
<li>Tesla Finally Shows Optimus Gen 3: Soccer, Sofas, And Sorting Groceries</li>
<li>Tesla Reveals Optimus Gen 3 With Robots Playing Soccer and Carrying a Sofa | Humanoids Daily</li>

</ul>
</details>

**Tags**: `#robotics`, `#humanoid robots`, `#Tesla Optimus`, `#embodied AI`, `#autonomy`, `#industry news`

---

<a id="item-twitter-news-4"></a>
### [Bill Gurley: China’s draft AI law protects open-source models, while US proprietary-AI lobbying risks harming American competitiveness](https://x.com/bgurley/status/2138789150711267802) ⭐️ 6.0/10

In a post on X, investor Bill Gurley argues that China’s new draft AI law “goes out of its way to protect open-source models.” In his reading, Beijing’s approach reflects a recognition that open models are the most competitive — “read low-cost producer” — and that this will make China’s AI the most globally competitive.

Gurley contrasts this with the United States, saying that “the lobbying groups of the proprietary AI companies in the US aim to hinder open-models.” He acknowledges such lobbying would help “their” business, but contends it would be “a massive blow for global American competitiveness.”

The post links to an external source for further detail \(“More here”\), but the text itself offers little concrete information about the draft law’s provisions, and no community discussion was available. The commentary is a short policy and competitiveness argument rather than a technical analysis; the claims about the draft law’s intent and about US lobbying are Gurley’s own interpretation, not independently verified in the available material.

twitter · Bill Gurley · Jan 1, 00:07

**「Background」** Bill Gurley’s post argues that China’s draft AI law deliberately protects open-source models because open models are the lowest-cost and therefore most globally competitive. He contrasts this with lobbying by US proprietary-AI companies against open models, which he says would benefit those companies but damage US competitiveness. The post does not provide article-level details about how the draft protects open-source models.

As external context, a Horizon archive summary reports that China submitted its draft Artificial Intelligence Law on December 28 for initial review by the 26th session of the 14th National People’s Congress Standing Committee. It describes the draft as having six chapters and 81 articles covering AI development, governance, and international cooperation, along with a coordination mechanism, full-lifecycle safety-risk prevention, and tiered and classified governance. That summary does not independently confirm the open-source provisions Gurley describes.

A December 2026 Horizon summary of an earlier Gurley post says he had criticized zero-sum framing of AI as a “race.” Separately, a Horizon summary reports that the bipartisan US TRACE Act draft would require model and code hosting platforms to verify and register users uploading or downloading certain AI models and tools, including models linked to countries of concern or meeting capability thresholds. No community comments were provided for the current item.

<details><summary>References</summary>
<ul>
<li><a href="https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools">2026-12-11 — U.S. TRACE Act Would Require KYC Checks on AI Model Uploads</a></li>
<li><a href="https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">2026-12-29 — China’s First AI Law Draft Submitted for Initial Review</a></li>
<li><a href="https://x.com/bgurley/status/2130809732801642509">2026-12-10 — Bill Gurley critiques the AI &quot;race&quot; narrative with a kindergarten test</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#open-source AI`, `#China`, `#US competitiveness`, `#lobbying`

---

<a id="item-twitter-news-5"></a>
### [River AI Starts Training a Trillion-Parameter Open-Weight Model From Scratch](https://x.com/dongxi_nlp/status/2138726241205436466) ⭐️ 6.0/10

A brief post by Dongxi 东锡 NLP reports that River AI, described as a new entrant in open models, has begun training a trillion-parameter open-weight model from scratch. According to the post, the company is placing strong emphasis on pretraining efficiency, sparse architectures, its own underlying computing system, and model-hardware co-design, and is willing to publicly release the base model weights. The post characterizes the approach as very similar to that of DeepSeek in the United States. The item is a short industry claim with no cited source or technical detail, and the claims remain unverified; no community comments are available.

twitter · Dongxi 东锡 NLP · Dec 31, 19:57

**「Background」** The source post presents River AI as a newcomer among open-weight model developers, said to be training a trillion-parameter open-weight model from scratch with heavy emphasis on pretraining efficiency, sparse architectures, an in-house low-level compute stack, and model–hardware co-design, with a stated willingness to publish base-model weights. The post is brief and supplies no source, technical detail, or timeline, so these points should be treated as the author&\#x27;s characterization rather than verified fact. The comparison to DeepSeek — that the approach is very similar to &quot;a US DeepSeek&quot; — is the author&\#x27;s analogy, not a statement attributed to River AI.

Same-day reporting covers a more concrete version of the same effort. One outlet describes River AI as a startup founded by former xAI co-founder Igor Babuschkin and says it released River-1-Base, a 2.66-trillion-parameter open-weight base model that the company says was pretrained from scratch in roughly 60 days by a team of four \(tool-2-1\). Another report gives 52.8 billion active parameters and a 1M context window, repeats the four-person, ~60-day claim, and frames the problem in terms of the expense of pretraining frontier open-weight models and the 20%–35% MFU typical of highly sparse MoE runs \(tool-2-2\). A third says the release came on December 31, that full weights are on Hugging Face, and that the model was trained for code, math, science and long documents \(tool-2-3\). These accounts report company claims; the same reporting notes comparative performance claims against other base models \(tool-2-1\), which are vendor assertions rather than independent benchmarks.

There is an apparent tension worth flagging: the source post describes the effort as beginning training \(&quot;开始从头训练&quot;\), while articles dated the same day describe a completed release. The available evidence does not establish the order or timing of the post relative to that announcement.

Broader context for late 2026: large open-weight sparse models have been arriving at substantial scale, including Reflection AI&\#x27;s 501B-parameter Beam Mixture-of-Experts model with 23B active parameters \(tool-1-1\) and Meta&\#x27;s 816B-parameter Muse Spark Open with 42B active parameters \(tool-1-2\), alongside vendor-reported deployment of trillion-parameter frontier models on wafer-scale systems, which reflects Cerebras&\#x27;s own account rather than independently verified results \(tool-1-3\). River AI&\#x27;s stated scale would be notable in that setting, but the trillion-parameter open-weight training claims in the source post remain unverified.

<details><summary>References</summary>
<ul>
<li><a href="https://reflection.ai/blog/introducing-beam">2026-10-06 — Reflection AI releases Beam, a 501B-parameter open-weight MoE model</a></li>
<li><a href="https://research.meta.ai/blog/muse-spark-open">2026-10-16 — Meta launches Muse Spark Open, an 816B-parameter open-weight model</a></li>
<li><a href="https://www.cerebras.ai/blog/how-we-deploy-trillion-parameter-frontier-models-on-cerebras">2026-10-26 — Cerebras Says It Deploys Trillion-Parameter Models on Wafer-Scale Systems</a></li>
<li><a href="https://officechai.com/ai/former-xai-cofounder-igor-babuschkins-river-ai-releases-2-66-trillion-parameter-open-model-built-by-4-people-in-60-days-says-it-beats-deepseek-v4-pro-base/">Former XAI Cofounder Igor Babuschkin&#x27;s River AI Releases 2.66 ...</a></li>
<li><a href="https://aicoder.com/news/news-20270101-river-ai-river-1-base-2-66t-open-weight-52-8b-active-1m-context">River AI, Led by xAI Co-Founder Igor Babuschkin, Releases ...</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#open-weight models`, `#LLM training`, `#sparse architecture`, `#hardware co-design`, `#industry news`

---