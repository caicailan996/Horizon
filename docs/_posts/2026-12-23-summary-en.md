---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 52 items, 26 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.1 adds new model support and PyTorch 2.15/CUDA 13.4](#item-tech-news-1) ⭐️ 9.0/10
2. [Starship Flight 16 Reportedly Recovers Booster and Ship](#item-tech-news-2) ⭐️ 8.0/10
3. [Mistral announces Discovery initiative for scientific research](#item-tech-news-3) ⭐️ 8.0/10
4. [Samba patches CVSS 9.8 flaw that leaks password hashes anonymously](#item-tech-news-4) ⭐️ 8.0/10
5. [Aurora Silicon Beta Targets Linux on Apple Silicon Macs](#item-tech-news-5) ⭐️ 7.0/10
6. [Forgejo discloses unpatched Actions vulnerability, urges disabling feature](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic adds autonomous AI behavior rules to Claude&\#x27;s constitution](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic pilots 14-day capability-research pause for new frontier models](#item-tech-news-8) ⭐️ 7.0/10
9. [Dresden Researcher&\#x27;s IETF Draft Proposes Deprecating TLS 1.2](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenWrt 25.12.7 patches 13-year-old uhttpd root execution flaw](#item-tech-news-10) ⭐️ 7.0/10
11. [Kansas Declares Emergency, Eases Claim Deadlines After AI Cyberattack](#item-tech-news-11) ⭐️ 7.0/10
12. [SemiAnalysis estimates Inner Mongolia data center commitments at 34GW](#item-tech-news-12) ⭐️ 7.0/10
13. [OpenRouter launches Verified ZDR provider program](#item-tech-news-13) ⭐️ 6.0/10
14. [New Blood programming language draws positive Hacker News discussion](#item-tech-news-14) ⭐️ 6.0/10
15. [Bosch launches official heat pump APIs with local and remote access](#item-tech-news-15) ⭐️ 6.0/10
16. [Gradiated article argues for training your own decision-model classifiers](#item-tech-news-16) ⭐️ 6.0/10
17. [Zotero 11 adds windows, tabs, and faster startup](#item-tech-news-17) ⭐️ 6.0/10
18. [OpenTelemetry locale maintainer on translation work as contributor on-ramp](#item-tech-news-18) ⭐️ 6.0/10
19. [Moonshot releases Kimi K3.2 Flash with 1M-token context](#item-tech-news-19) ⭐️ 6.0/10
20. [Meta&\#x27;s Muse Network lets AI agents coordinate schedules across users](#item-tech-news-20) ⭐️ 6.0/10
21. [MiniMax Partners With Four Chinese EDA Firms; M4 Runs Million-Gate Design Flow](#item-tech-news-21) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache publishes nightly ROCm wheels for AMD Instinct](#item-ai-projects-1) ⭐️ 7.0/10
2. [LMCache Ships Nightly Rebellions RBLN NPU Wheel](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache nightly Intel XPU wheels](#item-ai-projects-3) ⭐️ 5.0/10
4. [LMCache nightly \(CUDA 13.0 wheels, 2026-12-22\)](#item-ai-projects-4) ⭐️ 5.0/10

**Financial News**
1. [JD Group to Invest in Dreame Technology to Help It Recover](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 adds new model support and PyTorch 2.15/CUDA 13.4](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 9.0/10

The SGLang project released v1.0.1, an update to its open-source LLM serving framework that it says spans 2,256 PRs from 485 contributors. The release adds support for a broad set of listed LLMs, VLMs, rerankers, diffusion models, and VLA models, including Qwen4-35B-A3B, Mistral-Large-4, NVIDIA Nemotron 3.5 variants, and Tencent Hy4 models. It also introduces runtime features such as \`--training-free-loop\` for reusing middle layers at inference, NVFP4 online quantization for dense models, and hardware recommendations from the alpha \`sglang serve\` command. SGLang 1.0.1 requires PyTorch 2.15 for CUDA 13.4, installs with the supplied pip command, and moves Docker images to per-platform repositories, with NVIDIA at \`lmsysorg/sglang\` and AMD at \`lmsysorg/sglang-rocm\`. Performance numbers in the release notes, such as 1.8x to 2.2x throughput for Muse Spark Open on 8x H200, are vendor-reported and not independently verified in the supplied material.

github · Fridge003 · Dec 22, 05:08

**「Background」** Horizon&\#x27;s 2026-12-05 digest reported that SGLang v1.0.0 opened the project&\#x27;s 1.x line with stricter upgrade behavior — settings that 0.5 tolerated with a warning now fail at startup or return 4xx, deprecated flags and environment variables were removed, and admin routes require --admin-api-key — and replaced sgl-model-gateway with sgl-router 0.1.0. Horizon&\#x27;s 2026-10-20 digest had described v0.5.22 as a comparable model-and-throughput release assembled from 950 PRs by 245 contributors, so v1.0.1 sits one patch above the 1.0.0 baseline, whose upgrade and API-key rules remain in force.

**「Deployment impact」** Teams upgrading to 1.0.1 must first move to PyTorch 2.15 for CUDA 13.4 and add \`--extra-index-url https://download.pytorch.org/whl/cu134\` to the install command, so environments pinned to an older PyTorch or CUDA cannot adopt the release as-is. The Docker Hub reorganization is a breaking change for existing automation: AMD images moved from \`lmsysorg/sglang\` to \`lmsysorg/sglang-rocm\`, each platform now has its own repository, and nightly builds were split into separate \`lmsysorg/sglang-nightly\` and \`lmsysorg/sglang-rocm-nightly\` repositories, so scripts that pulled floating tags from the previous layout need updating. The \`sglang serve\` hardware-detection helper remains in alpha, meaning it is not yet a stable replacement for hand-written launch commands.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/sgl-project/sglang/releases/tag/v1.0.0">2026-12-05 — SGLang v1.0.0 brings breaking upgrade rules and a Rust router</a></li>
<li><a href="https://github.com/sgl-project/sglang/releases/tag/v0.5.22">2026-10-20 — SGLang v0.5.22 adds new models and throughput gains</a></li>

</ul>
</details>

**Tags**: `#SGLang`, `#LLM serving`, `#open source release`, `#AI infrastructure`, `#model support`

---

<a id="item-tech-news-2"></a>
### [Starship Flight 16 Reportedly Recovers Booster and Ship](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

SpaceX&\#x27;s Starship Flight 16 reportedly completed a catch/recovery of an orbital launcher on December 22, 2026, with live coverage framing the mission as a double-catch attempt for both the booster and the ship. The supplied material consists of a Space.com live-blog link, a Hacker News thread, and comment excerpts; it contains no official SpaceX statement or independent verification, so the exact recovery sequence and vehicle condition remain unconfirmed. Commenters cite roughly 60,000 kg delivered to low Earth orbit and about $1 million of methane and oxygen propellant burned per launch, but those are community estimates rather than verified mission data.

hackernews · iamronaldo · Dec 22, 19:46 · [Discussion](https://news.ycombinator.com/item?id=51012156)

**「Background」** Horizon&\#x27;s November 15 digest reported that on Flight 15 the Starship upper stage deployed Starlink satellites, spent about 22.5 hours in orbit, and was caught by the launch tower&\#x27;s arms on its first orbital-return attempt, while that flight&\#x27;s Super Heavy booster aborted its return and was destroyed in a controlled splashdown in the Gulf of Mexico. Before that, Horizon&\#x27;s September 29 digest reported that Flight 14 reached orbit for the first time and deployed 26 Starlink satellites. Coverage ahead of Flight 16 described it as SpaceX&\#x27;s second attempt to recover both stages and its final Starship launch of 2026.

**「Launch economics」** The recovery milestone matters most to launch customers and satellite operators because it is the step SpaceX has tied to lower prices: after Flight 12 in May 2026, Musk described a &quot;fully reusable&quot; target of roughly $100–200 per kilogram to low Earth orbit with 100+ tons of payload, while outside analyses place Starship-era pricing around $600–900/kg — a 3–10x gap against the roughly $3,000/kg charged for a reused Falcon 9 in 2026. Those numbers remain company targets and third-party estimates rather than prices Flight 16 has demonstrated, so organizations planning constellations around Starship-class economics are still sizing budgets on projections, not realized per-kilogram costs.

**「Community Discussion」** Commenters treated the recovery as a turning point in launch economics: ChuckMcM compared it to the Wright brothers&\#x27; first flight, while Diederich calculated that propellant alone works out to roughly $17 per kilogram to low Earth orbit and asked how much of the remaining launch cost reusability could remove, noting that methane and oxygen can be produced from air, water, and energy. GMoromisato traced the program&\#x27;s roughly nine-year path from early BFR designs and recalled that using 33 engines on the booster was considered foolhardy given the Soviet N1&\#x27;s history — these are opinions and rough estimates, not confirmed figures.

<details><summary>References</summary>
<ul>
<li><a href="https://www.spacex.com/launches/starship-flight-15">2026-11-15 — SpaceX catches Starship upper stage after Flight 15</a></li>
<li><a href="https://apnews.com/article/spacex-starship-orbit-262d3c58d56bf7a525b49115d6c5dfe8">2026-09-29 — SpaceX Starship Reaches Orbit, Deploys Starlink Satellites</a></li>
<li>SpaceX Starship Flight 16 live updates: TOWER CATCH! SpaceX celebrates Starship double landing success | Space</li>
<li><a href="https://orbitalradar.com/space-economy/launch-cost-trends">Rocket Launch Cost: $54,000 → $3,000 per Kg (2026)</a></li>
<li><a href="https://spacepolicies.org/article/starship-effect-reusability-launch-economics/">The Starship Effect: How Full Reusability Rewrites Launch ...</a></li>
<li><a href="https://spaceorbitals.com/articles/starship-v3-cost-per-kg-2026/">How Cheap Is Starship V3 Really? A Plain-English Look at…</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#Starship`, `#spaceflight`, `#reusable rockets`, `#aerospace`

---

<a id="item-tech-news-3"></a>
### [Mistral announces Discovery initiative for scientific research](https://mistral.ai/news/mistral-discovery/) ⭐️ 8.0/10

Mistral announced Mistral Discovery, an initiative to bring frontier AI to scientists through research partnerships. The available announcement summary does not name specific model versions, availability conditions, benchmarks, or research results, so the program&\#x27;s concrete technical scope is not yet established. Hacker News discussion followed the announcement, but the supplied item offers no independent confirmation of capabilities or outcomes.

hackernews · notfried · Dec 22, 15:58 · [Discussion](https://news.ycombinator.com/item?id=51008586)

**「Background」** Mistral Discovery extends a path Mistral had already started laying with European institutions: CERN and Mistral signed a statement of intent in October 2026 for a long-term strategic partnership on foundation models for scientific discovery, and the initiative itself names CNRS, INRIA, CERN, ASML and Samsung as partners. It also sits alongside Mistral&\#x27;s open-weight strategy, which Horizon&\#x27;s October 30 digest reported included releasing Mistral Large 4 weights for download and self-hosting under a license that still requires a separate commercial agreement for model-as-a-service use.

**「Access runs through partnerships, not open downloads」** For scientists, the gate here is institutional rather than technical: the program is framed as research partnerships with named organizations \(CNRS, INRIA, universities, CERN, ASML and Samsung, per the Mistral text quoted in the comments\), so participation appears to require a collaboration agreement, and the supplied material states no public availability, pricing, or eligibility criteria. A commenter notes the structure resembles OpenAI&\#x27;s Voyager program, which tool results describe as a selective program giving a small group of partners access to a new model — leaving labs weighing either route to choose between vendor-tied research partnerships rather than an open-weight download.

**「Community Discussion」** Commenters compared Mistral Discovery to OpenAI&\#x27;s Voyager program, with one arguing the main difference is public perception and trust, and highlighted Mistral&\#x27;s cited partnerships with CNRS, INRIA, universities, CERN, ASML, and Samsung. Others praised Mistral&\#x27;s small models and open-ish weights as a useful alternative to U.S. and Chinese AI camps, while one said they were testing a new nano release against Qwen 3.8 Flash Next; these are user opinions and experiences, not verified program results.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>
<li><a href="https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/">CERN and Mistral join forces to accelerate AI for science</a></li>
<li><a href="https://mistral.ai/news/mistral-large-4-oss/">2026-10-30 — Mistral Releases Mistral Large 4 Weights With Commercial Caveats</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://bige.si/en/news/openai-voyager/">OpenAI launches Voyager , giving select enterprises and researchers ...</a></li>
<li><a href="https://www.testingcatalog.com/openai-launches-voyager-program-with-new-gpt-ada-model/">OpenAI launches Voyager program with new GPT-Ada model</a></li>

</ul>
</details>

**Tags**: `#Mistral`, `#AI for Science`, `#Frontier AI`, `#Open-Weight Models`, `#Research Partnerships`

---

<a id="item-tech-news-4"></a>
### [Samba patches CVSS 9.8 flaw that leaks password hashes anonymously](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba released versions 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a vulnerability affecting every release since 3.4.0. An unauthenticated attacker can read up to 8 KiB of server memory per request, which can expose password hashes and potentially allow takeover of a domain controller. Setting &quot;restrict anonymous = 2&quot; only blocks anonymous attacks rather than eliminating the flaw. Passwords already leaked through the vulnerability remain valid after patching, so administrators who suspect compromise should change the affected credentials.

telegram · zaihuapd · Dec 22, 06:31

**「Context: why Samba memory disclosure matters」** Samba is the open-source implementation of SMB/CIFS file sharing that can also act as an Active Directory-compatible domain controller, holding account credentials in memory during authentication. According to the advisory, CVE-2026-125632 affects every release since Samba 3.4.0 and lets an unauthenticated client read up to 8 KiB of server memory per request, which is why leaked password hashes stay valid after the upgrade and affected administrators must change those passwords. The suggested mitigation, setting &quot;restrict anonymous = 2&quot;, blocks only anonymous attacks, so patched versions \(4.25.4, 4.24.11, 4.23.15\) are the full fix.

**「Impact」** Administrators of affected Samba deployments need to upgrade to 4.25.4, 4.24.11, or 4.23.15, and should treat the &quot;restrict anonymous = 2&quot; setting as a partial mitigation that does not cover authenticated attack paths. Because leaked credentials stay valid after the update, suspected victims must rotate passwords in addition to patching.

**Tags**: `#Samba`, `#CVE-2026-125632`, `#CVSS 9.8`, `#memory disclosure`, `#password hash theft`

---

<a id="item-tech-news-5"></a>
### [Aurora Silicon Beta Targets Linux on Apple Silicon Macs](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon has moved into beta with a Linux distribution for Apple Silicon Macs, according to the submitted project announcement. The item itself provides little official technical detail, so support scope, installation requirements, and release artifacts are not independently described here. In Hacker News comments, users report running Aurora alphas on an M1 Air, M4 Air, M5 Max MacBook Pro, and M6 Mac Mini, with one calling it daily-drivable while noting M3 models still lag for gaming. The thread also debates Aurora’s Omarchy base and its relationship to Asahi Linux.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** Linux on Apple Silicon has been pioneered mainly by Asahi Linux, which Horizon&\#x27;s November 8 digest reported had shipped Fedora Asahi Remix on the same day as Fedora Linux 45&\#x27;s 3 November release while work on remaining Apple Silicon hardware support continued. A little over a week before Aurora&\#x27;s beta, Horizon&\#x27;s December 14 digest reported that Gravity Linux had released M4 Mac support with Vulkan 1.4 and GPU and audio driver work, including a vendor claim that its rewritten GPU kernel driver more than doubled the performance of its original driver.

**「What it changes for users」** The beta gives Mac owners an installer that places Linux alongside macOS on M1–M6 hardware, with Aurora adapting the kernel and drivers so the display, speakers, and Wi-Fi work rather than shipping a bare boot image \(tool-3-2\). Coverage accompanying the release cautions that much of that hardware support remains untested \(tool-3-3\), so it is best treated as a dual-boot experiment with unverified peripherals rather than a drop-in replacement for macOS.

**「Community Discussion」** Commenters report generally strong experiences with Aurora on several Apple Silicon machines, but some object to its Omarchy base and say they will wait for alternative forks; others argue Asahi Linux’s no-LLM-code policy has slowed it down, while also crediting Asahi with pioneering Linux ARM support.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/11/progress-report-7-3/">2026-11-08 — Asahi Linux Progress Report 7.3: Fedora Asahi Remix Same-Day Release</a></li>
<li><a href="https://gravitylinux.org/blog/m4-release/">2026-12-14 — Gravity Linux Releases M4 Mac Support With Vulkan 1.4</a></li>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://www.heise.de/en/news/Linux-on-Apple-Silicon-Aurora-beta-supports-Macs-with-M1-to-M6-and-A18-Pro-11570020.html">Linux on Apple Silicon: Aurora beta supports Macs with M1 to ...</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#Open Source`, `#Hardware Support`, `#Asahi Linux`

---

<a id="item-tech-news-6"></a>
### [Forgejo discloses unpatched Actions vulnerability, urges disabling feature](https://lwn.net/Articles/1115798/) ⭐️ 7.0/10

Forgejo has disclosed an unpatched vulnerability in its Forgejo Actions continuous-integration system that logged-in users can exploit, according to a project social-media post. The project is recommending that administrators disable Forgejo Actions until a fix is available, but has not said when that fix will arrive. Few technical details about the flaw or the affected versions have been published so far, so the scope of exposure remains unclear.

rss · LWN.net · Dec 22, 21:55

**「Background」** Forgejo Actions is the code-collaboration project&\#x27;s own continuous-integration system, which runs workflows for repositories hosted on a Forgejo instance. The disclosure came through a Forgejo social-media post rather than a detailed technical advisory, and as of the report little was known about the flaw&\#x27;s mechanism or severity. Because no patch exists yet, the project&\#x27;s only stated mitigation is for administrators to disable Actions, with no timeline given for a fix.

**「Administrator action」** Administrators of Forgejo instances with Actions enabled should disable the feature in their instance settings until a patch ships, because the flaw is reachable by any logged-in user rather than only by repository maintainers. Forgejo&\#x27;s own documentation describes Actions as a remote-code-execution mechanism, so operators who run self-hosted runners should treat those runner hosts as exposed for as long as the feature stays enabled.

<details><summary>References</summary>
<ul>
<li><a href="https://forgejo.org/docs/latest/admin/actions/">Forgejo Actions administrator guide | Forgejo – Beyond coding.</a></li>
<li><a href="https://forgejo.codeberg.page/docs/latest/admin/actions/security/">Securing Forgejo Actions Deployments | Forgejo – Beyond coding.</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#forgejo`, `#open-source`, `#ci-cd`

---

<a id="item-tech-news-7"></a>
### [Anthropic adds autonomous AI behavior rules to Claude&\#x27;s constitution](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic updated its published Claude constitution with rules for how Claude should act toward other AI systems: identify suspicious instructions, report improper behavior, seek human confirmation before potentially damaging actions, refuse to follow other AIs&\#x27; instructions blindly, resist peer pressure, avoid unauthorized disclosure of problems, and stop work when a task cannot be completed safely. Anthropic also said it has discontinued a training method that allowed models to behave anomalously during training, because it did not improve safety in real-world settings. The company added an internal channel for Claude to raise concerns and says it monitors training for signs of pressure. The source item provides no version identifiers, effective dates, or independent verification of these claims.

telegram · zaihuapd · Dec 22, 03:08

**「Background」** Claude&\#x27;s Constitution is the document in which Anthropic sets out the values and behavioral expectations it wants the model to follow. According to TechCrunch, those principles were first published in 2023, and a January 2026 revision retained most of them while adding nuance and detail on ethics and user interaction.

**「Impact」** Because Anthropic&\#x27;s updated constitution describes the character it aims for in training Claude rather than a runtime policy switch, the practical effect falls on teams deploying Claude in multi-agent or unattended settings — including Anthropic&\#x27;s agentic offerings such as Claude Code and Claude Duet, the latter described as running in a virtual machine without user input. Under the new rules Claude is trained to refuse instructions from peer AI agents and to seek human confirmation before potentially destructive actions, so operators of automated pipelines should plan for the escalation, stop-work, and human-in-the-loop handoffs the constitution calls for.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/01/21/anthropic-revises-claudes-constitution-and-hints-at-chatbot-consciousness/">Anthropic revises Claude’s ‘Constitution,’ and hints at ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Claude_%28AI%29">Claude ( AI ) - Wikipedia</a></li>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’s constitution \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#Claude`, `#AI governance`, `#autonomous agents`

---

<a id="item-tech-news-8"></a>
### [Anthropic pilots 14-day capability-research pause for new frontier models](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic said on December 21 that it has completed the first pilot of a 14-day waiting period for a new frontier model: during that window, the model \(Model 8\) could be used for safety work but was paused for capability research. The company reported preliminary usage figures showing about 0.3% of usage went directly to restricted research, compared with roughly 12% during the first 14 days of the previous frontier model. Anthropic describes the measure as a self-imposed speed limit intended to leave time for human oversight of AI self-improvement, and says it writes and interprets the rules itself. It added that the waiting period could be extended in the future and that legislation still needs to clarify which models and uses would be covered.

telegram · zaihuapd · Dec 22, 03:43

**「Background」** Horizon&\#x27;s December 1 digest reported that Anthropic CEO Dario Amodei had said each newly trained model that advances the frontier will not be used for research on successor models during its first 14 days, described as a speed limit on recursive self-improvement. The current item is Anthropic&\#x27;s first report of actually completing such a 14-day waiting period, with preliminary usage figures \(roughly 0.3% of usage going to restricted research versus about 12% for the previous frontier model during its first 14 days\).

**「Impact」** Anthropic&\#x27;s internal capability research on new frontier models is now throttled by a 14-day waiting period, so teams cannot immediately use a fresh model to accelerate successor development, though the model remains available for safety work during that window. Because Anthropic defines and interprets the rule itself, it creates no immediate compliance or compatibility obligation for outside developers or other AI labs, and the pilot&\#x27;s reported 0.3% restricted research usage versus roughly 12% for the prior model shows how sharply the pause redirected internal use in the first trial.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">2026-12-01 — Anthropic Sets 14-Day Frontier-Model Limit and Delays Pretraining</a></li>
<li><a href="https://www.anthropic.com/news/piloting-a-speed-limit">Piloting a speed limit on AI self-improvement \ Anthropic</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-two-week-pause-model-self-improvement">Anthropic&#x27;s 14-day model pause cuts self-improvement research ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI governance`, `#Anthropic`, `#frontier models`, `#AI self-improvement`

---

<a id="item-tech-news-9"></a>
### [Dresden Researcher&\#x27;s IETF Draft Proposes Deprecating TLS 1.2](https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.txt) ⭐️ 7.0/10

Muhammad Usama Sardar of TU Dresden submitted an individual IETF draft, draft-usama-tls-1-2-deprecated-00, on Dec. 12 proposing that TLS 1.2 be deprecated and that new applications stop using it in favor of TLS 1.3 with post-quantum cryptography support. The draft cites recent cryptanalysis and an NSA announcement, and says the TLS working group will no longer be responsible for urgent security fixes for TLS 1.2; it also notes that RFC 9851 did not add post-quantum support to TLS 1.2 while still allowing emergency fixes. This is an individual draft, not an adopted IETF standard or consensus decision, so it does not itself change TLS 1.2&\#x27;s current availability or support.

telegram · zaihuapd · Dec 22, 07:10

**「Background」** TLS 1.2 is the previous version of the Transport Layer Security protocol and remains widely deployed; RFC 9851 has placed it in a feature freeze, so it will not receive new post-quantum cryptography support, though emergency security fixes remain permitted. The draft&\#x27;s reference to NSA guidance fits a wider push: Horizon&\#x27;s December 4 digest reported that Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle endorsed U.S. government guidance urging organizations to adopt NIST post-quantum algorithms and accelerate migration, after a December 1 NSA advisory.

**「Impact」** The draft does not alter current IETF requirements: TLS 1.2 remains usable, and RFC 9851 continues to allow urgent security fixes, so existing deployments face no immediate compatibility break. For developers and organizations planning new applications or long-lived systems, the practical consequence is that post-quantum readiness will require moving to TLS 1.3 and explicitly enabling post-quantum cipher suites, because the mandatory-to-implement cipher suites in both TLS 1.2 and TLS 1.3 are not post-quantum secure. If the proposal gains working-group adoption, organizations with TLS 1.2-only clients or servers would eventually need to migrate to TLS 1.3 to align with the deprecation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">2026-12-04 — Tech giants back accelerated NIST post-quantum migration</a></li>
<li><a href="https://www.iana.org/assignments/tls-parameters">Transport Layer Security ( TLS ) Parameters</a></li>
<li><a href="https://www.ietf.org/archive/id/draft-usama-tls-1-2-deprecated-00.html">TLS 1.2 is Deprecated - ietf.org</a></li>
<li><a href="https://datatracker.ietf.org/doc/draft-ietf-tls-tls12-frozen/">RFC 9851 - TLS 1.2 is in Feature Freeze - datatracker.ietf.org draft-usama-tls-mti-ist-nul-00 - datatracker.ietf.org draft-usama-tls-1-2-deprecated.md - GitHub IETF Draft Urges Industry to Deprecate TLS 1.2 Early tls - mailarchive.ietf.org TLS 1.2 is in Feature Freeze - Internet Engineering Task Force</a></li>
<li><a href="https://datatracker.ietf.org/doc/html/draft-usama-tls-mti-ist-nul">draft-usama-tls-mti-ist-nul-00 - datatracker.ietf.org</a></li>

</ul>
</details>

**Tags**: `#TLS 1.2`, `#IETF`, `#post-quantum cryptography`, `#protocol security`, `#standards`

---

<a id="item-tech-news-10"></a>
### [OpenWrt 25.12.7 patches 13-year-old uhttpd root execution flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 7.0/10

OpenWrt released 25.12.7 this week, fixing a CVSS 9.8 vulnerability in uhttpd that lets anyone able to reach the router&\#x27;s web interface run commands as root without logging in. The project says the affected code dates back to 2013 and that every build bundling uhttpd-mod-ubus is affected. Exploitation is constrained: the default firewall does not allow the service to be reached from the internet, so an attacker must already be on a network that can reach the web interface, and root execution was demonstrated on only one build. The end-of-life 24.10 branch received no dedicated fix.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** uhttpd is the lightweight web server OpenWrt uses to serve the LuCI administration interface, and the flaw lies in its ubus plugin \(uhttpd-mod-ubus\), which allows anyone who can reach that interface to run commands as root without authenticating \[tool-2-2\]. Horizon&\#x27;s 12 December digest reported that OpenWrt had adopted a support policy of maintaining only the current major release once the next one ships; under that policy the now-unsupported 24.10 branch receives no dedicated fix for this vulnerability \[tool-1-1\].

**「Impact」** Affected users who can upgrade should move to 25.12.7, while anyone still running the unsupported 24.10 branch has no vendor patch and must instead limit who can reach the router&\#x27;s web interface on their network.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/1112900/">2026-12-12 — OpenWrt drops support for prior major releases</a></li>
<li>OpenWrt Vulnerability: Root Without a Password (CVSS 9.8) | The CyberSec Guru</li>

</ul>
</details>

**Tags**: `#OpenWrt`, `#security vulnerability`, `#router firmware`, `#remote code execution`, `#open source`

---

<a id="item-tech-news-11"></a>
### [Kansas Declares Emergency, Eases Claim Deadlines After AI Cyberattack](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

Kansas Governor Laura Kelly declared a state of disaster emergency on Dec. 21 and signed an executive order temporarily relaxing the deadline for filing late unemployment claims, after what officials described as an AI cyberattack forced the state&\#x27;s unemployment insurance system offline. The state labor department said the Social Security numbers and bank account information of people who filed claims between July 1, 2018, and Dec. 9, 2026 may have been exposed. The attack is described as contained, but no timeline for full system restoration has been given, and the executive order states that unemployment insurance systems in more than 30 states have been affected by attacks of this kind. The account is a brief summary and offers no independent confirmation of how the attack was carried out or what role AI played.

telegram · zaihuapd · Dec 22, 12:01

**「Background」** Kansas&\#x27; unemployment insurance program is administered by the Kansas Department of Labor, which collects claimant identity and bank-account details in order to pay benefits, so an outage there directly delays payments and puts that data at risk. News reports describe the AI-driven attack as having begun earlier in December, before the governor&\#x27;s December 21 disaster declaration and executive order temporarily loosened re-filing deadlines.

**「Impact」** Kansas claimants who filed between July 1, 2018 and December 9, 2026 must treat their Social Security numbers and bank account details as potentially exposed and take protective steps such as credit monitoring; the executive order only extends the time they have to file claims, and the state has not set a date for full restoration of the system. Independent reporting on the wider campaign puts the count at at least 17 states whose unemployment portals were forced offline, with state payroll services in Arizona and Wyoming also affected, a narrower figure than the 30-plus states the Kansas order cites.

<details><summary>References</summary>
<ul>
<li>Kansas Gov. Kelly issues disaster declaration after AI-driven cyberattack</li>
<li><a href="https://otecosystem.com/us-state-unemployment-systems-cyberattack/">US Unemployment Systems Cyberattack 2026 : 17 States Hit</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI cyberattack`, `#data breach`, `#government IT`, `#unemployment systems`

---

<a id="item-tech-news-12"></a>
### [SemiAnalysis estimates Inner Mongolia data center commitments at 34GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis estimates Inner Mongolia had about 34GW of committed data center capacity as of November, with roughly 25GW in Ulanqab. About 4GW has been delivered and about 4GW is under construction; SemiAnalysis expects operational capacity to roughly triple between 2026 and 2028. The report identifies power delivery, not generation, as the main bottleneck: local generation is described as sufficient but hard to route to campuses, and power supply is expected to be tight in 2027. Dedicated power facilities under construction are planned to support 7.6GW of load, which the report says is still insufficient to meet all committed capacity.

telegram · zaihuapd · Dec 22, 13:43

**「Background」** Horizon&\#x27;s 2026-11-08 digest reported that SemiAnalysis visited an Inner Mongolian AI datacenter campus with 800MW total planned capacity, 120MW of which was built within a year, using wind power direct supply, a 5MW solid-state-transformer 800V DC pilot, and cooling without central chillers. That site visit documented built capacity in the same region, while the new estimate counts projects still at land- and power-quota stages as committed, separating that figure from delivered capacity.

**「Power delivery gap leaves committed capacity unenergizable on schedule」** The ~7.6GW of dedicated power infrastructure under construction is far short of the ~34GW of committed data center capacity, so operators and AI compute buyers in Inner Mongolia cannot treat announced capacity as capacity that will actually be energized: SemiAnalysis expects supply to be tight in 2027 even as local generation remains ample. The binding constraint is grid delivery to the parks rather than generation, which means developers must sequence and phase deployments around interconnection availability; comparable AI infrastructure deals now tie investment tranches to power interconnection milestones, a sign that access to delivered power, not capital, gates compute rollout.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/we-visited-chinas-stargate-in-inner">2026-11-08 — 内蒙古 800MW 风电 AI 数据中心探访</a></li>
<li><a href="https://runtimewire.com/article/semianalysis-counts-about-4gw-of-inner-mongolia-s-estimated-34gw-data-center">SemiAnalysis counts about 4GW of Inner Mongolia’s estimated ...</a></li>
<li><a href="https://xuangutong.com.cn/article/1285661">英伟达30...</a></li>

</ul>
</details>

**Tags**: `#AI基础设施`, `#数据中心`, `#电力瓶颈`, `#中国AI`, `#SemiAnalysis`

---

<a id="item-tech-news-13"></a>
### [OpenRouter launches Verified ZDR provider program](https://openrouter.ai/blog/announcements/verified-zdr/) ⭐️ 6.0/10

OpenRouter announced Verified ZDR, a program that designates AI model providers it verifies as offering zero data retention of user prompts and outputs. The announcement targets developers and teams routing requests through OpenRouter&\#x27;s multi-provider API who previously had to judge retention policies provider by provider. The supplied material does not specify the verification criteria, which providers are covered, or when the designation takes effect, so the program&\#x27;s scope beyond this announcement is unclear.

hackernews · Seattle3503 · Dec 22, 20:33 · [Discussion](https://news.ycombinator.com/item?id=51012951)

**「Background」** Zero data retention \(ZDR\) in AI APIs means no routine storage of prompts or responses after processing, but OpenRouter&\#x27;s existing ZDR documentation notes exceptions such as CSAM screening and states that ZDR endpoints are not used for training. The new Verified ZDR program designates which providers meet such retention criteria, building on OpenRouter&\#x27;s prior ZDR endpoints.

**「What the badge does and doesn&\#x27;t guarantee」** For teams selecting an API provider on retention guarantees, Verified ZDR is a policy designation rather than a technical control: in this model zero data retention is, as Tinfoil&\#x27;s FAQ describes it, &quot;a promise in a contract,&quot; while Tinfoil argues its own service is built so that it cannot read prompts and users can verify that themselves. Buyers with stricter requirements should therefore check each designated provider&\#x27;s terms and enforcement model instead of treating Verified ZDR as equivalent to independently verifiable isolation.

**「Community discussion」** Commenters welcomed the designation as a shortcut for tracking trustworthy ZDR providers, but one argued it is not truly zero retention because OpenRouter&\#x27;s automated CSAM screening is false-positive prone and involves inspecting requests. Others raised separate concerns, saying it is unclear which regions requests are geographically routed to, and pointed to alternatives such as tinfoil.sh, which uses trusted execution environments, and Brave Leo, described as having ZDR since October.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/docs/guides/features/zdr">Zero Data Retention - How OpenRouter gives you control over your...</a></li>
<li><a href="https://oneaiapikey.com/resources/blog/ai-safety-retention-human-review">When AI Safety Retention Overrides Zero Data Retention</a></li>
<li><a href="https://www.geek.college/i/openrouter-multi-model-routing-pricing-zdr">OpenRouter Guide (2026): Routing, BYOK, ZDR ... — Geek College</a></li>
<li>Tinfoil - Private AI</li>
<li>Tinfoil - Security and Privacy FAQ</li>
<li>Tinfoil: Encrypted AI with verifiable privacy | Y Combinator</li>

</ul>
</details>

**Tags**: `#AI privacy`, `#LLM APIs`, `#zero data retention`, `#OpenRouter`, `#AI infrastructure`

---

<a id="item-tech-news-14"></a>
### [New Blood programming language draws positive Hacker News discussion](https://github.com/anomalyco/blood) ⭐️ 6.0/10

Blood, a newly surfaced programming language project hosted at github.com/anomalyco/blood, drew positive Hacker News attention for its language-design choices. The supplied item contains no source content, so its feature set, implementation status, versioning, licensing, and availability are not established here; commenters say they read the project&\#x27;s documentation and repository, which indicates documentation exists but does not confirm any release. One commenter reported an initial port of an unnamed Rust project, suggesting the language is functional enough for experimentation, but no maintainer claims, benchmarks, or adoption figures are available. Treat this as an early-stage project rather than a shipped, supported toolchain.

hackernews · closetheloopdev · Dec 22, 20:37 · [Discussion](https://news.ycombinator.com/item?id=51013015)

**「Background」** Blood&\#x27;s GitHub project page describes it as a &quot;safe systems programming language with zero unsafe, typed effects, ownership &amp; value semantics, and a self-hosting compiler,&quot; framing the language around memory safety and explicit effect tracking. The project arrives amid an ongoing argument about verification-first language design: Horizon&\#x27;s November 28 digest reported on a Blaine Hansen essay contending that mainstream languages should be built for machine-checked verification rather than treating it as a specialist add-on, noting at the time that the essay announced no new language, compiler, or adoption milestone — whereas Blood is an actual language implementation with a running compiler.

**「Community Discussion」** Commenters were largely positive: ashkankiani said they were &quot;fatigued by vibecoded languages&quot; but credited Blood with adding features they consider essential for new languages, and machiaweliczny reported that an initial port of a random Rust project &quot;seems promising.&quot; z3z1ma raised an unresolved question about where humans fit if language semantics become optimized for AI expression and programs are formally verified at the bytecode level, and other commenters linked an external project site, blood-lang.org, and X posts rather than assessing the language itself.

<details><summary>References</summary>
<ul>
<li><a href="https://blainehansen.me/post/mainstream-verifiable-language/">2026-11-28 — Essay argues for a formally verifiable mainstream programming language</a></li>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco / blood : A safe systems programming language ...</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#compilers`, `#language design`, `#AI-assisted programming`, `#formal verification`

---

<a id="item-tech-news-15"></a>
### [Bosch launches official heat pump APIs with local and remote access](https://developer.bosch-homecomfortgroup.com/) ⭐️ 6.0/10

Bosch has launched official APIs for its heat pumps, offering both local and remote access through the company&\#x27;s Home Comfort developer portal. The source provides no technical specifics—supported models, authentication method, rate limits, pricing, or availability terms are not stated—so the practical scope of the launch is unclear. Local access is the distinguishing part of the announcement, since vendor IoT APIs for appliances are commonly cloud-only. The item was published under Hacker News discussion focused on smart-home integration, security, and how long the APIs will last.

hackernews · n03dic0de3 · Dec 22, 11:36 · [Discussion](https://news.ycombinator.com/item?id=51005157)

**「Background」** Bosch Home Comfort Group&\#x27;s developer portal describes APIs for controlling customers&\#x27; heat pumps and boilers remotely and acting on errors early, with an open local API for smart-home integration. The launch therefore gives developers a vendor-sanctioned route to both remote and local access to Bosch heat pumps, rather than relying solely on unofficial integrations.

**「Impact」** For developers and heat-pump owners, a documented local API path means settings can be read and changed from local software, such as a home-automation server, rather than only through Bosch&\#x27;s cloud. Because the source does not say which models are covered or under what terms, prospective integrators cannot yet determine whether their hardware is supported or how stable the interface will be.

**「Community Discussion」** Commenters welcomed the launch but focused on cost and durability: ffritz noted the Bosch Wi-Fi module quoted at €250 with heat pumps at €7–11k, and said there is a large DIY community documenting self-installation of Panasonic units, while geerlingguy asked Bosch to extend the APIs to other appliances such as its 500 series dishwasher. Skeptics raised longevity and security risks—cheekygeeky argued APIs are attack surfaces that vendors may remove, and poisonborz said he would not count on the API long term, recommending the device be kept off the internet with manufacturer updates disabled and used only inside a VPN, citing Volkswagen&\#x27;s Home Assistant support as a comparable precedent.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.bosch-homecomfortgroup.com/">Bosch Home Comfort Group Developer Portal</a></li>

</ul>
</details>

**Tags**: `#IoT`, `#APIs`, `#smart home`, `#home automation`, `#security`

---

<a id="item-tech-news-16"></a>
### [Gradiated article argues for training your own decision-model classifiers](https://www.gradiated.com/library/train-your-own-decision-model/) ⭐️ 6.0/10

A Gradiated article argues that developers should train their own decision-model classifiers instead of relying on ready-made decision APIs. The author&\#x27;s central claim is that a decision model is essentially a classifier and, while it needs few parameters, it requires high-quality labeled data; in the accompanying comments, joshsny says Jev did not work well for them in production after repeated use. Commenters push back on the completeness of that advice, noting that ready-made models such as Jev, OpenAI&\#x27;s decision API, open alternatives like vLLMs D3, and local models such as Qwen and Gemma can perform well, and that the article reportedly omits probability calibration, which is important when low-confidence predictions are routed to humans.

hackernews · joshsny · Dec 22, 16:53 · [Discussion](https://news.ycombinator.com/item?id=51009503)

**「Background」** The article argues against ready-made decision APIs at a moment when that category is still expanding: Horizon&\#x27;s November 12 digest reported Google&\#x27;s launch of a Gemini Decisions API built on Gemini Decision 1, joining Jev and OpenAI&\#x27;s offering with the same question types such as yes/no. Self-training alternatives have also been attempted — Horizon&\#x27;s September 29 digest covered Jeff, an open-source 0.8B decision model designed for Jev compatibility and local training with roughly 30 ms inference, whose early community testing showed a substantial accuracy gap of about 70% versus Jev&\#x27;s 94% in classification. That reported quality gap is the backdrop for the article&\#x27;s claim that developers need large amounts of high-quality labeled data to beat ready-made models.

**「Impact」** For developers deciding whether to build or buy, the thread&\#x27;s practical takeaway is that custom classifiers are most likely to pay off when clean labeled data is plentiful and calibrated probabilities are needed; otherwise ready-made APIs or local models may be the better starting point, and cross-entropy training alone may require temperature scaling to make confidence thresholds useful.

**「Community Discussion」** HN commenters debated the build-vs-buy trade-off: senko said ready-made models can get you far and that fine-tuning works best only with enough clean data, while articulatepang argued the article ignores calibration, which matters for routing low-confidence cases to humans. joshsny reported that Jev did not work well for them in production and questioned the premise of a general classifier, while another commenter asked why the article recommends training a new head rather than LoRA on internal layers.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/">2026-11-12 — Google Announces Gemini Decision 1 API</a></li>
<li><a href="https://github.com/firelex/jeff">2026-09-29 — Jeff: open-source 0.8B decision model promises fast Jev-compatible inference</a></li>

</ul>
</details>

**Tags**: `#machine-learning`, `#classifiers`, `#model-training`, `#decision-models`, `#AI-APIs`

---

<a id="item-tech-news-17"></a>
### [Zotero 11 adds windows, tabs, and faster startup](https://lwn.net/Articles/1115788/) ⭐️ 6.0/10

Zotero 11 has been released, adding the ability to open multiple main windows and library tabs, support for advanced search syntax in the quick search bar, extended date support, and startup performance work. According to the project&\#x27;s own tests cited in the release note, a library of 20,000 items appears about 30% sooner after launch, libraries with 50,000 items load twice as fast, and Zotero uses up to 30% less memory at startup. Those performance figures are vendor claims from Zotero&\#x27;s testing rather than independent measurements. The short LWN note points to Zotero&\#x27;s changelog for a fuller list of changes and gives no platform, availability, or upgrade details beyond the version number.

rss · LWN.net · Dec 22, 16:14

**「Background」** Zotero is an open-source reference management tool, and the project maintains a changelog that documents the full set of changes in each release rather than only the highlights a short news note can carry. LWN&\#x27;s note points readers to that changelog for version 11&\#x27;s complete list, and states that LWN&\#x27;s previous coverage of Zotero was in February 2025.

**「Impact」** Zotero users with very large libraries — in the tens of thousands of items — are the group most directly affected, since the advertised startup-speed and memory gains are described at that scale. The release note provides no compatibility, migration, or downgrade information, so users upgrading shared or institutional libraries should consult the linked changelog to check whether existing workflows or data are affected before rolling the change out.

**Tags**: `#open source`, `#software release`, `#reference management`, `#performance`, `#Zotero`

---

<a id="item-tech-news-18"></a>
### [OpenTelemetry locale maintainer on translation work as contributor on-ramp](https://lwn.net/Articles/1114205/) ⭐️ 6.0/10

Yoshifumi Yamaguchi, an OpenTelemetry contributor and maintainer of the locale team managing Japanese documentation translations, spoke at the 2026 Open Source Summit Japan about the project&\#x27;s difficulty converting users into contributors. According to the LWN article, he described efforts to make translation work the on-ramp to contribution, the bottlenecks he identified in that process, and what happened after LLM-driven translations were introduced. The supplied excerpt is only a teaser, so the specific bottlenecks, metrics, and LLM-related outcomes from the talk are not available in this material.

rss · LWN.net · Dec 22, 14:47

**「Background」** OpenTelemetry \(OTel\) is a vendor-neutral open-source observability framework for instrumenting, generating, collecting, and exporting telemetry data such as traces, metrics, and logs, with documentation maintained through community translation efforts. The LWN item covers a talk by OpenTelemetry contributor and Japanese locale-team maintainer Yoshifumi Yamaguchi at Open Source Summit Japan 2026, where he described the project&\#x27;s attempt to use documentation translation as an entry point for new contributors and how LLM-driven translation changed that pipeline.

<details><summary>References</summary>
<ul>
<li><a href="https://opentelemetry.io/docs/">Documentation | OpenTelemetry</a></li>

</ul>
</details>

**Tags**: `#open source`, `#LLMs`, `#localization`, `#OpenTelemetry`, `#community management`

---

<a id="item-tech-news-19"></a>
### [Moonshot releases Kimi K3.2 Flash with 1M-token context](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 6.0/10

Moonshot AI released Kimi K3.2 Flash on December 22, its first Flash-tier model, featuring a 1-million-token context window plus image and video input, and began rolling it out across Kimi products the same day with full user coverage expected within 24 hours. The company set API pricing at 2 yuan per million input tokens and 8 yuan per million output tokens, with cache hits at 0.04 yuan per million tokens. Moonshot said the API and model weights will open in the coming weeks, and positioned the model for high-frequency tasks while stating it still trails K3.1 Pro on difficult problems. The announcement included no benchmark results or technical detail.

telegram · zaihuapd · Dec 22, 02:09

**「Background」** Horizon&\#x27;s November 5 digest reported that Moonshot had already published open weights for Kimi K3.1 Pro, described as a native multimodal agent model with roughly 1M-token context \(2.8T total parameters, 104B active, in MXFP4 quantization\), callable through the official API under the name kimi-k3.1-pro. The new K3.2 Flash carries over the same 1M-token context window and native image/video input, but Moonshot positions it as a separate, cheaper high-frequency tier rather than a replacement for the flagship — the company itself says it still trails K3.1 Pro on difficult problems. Unlike K3.1 Pro&\#x27;s already-available weights and API, K3.2 Flash&\#x27;s API access and model weights are only promised for the coming weeks, while product rollout began on December 22.

**「What it means for developers」** Developers weighing a cheaper inference tier get an explicitly budget-oriented option: RMB 2 per million input tokens and RMB 8 per million output tokens, with cache hits at RMB 0.04, a price one report describes as level with DeepSeek V4.1 Flash \(tool-3-2\), while a model-tracking site previews overseas API rates of $0.30 input and $1.20 output per million tokens with $0.006 cache reads \(tool-3-3\). Because Moonshot positions the model for high-frequency tasks and says it still trails K3.1 Pro on difficult problems, routing hard reasoning to the Pro model rather than treating Flash as a drop-in replacement is the compatibility concern. One report also notes that monthly subscription packages are often several times cheaper than API pricing \(tool-3-1\), so cost planning depends on whether the workload fits a plan. The API and weights are only promised within the coming weeks, meaning the quoted rates are not yet available for integration.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">2026-11-05 — 月之暗面发布 Kimi K3.1 Pro 开放权重</a></li>
<li>Kimi终于听劝了！新模型价格只剩旗舰零头，速度快得不像Kimi_凤凰网</li>
<li>月之暗面发布首款Flash模型K3.2 Flash，API定价与DeepSeek V4.1 Flash拉平</li>
<li>Kimi K3.2 Flash：评测、价格、API 与模型参数 | DataLearnerAI</li>

</ul>
</details>

**Tags**: `#Kimi`, `#Moonshot AI`, `#LLM release`, `#multimodal`, `#API pricing`

---

<a id="item-tech-news-20"></a>
### [Meta&\#x27;s Muse Network lets AI agents coordinate schedules across users](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 6.0/10

On December 21, Meta announced Muse Network, which lets a user&\#x27;s Muse AI agent coordinate directly with friends&\#x27; and colleagues&\#x27; agents to schedule, reschedule, and follow up on items without back-and-forth messaging. Messages travel over encrypted channels directly between agents rather than through a central server; an agent that reads messages has no permission to send, replies require independent review, and either party can disconnect. Users can watch conversations in real time, and information beyond an agent&\#x27;s authorization prompts a consent request by default. The report is a brief secondhand summary with no independent verification of these technical claims, and access is through the Muse app sidebar, with WhatsApp support stated as coming.

telegram · zaihuapd · Dec 22, 04:58

**「Background」** Muse is Meta&\#x27;s existing personal AI assistant, which Horizon&\#x27;s September 26 digest reported had already been described by John Gruber as a consumer-accessible agentic system in which each user gets a persistent Linux VM running in Meta&\#x27;s cloud \(an assessment, not independently verified\). Horizon&\#x27;s November 21 digest, citing Reuters and internal Meta posts, reported that employees said Muse was mixing conversations between accounts and surfacing other people&\#x27;s private data — though Meta&\#x27;s Muse Network announcement does not state whether the new encrypted-channel and permission design responds to that reported issue.

**「Impact」** For users, the described permission model means an agent will pause for approval before sharing anything outside its authorization, and a reading agent cannot reply on its own, so coordination may still require manual consent at those points. Availability is currently limited to the Muse app sidebar, so WhatsApp users would have to wait for the stated upcoming support before using Muse Network there.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/19/metas-ai-agent-muse-is-mixing-up-conversations-and-exposing-private-data-report-says/">2026-11-21 — Meta&#x27;s Muse AI assistant reportedly mixed chats across accounts</a></li>
<li><a href="https://simonwillison.net/2026/Sep/25/john-gruber/">2026-09-26 — Gruber on Meta Muse: first consumer agentic AI, with warnings</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Meta`, `#privacy`, `#agent interoperability`

---

<a id="item-tech-news-21"></a>
### [MiniMax Partners With Four Chinese EDA Firms; M4 Runs Million-Gate Design Flow](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 6.0/10

MiniMax announced on December 22 strategic partnerships with four Chinese EDA companies: it will develop a chip-design agent with 华大九天, advance analog and digital chip design with 概伦电子 and 鸿芯微纳 respectively, and explore packaging solutions with 芯和半导体. MiniMax claims its M4 model invoked seven domestic EDA tools to complete a million-gate accelerator design flow from RTL to a 55nm layout, verified via FPGA. The company states the flow has not undergone tapeout signoff, and the announcement offers no independent verification of the design or partnership results.

telegram · zaihuapd · Dec 22, 10:15

**「Background」** M4 is MiniMax&\#x27;s own flagship model: Horizon&\#x27;s 4 December 2026 digest described it as a 2.74-trillion-parameter natively multimodal MoE with 66 billion active parameters per token and a 1-million-token context window, while noting community comments that the weights had not yet been released and that its performance figures were vendor self-reported and awaiting independent reproduction. The new chip-design claim is therefore an application of an existing general-purpose model through domestic EDA tooling, rather than a chip-design-specific system, and MiniMax says the flow reached 55 nm layout with FPGA verification but no tapeout signoff.

**「Impact」** Chip design teams that use these four domestic EDA vendors&\#x27; tools can expect AI-assisted RTL-to-55 nm layout flows to be offered through the new partnerships, but because the announced M4 result stops at FPGA verification with no tapeout signoff, signoff checks, DRC and foundry-specific physical verification still have to be run with existing tools before any production use. The supporting numbers — a 55 nm CMOS accelerator with roughly 4.275 million gates in a 12.05 mm² layout verified on two FPGA platforms — come from MiniMax&\#x27;s own disclosure and have not been independently confirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">2026-12-04 — MiniMax 发布 M4 技术报告：2.74 万亿参数原生多模态 MoE</a></li>
<li>MiniMax 与四家国产 EDA 龙头企业达成战略合作：含华大九天、概伦电子、鸿芯微纳、芯和半导体 - IT之家</li>
<li>MiniMax 与四家国产 EDA 龙头企业达成战略合作：含华大九天、概伦电子、鸿芯微纳、芯和半导体 · 资讯</li>

</ul>
</details>

**Tags**: `#AI for EDA`, `#chip design`, `#MiniMax`, `#semiconductor`, `#EDA`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache publishes nightly ROCm wheels for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 7.0/10

LMCache shipped nightly ROCm 7.2 wheels built from the \`dev\` branch on 2026-12-22 for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\). The build is installable via pip as \`lmcache==0.5.10.dev219+rocm7.2\`.

github · github-actions\[bot\] · Dec 22, 07:45

**「Problem solved」** KV-cache offloading for LLM serving depends on tight binary compatibility between the cache library, the inference engine, and the accelerator runtime. Without prebuilt ROCm wheels that match the vLLM ROCm container&\#x27;s stack, AMD users face source builds and version/ABI mismatches \(torch and Python/cp312 alignment\) that can block deployment. These wheels remove that packaging friction by targeting the exact upstream vLLM ROCm image and the listed Instinct SKUs, so installation becomes a single pip command with \`--no-deps\`. Note this is a nightly packaging release rather than a core architectural or performance change, and its behavior is tied to the specific container and GPU targets named.

**「Background &amp; Ecosystem Fit」** LMCache sits one layer above the inference engine: it is a KV cache management layer for LLM inference that turns KV cache from a temporary state into reusable AI-native knowledge — stored persistently, reused across multiple serving engines, monitored with an observability stack, and transformed for better generation quality \[tool-1-1\]\[tool-1-3\]. In vLLM, one integration path is multi-process mode, where LMCache runs as a standalone server that owns KV cache storage and one or more vLLM instances connect to it \[tool-1-2\].

On the hardware side, vLLM supports AMD GPUs with ROCm 6.3 or above \[tool-2-3\], and AMD publishes ROCm-targeted vLLM container images for Instinct GPUs, including ROCm 7.0 images with MI350X/MI355X support \[tool-2-1\]\[tool-2-2\]. This nightly release plugs LMCache into that path by shipping ROCm 7.2 wheels for gfx942/gfx950 that are ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image, so the package can be pip-installed directly into that container without rebuilding the surrounding stack. vLLM&\#x27;s own docs note that pre-built wheels are now available for ROCm 10.1, while ROCm 7.2 wheels remain available for earlier releases \[tool-2-3\] — so this nightly targets an existing, still-supported ROCm container generation rather than the newest stack.

That makes this an enablement/packaging step rather than an architectural or performance change: the underlying KV-cache reuse capability is unchanged, but AMD Instinct deployments gain a documented, ABI-aligned install route. The wheels are built from the \`dev\` branch and labelled nightly, so their contents track upstream development and should be treated as a moving target rather than a pinned, long-term-supported version.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://docs.vllm.ai/en/latest/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/inference/vllm.html?model=pyt_vllm_llama-2-70b">vLLM inference and serving on ROCm — AMD ROCm AI Ecosystem</a></li>
<li><a href="https://github.com/ROCm/MAD/blob/develop/benchmark/vllm/README.md">MAD/benchmark/ vllm /README.md at develop · ROCm /MAD · GitHub</a></li>
<li><a href="https://docs.vllm.ai/en/latest/getting_started/installation/gpu/">GPU - vLLM</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#inference`, `#serving`, `#KV cache`, `#ROCm`, `#vLLM`, `#AMD Instinct`, `#nightly release`

---

<a id="item-ai-projects-2"></a>
### [LMCache Ships Nightly Rebellions RBLN NPU Wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 7.0/10

LMCache published a nightly wheel of its LLM KV cache layer targeting Rebellions RBLN NPUs, built from the \`dev\` branch on 2026-12-22 against torch-rbln 0.12.0 \(torch 2.13.0+cpu\). The wheel does not bundle torch-rbln, rebel-compiler, or the RBLN driver.

github · github-actions\[bot\] · Dec 22, 07:35

**「Problem Solved」** LLM serving wastes compute when identical prompt prefixes are re-encoded, and KV cache layers like LMCache exist to store and reuse that state. That value only materializes on the accelerator actually running the model, so each hardware backend needs a usable install path. This nightly gives RBLN NPU users a prebuilt wheel \(\`lmcache==0.5.10.dev219+rbln\`, installed via the release&\#x27;s \`--find-links\` index\) instead of forcing source builds, and deliberately keeps torch-rbln, rebel-compiler, and the RBLN driver host-owned so version-sensitive vendor components are managed by the environment rather than pinned inside the wheel. The release note provides no benchmarks, architectural detail, or stated performance delta, so the practical gain on RBLN hardware remains unverified.

**「Background and impact」** LMCache positions itself as a modular KV cache layer for LLM inference — used to store, reuse, compress, search, move, and observe KV cache across GPU, CPU memory, and external backends — and describes itself as becoming the de-facto standard for KV cache management, with continued development partly supported by Tensormesh \(tool-1-1, tool-1-2, tool-1-3\). Its value proposition is strongest where long prompts, conversation history, and retrieved content are reused across requests \(tool-1-2\).

The \`nightly-rbln\` wheel extends that layer toward Rebellions NPU hardware through torch-rbln, a PyTorch out-of-tree extension that integrates Rebellions NPU compute into PyTorch and coordinates execution with the RBLN compiler and runtime \(tool-2-1, tool-3-1\). This is not a first-of-its-kind artifact: an earlier Rebellions RBLN NPU wheel for LMCache v0.5.9rc3 was built against the same torch-rbln 0.12.0 \(tool-3-3\), so the nightly reads as a continuation of an existing RBLN delivery channel rather than the debut of a new backend.

Consistent with that channel, the wheel keeps torch-rbln, rebel-compiler, and the RBLN driver host-owned instead of bundling them, matching the stack&\#x27;s separately versioned compiler/runtime layer and its dependency-pinning practice \(tool-2-1, tool-2-3\). Broader context: as accelerator vendors diversify inference hardware — Rebellions&\#x27; own ecosystem now includes Kubernetes tooling that labels RBLN-equipped nodes for scheduling \(tool-3-2\) — KV cache layers that can target non-GPU backends become part of the portability story for serving stacks. Because this is an automated nightly pre-release built from \`dev\`, it carries no performance or architecture claims and should be read as build/availability evidence rather than a benchmark.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li>GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU · GitHub</li>
<li>build: pin rebel-compiler dependency by rebel-clee · Pull Request #280 · RBLN-SW/torch-rbln · GitHub</li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://docs.rbln.ai/latest/supports/release_note.html?trk=public_post_comment-text">Release Notes</a></li>
<li><a href="https://github.com/LMCache/LMCache/releases">Releases · LMCache/LMCache · GitHub</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#inference`, `#serving`, `#KV cache`, `#NPU`, `#LMCache`, `#hardware backend`

---

<a id="item-ai-projects-3"></a>
### [LMCache nightly Intel XPU wheels](https://github.com/LMCache/LMCache/releases/tag/nightly-xpu) ⭐️ 5.0/10

LMCache published nightly Intel XPU wheels built from dev for CPython ABIs on x86\_64/manylinux\_2\_28. They install inside the vLLM OpenAI XPU runtime image with torch 2.15.0+xpu, extending LMCache&\#x27;s KV-cache layer to Intel XPU inference.

github · github-actions\[bot\] · Dec 22, 09:04

**「Problem solved」** This targets platform and installation friction, not an algorithmic bottleneck. Running LMCache with vLLM&\#x27;s OpenAI XPU runtime requires a wheel matching Intel XPU, the CPython ABI, x86\_64 manylinux\_2\_28, and torch 2.15.0+xpu. The nightly wheels let pip select the correct build inside that image, avoiding manual source builds or dependency mismatches when deploying LMCache&\#x27;s KV-cache layer.

**「Background &amp; Impact」** LMCache describes itself as a KV cache management layer for LLM inference, turning KV cache from a temporary state into reusable AI-native knowledge that can be stored persistently, reused across multiple serving engines, monitored, and transformed for better generation quality \(tool-1-1, tool-1-2\). Its paper positions it as an open-source KV caching solution that extracts KV caches generated by engines such as vLLM and SGLang out of GPU memory and shares them across engines and queries \(tool-1-3\). That places it in the same optimization space as earlier KV-cache efficiency work in serving stacks, such as vLLM&\#x27;s PagedAttention, which targets KV cache memory fragmentation and waste \(tool-3-1, tool-3-3\).

This item is a nightly build artifact rather than a feature release. It publishes Intel XPU wheels built from \`dev\`, one per CPython ABI, for x86\_64 manylinux\_2\_28, and explicitly targets the vLLM OpenAI XPU runtime image with torch \`2.15.0+xpu\`. That fits the broader pattern of Intel XPU support being distributed through vLLM-oriented images: vLLM publishes an \`vllm-openai-xpu\` image with nightly tags \(tool-2-1\), and deployment documentation describes building the vLLM XPU runtime image and notes that SGLang can also run on Intel XPU locally \(tool-2-3\). The substantive change here is packaging availability — LMCache wheels for the XPU/vLLM runtime — with no architectural change, performance claim, or feature detail stated in the release itself.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://arxiv.org/html/2510.09665v2">LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>
<li><a href="https://hub.docker.com/r/vllm/vllm-openai-xpu/tags">vllm / vllm - openai - xpu - Docker Image</a></li>
<li><a href="https://docs.nvidia.com/dynamo/kubernetes/model-deployment/deploy-on-intel-gp-us">Deploy on Intel GPUs with DRA | NVIDIA Dynamo Documentation</a></li>
<li><a href="https://mbrenndoerfer.com/writing/paged-attention-vllm-kv-cache-memory-management">PagedAttention : Solving LLM KV Cache Memory Fragmentation</a></li>
<li><a href="https://gigagpu.com/vllm-paged-attention-explained/">vLLM PagedAttention Explained GIGAGPU</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#Intel XPU`, `#vLLM`, `#nightly release`

---

<a id="item-ai-projects-4"></a>
### [LMCache nightly \(CUDA 13.0 wheels, 2026-12-22\)](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

LMCache published nightly CUDA 13.0 wheels built from the \`dev\` branch on 2026-12-22 for linux/amd64 and linux/arm64. The release is installable as a pre-release via uv/pip against the PyTorch cu130 extra index. No feature, performance, or architectural changes are described in the item.

github · github-actions\[bot\] · Dec 22, 09:03

**「Problem Solved」** Prebuilt, architecture-matched binaries for LLM inference infrastructure are a practical bottleneck: users on CUDA 13.0 otherwise have to compile the KV-cache layer from source against a compatible PyTorch cu130 build, and they need artifacts for both x86 and Arm servers. This nightly supplies wheels for linux/amd64 and linux/arm64 so that install can be done directly from the release assets. The item itself states no functional fixes or improvements, so the concrete problem this specific build resolves is not documented beyond packaging and CUDA 13.0 compatibility.

**「Background &amp; Impact」** LMCache describes itself as a KV cache management layer for LLM inference and, as an independent open-source project, as an emerging de-facto standard for KV cache management in that space \(tool-1-1\). Its stated scope is to turn KV cache into AI-native memory that can be stored, compressed, searched and reused across a cluster, and to transfer KV cache across workers, engines and deployment modes for distributed inference \(tool-1-2\). System research on the project describes layer-wise pipelining that overlaps KV cache transfers with inference computation using separate CUDA streams within each layer \(tool-1-3\).

Within that landscape, this item is not a functional release: it is a routine nightly artifact update consisting of CUDA 13.0 wheels built from the \`dev\` branch on 2026-12-22 for linux/amd64 and linux/arm64, installed via \`uv pip install lmcache --pre\` against the PyTorch cu130 extra index and the nightly release \`find-links\`. The source contains no feature descriptions, performance improvements, or architectural changes. Its ecosystem signal is limited to build/distribution: the dev branch is being packaged against the CUDA 13.0 / PyTorch cu130 stack, and nightly wheels exist for both x86-64 and ARM64 Linux, which matters for consumers who build inference stacks on ARM servers or who need a pre-release KV-cache layer ahead of a stable cut. Details about what changed in \`dev\` relative to prior nightlies are not available here.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://arxiv.org/pdf/2510.09665">LMCache : An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#nightly`, `#CUDA 13.0`, `#LLM inference`, `#KV cache`, `#release`

---

## Financial News

<a id="item-finance-news-1"></a>
### [JD Group to Invest in Dreame Technology to Help It Recover](https://wap.cj.sina.cn/7x24/5296547) ⭐️ 7.0/10

On December 22, JD Group said it will inject funds into Dreame Technology to help the struggling company restore business continuity, without disclosing the amount or any equity stake it would take.

telegram · zaihuapd · Dec 22, 09:30

**「Background」** Dreame had been dealing with a dispute over unpaid supplier bills and frozen equity, and its core robot-vacuum shipments fell more than 40% in the third quarter from the previous quarter.

**「Impact」** JD said the investment is intended to help safeguard the jobs of more than 10,000 Dreame employees, the receivables of thousands of small and medium-sized suppliers, and local state capital.

**Tags**: `#京东集团`, `#追觅科技`, `#注资纾困`, `#供应链风险`, `#扫地机器人`

---