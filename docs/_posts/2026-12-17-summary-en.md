---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 79 items, 35 important content pieces were selected

---

**Technology News**
1. [CVE-2026-86990 let iOS apps use camera after &\#x27;Don&\#x27;t Allow&\#x27;](#item-tech-news-1) ⭐️ 8.0/10
2. [Oracle fixes Oracle24Shell, a 24-year-old unauthenticated RCE in XML DB](#item-tech-news-2) ⭐️ 8.0/10
3. [Reported end of Anna&\#x27;s Archive draws preservation and alternative debate](#item-tech-news-3) ⭐️ 7.0/10
4. [Google announces Gemini Live 1 and Live Duplex 1 for voice agents](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis confirms 8.4 MB of backups taken from 26 customer databases](#item-tech-news-5) ⭐️ 7.0/10
6. [Fast.ai essay argues AI can undermine problem-finding research](#item-tech-news-6) ⭐️ 7.0/10
7. [Google announces Gemini Titanium, a gated cyber-defense model](#item-tech-news-7) ⭐️ 7.0/10
8. [Allstate reports near-continuous AI-driven attacks and customer remedies](#item-tech-news-8) ⭐️ 7.0/10
9. [Paper Proposes Decoupling the Unix Dynamic Linker from libc](#item-tech-news-9) ⭐️ 7.0/10
10. [Real-time volumetric clouds rendered in the browser with WebGL 2](#item-tech-news-10) ⭐️ 7.0/10
11. [Google releases Gemini Decision 2 and Lyria 4, report says](#item-tech-news-11) ⭐️ 7.0/10
12. [OpenAI&\#x27;s Jalapeño chip claimed at 17x Nvidia Vera Rubin per-watt](#item-tech-news-12) ⭐️ 7.0/10
13. [Four US states sue AI firms over safety oversight](#item-tech-news-13) ⭐️ 7.0/10
14. [Own Your Phone Initiative Pitches Post-Sale Device Control](#item-tech-news-14) ⭐️ 6.0/10
15. [Apple and Micron plan U.S. LPDDR5X modem memory production for 2028](#item-tech-news-15) ⭐️ 6.0/10
16. [Opensky: open-source alternative to OpenAI Skydive](#item-tech-news-16) ⭐️ 6.0/10
17. [Datasette 1.0a49 adds column extraction and API explorer](#item-tech-news-17) ⭐️ 6.0/10
18. [Xenomai explainer covers Cobalt kernel and interrupt pipeline](#item-tech-news-18) ⭐️ 6.0/10
19. [Anthropic reports 43,000 internal Claude agents, about 8x staff](#item-tech-news-19) ⭐️ 6.0/10
20. [ByteDance unveils Seedance 2.6 video model, teases 3.0](#item-tech-news-20) ⭐️ 6.0/10
21. [OpenAI report: frontier firms use 8.1x more output tokens per user](#item-tech-news-21) ⭐️ 6.0/10
22. [Xiaomi team&\#x27;s low-voltage GaN 6G power amplifier paper accepted at IEDM 2026](#item-tech-news-22) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache v0.6.0rc2: KV-Cache Serving Performance and Compatibility Update](#item-ai-projects-1) ⭐️ 8.0/10
2. [LMCache v0.6.0rc2-xpu: Intel XPU/SYCL Wheel](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache v0.6.0rc2-rocm: Prebuilt ROCm 7.2 Wheel for AMD Instinct](#item-ai-projects-3) ⭐️ 7.0/10
4. [LMCache v0.6.0rc2 ROCm Wheel: ABI-Pinned Packaging for AMD GPUs](#item-ai-projects-4) ⭐️ 6.0/10
5. [LMCache Nightly ROCm 7.2 Wheel Build](#item-ai-projects-5) ⭐️ 6.0/10
6. [LMCache v0.6.0rc2-rbln: Rebellions RBLN NPU Wheel](#item-ai-projects-6) ⭐️ 5.0/10
7. [LMCache nightly Intel XPU wheel for vLLM XPU](#item-ai-projects-7) ⭐️ 5.0/10
8. [LMCache Ships a Nightly RBLN NPU Wheel](#item-ai-projects-8) ⭐️ 5.0/10

**Financial News**
1. [Apple and Micron Sign $8.5 Billion U.S. Memory Deal](#item-finance-news-1) ⭐️ 7.0/10

**Twitter News**
1. [Google launches Gemini Live 1 and Gemini Live Duplex 1 voice models](#item-twitter-news-1) ⭐️ 8.0/10
2. [Justine Moore&\#x27;s Early Test of Muse Video 2](#item-twitter-news-2) ⭐️ 6.0/10
3. [LangChain Releases raven-1 Trajectory Model for LangSmith Trace Analysis](#item-twitter-news-3) ⭐️ 6.0/10
4. [Google’s reported design-focused training approach for Gemini Neon](#item-twitter-news-4) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [CVE-2026-86990 let iOS apps use camera after &\#x27;Don&\#x27;t Allow&\#x27;](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A CVE-documented iOS flaw, CVE-2026-86990, let an app access the camera after the user tapped “Don’t Allow,” so the denial did not stop capture for affected users. The article, as quoted in a comment, reports Apple fixed it on October 26, 2026 in iOS and iPadOS 27.2, 26.7.2, and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. The supplied item does not name the app or describe the conditions required to trigger the bypass.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** iOS normally gates camera access behind a per-app permission prompt, and denying access is supposed to block capture. CVE-2026-86990, published on October 26, 2026, was a CoreMedia flaw that bypassed that check, according to coverage of the fix.

**「Required action」** Affected users should update to the fixed releases: iOS and iPadOS 27.2, 26.7.2, or 18.7.11; macOS 27.2 or 26.7.2; and visionOS 27.2. On unpatched systems, a denied camera prompt did not reliably block capture, so anyone who relied on “Don’t Allow” as a privacy boundary should treat that control as ineffective until the update is installed.

**「Community discussion」** A former FaceTime team member said the green camera indicator was controlled by the app using the camera, so processes with that privilege could access the camera regardless of the dot, though they said things may have changed. Another commenter argued the indicator should be hardware-enforced and cited Apple’s secure-enclave material as saying only the iPhone 18 and Duo do so.

<details><summary>References</summary>
<ul>
<li><a href="https://watchstack.io/intel/cve/CVE-2026-86990">CVE - 2026 - 86990 - Malicious app accesses camera ... | WatchStack.io</a></li>
<li><a href="https://www.androidpure.com/iphone-xs-xr-ios-18-7-11-security-fix/">iPhone XS and XR Finally Get the Exploited Flaw Fix in iOS 18 . 7 . 11 ...</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#camera permissions`, `#privacy`, `#vulnerability`, `#CVE`

---

<a id="item-tech-news-2"></a>
### [Oracle fixes Oracle24Shell, a 24-year-old unauthenticated RCE in XML DB](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle&\#x27;s December Critical Patch Update addressed CVE-2026-127507, a flaw nicknamed Oracle24Shell that had reportedly existed for about 24 years in the Oracle XML DB component. An integer underflow during parsing of HTTP authentication headers causes an out-of-bounds write, letting an unauthenticated attacker execute operating-system commands; the issue carries a CVSS score of 9.8. It can be triggered through the normal web interface or through the database listener on the default port 1521, and it does not leave the usual failed-login audit records. Affected releases are 19.3 through 19.32, 21.3 through 21.24, and 23.4.0 through 23.26.3 \(including Free\); Oracle 19c and 23ai users need 19.33 and 23.26.4 or later respectively, while 21c requires the December patch. No confirmed in-the-wild exploitation has been reported, but technical analysis and third-party exploit code are circulating, and unsupported versions such as 9.2 and 10.2 share the same underlying defect without regular patches.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** Oracle XML DB is Oracle Database&\#x27;s built-in XML repository and HTTP/HTTPS interface; the flaw sits in its HTTP Authorization header parser, where a 16-bit length underflow produces a single-byte NUL out-of-bounds write, according to a public technical analysis and proof-of-concept targeting Oracle Database Free 23.26.3. Oracle fixed the issue in its December 2026 Critical Security Patch Update, released on December 15, 2026 \(UTC\).

**「Impact」** Database administrators should apply the fixed releases or December patch and restrict network access to port 1521, since exposure through the default listener is enough for unauthenticated command execution with no failed-login trace in standard auditing. Organizations still running unsupported versions such as 9.2 or 10.2 cannot obtain a regular patch and would need to upgrade or tightly limit network reachability.

<details><summary>References</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24 Shell : A 24-Year-Old Pre-Authentication RCE in Oracle ...</a></li>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/ CVE - 2026 - 127507 : CVE - 2026 - 127507 Oracle 24 Shell ...</a></li>

</ul>
</details>

**Tags**: `#Oracle`, `#CVE-2026-127507`, `#database security`, `#unauthenticated RCE`, `#CVSS 9.8`

---

<a id="item-tech-news-3"></a>
### [Reported end of Anna&\#x27;s Archive draws preservation and alternative debate](https://annas-archive.gl/) ⭐️ 7.0/10

The item reports the end of Anna&\#x27;s Archive, a shadow library used to find books and academic documents, but supplies no article text explaining the cause, scope, or whether the service could return. For researchers and general readers who relied on it, the immediate change is the loss of that search and download route; the supplied material does not establish whether mirrored data or replacement services are official or complete. No technical details or confirmation beyond the item title and its Dec. 16, 2026 publication date are available in the source.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**「What the archive was」** Commenters describe Anna&\#x27;s Archive as a shadow library whose holdings overlapped heavily with Z-Library and Library Genesis, with at least part of the collection distributed through torrents. One commenter said they had downloaded Sci-Hub, Z-Library and LibGen material along with assorted Anna&\#x27;s Archive files onto a self-hosted server, while others pointed readers to Z-Library, LibGen and WeLib as remaining alternatives.

**「Impact」** Users and donors lose access with no recourse: the team says it has been locked out of its servers and cannot issue refunds, so contributions made toward continued operation are unrecoverable. With the site offline, volunteer-seeded torrent copies become the main preservation path, though community members in the thread warn that relatively few people host them — one commenter reports spending about €11,000 on second-hand server hardware to seed portions of the collection. Readers in the discussion pointed to Z-Library, Libgen, and WeLib as partial substitutes for the material they previously obtained from Anna&\#x27;s Archive.

**「Community discussion」** One commenter invoked David Graeber to argue that informal, sometimes illegal systems arise when official institutions underserve ordinary people, while another argued that Anna&\#x27;s Archive&\#x27;s torrents were too poorly categorized and too sparsely hosted to be a dependable backup. A commenter who said they spent about €11,000 on a second-hand server to seed the archive said copies still exist, and other users recommended Z-Library, Libgen, open-slum.org, and WeLib as alternatives.

<details><summary>References</summary>
<ul>
<li><a href="https://adigitalboom.com/news/annas-archive-shut-down/">Anna’s Archive Shut Down: What Happened, and No Refunds</a></li>
<li><a href="https://www.digitalmusicnews.com/2026/12/16/annas-archive-enforcement-action/">Digital Music NewsIndustry Nemesis Anna&#x27;s Archive Faces ...</a></li>
<li><a href="https://torrentfreak.com/annas-archive-shuts-down-following-apparent-enforcement-action/">Anna&#x27;s Archive Shuts Down Following Apparent Enforcement ...</a></li>

</ul>
</details>

**Tags**: `#digital preservation`, `#shadow libraries`, `#open access`, `#copyright`, `#Anna&\#x27;s Archive`

---

<a id="item-tech-news-4"></a>
### [Google announces Gemini Live 1 and Live Duplex 1 for voice agents](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announced Gemini Live 1 for production voice agents and Gemini Live Duplex 1 for real-time duplex interactions, with model IDs gemini-live-1 and gemini-live-duplex-1. Gemini Live 1 is available in Google AI Studio and the Gemini API, while Duplex can be tried in AI Studio or built over WebRTC and WebSocket through the Live Interactions API. Duplex adds asynchronous tool calling and Google Search grounding. The supplied material is an announcement plus early user impressions, not an independent technical evaluation.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Google&\#x27;s Gemini Live API already provided low-latency, bidirectional voice and video interactions, according to reference documentation dated Dec. 1, 2026. The new release adds model options on that API: Gemini Live 1 for production voice agents and Gemini Live Duplex 1 as the full-duplex audio-visual model on the Live Interactions API.

**「Impact」** Developers can target gemini-live-1 to upgrade production voice agents, while duplex applications must use WebRTC or WebSocket and can combine asynchronous tool calls with Google Search grounding; that makes transport and tool-call handling part of the integration work.

**「Community discussion」** One commenter reported that after a couple of minutes in the AI Studio duplex demo, the audio lagged behind the on-screen transcript and suspected a UI problem. Another estimated duplex costs about $6 per hour in practice and argued sub-$1-per-hour pricing is needed for most practical use cases, while saying Live 1 appears priced like Gemini 4 Live but with caching that could lower actual cost.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/live-api">Gemini Live API reference | Gemini Enterprise Agent Platform ...</a></li>

</ul>
</details>

**Tags**: `#Gemini Live`, `#real-time voice AI`, `#developer APIs`, `#WebRTC/WebSocket`, `#Google AI`

---

<a id="item-tech-news-5"></a>
### [Redis confirms 8.4 MB of backups taken from 26 customer databases](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis confirmed a security incident in which 8.4 MB of backups from 26 customer databases were taken. The supplied material does not detail how the backups were accessed, when the incident occurred, or which customers were affected.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Background」** Redis is an in-memory data store widely used for caching, session storage, and as a primary database, and hosted Redis services typically provide downloadable backups for recovery purposes. Because those backups contain customer data, the storage holding them and the credentials that authorize exporting them form part of the attack surface for a managed service provider.

**「Impact」** Customers among the 26 whose database backups were exfiltrated should treat any credentials, connection strings, or configuration held inside those backups as exposed — the 8.4 MB total bounds the volume taken, not the sensitivity of its contents. Reported coverage traces the intrusion to hijacked GitHub accounts belonging to two Redis engineers, so teams that let Redis tooling or CI pipelines reach production backups should audit what those tokens can read and revoke anything tied to the compromised development systems.

**「Community discussion」** Commenters focused on whether access tokens should be scoped by data volume as well as read and write permissions, with one arguing that a temporary token should not be able to download all history when only a small subset is needed. Another commenter praised the clarity of Redis&\#x27;s disclosure and contrasted it with other vendors.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>

</ul>
</details>

**Tags**: `#Redis`, `#security breach`, `#data exfiltration`, `#access control`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Fast.ai essay argues AI can undermine problem-finding research](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

Fast.ai has published an essay arguing that AI can undermine decades of research on effective problem solving, especially research on identifying and framing a problem before solving it. The piece is opinion and analysis rather than a technical result; the surrounding discussion frames the issue as a choice between automating problem finding and collaborating on it. The argument is directed at practitioners and educators who use AI in design and research workflows, where faster answer generation can displace the slower work of problem selection.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**「Context」** The essay is based on an invited keynote given at the NeurIPS Education Track 2026 and is the first of a two-part series, with the second part addressing research on human happiness. Its premise is a long-standing finding across fields including art, molecular biology, and industrial design: the hard part of problem solving is framing the right problem, whereas most AI models are built to accept a well-specified problem with clear constraints and return a solution.

**「Impact」** The practical consequence for designers, researchers, and educators is to make problem framing an explicit human step in AI-assisted work; otherwise the speed of generating options can bypass the exploratory stage that the research treats as important.

**「Community discussion」** Commenters focused on how to frame the human role: iainmerrick argued that AI is a strong tool for problem finding when the human still does the work of choosing the problem. gavmor argued the title is backwards, because the essay&\#x27;s actual claim is that AI neglects, rather than erodes, decades of problem-solving research.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving</a></li>
<li><a href="https://daily.rclabs.in/i/ai-undermines-decades-of-research-on-effective-problem-solving-d1d50c">AI Undermines Decades of Research on Effective Problem Solving</a></li>

</ul>
</details>

**Tags**: `#AI`, `#problem solving`, `#human-AI collaboration`, `#education`, `#design research`

---

<a id="item-tech-news-7"></a>
### [Google announces Gemini Titanium, a gated cyber-defense model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google announced Gemini Titanium, a Gemini model positioned around frontier cyber defense rather than general-purpose use. The supplied material contains no model card, benchmark results, parameter counts, release date, or pricing, so the specific defensive capabilities and any performance claims remain unverified. Access appears to be restricted: the Hacker News discussion describes application and vetting requirements for cyber-focused models, though the announcement text itself was not available to confirm the exact conditions or eligibility criteria.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Background」** Gemini Titanium is Google&\#x27;s frontier cybersecurity model aimed at vulnerability discovery, patching, and red teaming. Rather than open access, Google is distributing it to a small set of vetted cyber-defense partners through a new Fairwind Beacon tier; Wiz says Titanium will reach Google&\#x27;s CodeMender tool in coming weeks and already powers a swarm capability in Red Agent Penetration Testing for launch partners.

**「Gated access limits adoption」** Google is making Gemini Titanium available only to select cybersecurity partners and critical-infrastructure customers, so smaller security teams and independent developers cannot adopt it directly. Those organizations will need to rely on general-purpose models or work through an approved partner to use its vulnerability-discovery and patching capabilities.

**「Community discussion」** Commenters questioned why reverse engineering would be treated as more dangerous than penetration testing, arguing that quickly decoding malicious scripts and executables is a core defensive task that models already perform well. Others said gated access to security-focused models mainly suits large, established organizations, leaving individual developers and small startups unsure whether an audit with a general-purpose model is an adequate substitute.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>
<li><a href="https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz">Gemini Titanium : Frontier AI for Penetration Testing | Wiz Blog</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.unite.ai/google-restricts-gemini-titanium-access-to-vetted-cyber-defenders/">Google Restricts Gemini Titanium Access to Vetted Cyber ...</a></li>

</ul>
</details>

**Tags**: `#Gemini`, `#AI security`, `#cybersecurity`, `#Google`, `#model access`

---

<a id="item-tech-news-8"></a>
### [Allstate reports near-continuous AI-driven attacks and customer remedies](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate&\#x27;s service update says the insurer has faced almost continuous attacks by AI tools and addresses customer remediation. A passage quoted by a commenter says Allstate reversed late fees and reinstated policies that had expired so customers would not be financially harmed or left unprotected, and that it will remediate further losses caused by the attack. The update provides little technical detail—no attack volume, vectors, or affected systems are disclosed—so the incident&\#x27;s scope remains unclear.

hackernews · deroe · Dec 16, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50921788)

**「Context」** Allstate&\#x27;s item is a service-status update rather than a technical incident report, so it does not specify the attack vector, traffic volume, duration, or which systems were affected. The title&\#x27;s “AI tools” framing also leaves open whether the automation was operating autonomously or under human direction, a distinction the update does not resolve.

**「Customer remediation」** Allstate&\#x27;s update, as quoted in the discussion, says the company reversed late fees and reinstated policies that expired so customers would not be left financially harmed or unprotected, and that it will remediate further losses for customers affected by the attack. Affected policyholders should check whether their coverage lapsed or fees were charged and pursue remediation through the stated process.

**「Community discussion」** Commenters largely agreed that persistent bot attacks are routine across large and small companies, with one praising Allstate for disclosing the problem more openly than peers. A commenter describing security work said bots are increasingly bypassing Cloudflare&\#x27;s enterprise edge defenses and predicted growth in runtime AI defense, while another argued that continuous automated scanning of public IP addresses long predates current AI tools.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50921788">Allstate has been attacked almost continuously by AI ... | Hacker News</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#automated attacks`, `#enterprise systems`, `#bot traffic`

---

<a id="item-tech-news-9"></a>
### [Paper Proposes Decoupling the Unix Dynamic Linker from libc](https://arxiv.org/abs/2612.23815) ⭐️ 7.0/10

A new arXiv preprint proposes separating the Unix dynamic linker from the C library so the loader can be developed and replaced independently of libc. The work is research-stage rather than a shipped implementation, and the available summary reports no benchmarks, supported platforms, or release timeline. It frames the potential payoff as more portable executables and better binary compatibility for systems programmers and OS maintainers.

hackernews · mfrw · Dec 16, 14:01 · [Discussion](https://news.ycombinator.com/item?id=50919789)

**「Background」** On Unix-like systems the dynamic linker is not a standalone component: it builds a process&\#x27;s memory image before the program runs by mapping shared libraries, resolving symbols and applying relocations, and it is tightly coupled to the C library. Because of that coupling, a program that wants to use a loader of its own must also ship its own libc in place of the system&\#x27;s, a cost the paper&\#x27;s abstract treats as prohibitive. Decoupling the two is the prerequisite the paper addresses before any claim about portable executables or cross-implementation binary compatibility can be evaluated.

**「Impact」** For toolchain and distribution maintainers, the key test is whether a standalone loader can preserve existing ABI behavior across libc implementations; the item provides no implementation or compatibility results, so that remains unproven.

**「Community Discussion」** Commenters argued that the paper should acknowledge Windows NTDLL as prior art, saying the Win32/Native API split is directly analogous. Others focused on loader experimentation and performance, suggesting indexed symbol lookup and noting that a custom loader could be tested without forking an entire libc.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.23815">Decoupling the Unix Dynamic Linker from the C Library</a></li>
<li><a href="https://www.emergentmind.com/papers/2612.23815">Decoupling Unix Dynamic Linker from C Library</a></li>

</ul>
</details>

**Tags**: `#dynamic linking`, `#Unix`, `#C library`, `#systems programming`, `#binary compatibility`

---

<a id="item-tech-news-10"></a>
### [Real-time volumetric clouds rendered in the browser with WebGL 2](https://cloud-lab-lovis.vercel.app/) ⭐️ 7.0/10

A browser-based demo renders volumetric clouds in real time using WebGL 2, with source code linked in the discussion. The item provides no performance figures, supported browser versions, or implementation details beyond the WebGL 2 basis. It is presented as a rendering demo, not a validated cloud-physics simulation.

hackernews · Ericuka · Dec 16, 10:14 · [Discussion](https://news.ycombinator.com/item?id=50917360)

**「Background」** WebGL 2 is the browser API for GPU-accelerated 3D rendering from JavaScript, which lets a scene like this run client-side without a native install. The project&\#x27;s repository describes it as “Volumetric clouds in WebGL 2,” with seeded formations, animated airflow and a real-time lighting pipeline, so the published source is the concrete artifact behind the demo.

**「Impact」** Browser graphics developers can inspect the linked source to study a WebGL 2 volumetric-cloud rendering approach, but the absence of performance measurements and compatibility details means it should not be treated as a production-ready library.

**「Community discussion」** A paraglider pilot argued that the model lacks the physics of real cumulus clouds—thermals, dew-point condensation, downwind decay, and vortices—and called it &\#x27;Good bones&\#x27; that needs simulation. Other commenters praised the rendering and asked whether the clouds are fully dynamic and whether they use a Perlin-Worley noise setup, requesting a technical breakdown.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/lovisdotio/cloud-lab">GitHub - lovisdotio / cloud - lab : Volumetric clouds in WebGL ...</a></li>

</ul>
</details>

**Tags**: `#WebGL`, `#real-time rendering`, `#volumetric clouds`, `#computer graphics`, `#open source`

---

<a id="item-tech-news-11"></a>
### [Google releases Gemini Decision 2 and Lyria 4, report says](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2) ⭐️ 7.0/10

According to a brief Telegram report, Google released Gemini Decision 2, a model for multimodal and long-context judgment, and Lyria 4, a music-generation model with timeline-level controls. The report says Gemini Decision 2 raised its score on the Artificial Analysis decision index from 66 to 79, cut end-to-end API latency to 120–170 ms, and lets one request evaluate hundreds of questions against the same material with shared input billed once at $0.10 per million input tokens and free output. Lyria 4 is said to plan tempo, instrumentation, and lyrics along a timeline, generate 45-second to 5-minute songs at 48 kHz, and support conversational edits such as rewriting a lyric line, replacing one instrument, re-arranging accompaniment while keeping vocals, or extending a 15-second hum into a full song. The report did not provide independent verification, model IDs, or rollout details.

telegram · zaihuapd · Dec 16, 05:08

**「Background」** Gemini Decision 2 is the successor to Gemini Decision 1, which Horizon&\#x27;s November 12 and 13 digests reported as Google&\#x27;s first decision model and API for closed-ended tasks. That earlier release supported native multimodal input, up to 1,000 questions per request, and pricing of $0.10 per million input tokens with free decision output, establishing the product line that Decision 2 upgrades.

**「Impact」** For developers who batch-evaluate documents, the reported shared-input billing could lower the effective cost per question, but teams should confirm the terms in Google’s API documentation before budgeting because the brief report gives no model identifier or availability details.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/">2026-11-12 — Google Announces Gemini Decision 1 API</a></li>
<li><a href="http://weixin.sogou.com/weixin?type=2&amp;query=%E6%96%B0%E6%99%BA%E5%85%83+%E8%B0%B7%E6%AD%8C%E5%8F%91%E5%B8%83%E9%A6%96%E4%B8%AA%E5%86%B3%E7%AD%96%E6%A8%A1%E5%9E%8B%EF%BC%81%E8%BE%93%E5%87%BA%E5%85%A8%E5%85%8D%E8%B4%B9%EF%BC%8C%E7%99%BE%E4%B8%87Token%E4%BD%8E%E8%87%B30.1%E7%BE%8E%E5%85%83">2026-11-13 — Google Launches Gemini Decision 1: Free Output, $0.10 per Million Input Tokens</a></li>

</ul>
</details>

**Tags**: `#Google`, `#Gemini Decision 2`, `#Lyria 4`, `#multimodal AI`, `#music generation`

---

<a id="item-tech-news-12"></a>
### [OpenAI&\#x27;s Jalapeño chip claimed at 17x Nvidia Vera Rubin per-watt](https://x.com/SemiAnalysis_/status/2132922319513239687) ⭐️ 7.0/10

A SemiAnalysis social post, relayed by a Telegram aggregator, claims OpenAI submitted its first in-house chip, Jalapeño, to an &quot;AgentX&quot; benchmark and reached about 17 times the per-watt throughput of Nvidia&\#x27;s Vera Rubin NVL72. The cited figures are roughly 22.1 million tok/s per megawatt for Jalapeño versus 1.29 million for Vera Rubin NVL72, at P90 end-to-end latencies of 4.36 and 4.39 seconds respectively, using Meta&\#x27;s Muse Spark Open 816B model. No primary benchmark report, methodology, test configuration, or independent confirmation accompanies the claim, which is attributed to a single SemiAnalysis post rather than an OpenAI or Nvidia disclosure. The result should therefore be treated as an unverified vendor-adjacent assertion rather than a measured, reproducible outcome.

telegram · zaihuapd · Dec 16, 07:26

**「Background」** SemiAnalysis reported in August that OpenAI had spent years developing Jalapeño, announced the inference chip at Hot Chips, and allowed the firm to inspect and benchmark it with its InferenceX suite. AgentX, the benchmark cited in the current claim, is a SemiAnalysis benchmark for AI systems.

**「Procurement caveat」** For teams sizing AI datacenters by tokens per megawatt, the reported 22.1M vs 1.29M tok/s per MW would materially change power-per-throughput planning, but the figure is scoped to one 816B open model at a fixed ~4.4s P90 latency and comes with no published methodology, so it is not yet usable to justify accelerator purchases or power contracts. The comparison is also asymmetrical: NVIDIA&\#x27;s own efficiency figures for Vera Rubin NVL72 — up to 30x throughput per MW and 45x lower token cost versus the prior generation, per its blog — are vendor claims as well, leaving both sides of the benchmark resting on different, undisclosed baselines.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/articles/openai-jalapeno-ai-chip-beats-040011649.html">OpenAI’s Jalapeno AI Chip Beats Nvidia’s Vera Rubins By 17X ...</a></li>
<li><a href="https://newsletter.semianalysis.com/p/openai-jalapeno-better-than-nvidia">OpenAI Jalapeño: Better Than Nvidia Blackwell</a></li>
<li><a href="https://blogs.nvidia.com/blog/vera-rubin-nvl72-efficiency-ai-agents/">NVIDIA Vera Rubin NVL 72 Sets a New Efficiency ... | NVIDIA Blog</a></li>
<li><a href="https://techbeat.co/story/nvidia-vera-rubin-nvl72-claims-30x-more-agentic-ai-throughput-per-megawatt">NVIDIA Vera Rubin NVL 72 Claims 30x More Agentic AI Throughput ...</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#OpenAI`, `#custom silicon`, `#Nvidia`, `#energy efficiency`

---

<a id="item-tech-news-13"></a>
### [Four US states sue AI firms over safety oversight](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico and New Hampshire filed suit Wednesday in Rhode Island federal court against Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot and Zhipu, according to CNBC. The states seek court-ordered independent safety oversight, a finding that companies are liable for harms caused by their models, and whistleblower protections. They also requested a preliminary injunction barring the US companies from training or releasing frontier models until they prove their systems are safe enough.

telegram · zaihuapd · Dec 16, 15:33

**「From voluntary pledges to court-ordered oversight」** Horizon&\#x27;s October 1 digest reported that President Trump signed a one-page AI safety agreement with the leaders of Google, Anthropic, Meta, OpenAI, xAI and Nvidia that committed them to independent external audits, board-level oversight committees and monitoring of cyber and biological risks, but was described as having only &quot;moral binding force.&quot; State attorneys general had already turned to litigation: Horizon&\#x27;s November 28 digest reported a suit by state AGs against SpaceX over xAI&\#x27;s Grok allegedly generating child sexual abuse material and non-consensual intimate images. The new four-state complaint escalates that litigation path by asking a federal court to impose independent safety supervision and to pause frontier model training or release until safety is demonstrated, rather than relying on the companies&\#x27; voluntary commitments.

**「Impact」** If granted, the requested injunction would pause frontier-model training and releases at Anthropic, OpenAI, Meta, SpaceX and Alphabet, creating a direct operational and compliance risk for those companies and their users. The injunction request targets the US companies, while all named defendants would face the oversight and liability claims.

<details><summary>References</summary>
<ul>
<li><a href="https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform">2026-11-28 — States sue SpaceX to stop Grok from generating child sex images, revenge porn</a></li>
<li><a href="https://www.zaobao.com.sg/news/world/story20260930-9758185">2026-10-01 — Trump signs non-binding AI safety deal with six tech companies</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI safety`, `#lawsuits`, `#frontier models`, `#tech policy`

---

<a id="item-tech-news-14"></a>
### [Own Your Phone Initiative Pitches Post-Sale Device Control](https://www.ownyourphone.org/) ⭐️ 6.0/10

The Own Your Phone Initiative has launched as an advocacy campaign arguing that phone buyers should retain control over their devices after purchase and should be protected from discriminatory treatment by apps and services. According to the analysis and commenters, its two stated principles are &quot;power symmetry&quot; — the end user should have equal or greater control over code execution post-sale than the manufacturer, never less — and non-discrimination, meaning the choice to exercise that control should not be penalized by app or service providers. The supplied material contains no specific policy proposals, technical mechanisms, timelines, or governance details, so the campaign&\#x27;s concrete demands remain unspecified.

hackernews · todsacerdoti · Dec 16, 19:58 · [Discussion](https://news.ycombinator.com/item?id=50925154)

**「Background」** Horizon&\#x27;s November 6 digest reported that Motorola announced the Signature 27 with GrapheneOS support at a $1,599 starting MSRP, aimed at privacy-focused Android users; the archived report did not confirm shipping dates or independently verify hardware trust. The Own Your Phone Initiative addresses a broader ownership question—post-sale control over devices and protection from discriminatory app or service behavior—rather than a specific handset launch.

**「Impact」** For now the initiative&\#x27;s practical footprint is a statement of principles rather than an enforceable standard: one commenter reported that submitting an email address to register returned &quot;Something went wrong. Please try again later,&quot; indicating the sign-up path was not working at the time of discussion.

**「Community Discussion」** Commenters were broadly supportive, with one framing the initiative as a counterweight to companies limiting experimentation built on LLMs and another describing a hope for on-device ML models that filter advertising. A separate commenter noted that the site&\#x27;s &quot;Analytics&quot; link leads to a public, self-hosted Rybbit dashboard showing user statistics rather than a cookie-settings page.

<details><summary>References</summary>
<ul>
<li><a href="https://motorolanews.com/motorola-signature-27-2/">2026-11-06 — Motorola Signature 27 Announced With GrapheneOS Support</a></li>

</ul>
</details>

**Tags**: `#device ownership`, `#mobile platforms`, `#software freedom`, `#tech policy`

---

<a id="item-tech-news-15"></a>
### [Apple and Micron plan U.S. LPDDR5X modem memory production for 2028](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) ⭐️ 6.0/10

Apple and Micron plan to produce LPDDR5X memory for cellular modems in the United States, with production expected to begin in 2028. The companies described the effort as the first U.S. production of LPDDR5X for cellular modems. The announcement is a corporate press release with limited technical detail and does not specify volumes, pricing, or which Apple devices will use the memory.

hackernews · frizlab · Dec 16, 14:29 · [Discussion](https://news.ycombinator.com/item?id=50920167)

**「Context: LPDDR5X and Micron&\#x27;s manufacturing footprint」** LPDDR5X is a low-power DRAM standard aimed at mobile and other power-constrained devices, so producing it in the United States means adding DRAM fabrication capacity rather than logic capacity. Micron&\#x27;s memory manufacturing has been concentrated in Asia; Horizon&\#x27;s November 6 digest reported that the company had paused construction of its $4.5 billion Taoyuan, Taiwan, plant after a labor dispute, while saying its existing Taiwan operations remained normal.

**「Impact」** The commitment would give Apple a domestic source for one component—modem memory—starting in 2028, but it does not cover the main processors or other memory in its devices, so near-term supply-chain effects are years away.

**「Community Discussion」** Commenters welcomed more domestic memory manufacturing but challenged Apple&\#x27;s &quot;end-to-end silicon supply chain&quot; framing, noting that the announcement covers only modem memory and that 2028 may be late enough for Apple to have moved to LPDDR6. Others described the timeline as slow but argued that domestic chip production is becoming a national-security priority.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-05/micron-pauses-work-on-4-5-billion-taiwan-plant-after-labor-spat">2026-11-06 — Micron Pauses $4.5 Billion Taoyuan Chip Plant After Labor Dispute</a></li>

</ul>
</details>

**Tags**: `#semiconductor manufacturing`, `#supply chain`, `#Apple`, `#Micron`, `#LPDDR5X`

---

<a id="item-tech-news-16"></a>
### [Opensky: open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) ⭐️ 6.0/10

Opensky has been published on GitHub as an open-source alternative to OpenAI Skydive, and its Hacker News submission drew 420 points and 108 comments. The supplied material does not include repository documentation or source content, so the project&\#x27;s feature set, license, model support, and measured performance are not established here. Commenters describe it as relevant to local speech recognition and local inference, while questioning whether its demo and latency claims are representative.

hackernews · alfanick · Dec 16, 15:19 · [Discussion](https://news.ycombinator.com/item?id=50920909)

**「What Skydive is」** Skydive is OpenAI&\#x27;s computer-use interface that lets ChatGPT see and operate a Mac in real time, taking typed or spoken instructions while the user watches and guides it; OpenAI claims it can complete desktop tasks in a fraction of the time a human would take. Horizon&\#x27;s December 15 digest reported that OpenAI&\#x27;s Skydive page was at that point a demo video of hands-free, voice-driven computer use, with no technical specification, supported platforms, availability date, or pricing disclosed, leaving open whether it was a shipped capability or a preview. OpenSky positions itself as an open-source alternative to that product.

**「Impact」** For users who want speech recognition without giving a hosted provider access to device data, Opensky offers a project to evaluate for local inference; the available evidence is early-stage and does not show that it matches Skydive&\#x27;s capabilities or that its latency holds outside the demo.

**「Community discussion」** Commenters were impressed by 356 commits in roughly two days from multiple contributors, but skeptical of the demo: one said the documentation cites 73 seconds while the video runs 33 seconds and uses later AI voice dubbing, and another argued that millisecond transcription latency does not remove the sequential steps needed to compete with models that consume audio and video streams directly. Others valued the prospect of local inference to avoid giving a hosted provider access to device data.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use">OpenAI claims ChatGPT will use your computer faster... | The Verge</a></li>
<li><a href="https://openai.com/index/meet-skydive/">2026-12-15 — OpenAI&#x27;s Skydive demo shows hands-free, voice-driven computer use</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#OpenAI alternatives`, `#speech recognition`, `#local inference`, `#AI tooling`

---

<a id="item-tech-news-17"></a>
### [Datasette 1.0a49 adds column extraction and API explorer](https://simonwillison.net/2026/Dec/16/datasette/) ⭐️ 6.0/10

Datasette 1.0a49, an alpha release, adds column extraction: users can select one or more columns in a table and extract them into another table, linked by a foreign key. The release also introduces an API explorer at latest.datasette.io/-/api and changes permission-check tracking for users with the permissions-debug permission. Datasette records the 200 most recent permission checks and marks checks as &quot;used&quot; when they gate a real action such as updating or deleting a row; plugins can act on those used checks through the new request\_permission\_checks\(\) hook.

rss · Simon Willison · Dec 16, 05:30

**「Preceding alpha releases」** Datasette&\#x27;s 1.0 alpha line has been shipping in rapid increments: Horizon&\#x27;s December 10 digest covered 1.0a48, which added foreign-key filter autocomplete, a redesigned restricted-API-token UI, and creation of trusted stored queries through the web UI. Horizon&\#x27;s December 15 digest then reported that column extraction existed only as a demonstrated, unreleased feature \(pull request 3225\) layered over sqlite-utils&\#x27; extract mechanism, not yet in any alpha. This release is where that work becomes part of a published alpha, alongside a new API explorer and reworked permission-check tracking.

**「Impact」** The used-check marker gives permissions-debug users a way to distinguish checks that gated a real action from incidental UI checks, while plugin authors can use request\_permission\_checks\(\) to take custom actions against the checks used during a request.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/9/datasette/">2026-12-10 — Datasette 1.0a48 adds filter autocomplete, token UI, trusted queries</a></li>
<li><a href="https://simonwillison.net/2026/Dec/14/refactoring-tables/">2026-12-15 — Datasette demo shows unreleased extract-columns UI for table refactoring</a></li>

</ul>
</details>

**Tags**: `#Datasette`, `#open source`, `#release notes`, `#API tooling`, `#permissions`

---

<a id="item-tech-news-18"></a>
### [Xenomai explainer covers Cobalt kernel and interrupt pipeline](https://lwn.net/Articles/1114418/) ⭐️ 6.0/10

The Sigma Star blog has published an article by Richard Weinberger introducing Xenomai, the dual-kernel realtime system for Linux. As summarized by LWN, the piece explains that Xenomai does not turn Linux into a realtime kernel but instead places its own realtime kernel, Cobalt, inside Linux so the two run side by side on the same hardware. An interrupt pipeline decides which kernel handles a given interrupt first, and Weinberger describes that mechanism as what makes realtime happen on a Xenomai system, while applications still feel as though they are programming for ordinary Linux. The material is presented as a conceptual introduction rather than an announcement of a new release or measured results.

rss · LWN.net · Dec 16, 15:07

**「Background」** Xenomai takes a dual-kernel approach to realtime rather than turning Linux itself into a realtime kernel: it embeds its own small realtime kernel, Cobalt, inside the Linux kernel so the two run side by side, while applications still program as if for Linux. Because both kernels share the same hardware, an interrupt pipeline arbitrates which one handles a given interrupt first — the mechanism the article identifies as what makes realtime behavior possible on a Xenomai system.

**「Impact」** For developers weighing realtime approaches, the article describes an option in which existing Linux-facing application code can in principle remain largely unchanged while realtime handling is delegated to Cobalt. Because the post is explanatory, it offers no latency figures, version guidance, or hardware support details, so it cannot on its own support a platform decision.

**Tags**: `#Xenomai`, `#realtime Linux`, `#embedded systems`, `#kernel`, `#interrupt pipeline`

---

<a id="item-tech-news-19"></a>
### [Anthropic reports 43,000 internal Claude agents, about 8x staff](https://www.anthropic.com/institute/scaling-agents) ⭐️ 6.0/10

Anthropic said its most-used internal agent platform had about 43,000 Claude agents running concurrently as of October 2026, against roughly 5,300 employees, and that about three-quarters of those agents worked in groups of at least 10. The company reported that the share of complex, open-ended work its internal agents handled successfully rose from 5% in March to 41% in October, and that in a simulated AI R&amp;D test a 20-agent team matched a 5-agent team&\#x27;s model-training speedup in about half the time. These are Anthropic&\#x27;s own figures, relayed in a secondary Telegram summary, and have not been independently verified.

telegram · zaihuapd · Dec 16, 03:55

**「Earlier Anthropic multi-agent claims」** Horizon&\#x27;s November 10 digest reported Anthropic claiming that 1,000 Fable 5.2 agents fully formalized Fermat&\#x27;s Last Theorem in 30 hours with minimal human intervention, compared with 11 days for an earlier research version that used a purpose-built harness and guidance from a human researcher. The new report moves from that single research demonstration to an internal platform running tens of thousands of agents.

**「Scaling caveat for multi-agent deployments」** For organizations weighing multi-agent deployments, Anthropic&\#x27;s report is an internal vendor benchmark rather than an independently verified product result: the 43,000-agent count and the 5% to 41% task-success gain come from its own platform. The accompanying analysis also notes diminishing returns as agent teams grow, so teams should test whether added agents improve their own workflows rather than treating agent count as a proxy for capability.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-fable-and-mythos-5-2">2026-11-10 — Anthropic announces Claude Fable 5.2 and Mythos 5.2; 1,000 agents formalize FLT in 30 hours</a></li>
<li><a href="https://cellcog.ai/blog/anthropic-agent-teams-scaling/">Anthropic Has 43 , 000 Agents for 5 , 300 Employees | CellCog</a></li>
<li><a href="https://www.anthropic.com/institute/scaling-agents">Evidence from scaling agents at Anthropic \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI agents`, `#multi-agent systems`, `#enterprise AI`, `#AI R&amp;D automation`

---

<a id="item-tech-news-20"></a>
### [ByteDance unveils Seedance 2.6 video model, teases 3.0](https://mp.weixin.qq.com/s/KNI7nlQ8jEwN5Q1_qqXcXA) ⭐️ 6.0/10

ByteDance&\#x27;s Volcano Engine announced Seedance 2.6, a video-generation model offered in flagship and Flash versions, at its 2026 Force conference; an API is slated to launch soon. Volcano Engine calls it the most comprehensive and balanced SOTA video-generation model, but the announcement included no benchmarks, technical specifications, pricing, or release date, so the SOTA claim is vendor-reported and unverified. The company also said Seedance 3.0 is coming soon, without a date.

telegram · zaihuapd · Dec 16, 06:28

**「Background」** Horizon&\#x27;s October 24 digest reported that Volcano Engine had released Seedance 2.5 4K, billed as the series&\#x27; strongest version and aimed at big-screen use, with 10-bit color and a Draft mode for validating 480p storyboards before generating 4K; that model was limited to select enterprise customers and not publicly available. A Sina Finance report on the current launch describes Seedance 2.6 as part of a product matrix alongside 2.5, Flash high-frequency iteration, 4K delivery, and low-cost draft previews, indicating an incremental expansion of the lineup rather than a replacement.

**「Impact」** Developers and product teams using Volcano Engine&\#x27;s APIs are slated to get two Seedance 2.6 tiers once access opens, but with no launch date, price, or published benchmark, they cannot yet evaluate it against existing video-generation models.

<details><summary>References</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/yUa8oh-IWfl5lDQzGSKWeg">2026-10-24 — 字节发布 Seedance 2.5 4K 模型，面向大荧幕</a></li>
<li><a href="https://cj.sina.com.cn/articles/view/1618051664/m6071825003301t8i8">火山引擎大会发布豆包Seedance 2.6视频生成模型_新浪财经</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#video generation`, `#ByteDance`, `#model release`, `#Volcano Engine`

---

<a id="item-tech-news-21"></a>
### [OpenAI report: frontier firms use 8.1x more output tokens per user](https://openai.com/signals/enterprise-data/) ⭐️ 6.0/10

OpenAI&\#x27;s Enterprise Signals report says frontier enterprises generated 8.1 times as many output tokens per active user as typical enterprises in November, up from a 4.9x gap in May. The vendor-reported figures also show agent products rising to 76% of enterprise output tokens from 38% over the same period. OpenAI reports that 15% of frontier-enterprise users frequently use browser or computer tools, versus 2% at typical enterprises, while frequent use of each of four agent capabilities remains below half even at frontier firms.

telegram · zaihuapd · Dec 16, 12:35

**「Background」** OpenAI&\#x27;s Enterprise Signals report measures usage of the company&\#x27;s own enterprise products, so the 8.1x figure is a vendor-reported usage-intensity metric rather than an independent market survey. Secondary summaries describe &quot;frontier&quot; enterprises as the top decile of ChatGPT Enterprise accounts by output tokens per active user.

**「Impact」** For enterprise buyers, the report&\#x27;s usage gap means per-seat token budgets and monitoring may understate consumption at frontier firms, where output-token use per active user is 8.1 times the typical level.

<details><summary>References</summary>
<ul>
<li>Prasenjit Sarkar on X: &quot;76 percent. That&#x27;s the share of enterprise AI ...</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#enterprise AI adoption`, `#AI agents`, `#token usage`, `#industry report`

---

<a id="item-tech-news-22"></a>
### [Xiaomi team&\#x27;s low-voltage GaN 6G power amplifier paper accepted at IEDM 2026](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 6.0/10

Xiaomi&\#x27;s handset RF team, working with Suzhou Nengxun High-Energy Semiconductor and the Hong Kong University of Science and Technology, said its paper was accepted for the 72nd International Electron Devices Meeting \(IEDM 2026\), its second consecutive year at the conference. The paper reports a low-voltage gallium nitride \(GaN\) RF power amplifier covering the 6.425–7.125 GHz U6G candidate band for 5G-Advanced and future 6G. Under a 10 V supply and continuous-wave testing, it achieved 57% power-added efficiency and 39 dBm saturated output power. These are reported paper results, not a commercial handset product; no packaging, integration, or deployment details were disclosed.

telegram · zaihuapd · Dec 16, 13:37

**「Background」** GaN RF power amplifiers can deliver high output power and efficiency, but conventional GaN devices typically require supply voltages well above what a handset can provide, limiting their use in phones. Xiaomi&\#x27;s paper targets the 6.425–7.125 GHz U6G candidate band for 5G-Advanced and future 6G. IEDM is a peer-reviewed semiconductor device conference, and Xiaomi says this is its second consecutive paper there after a first appearance last year.

**「Impact」** The 10 V supply targets the voltage mismatch that has made conventional GaN power amplifiers difficult to adapt to phone power supplies, making this a step toward U6G handset front-ends that do not require a dedicated high-voltage rail. The disclosure does not establish whether the amplifier can be integrated with handset transceivers or meet production reliability and cost constraints.

**Tags**: `#6G`, `#GaN 射频功放`, `#IEDM`, `#半导体`, `#小米`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache v0.6.0rc2: KV-Cache Serving Performance and Compatibility Update](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2) ⭐️ 8.0/10

LMCache v0.6.0rc2 is a release candidate focused on LLM KV-cache serving. It adds GDS/NVMe transfer overlap, CUDA IPC and vLLM/SGLang compatibility fixes, eviction-policy corrections, and opt-in bounded sliding-window replay for DeepSeek-V4, alongside Rust-core and backend groundwork.

github · travisVux · Dec 16, 16:48

**「Problem Solved」** Reusing KV cache across LLM serving paths is often limited by data-movement overhead and framework integration gaps. This release overlaps aligned GDS transfers in the NVMe DMA context, releases the GIL while preopening CUDA IPC mappings, ships import paths needed by vLLM’s in-tree connector, fixes eviction and unfull-chunk handling, and adds opt-in bounded SWA replay for DeepSeek-V4.

**「Background &amp; Impact」** LMCache positions itself as a KV cache management layer for LLM inference — turning cached KV tensors into memory that can be stored, compressed, searched and reused across a serving cluster \(tool-1-1, tool-1-3\). Its vLLM integration lets the engine look up and inject cached KV chunks for repeated input content, which is why the client change here to ship the older import paths that vLLM&\#x27;s in-tree connector expects matters: the connector is a moving upstream target and LMCache has to stay import-compatible with it.

Two optimization threads in this rc track wider hardware and model trends. The GDS work sits on GPUDirect Storage, whose direct DMA path between GPU memory and NVMe storage avoids a bounce buffer in CPU memory \(tool-2-1, tool-2-3\); overlapping aligned GDS transfers inside the NVMe DMA context is an attempt to hide that transfer time rather than eliminate it. The opt-in bounded SWA replay targets DeepSeek-V4, whose hybrid attention keeps a sliding-window branch of recently uncompressed KV entries \(tool-3-2\); bounded replay re-runs only a small trailing window and truncates there, which the model&\#x27;s authors describe as a negligible but not bit-exact quality trade \(tool-3-1, tool-3-3\).

As a release candidate, the rest of the changelog reads as incremental hardening — refactors, bugfixes, test relocations, and an early Rust core bootstrap — rather than an architectural shift. The practical impact lands on teams already running LMCache in front of vLLM or SGLang, where KV residency and transfer latency, not raw FLOPs, dominate serving cost.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://www.cloudspress.com/what-is-lmcache-and-how-does-it-fit-into-an-llm-inference-stack/">What Is LMCache ? KV Cache Reuse in an LLM Inference Stack</a></li>
<li><a href="https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html">Overview Guide — GPUDirect Storage Overview Guide</a></li>
<li><a href="https://developer.nvidia.com/gpudirect">GPUDirect | NVIDIA Developer</a></li>
<li><a href="https://www.clawpit.io/clawpit/1257/deepseek-v4-1-flash-runs-5-3x-faster-vllm-after-three-weeks">DeepSeek - V 4 .1-Flash runs 5.3x faster on vLLM after three... — Clawpit</a></li>
<li><a href="https://jianyuh.github.io/llm/2026/04/26/DeepSeek-V4-Arch-Train.html">DeepSeek - V 4 Architecture &amp; Training: Hybrid Attention , Muon...</a></li>
<li><a href="https://xenospectrum.com/en/deepseek-v8-sandbox-claim-exploitbench-analysis/">DeepSeek Chrome Exploit Claim Lacks Evidence... | XenoSpectrum</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#inference`, `#serving`, `#KV cache`, `#CUDA`, `#vLLM`, `#performance`, `#LMCache`, `#release candidate`

---

<a id="item-ai-projects-2"></a>
### [LMCache v0.6.0rc2-xpu: Intel XPU/SYCL Wheel](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2-xpu) ⭐️ 7.0/10

LMCache v0.6.0rc2-xpu is an Intel XPU/SYCL wheel for the v0.6.0rc2 release candidate, built against pinned torch-xpu and oneAPI, and intended for installation in upstream Intel vLLM XPU containers.

github · github-actions\[bot\] · Dec 16, 18:51

**「Problem Solved」** LMCache provides KV-cache infrastructure for LLM inference, but Intel XPU deployments need binaries matched to torch-xpu and oneAPI. This wheel packages that combination and binds to host oneAPI/SYCL libraries at runtime, reducing build-from-source and dependency-matching work inside Intel vLLM XPU containers.

**「Background and impact」** LMCache positions itself as KV-cache infrastructure for LLM inference, turning KV cache into reusable AI-native memory across a cluster \(tool-1-1\), and vLLM’s production stack uses it for remote KV-cache sharing \(tool-1-3\). This XPU wheel extends that layer to Intel GPU deployments: the source says it is built against a pinned torch-xpu + oneAPI toolchain, binds to host oneAPI/SYCL libraries at runtime, and is meant to be installed into an upstream Intel vLLM XPU container. That matters because PyTorch’s XPU backend reaches Intel GPUs through SYCL and oneAPI \(tool-2-1\), while vLLM documents a separate XPU installation path \(tool-2-3\). The release is therefore platform enablement and packaging for v0.6.0rc2, not a core KV-cache architecture or performance breakthrough.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/sharing-kv-cache.html">Sharing KV Cache Across Instances — production-stack</a></li>
<li><a href="https://deepwiki.com/pytorch/pytorch/3.4-xpu-backend-%28intel-gpu%29">XPU Backend ( Intel GPU) | pytorch/pytorch | DeepWiki</a></li>
<li><a href="https://docs.vllm.ai/en/v0.6.6/getting_started/xpu-installation.html">Installation with XPU — vLLM</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#inference`, `#KV cache`, `#Intel XPU`, `#SYCL`, `#vLLM`, `#release candidate`

---

<a id="item-ai-projects-3"></a>
### [LMCache v0.6.0rc2-rocm: Prebuilt ROCm 7.2 Wheel for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2-rocm) ⭐️ 7.0/10

LMCache v0.6.0rc2-rocm ships a ROCm 7.2 wheel of LMCache built for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\). It is ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\) and installs with a single \`pip install lmcache==0.6.0rc2+rocm7.2\` into that container.

github · github-actions\[bot\] · Dec 16, 18:51

**「Problem Solved」** LMCache&\#x27;s KV-cache offloading path has largely been packaged and validated around CUDA, so AMD users had to build the extension themselves against a specific torch/Python ABI. Any mismatch between the wheel&\#x27;s toolchain and the vLLM ROCm container&\#x27;s torch 2.13 / cp312 environment breaks the install or produces incompatible binaries at runtime. This release removes that build step: a prebuilt wheel targeting the exact GPU architectures and the exact upstream container ABI means serving teams can drop LMCache into an existing vLLM ROCm deployment without compiling from source or pinning a custom image.

**「Background and impact」** LMCache is a KV-cache management layer for LLM inference that treats KV cache as reusable state, allowing it to be stored outside GPU memory and reused across queries and serving engines; this reduces time-to-first-token and improves throughput, especially for long-context workloads \[tool-1-1\]\[tool-1-2\]. The v0.6.0rc2-rocm release packages that layer as a ROCm 7.2 wheel for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), ABI-matched to the upstream vllm/vllm-openai-rocm image with torch 2.13 and Python 3.12 \[tool-3-2\]. Those gfx942 and gfx950 targets map to AMD&\#x27;s MI300X/MI325X and MI350X/MI355X GPUs \[tool-2-1\]. It is distributed through a dedicated GitHub Release rather than PyPI, with installation via the release&\#x27;s find-links index inside the vLLM ROCm container \[tool-3-2\].

In the broader inference stack, this is platform enablement: LMCache&\#x27;s cache-reuse benefits depend on being deployable on the serving hardware and container stack operators use. Matching the upstream vLLM ROCm image reduces integration friction for AMD Instinct deployments, while the rc2 packaging itself does not signal an architectural change to LMCache&\#x27;s KV-cache layer.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://arxiv.org/abs/2510.09665">[2510.09665] LMCache: An Efficient KV Cache Layer for ...</a></li>
<li><a href="https://rocm.docs.amd.com/en/docs-7.2.4/how-to/rocm-for-ai/inference-optimization/workload.html">AMD Instinct MI300 Series / MI350 Series workload optimization</a></li>
<li><a href="https://docs.lmcache.ai/getting_started/installation.html">Installation | LMCache</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#KV cache`, `#vLLM`, `#AMD Instinct`, `#LLM inference`, `#serving`

---

<a id="item-ai-projects-4"></a>
### [LMCache v0.6.0rc2 ROCm Wheel: ABI-Pinned Packaging for AMD GPUs](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2-rocm-torch210) ⭐️ 6.0/10

LMCache published a ROCm-compatible wheel for v0.6.0rc2, built and tested for a pinned AMD PyTorch 2.10.0 + ROCm 7.2.4 stack. It packages the existing release and integrations for supported AMD GPUs; no new core feature or performance claim is introduced.

github · github-actions\[bot\] · Dec 16, 18:51

**「Problem Solved」** ROCm/PyTorch ABI combinations are tightly pinned, so AMD GPU users often face source builds or mismatched binaries. This wheel targets an exact stack — torch 2.10.0+rocm7.2.4 at git 3d3aa833, ROCm 7.2.4 with HIP 7.2.53211, CPython 3.12 manylinux\_2\_39 x86\_64, and C++11 ABI=1 — and includes gfx942/gfx950 code objects. It provides a prebuilt, no-dependency install path inside the matching AMD PyTorch container rather than a new runtime capability.

**「Ecosystem context」** LMCache is a KV-cache management layer for LLM inference: it stores, reuses, compresses, and moves KV cache across GPU, CPU, and external backends, targeting long prompts and reused context to reduce time-to-first-token and improve throughput \(tool-1-2, tool-1-3\). This ROCm wheel is platform enablement rather than a new core feature: it makes the v0.6.0rc2 release installable on a pinned AMD stack—ROCm 7.2.4, PyTorch 2.10.0+rocm7.2.4, Python 3.12, and the C++11 ABI—with gfx942/gfx950 code objects. It matters because AMD ROCm is an open GPU software stack for AI/HPC workloads, and exact ABI-matched wheels reduce deployment friction for teams running LMCache on AMD hardware \(tool-2-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://www.amd.com/en/products/software/rocm.html">ROCm Software - AMD</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#ROCm`, `#AMD GPU`, `#release wheel`, `#PyTorch`

---

<a id="item-ai-projects-5"></a>
### [LMCache Nightly ROCm 7.2 Wheel Build](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

Automated nightly ROCm 7.2 wheel build of LMCache, version 0.5.10.dev168+rocm7.2, from the dev branch. It targets AMD Instinct gfx942/gfx950 and is ABI-matched to the upstream vLLM ROCm image for direct installation.

github · github-actions\[bot\] · Dec 16, 07:44

**「Problem Solved」** It reduces deployment friction for running LMCache with vLLM on AMD ROCm: users get a prebuilt wheel compatible with the vLLM ROCm container&\#x27;s Python/torch ABI, rather than building from source. The release describes packaging and compatibility only; it gives no architectural change, performance data, or feature details.

**「Ecosystem position and what this build represents」** LMCache occupies a specific slot in the LLM serving stack: it is the KV-cache tier that sits alongside vLLM v1, moving cached attention state off the GPU into CPU memory and other destinations, and enabling patterns such as KV cache offloading, disaggregated prefilling, and cache sharing between instances \[tool-1-1\]\[tool-1-2\]. Because that layer has to be compiled against the exact runtime it plugs into, distribution matters as much as the algorithm.

This item is a packaging event rather than an architectural one. The wheels are automated nightlies from the \`dev\` branch \(v0.5.10.dev168+rocm7.2\), published by a CI bot with no accompanying feature notes, benchmarks, or API changes. What is notable is the target surface: ROCm 7.2 on AMD Instinct, with gfx942 covering the MI300X/MI300A \(CDNA3\) parts and gfx950 covering the MI350X/MI350P/MI355X \(CDNA4\) parts \[tool-2-2\]. The build is ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image at torch 2.13 / cp312 and installed with \`--no-deps\`, so it drops into a stock vLLM ROCm container without a dependency solve.

In ecosystem terms, this is the AMD counterpart to the CUDA path: it lowers the friction of running LMCache&\#x27;s paged KV offloading on non-NVIDIA accelerators, where a torch or Python ABI mismatch is the usual failure mode. Treat it as an installer convenience for developers tracking ROCm support, not as an upstream-proven performance or feature milestone.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.lmcache.ai/getting_started/quickstart/offload_kv_cache.html">Example: Offload KV cache to CPU | LMCache</a></li>
<li><a href="https://docs.vllm.ai/en/stable/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>
<li><a href="https://gist.github.com/AC-amd/f904f64cc4af9538b0865ef8c2d6e03b">ROCm Validation Guide — MI 300 / MI 350 / MI400-Series ONLY · GitHub</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#vLLM`, `#KV cache`, `#inference`, `#serving`, `#ROCm`, `#AMD Instinct`, `#nightly build`

---

<a id="item-ai-projects-6"></a>
### [LMCache v0.6.0rc2-rbln: Rebellions RBLN NPU Wheel](https://github.com/LMCache/LMCache/releases/tag/v0.6.0rc2-rbln) ⭐️ 5.0/10

LMCache v0.6.0rc2-rbln is a release-candidate wheel for running LMCache on Rebellions RBLN NPUs, built against torch-rbln 0.12.0 and torch 2.13.0+cpu.

github · github-actions\[bot\] · Dec 16, 18:51

**「Problem Solved」** Deploying LMCache on RBLN NPUs requires a hardware-specific package that matches the host&\#x27;s torch-rbln and compiler stack. This wheel provides that packaging option while leaving torch-rbln, rebel-compiler, and the RBLN driver host-owned, so users install it into an environment that already provides those dependencies.

**「Ecosystem context」** LMCache is a KV-cache management layer for LLM inference, intended to store, transfer, and reuse KV cache across workers and deployment modes \[tool-1-1\]\[tool-1-2\]; its design includes moving KV cache between lower-tier storage and GPU memory \[tool-1-3\]. This v0.6.0rc2-rbln artifact is a platform-specific release candidate that packages LMCache for Rebellions RBLN NPUs, built against torch-rbln 0.12.0. In that stack, torch-rbln provides the rbln device and PyTorch integration and works with the RBLN compiler/runtime, while the compiler and driver remain host-owned in this release \[tool-2-1\]\[tool-2-2\]\[tool-2-3\]. The supplied notes describe installation and dependency boundaries only; they do not document architectural changes, new features, or performance improvements, so the release&\#x27;s impact beyond hardware-specific packaging is not established.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://arxiv.org/pdf/2510.09665">LMCache : An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">GitHub - RBLN-SW/torch-rbln: PyTorch extension for Rebellions NPU</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch-rbln · PyPI</a></li>
<li><a href="https://docs.rbln.ai/v0.8.2/software/rbln_pytorch/overview.html">PyTorch RBLN: A PyTorch extension for RBLN NPU - docs.rbln.ai</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#KV cache`, `#NPU`, `#LMCache`, `#release candidate`, `#packaging`

---

<a id="item-ai-projects-7"></a>
### [LMCache nightly Intel XPU wheel for vLLM XPU](https://github.com/LMCache/LMCache/releases/tag/nightly-xpu) ⭐️ 5.0/10

A nightly LMCache wheel built from \`dev\` for Intel XPU, version \`0.5.10.dev168+xpu\`, with install instructions for a specified vLLM OpenAI XPU runtime image.

github · github-actions\[bot\] · Dec 16, 08:45

**「Problem solved」** It provides a platform-specific LMCache package for Intel XPU that can be installed directly into a matching vLLM XPU runtime image. The release addresses XPU packaging and installation compatibility; it does not show new cache features or optimizations.

**「Background and impact」** LMCache sits in the LLM serving stack as a KV cache management layer, with work spanning cache reuse, offloading, compression, and serving optimization \[tool-1-1\]. It integrates with vLLM v1 for KV cache offloading, disaggregated prefilling, and KV cache sharing \[tool-1-2\].

This item is a nightly Intel XPU wheel built from \`dev\` on 2026-12-16, packaged for installation inside a specific vLLM XPU runtime image. The installation docs state that the Intel XPU wheel is ABI-matched to the upstream \`vllm/vllm-openai-xpu:v0.26.0\` image, with \`torch 2.12.0+xpu\` and oneAPI/SYCL \[tool-1-3\]. Its impact is therefore platform enablement: it gives XPU users a prebuilt LMCache wheel aligned with a vLLM XPU environment. The source provides no evidence of new features, optimizations, or architectural changes, so it should be treated as nightly packaging rather than a feature release.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://docs.vllm.ai/en/stable/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>
<li><a href="https://docs.lmcache.ai/getting_started/installation">Installation | LMCache</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#vLLM`, `#Intel XPU`, `#nightly build`, `#inference serving`

---

<a id="item-ai-projects-8"></a>
### [LMCache Ships a Nightly RBLN NPU Wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

A nightly build of the LMCache KV-cache wheel targeting Rebellions RBLN NPUs. Compiled from the \`dev\` branch against torch-rbln 0.12.0 \(torch 2.13.0+cpu\), it ships without vendor libraries and expects torch-rbln, rebel-compiler, and the RBLN driver to already exist in the environment.

github · github-actions\[bot\] · Dec 16, 07:39

**「Problem Solved」** Shipping prebuilt Python wheels for non-CUDA accelerators is fragile: if the wheel bundles the vendor compiler and runtime, it locks users to a single driver/compiler combination and collides with whatever stack is already installed on the host. This release avoids that by keeping torch-rbln, rebel-compiler, and the RBLN driver host-owned and out of the wheel, distributing instead through a \`--find-links\` index with a locally versioned build \(\`0.5.10.dev168+rbln\`\) that installs on top of an existing vendor stack. The nightly cadence also gives RBLN users a way to track the \`dev\` branch before a stable cut, rather than waiting on a full release cycle.

**「Background and impact」** LMCache sits in the LLM-serving stack as KV-cache infrastructure: it stores, compresses, searches and reuses KV cache across a cluster, with reported 3–10x latency savings in RAG and multi-turn QA \[tool-1-1\]\[tool-1-3\]. This nightly wheel widens that deployment surface to Rebellions RBLN NPU environments, built from \`dev\` against torch-rbln 0.12.0 \(torch 2.13.0+cpu\). The packaging is deliberately host-owned: torch-rbln, rebel-compiler and the RBLN driver are not bundled, so the wheel must be installed into an environment that already provides them. That mirrors the upstream RBLN split, where torch-rbln is a PyTorch extension for Rebellions NPUs and rebel-compiler is a required, separately installed component \[tool-2-1\]\[tool-2-3\]. The release is a routine platform-specific nightly, not a core LMCache architecture change; its impact is making KV-cache reuse available on another AI accelerator stack.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://llmsystem.github.io/llmsystem2025spring/assets/files/llmsys-23-LMCache_yuhan_liu-168b4d638987bf0e6408d553486059b1.pdf">Better KV Cache for LLM Serving</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM serving`, `#RBLN NPU`, `#nightly release`, `#packaging`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Apple and Micron Sign $8.5 Billion U.S. Memory Deal](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

Apple and Micron announced an $8.5 billion agreement for Micron to produce LPDDR5X memory for Apple’s future 5G modems at its Manassas, Virginia, plant starting in 2028, with at least $1 billion in additional expansion investment and more than 3,100 expected jobs.

telegram · zaihuapd · Dec 16, 15:15

**「Background」** LPDDR5X is low-power memory used in mobile devices, and Micron is customizing it for Apple’s in-house 5G modem, a cellular component Apple designs itself.

**「Impact」** Apple said the expansion is expected to support more than 3,100 direct manufacturing and community jobs in Virginia and bring Micron’s total investment there to over $3.5 billion.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/dram/apple-to-procure-american-made-memory-from-micron-starting-in-2028-and-beyond-2030-companies-announce-usd8-5-billion-deal">Apple to use U.S.-made memory from Micron inside its modems .</a></li>
<li><a href="https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/">Micron and Apple expand partnership with American-made memory</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#Micron`, `#semiconductors`, `#US manufacturing`, `#supply chain`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [Google launches Gemini Live 1 and Gemini Live Duplex 1 voice models](https://x.com/dotey/status/2133304653571924140) ⭐️ 8.0/10

In a Dec. 16 X post, @dotey breaks down Google&\#x27;s two new real-time voice models: Gemini Live 1 and Gemini Live Duplex 1.

Gemini Live 1 is positioned for everyday voice use and voice agents such as customer service and phone assistants. It supports more than 70 languages, is available in Google AI Studio and the Gemini API, and is rolling out to Gemini Live in the mobile Gemini App for free. Google says it improves voice quality over long conversations, narration during asynchronous multi-step tool calls, and completion of complex multilingual tasks.

Gemini Live Duplex 1 is the developer-only model, available in AI Studio and via the Live Interactions API, and is mainly optimized for English. The post frames it as Google&\#x27;s full-duplex model: unlike walkie-talkie-style assistants that wait for the user to finish, Duplex 1 can keep speaking while the user talks, respond with brief cues like “mm-hmm,” pause without being cut off, and chime in mid-thought. With the camera or screen share on, it can watch while speaking; Google&\#x27;s demo shows it watching a person draw a pirate ship and updating its guesses. OpenAI&\#x27;s full-duplex GPT-Live-1 opened its API in September, but the post says it accepts only audio and text, not video.

The post cites third-party benchmark results. On Artificial Analysis&\#x27;s voice conversation leaderboard, Duplex 1 ranks first at 90.9, Phonic&\#x27;s Phonic 1.1 is second at 90.2, Live 1 is third at 89.6, and GPT-Live-1 scores 83.6. On Tau-Bench 3.0 Voice, a multilingual customer-service task test, Live 1 completes 88.0%, up from 79.2% for the previous generation and 0.7 percentage points ahead of the second-place model. The post notes that the Tau-Bench figure comes from Google&\#x27;s own chart and compares against OpenAI&\#x27;s September GPT-Live-1. It also points out that on Artificial Analysis&\#x27;s “conversation rhythm” subscore, Duplex 1 scores 95.2%, lower than Live 1 and GPT-Live-1 paired with Sol.

Pricing: both models have a free tier in the Gemini API. Duplex 1 is billed by connection time at $0.09 per minute for voice and $0.105 per minute with video; background thinking is billed separately, and time is charged even when nobody is speaking. The post says OpenAI&\#x27;s GPT-Live-1.1 costs $0.05 per minute, making Duplex 1 nearly twice as expensive. Live 1 keeps the same unit price as the previous Gemini 4 Live and adds caching, with repeated context charged at 5% of the normal rate.

For consumers, the post notes that on Dec. 14 Google announced Gemini Live could handle tasks while chatting and continue after a call ends, initially saying it was powered by Gemini 4 Live; Google now says it is driven by Live 1 and is rolling out on Android and iOS. Those task features are not yet available in the UK and European Economic Area. The post contrasts OpenAI&\#x27;s Skydive, launched two days earlier, which can see the screen and then operate a Mac by clicking and typing for Pro and Business Premium users. Duplex 1 can see and discuss the screen but does not control the computer, while Gemini Live&\#x27;s task handling works through connected Google apps such as Gmail, Calendar, and Docs.

The post also lists developer distribution details: both models can be tried in Google AI Studio; Duplex 1 is available through the Live Interactions API, and Live 1 through the Gemini API, with built-in support from AgoraIO, Fishjam from Software Mansion, LiveKit, Pipecat, Stream, and Vercel.

twitter · 宝玉 · Dec 16, 20:53

**「Background」** \*\*What the post covers\*\*
The post is a detailed breakdown of Google&\#x27;s two new real-time voice models. It frames the main technical distinction as full-duplex versus turn-taking: older assistants behave like walkie-talkies, while Gemini Live Duplex 1 can keep speaking while the user interjects, acknowledge short utterances such as “mm-hmm,” and watch a camera or shared screen while talking. The post describes Gemini Live 1 as the broader model for customer-service and phone-agent use across 70+ languages, free in the Gemini mobile app, while Duplex 1 is developer-only in AI Studio and the API and mainly optimized for English.

\*\*Benchmarks and competitive context\*\*
The post reports Artificial Analysis scores of 90.9 for Duplex 1, 89.6 for Live 1, 90.2 for Phonic 1.1, and 83.6 for GPT-Live-1. It says Live 1 scored 88.0% on Tau-Bench 3.0 Voice, up from 79.2% and 0.7 points ahead of second place, but notes that chart came from Google and compared with OpenAI&\#x27;s September GPT-Live-1. It also notes Duplex 1&\#x27;s 95.2% “conversation rhythm” subscore trailed Live 1 and GPT-Live-1 with Sol. The post says OpenAI&\#x27;s GPT-Live-1 had been API-available since September with audio and text but no video, and that OpenAI&\#x27;s newer Skydive can see the screen and operate a Mac, whereas Duplex 1 can watch and discuss but does not control the computer.

Earlier Horizon archive entries show the competitive backdrop: an Oct. 16 digest recorded OpenAI announcing GPT-Live-1.1 with improved voices, accents, lower latency, and new languages, with API availability “coming soon” at that time \[tool-1-1\]; a Nov. 7 digest recorded Boson AI&\#x27;s Higgs Realtime Duplex, a 45B MoE full-duplex model with audio/video/text input and a waitlisted API \[tool-1-3\]. These archive entries are context, not independent verification of Google&\#x27;s benchmark or pricing claims.

\*\*Pricing and rollout\*\*
The post says both models have free tiers in the Gemini API. Duplex 1 is billed by connection time: $0.09 per minute for voice, $0.105 with video, plus thinking charges, and it bills even when no one is speaking. It compares that with OpenAI&\#x27;s GPT-Live-1.1 at $0.05 per minute. Live 1 is said to keep the same unit price as Gemini 4 Live and add caching at 5% of normal cost. Google&\#x27;s AI Studio documentation describes Duplex 1 as a full-duplex audio-visual model on the Live Interactions API \[tool-2-1\], and secondary coverage summarizes the $0.09-per-minute plus thinking model \[tool-2-2\]. The post adds that Gemini Live&\#x27;s task features are rolling out on Android and iOS but are not yet available in the UK and EEA.

\*\*Community discussion\*\*
No community comments were available with the item.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/OpenAI/status/2110797830361436604">2026-10-16 — OpenAI announces GPT-Live-1.1 with new voices and lower latency</a></li>
<li><a href="https://www.reddit.com/r/MachineLearning/comments/1xpn5pv/higgs_realtime_duplex_a_45b_moe_fullduplex_model/">2026-11-07 — Higgs Realtime Duplex: Boson AI 45B MoE Full-Duplex API</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://thegenaimagazine.com/gemini-live-duplex-1-benchmarks-pricing-comparison">Gemini Live Duplex 1: Benchmarks, Pricing and Rivals</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Google Gemini`, `#voice models`, `#real-time speech`, `#benchmarks`, `#OpenAI`, `#industry news`

---

<a id="item-twitter-news-2"></a>
### [Justine Moore&\#x27;s Early Test of Muse Video 2](https://x.com/venturetwins/status/2133332794365620602) ⭐️ 6.0/10

In a December 16, 2026 post, Justine Moore shared a first-hand, positive early impression of Muse Video 2, describing it as a text-to-video model with strong spatial awareness, photorealism, and performance that holds up over longer generations. She also called it “really fast and pretty cheap,” noting that one pure text-to-video clip cost $2.40 on fal.

The post is a brief subjective evaluation rather than a technical review: it does not include comparative benchmarks, model settings, or detailed methodology. No community comments were available.

twitter · Justine Moore · Dec 16, 22:45

**「Background」** Justine Moore’s post is an early, first-hand impression of Muse Video 2, a text-to-video model she tested through fal. She highlights strong spatial awareness, photorealism and “performance” that held up over longer generations, and describes the model as fast and “pretty cheap.” The only cost detail is anecdotal: she says one pure text-to-video clip cost $2.40 on fal. The post does not give the prompt, duration, resolution, settings or a comparison model, so these are subjective observations rather than benchmark results.

For context, fal’s model page lists Muse Video 2 as a text-to-video model that generates video with audio from descriptions of scenes, actions, camera movements and dialogue, with configurable durations from 4 to 30 seconds. That page establishes the product’s basic capabilities, but not independent performance or pricing claims. No community comments were available for this item, so there is no additional discussion to summarize.

<details><summary>References</summary>
<ul>
<li><a href="https://fal.ai/models/meta/muse-video-2/text-to-video">Muse Video 2 (Text to Video) API on fal</a></li>

</ul>
</details>

**Tags**: `#AI video`, `#Muse Video 2`, `#text-to-video`, `#model evaluation`, `#fal`

---

<a id="item-twitter-news-3"></a>
### [LangChain Releases raven-1 Trajectory Model for LangSmith Trace Analysis](https://x.com/dongxi_nlp/status/2133322353648050281) ⭐️ 6.0/10

NLP commentator Dongxi \(@dongxi\_nlp\) flagged the release of LangChain&\#x27;s Trajectory Model, raven-1, in a short post dated 16 December 2026.

\*\*What the source says\*\*
\- LangChain has released a &quot;Trajectory Model&quot; named raven-1.
\- The author&\#x27;s practical observation is that, in real-world use, essentially all LangSmith traces are currently sent directly to Claude for analysis, which consumes a large number of tokens.
\- In the author&\#x27;s framing, raven-1 targets exactly this scenario: the model is designed to work alongside LangChain&\#x27;s own product to analyze trajectories directly.

\*\*Background\*\*
LangSmith is LangChain&\#x27;s tracing and observability product for LLM applications; a trace records the sequence of steps \(the &quot;trajectory&quot;\) an agent or chain takes. The post&\#x27;s premise is that teams have been routing those raw traces into a general-purpose model for interpretation rather than using a purpose-built analyzer. The claim that this is token-expensive is presented as the author&\#x27;s own experience, not as a measured result.

\*\*What is not established\*\*
The post is brief and does not include technical details about raven-1&\#x27;s architecture, training data, context limits, pricing, availability, or any benchmark or quality comparison against Claude or other models. It also does not quantify the token savings it implies. Those specifics would need to come from LangChain&\#x27;s own announcement or documentation, which is not part of the supplied material.

twitter · Dongxi 东锡 NLP · Dec 16, 22:04

**「Background」** Dongxi&\#x27;s post is a short commentary on LangChain&\#x27;s release of raven-1, which the author calls a &quot;Trajectory Model.&quot; The central observation is practical: in current workflows, LangSmith traces are often sent directly to Claude for analysis, which is very token-expensive. Dongxi says raven-1 targets that scenario by having a model analyze trajectories in conjunction with LangChain&\#x27;s own product. The post does not provide architecture details, benchmarks, pricing, or independent evaluation, so those points should be read as the author&\#x27;s characterization rather than verified results.

LangChain&\#x27;s own published material supplies more context. Its blog describes raven-1 as pairing a 70M-parameter projection model with a pruned mixture-of-experts decision model to evaluate trajectories of up to 5M tokens at low cost \[tool-1-2\]. A separate result summary describes it as a model for evaluating entire agent trajectories—messages, tool calls, and tool results—that can answer evaluation questions and return evidence spans, and says it was free at launch in LangSmith Online Evaluators and via OpenRouter&\#x27;s System One API \[tool-1-3\]. LangChain&\#x27;s security documentation adds that, for an evaluation, LangSmith sends the evaluator&\#x27;s questions and the thread&\#x27;s trajectory to the inference service, including images, audio, and files in the trajectory&\#x27;s messages, while raven-1 currently answers from text \[tool-1-1\].

No community comments were available for this item, so there is no direct community reaction to summarize.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.langchain.com/langsmith/online-evaluations-trajectory-model-security">raven-1 security - Docs by LangChain</a></li>
<li><a href="https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories">How we built raven-1 to evaluate million-token agent trajectories</a></li>
<li><a href="https://www.youtube.com/watch?v=65RiSOu0ZX0">raven-1: A Model for Evaluating Agent Trajectories - YouTube Raven 1 API, Pricing &amp; Playground | Vercel AI Gateway LangChain launches raven-1, a cheap trajectory model for ... Langchain releases raven-1 model for evaluating agent ... Raven 1 now available on AI Gateway for free - Vercel</a></li>

</ul>
</details>

**Tags**: `#langchain`, `#raven-1`, `#trajectory-model`, `#llm-observability`, `#langsmith`, `#model-release`

---

<a id="item-twitter-news-4"></a>
### [Google’s reported design-focused training approach for Gemini Neon](https://x.com/lennysan/status/2133292217649488037) ⭐️ 6.0/10

Lenny Rachitsky shared a four-step process that he attributes to Melvin Johnson for how Google is reportedly improving the design of Gemini Neon, described as the next model. The steps are: give top designers unlimited tokens; have them prompt and edit until they like the output; train on the trajectory of every fix rather than only the final result; and convert good and bad elements into reinforcement-learning rewards. Rachitsky presents this as a way to move AI away from generating “all beige” slop.

The post is a brief, secondhand account. It does not include technical details, supporting evidence, or an official Google source, so the process should be treated as an unverified report rather than confirmed product information. No community comments were available.

twitter · Lenny Rachitsky · Dec 16, 20:04

**「Background」** The post concerns design quality in Gemini Neon, which in the supplied context appears to correspond to Gemini 4 Neon. An earlier Horizon digest, dated Nov. 19, 2026, summarized Google&\#x27;s announcement of Gemini 4 Neon as a new model in the Gemini family, based on an official blog post dated Nov. 18, 2026 \[tool-1-1\]. A separate archived post described the announcement promotionally as offering “frontier-level intelligence with fast end-to-end task completion” across software engineering, knowledge work, and science workflows, without benchmark results or independent evaluation in the excerpt \[tool-1-2\]. Google DeepMind&\#x27;s model card says Gemini 4 Neon is adapted from Gemini 4 Carbon and has a March 2026 knowledge cutoff \[tool-2-2\].

Against that backdrop, Lenny Rachitsky&\#x27;s Dec. 16, 2026 post characterizes design as the “\#1 criticism” of Gemini Neon and relays a four-step process, attributed to @MelvinJohnsonp, for fixing it in “the next model”: give top designers unlimited tokens; have them prompt and edit until they love the output; train on the trajectory of every fix rather than only the final result; and turn the good and bad elements into reinforcement-learning rewards. The post presents this as a way to reduce generic “all beige” output. It is a secondhand account: the supplied material does not include Melvin Johnson&\#x27;s original statement, Google documentation of the method, or evidence that the process has been implemented. It also does not specify whether “next model” means a successor to Gemini 4 Neon or an update.

No community comments were supplied, so there is no community reaction to summarize. The available background is therefore the earlier public model announcement and the unverified process claim in the post.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">2026-11-19 — Google announces Gemini 4 Neon</a></li>
<li><a href="https://x.com/GoogleAI/status/2123168242797809944">2026-11-19 — Google announces Gemini 4 Neon, a frontier model with 1M-token context and adjustable thinking</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-neon/">Gemini 4 Neon - Model Card — Google DeepMind</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#reinforcement learning`, `#design`, `#Google Gemini`, `#training data`

---