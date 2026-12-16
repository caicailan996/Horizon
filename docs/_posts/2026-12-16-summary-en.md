---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 70 items, 25 important content pieces were selected

---

**Technology News**
1. [Researcher Publicly Releases iOS Zero-Day, Citing No Apple Response](#item-tech-news-1) ⭐️ 8.0/10
2. [Shadow-utils fixes decades-old local privilege escalation with AccountsService](#item-tech-news-2) ⭐️ 8.0/10
3. [comma.ai releases OpenPilot 1.0 driver-assistance software](#item-tech-news-3) ⭐️ 7.0/10
4. [Go Team Sets Expectations for LLM-Assisted Contributions](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic and OpenAI Go SDKs reportedly add 75 MB to a Go binary](#item-tech-news-5) ⭐️ 7.0/10
6. [Essay on Loop Engineering for AI-Assisted Software Development](#item-tech-news-6) ⭐️ 7.0/10
7. [BPF patch set proposes uniform mid-execution cancellation](#item-tech-news-7) ⭐️ 7.0/10
8. [EU member states vote to authorize Dutch type approval for Tesla&\#x27;s TAD driver-assist system](#item-tech-news-8) ⭐️ 7.0/10
9. [Ask HN: How to avoid becoming a human proxy for AI coding agents](#item-tech-news-9) ⭐️ 6.0/10
10. [Ask HN: Vibecoded internal tools proliferate with little reuse](#item-tech-news-10) ⭐️ 6.0/10
11. [Meituan launches Tabbit 2.0 AI browser “页问” with local Codex CLI tasks, Linux build](#item-tech-news-11) ⭐️ 6.0/10
12. [iOS 27.3 Reportedly Reopens iCloud Private Relay IP Leak via WebTransport](#item-tech-news-12) ⭐️ 6.0/10
13. [Microsoft to drop legacy BIOS support from new Windows Insider builds in 2027](#item-tech-news-13) ⭐️ 6.0/10

**Technology Blog**
1. [Multi-Node Disaggregated Inference for Kimi K3.1 Pro on MI355X](#item-tech-blog-1) ⭐️ 8.0/10

**AI Open Source Projects**
1. [LMCache nightly RBLN NPU wheel](#item-ai-projects-1) ⭐️ 6.0/10
2. [LMCache Nightly ROCm 7.2 Wheels](#item-ai-projects-2) ⭐️ 5.0/10

**Financial News**
1. [Nvidia Pauses China Shipments of Four Export-Compliant AI Chips](#item-finance-news-1) ⭐️ 7.0/10

**Twitter News**
1. [GPT-6 Cyber and Dynamic Weird Machine Programming](#item-twitter-news-1) ⭐️ 8.0/10
2. [Anthropic survey reports Claude users see AI handling 44% of work tasks](#item-twitter-news-2) ⭐️ 7.0/10
3. [Anthropic: AI Has Not Yet Visibly Shifted US Unemployment or Pay](#item-twitter-news-3) ⭐️ 7.0/10
4. [Anthropic Economic Index: AI-exposed US industries show 20% productivity growth since 2022](#item-twitter-news-4) ⭐️ 7.0/10
5. [Google Lyria 4: Segment-Level Music Editing, Audio Input, and $0.10 API Requests](#item-twitter-news-5) ⭐️ 7.0/10
6. [Anthropic moves Economic Index to monthly releases](#item-twitter-news-6) ⭐️ 6.0/10
7. [Anthropic: AI beliefs may be shifting US college major choices](#item-twitter-news-7) ⭐️ 6.0/10
8. [Anthropic Shares Seven Principles for Legislating Embedded Evaluators at Frontier AI Labs](#item-twitter-news-8) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher Publicly Releases iOS Zero-Day, Citing No Apple Response](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

A researcher has publicly released an iOS zero-day after reportedly receiving no response from Apple, according to the GitHub post. The supplied material does not include technical exploit details, the number or timing of prior contacts with Apple, or any Apple response, so the scope and affected iOS versions remain unclear.

hackernews · edent · Dec 15, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50906571)

**「Background」** The disclosed flaw, dubbed hotd0g, is an iOS sandbox escape: apps normally run inside isolated containers that prevent them from reading or modifying other apps&\#x27; data, so a chain that breaks those boundaries exposes files and settings the sandbox is meant to protect. Coverage of the release reports that the researcher says he notified Apple nearly five months before publishing; the item itself does not include the exploit chain or the full contact history.

**「Unpatched and now public」** iOS users are left with a publicly described vulnerability and no vendor fix to install, since the item reports no Apple response and gives no indication of when or whether a patch will ship. The case also sharpens the question of what disclosure window applies: commenters point to Google&\#x27;s Project Zero practice of publishing 90 days after notifying a vendor, while the item itself does not specify how often or through which channel the researcher followed up before releasing details.

**「Community Discussion」** Commenters focused on disclosure ethics and Apple’s responsiveness: one argued a researcher can prove priority by publishing a cryptographic hash before full disclosure, while another asked how many follow-ups occurred during the five months discussed. Others described Apple bug reports as slow or prone to going unanswered, though those accounts are personal impressions rather than verified facts about this case.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/apple-zero-day-vulnerability-ios-apps/">iOS zero-day vulnerability hotd0g lets apps bypass Apple ...</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd0g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://news.ycombinator.com/item?id=50906571">Researcher releases iOS zero - day after no response from Apple</a></li>

</ul>
</details>

**Tags**: `#iOS zero-day`, `#vulnerability disclosure`, `#Apple security`, `#security research`, `#exploit ethics`

---

<a id="item-tech-news-2"></a>
### [Shadow-utils fixes decades-old local privilege escalation with AccountsService](https://lwn.net/Articles/1114185/) ⭐️ 8.0/10

Alejandro Colomar announced a decades-old local privilege escalation in shadow-utils that is exposed when the package is used with the AccountsService D-Bus service. Fixed releases are shadow-utils 4.20.5, 4.19.5, 4.18.1, 4.17.5, 4.16.1, 4.15.4, 4.14.9, and 4.13.1. He urged users who rely on AccountsService to upgrade immediately and said those who do not should consider upgrading soon, warning that older versions should be assumed vulnerable.

rss · LWN.net · Dec 15, 14:56

**「Background」** shadow-utils is the upstream package providing Linux account-management utilities, and AccountsService is a D-Bus service that exposes user-account information. The flaw emerges from their interaction, and Colomar notes that the underlying bug is decades old, so existing installations should be assumed vulnerable unless they have received one of the fixed releases.

**「Impact」** Administrators should check for AccountsService and upgrade shadow-utils to a fixed release for their branch—4.20.5, 4.19.5, 4.18.1, 4.17.5, 4.16.1, 4.15.4, 4.14.9, or 4.13.1—because the flaw is decades old and existing packaged versions should be treated as vulnerable. Until upgraded, a local user on an affected system may be able to escalate privileges.

<details><summary>References</summary>
<ul>
<li><a href="https://tproger.ru/news/v-shadow-utils-zakryli-lpe-cherez-accountsservice-patchi-vywli-dl">shadow - utils : LPE через AccountsService и патчи для 8 веток</a></li>

</ul>
</details>

**Tags**: `#security`, `#linux`, `#privilege-escalation`, `#shadow-utils`, `#accounts-service`

---

<a id="item-tech-news-3"></a>
### [comma.ai releases OpenPilot 1.0 driver-assistance software](https://blog.comma.ai/openpilot1.0/) ⭐️ 7.0/10

comma.ai has published OpenPilot 1.0, the first 1.0 release of its open-source driver-assistance system, according to the project blog. The supplied material does not describe which features, supported vehicles, or hardware compatibility changed in 1.0, so the release&\#x27;s technical scope is not established here.

hackernews · aghuang · Dec 15, 19:14 · [Discussion](https://news.ycombinator.com/item?id=50909348)

**「Background」** Openpilot is comma.ai&\#x27;s open-source driver-assistance software that runs on aftermarket retrofit hardware and replaces the factory ADAS in supported vehicles; as of 2026 it supports more than 325 car models, with over 30,000 users and roughly 402 million miles driven. The 1.0 release arrives ten years after the 0.1 alpha, and it takes &quot;autospeed&quot; \(previously called Experimental Mode\) out of beta and enables it by default, letting the system stop for red lights, slow for curves, and choose scene-based speeds wherever it is engaged.

**「Regulatory scrutiny」** For Comma.ai users, OpenPilot 1.0 arrives while NHTSA&\#x27;s Office of Defects Investigation is conducting a preliminary probe into the company&\#x27;s aftermarket hands-off driver-assistance devices, opened after five reported crashes in which equipped vehicles hit slow-moving or stopped vehicles in their lane. The agency reported 11 injuries and three deaths across those incidents; the probe is preliminary, but it means users and developers should expect continued regulatory scrutiny of the system&\#x27;s hands-off operation.

**「Community discussion」** Commenters offered sharply different real-world assessments: one six-year user who had run the system across three hardware versions called it the best quality-of-life upgrade for the cost and said they would only buy a supported car, while another pointed to an NHTSA document and said the system had been involved in at least two crashes and three fatalities. A separate commenter argued that 10 million minutes of human driving data is too small a training set to cover edge cases.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Openpilot">openpilot - Wikipedia</a></li>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://blog.comma.ai/1.0release/">openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://aiweekly.co/alerts/nhtsa-probes-commaai-hands-off-tech-after-two-fatal-crashes">NHTSA Probes Comma . ai Hands-Off Tech After Two Fatal Crashes</a></li>
<li><a href="https://dnyuz.com/2026/09/23/authorities-are-investigating-comma-ais-hands-off-driving-tech-after-fatal-crashes/">Authorities are investigating Comma AI ’s hands-off driving tech after...</a></li>
<li><a href="https://national-gazette.com/comma-ai-investigation-after-crashes/">Comma AI investigation opened after crashes</a></li>

</ul>
</details>

**Tags**: `#openpilot`, `#driver assistance`, `#open source`, `#autonomous driving`, `#safety`

---

<a id="item-tech-news-4"></a>
### [Go Team Sets Expectations for LLM-Assisted Contributions](https://go.dev/blog/llm-era) ⭐️ 7.0/10

The Go team has published guidance for LLM-assisted contributions, stating that authors must understand, review, and stand behind the code they submit rather than shifting the review burden to maintainers. The guidance applies to contributors sending LLM-generated or LLM-assisted changes to the Go project and treats author accountability as a condition of contribution. It is a policy statement, not a new tool, version, or enforcement mechanism.

hackernews · technics256 · Dec 15, 14:53 · [Discussion](https://news.ycombinator.com/item?id=50905666)

**「Background」** The Go guidance arrives amid broader open-source debate over LLM-written patches: Horizon&\#x27;s November 10 digest reported that the Git project was considering a voting process to settle its LLM contribution policy after a contributor summit, with no decision yet, while a December 8 Horizon entry summarized an opinion piece calling for GitHub moderation primitives to help maintainers handle AI-generated contributions.

**「Impact」** Contributors using LLMs should plan to validate and vouch for their changes before submitting, because the guidance places the review burden on the author; patches that require maintainers to reconstruct the author&\#x27;s understanding fall outside the stated expectations.

**「Community Discussion」** Commenters mostly welcomed the guidance as a realistic middle ground. One argued that banning LLMs is unenforceable and that requiring authors to explain and defend their changes puts the filter where it works, while another predicted most teams will adopt a hybrid of LLM assistance and human review rather than a ban.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives">2026-12-08 — Blog post argues GitHub needs collective moderation primitives</a></li>
<li><a href="https://lwn.net/Articles/1104195/">2026-11-10 — Git Considers Voting to Set LLM Contribution Policy</a></li>

</ul>
</details>

**Tags**: `#Go`, `#LLM-assisted development`, `#open source governance`, `#software maintenance`, `#AI code contributions`

---

<a id="item-tech-news-5"></a>
### [Anthropic and OpenAI Go SDKs reportedly add 75 MB to a Go binary](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

A developer write-up reports that importing the Anthropic and OpenAI Go SDKs increased a Go binary by about 75 MB. The post examines that SDK bloat, while commenters discuss method pruning being disabled by dependencies and alternatives that call provider APIs directly. In the thread, an OpenAI API engineer said the company reviewed the report and immediately cut 20% from the openai-go binary size, with more reductions under consideration.

hackernews · jo3\_l · Dec 15, 16:19 · [Discussion](https://news.ycombinator.com/item?id=50906767)

**「Why Go SDK imports can grow binaries」** Go&\#x27;s linker normally removes unused functions, but that pruning can fail when dependencies rely on reflection, interface dispatch, or package-level registration, leaving code reachable in the final binary. The post examines what happens when a Go program imports both the Anthropic and OpenAI client SDKs; commenters point to specific pruning blockers such as \`html/template\` and gRPC-related packages.

**「What developers can do」** Go teams that pull in both SDKs can reclaim tens of megabytes by finding the imports that defeat the linker&\#x27;s method pruning; one commenter reported the Juggler agent&\#x27;s binary falling from over 120 MB to 80 MB after removing packages such as go-cmp \(whose comparers call reflect.Type.Method\), html/template and gRPC&\#x27;s x/net dependencies. Because an OpenAI API engineer said in the discussion that the company cut about 20% of the Go SDK&\#x27;s binary size after the post and is weighing further trims, projects should check whether upgrading the SDK removes the need for such workarounds before restructuring their API layer.

**「Community Discussion」** A commenter describing the Juggler Go desktop app said it bundles both SDKs plus Gemini and other dependencies but keeps platform downloads near 30 MB, after finding that html/template and three other dependencies disabled method pruning. Another commenter argued that calling seven provider APIs directly, including streaming, took 4,331 lines and added only about 0.2 MB to the binary, and recommended against using the SDKs.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50906767">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</a></li>

</ul>
</details>

**Tags**: `#Go`, `#SDK design`, `#binary size`, `#dependency bloat`, `#OpenAI`

---

<a id="item-tech-news-6"></a>
### [Essay on Loop Engineering for AI-Assisted Software Development](https://jonathannen.com/principles-of-loop-engineering/) ⭐️ 7.0/10

For developers working with AI coding agents, the item is an essay titled &\#x27;Principles of Loop Engineering&\#x27; on structuring iterative feedback loops and agent harnesses for long-horizon software tasks. It is not a product announcement and reports no version, availability, or benchmark results. The accompanying Hacker News discussion debates whether elaborate harnesses remain necessary as frontier models improve.

hackernews · goatley · Dec 15, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50903585)

**「What loop engineering means here」** Loop engineering refers to designing the iterative cycle an AI coding agent runs inside: giving each loop a single measurable goal, capping how many pull requests it can keep open, keeping the harness in the repository, and providing a way to pause or revert the loop&\#x27;s work. The essay sets out nine principles the author applies when building and testing agent loops so that they keep incrementing toward better output and get corrected when they don&\#x27;t.

**「Impact」** Teams building agent workflows should test whether a detailed instruction set can replace custom orchestration before investing in complex harnesses; one practitioner reports that with Opus 4.5, many convoluted harnesses could be replaced by detailed instructions.

**「Community Discussion」** Commenters disagree on how much harness engineering is still needed: jrflo argues that with Opus 4.5, frontier models handle long-horizon tasks well enough that many convoluted harnesses can be replaced by detailed instructions, while ttul describes building a ticket-driven &\#x27;software factory&\#x27; to manage more than 100 external integrations after a desktop meta-harness like T3 Code became unwieldy. Geof25 frames the shift as a rediscovery of feedback-driven development and TDD, and zumtrotz raises formal verification as a possible backstop for AI-generated code.

<details><summary>References</summary>
<ul>
<li><a href="https://jonathannen.com/principles-of-loop-engineering/">Principles of Loop Engineering - jonathannen.com</a></li>
<li><a href="https://bytesprint.io/blog/loop-engineering-principles">Loop Engineering Principles: 8 Rules for Running AI Agents</a></li>
<li><a href="https://daily.dev/posts/principles-of-loop-engineering-kfmioi29d">Principles of Loop Engineering - daily.dev</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#software engineering`, `#feedback loops`, `#agent harnesses`, `#long-horizon tasks`

---

<a id="item-tech-news-7"></a>
### [BPF patch set proposes uniform mid-execution cancellation](https://lwn.net/Articles/1112695/) ⭐️ 7.0/10

Kumar Kartikeya Dwivedi has posted a BPF patch set that implements a uniform way for BPF programs to be canceled mid-execution, rather than handling overlong loops, excessive stack use, and explicit bpf\_throw\(\) calls separately. The mechanism lets the kernel automatically release resources held by a canceled BPF program, potentially allowing cancellation in more circumstances than currently possible. The patch set also introduces a security restriction on how such programs can be loaded; it is an in-progress proposal, not a shipped kernel feature.

rss · LWN.net · Dec 15, 14:50

**「Background」** BPF&\#x27;s existing exception path, \`bpf\_throw\(\)\`, walks the call stack to an exception boundary and discards every intervening frame. A separate patch effort has proposed cleanup landing pads so that unwinding can release resources rather than simply dropping frames; the cancellation proposal addresses that same resource-cleanup gap with a uniform mechanism.

**「Impact」** BPF developers would need to account for a new security restriction at program load time if the series is adopted, even as it enables broader mid-execution cancellation and automatic resource cleanup.

<details><summary>References</summary>
<ul>
<li><a href="https://freenode.net/article/bpf-adds-unwind-landing-pads-for-resource-cleanup">BPF adds unwind landing pads for resource cleanup · freenode</a></li>

</ul>
</details>

**Tags**: `#BPF`, `#Linux kernel`, `#resource management`, `#patch set`, `#systems programming`

---

<a id="item-tech-news-8"></a>
### [EU member states vote to authorize Dutch type approval for Tesla&\#x27;s TAD driver-assist system](https://x.com/teslaeurope/status/2132784551839637855) ⭐️ 7.0/10

EU member states voted on December 15 at the EU Motor Vehicle Technical Committee to authorize the Netherlands to grant EU type approval for Tesla&\#x27;s TAD assisted-driving system, the European name for what was previously the supervised version of FSD. This is a committee vote rather than final European Commission approval, and Tesla says it will begin the rollout only after the Commission formally publishes the approval decision. The effective date, which countries will be covered, and the conditions under which individual features can be used have not been announced.

telegram · zaihuapd · Dec 15, 12:56

**「Background」** EU vehicle type approval is granted by a national authority and is recognized across the bloc; in this case, member states authorized the Netherlands to issue it for Tesla&\#x27;s TAD system. Horizon&\#x27;s December 5 digest reported that Elon Musk, speaking at Tesla&\#x27;s shareholder meeting, said EU-wide approval was progressing, while the current item reflects a committee vote rather than the Commission&\#x27;s formal publication that Tesla says will precede rollout.

**「Rollout conditions」** The approval would clear the way for Tesla to roll out TAD across the EU, but not immediately: Tesla says deployment starts only after the European Commission formally publishes the decision, and timing, covered countries, and feature conditions remain undisclosed. Owners should check hardware and software eligibility before expecting the feature; separate reporting on the Dutch RDW approval mentions a 10% speed-margin limit and updated settings for HW4 vehicles.

<details><summary>References</summary>
<ul>
<li><a href="https://eletric-vehicles.com/tesla/musk-says-fsd-approval-in-europe-and-china-coming-hopefully-this-month/?hl=zh-CN">2026-12-05 — Musk: Tesla FSD China approval hoped for this month; paid users top 1.7M</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-15/tesla-secures-approval-to-launch-assisted-driving-across-the-eu">Tesla Secures Approval to Launch Assisted Driving Across the EU</a></li>
<li><a href="https://driveteslacanada.ca/news/rdw-approves-tesla-assisted-driving-changes-europe/">Tesla Receives Approval for Assisted Driving Changes in Europe ...</a></li>

</ul>
</details>

**Tags**: `#Tesla`, `#autonomous driving`, `#EU regulation`, `#type approval`, `#FSD`

---

<a id="item-tech-news-9"></a>
### [Ask HN: How to avoid becoming a human proxy for AI coding agents](https://news.ycombinator.com/item?id=50906074) ⭐️ 6.0/10

A junior developer asked Hacker News how to keep learning and avoid becoming a passive proxy for AI coding agents, saying they skim AI logs without retaining new information. The thread drew advice to stay curious, study lower layers of the stack, and spend time coding or building personal projects without AI. Commenters disagreed mainly over whether hands-on work must happen outside AI-assisted workflows, with one arguing that reading or reviewing generated code is not a substitute for doing the work.

hackernews · akapadia4 · Dec 15, 15:26

**「Background」** AI coding agents can generate or modify code from natural-language prompts, shifting some developer effort from writing code to reviewing and directing generated changes. The poster&\#x27;s concern is whether that shift leaves junior developers with less hands-on understanding of the systems they work on.

**「Impact」** For junior developers, the practical takeaway is to reserve deliberate practice—such as building a project without an agent or learning lower-level systems—rather than assuming review of AI output will build the same debugging and design skills.

**「Community Discussion」** Several commenters said the surest way to keep skills is to do personal projects without AI, with one arguing that reading or reviewing code is never equivalent to writing it. Others framed AI as the latest tool to learn and use as a force multiplier, while acknowledging the tension between delegating work and understanding the codebase.

**Tags**: `#AI coding agents`, `#developer skill development`, `#career advice`, `#software engineering culture`

---

<a id="item-tech-news-10"></a>
### [Ask HN: Vibecoded internal tools proliferate with little reuse](https://news.ycombinator.com/item?id=50908326) ⭐️ 6.0/10

An Ask HN poster reports that colleagues demo many AI-assisted “vibecoded” internal tools, often ending with a download link, yet people mostly use only their own; on the poster’s team, roughly 10 such tools exist but are not reused in practice. Commenters describe reuse as harder than generating a replacement: a generally useful tool needs interface design, documentation, composition with other tools, and error handling, and one commenter says a short rebuild can be less work than learning a coworker’s quirks. Others flag the resulting duplication and unvetted dependency trees across laptops as a growing attack surface, while noting that old tool source can still serve as a starting point for new AI-assisted builds.

hackernews · ex-aws-dude · Dec 15, 18:02

**「What &quot;vibecoded&quot; tools are」** &quot;Vibecoded&quot; tools are small internal utilities built largely by prompting an AI coding assistant rather than through conventional design, review, and documentation. The Ask HN thread starts from the premise that this style of development has become cheap enough that individual contributors now produce many single-purpose tools, each written by the person who needed it.

**「Impact」** For teams adopting these tools, reuse requires investment in documentation, interfaces, error handling, and dependency vetting rather than just posting a download link; otherwise teams can end up maintaining duplicate tools and expanding unvetted dependency exposure on individual machines.

**「Community discussion」** Commenters largely treat the pattern as a reuse problem rather than a tooling shortage: one says reusable tools are “hard to create” because they need interface, composition, documentation, and error-condition work, while another argues rebuilding is often cheaper than adapting a coworker’s tool. A separate concern raised is that many single-author tools expand unvetted dependency trees on individual machines.

**Tags**: `#AI coding assistants`, `#internal tooling`, `#software engineering culture`, `#dependency security`, `#code reuse`

---

<a id="item-tech-news-11"></a>
### [Meituan launches Tabbit 2.0 AI browser “页问” with local Codex CLI tasks, Linux build](https://www.tabbit.com/) ⭐️ 6.0/10

Meituan announced the launch of Tabbit 2.0, its AI browser, under the Chinese name “页问,” alongside a full-feature Linux version. The update adds a Codex CLI-based “local task mode” that lets users designate a local folder so the AI can run code and process large files on the machine without uploading them to the cloud. A “妙用” feature also lets users describe requirements in natural language to create desktop applications. The announcement provides no benchmarks, pricing details, or independent testing results.

telegram · zaihuapd · Dec 15, 07:02

**「Background」** Codex CLI is OpenAI&\#x27;s command-line coding agent, designed to run on a user&\#x27;s own machine rather than in a hosted sandbox. Horizon&\#x27;s October 13 digest reported user complaints that it installs a persistent, self-updating background daemon by default, with an undocumented flag \(\[features\] daemon\_auto\_start = false in ~/.codex/config.toml\) to disable it — the same tool that Meituan&\#x27;s 页问 now calls on for its local task mode.

**「Local execution shifts the privacy trade-off」** For users who handle large audio, video, or other bulky local files, Tabbit 2.0’s local task mode removes the need to upload them, addressing both bandwidth and privacy constraints; Linux users also get the full feature set rather than a reduced build. The trade-off is that the Codex CLI-based agent executes code on the machine with access to the folder the user designates, so users should limit that folder scope rather than grant broad disk access.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/48195">2026-10-13 — Codex CLI’s default background daemon draws user complaints</a></li>
<li><a href="https://www.ithome.com/1/041/919.htm">美团 AI 浏览器 Tabbit 2.0 上线，中文名“页问”同步启用 - IT之家</a></li>
<li><a href="https://www.chinaz.com/ainews/32909.shtml">美团发布AI浏览器Tabbit2.0“页问”，引入本地任务模式与零代码应用生成</a></li>

</ul>
</details>

**Tags**: `#AI browser`, `#local AI agents`, `#Codex CLI`, `#Linux`, `#Meituan`

---

<a id="item-tech-news-12"></a>
### [iOS 27.3 Reportedly Reopens iCloud Private Relay IP Leak via WebTransport](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 6.0/10

Security research team Mysk says iOS 27.3 has reintroduced a previously fixed iCloud Private Relay flaw in which WebTransport bypasses the relay and exposes the user&\#x27;s IP address. According to the report, Apple&\#x27;s change was meant to make WebTransport honor proxy settings and fail rather than bypass the proxy when no compatible proxy is available, but the same change also bypasses Private Relay. Mysk speculates that some of the original fix commits did not land in the branch that handled the proxy change. The report does not say whether Apple has acknowledged the issue or shipped a fix.

telegram · zaihuapd · Dec 15, 13:39

**「Background」** iCloud Private Relay is Apple&\#x27;s iCloud+ feature that hides a user&\#x27;s IP address from websites by routing traffic through intermediary relays. The issue described is a regression of an earlier fix meant to make WebTransport honor the device&\#x27;s proxy configuration: per Mysk, Apple&\#x27;s change made WebTransport fail rather than bypass a proxy when no compatible proxy is present, but the same change sidesteps Private Relay, and the researchers speculate that some commits from the original fix never landed in the branch handling the proxy change.

**「Impact」** For people who rely on iCloud Private Relay for IP-address privacy, the reported bypass means that privacy should not be assumed for WebTransport traffic on iOS 27.3 until Apple confirms a fix; other traffic is not described as affected.

**Tags**: `#iOS`, `#iCloud Private Relay`, `#privacy`, `#security vulnerability`, `#WebTransport`

---

<a id="item-tech-news-13"></a>
### [Microsoft to drop legacy BIOS support from new Windows Insider builds in 2027](https://blogs.windows.com/windows-insider/2026/12/14/announcing-new-builds-for-11-december-2026/) ⭐️ 6.0/10

Microsoft announced on December 14, 2026, that newly released Windows Insider preview builds will support only UEFI firmware starting in early January 2027. Devices using legacy BIOS, including first-generation Hyper-V virtual machines, will no longer receive or be able to boot new preview builds. Already released Windows versions are unaffected, and testers must use a UEFI-booted device or a second-generation Hyper-V VM to continue testing new builds.

telegram · zaihuapd · Dec 15, 16:18

**「Background」** UEFI is the firmware interface that succeeded the legacy BIOS, and it is the boot environment used by second-generation Hyper-V virtual machines; first-generation Hyper-V VMs still boot through legacy BIOS. Microsoft&\#x27;s change therefore targets the older firmware path rather than the Windows release itself.

**「Impact」** Windows Insiders running legacy BIOS hardware or first-generation Hyper-V VMs must move to UEFI hardware or a Generation 2 Hyper-V VM to keep receiving and booting new preview builds after the cutoff.

**Tags**: `#Windows Insider`, `#UEFI`, `#legacy BIOS`, `#platform deprecation`, `#virtualization`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Multi-Node Disaggregated Inference for Kimi K3.1 Pro on MI355X](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · Dec 16, 00:00

**「Background」** Multi-turn agentic workloads replay 100K+ token histories across many tool-use turns, making serving cost per token a total-cost-of-ownership problem. On a 2.8T-parameter hybrid MoE model such as Kimi K3.1 Pro, the author argues that single-node serving forces prefill and decode to share one parallelism layout and HBM pool, stranding compute at low concurrency and exhausting KV capacity under heavy load.

**「Solution」** The author&\#x27;s central move is to disaggregate prefill and decode into separately sized pools in vLLM, then specialize each phase. Prefill runs TP8 with DCP8 sequence sharding and EP8 to handle 1M-token contexts, while decode switches between a low-inter-token-latency regime \(DCP1, draft K=7\) and a throughput regime \(DCP8, K=4\), with a same-rail MoRI-IO handoff converting sequence-sharded KV into replicated decode state. Roughly 1.8 TB of host DRAM per node is pooled through MoRI-UMBP, supplying 62.2% of queried prefill tokens at c264, aided by Shortest-Prefill-First admission and load-aware routing. On the kernel side, removing TP collectives around MegaMoE EP8 and enabling Large-M 4-bit MXFP4 turned an initial 11% slowdown into a 14.7% median wall-time reduction on a 128K benchmark, while HBM deduplication preserved 44.73 GiB prefill and 72.60 GiB decode KV per GPU. The author reports 63.1M tokens/$ at 2P3D c264 and 335.3 tok/s/user at 1P1D c8, or +21.9% to +48.4% over overlapping single-node points; these are vendor-published InferenceX results at $1.50/GPU-hr, with synthetic acceptance curves for throughput sweeps and 97.88%–98.33% GSM8K strict match under real sampling.

**「Takeaway」** The author&\#x27;s broader thesis is that tokens-per-dollar gains come from co-designing phase-specific parallelism, the memory hierarchy, and request scheduling rather than forcing one layout onto both prefill and decode. Disaggregation helps most when host memory replaces GPU recomputation and kernel changes recover the HBM capacity those optimizations consume.

**Tags**: `#disaggregated inference`, `#vLLM`, `#MoE serving`, `#AMD MI355X`, `#KV cache`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache nightly RBLN NPU wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 6.0/10

A nightly LMCache wheel for Rebellions RBLN NPUs, built from the dev branch against torch-rbln 0.12.0 and torch 2.13.0+cpu. It provides a platform-specific package for environments that already have the RBLN compiler and runtime installed.

github · github-actions\[bot\] · Dec 15, 09:05

**「Problem Solved」** Running LMCache on RBLN NPUs requires a compatible combination of PyTorch, torch-rbln, rebel-compiler, and the RBLN driver. This wheel provides a version-aligned package while leaving those vendor dependencies host-owned, so they are not bundled and must already be present in the target environment.

**「Ecosystem context」** LMCache describes itself as a KV cache management layer for LLM inference, with work spanning cache reuse, offloading, compression, and serving optimization; it also frames KV cache as memory that can move across workers, engines, and deployment modes for distributed inference \[tool-1-1\]\[tool-1-2\]. Integration guidance shows it fitting into an inference stack with vLLM by looking up and injecting cached KV chunks for reused input \[tool-1-3\]. This nightly wheel extends LMCache packaging to Rebellions&\#x27; RBLN NPU stack. torch-rbln is a PyTorch extension for RBLN compute, while rebel-compiler is required but installed separately from the RBLN package index \[tool-2-2\]\[tool-2-3\]. Because torch-rbln, rebel-compiler, and the driver remain host-owned, the release notes describe no new caching feature; it is a platform-specific build artifact whose main ecosystem signal is reach into a non-GPU accelerator, with nightly-build caveats.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://www.cloudspress.com/what-is-lmcache-and-how-does-it-fit-into-an-llm-inference-stack/">What Is LMCache ? KV Cache Reuse in an LLM Inference Stack</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#RBLN NPU`, `#nightly release`, `#packaging`

---

<a id="item-ai-projects-2"></a>
### [LMCache Nightly ROCm 7.2 Wheels](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 5.0/10

LMCache published nightly ROCm 7.2 wheels built from \`dev\` for AMD Instinct MI300X/MI325X and MI350X/MI355X, ABI-matched to the upstream vLLM ROCm container \(torch 2.13, cp312\).

github · github-actions\[bot\] · Dec 15, 08:36

**「Problem Solved」** It reduces packaging and compatibility friction for LMCache on AMD GPUs: engineers can install a prebuilt wheel instead of building from source, and the ABI match is intended to avoid runtime mismatches with the upstream vLLM ROCm container.

**「Background &amp; Impact」** LMCache is positioned as a vendor-neutral KV cache layer for LLM serving: it can sit under multiple open-source serving engines, inference frameworks, hardware vendors, and storage systems \(tool-1-2\), and its broader goal is to turn KV cache into AI-native memory that can be stored, compressed, searched, and reused across a cluster \(tool-1-3\). The nightly-rocm artifact extends that layer to AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\) with ROCm 7.2 wheels built from dev on 2026-12-15. The wheels are ABI-matched to the upstream vllm/vllm-openai-rocm image \(torch 2.13, cp312\), so the practical impact is packaging and platform reach rather than a new cache algorithm or serving feature: it gives AMD/vLLM users an automated, prebuilt path to test LMCache without building ROCm binaries themselves. This fits a wider pattern in which KV cache is treated as dedicated infrastructure for distributed inference; AMD&\#x27;s ROCm ecosystem has separately described ROCm AMD Infinity Context as using RDMA-capable network-attached storage as a KV cache tier for prefill data \(tool-1-1\). LMCache&\#x27;s ROCm nightly is narrower—a wheel tied to a specific container ABI—but it helps keep the vendor-neutral KV cache layer usable across hardware vendors.

<details><summary>References</summary>
<ul>
<li><a href="https://rocm.blogs.amd.com/software-tools-optimization/amd-infinity-context/README.html">Introducing ROCm ™ AMD Infinity Context: A Purpose-Built KV Cache ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#ROCm`, `#vLLM`, `#AMD Instinct`, `#nightly build`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Nvidia Pauses China Shipments of Four Export-Compliant AI Chips](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/) ⭐️ 7.0/10

Reuters, citing two people familiar with the matter, reported that Nvidia has told Chinese customers it is pausing shipments of four AI chips that comply with U.S. export rules, including the L20, RTX Pro 5000 and RTX Pro 6000D. The report said Nvidia also canceled a planned small-batch December delivery of the RTX Pro 5500; the reason for the pause and how long it will last were not known.

telegram · zaihuapd · Dec 15, 06:31

**「Background」** The four affected products are high-end workstation graphics cards that Nvidia had positioned as compliant with U.S. export limits for China; the RTX Pro 5500, for example, was introduced in September as a new China-compliant model.

**「Impact」** Chinese AI developers and cloud providers that planned to use these Nvidia models face delayed access to compliant chips, with no announced timeline for resumption.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techpowerup.com/355841/nvidia-halts-rtx-pro-5500-and-rtx-pro-6000d-shipments-to-china">NVIDIA Halts RTX PRO 5500 and RTX PRO 6000D Shipments to China</a></li>
<li><a href="https://videocardz.com/newz/nvidia-reportedly-halts-rtx-pro-5500-and-rtx-pro-6000d-shipments-to-china">NVIDIA reportedly halts RTX PRO 5500 and RTX PRO 6000D ...</a></li>

</ul>
</details>

**Tags**: `#英伟达`, `#中国`, `#AI芯片`, `#美国出口管制`, `#半导体供应链`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [GPT-6 Cyber and Dynamic Weird Machine Programming](https://x.com/OpenAI/status/2132963443158511930) ⭐️ 8.0/10

OpenAI says GPT-6 Cyber reliably achieved code execution on a live NGINX test server under heavy load by adapting an exploit while it ran; the original script failed under the same conditions. OpenAI describes the approach as “dynamic weird machine programming,” in which a model customizes an exploit for a live target as it assesses runtime state. The post argues this could reduce attackers’ need for a single exploit that works across every configuration. For defenders, OpenAI frames exploit reliability across real deployments as an input to patch prioritization, using a rough impact estimate: how reliably the exploit works × how many systems are exposed × how important those systems are. OpenAI says faster AI-driven exploit adaptation could let attackers reach more systems sooner, while defenders can use the same capabilities to test exposure and prioritize fixes. The post is a promotional summary and does not provide the underlying technical evidence in the excerpt.

twitter · OpenAI · Dec 15, 22:18

**「Background」** OpenAI’s December 15, 2026 post follows its earlier GPT-6 Cyber rollout. A November 6, 2026 Horizon digest entry recorded OpenAI announcing GPT-6 Cyber as a security-focused model, initially limited to some Daybreak Red customers with plans to widen access \[tool-1-1\]. A November 26 digest entry, citing The Information, reported that OpenAI was framing cybersecurity as a potentially larger business than coding and expanding its Daybreak trusted-access program \[tool-1-2\]. That context matters because the current post makes a specific operational claim—runtime adaptation of an exploit against a live NGINX test server—rather than announcing a general model capability.

The linked OpenAI write-up describes the same NGINX HTTP/2 vulnerability test and says GPT-6 Cyber achieved code execution in every trial under conditions where a conventional exploit consistently failed \[tool-2-1\]. The post itself says the model achieved code execution “under heavy load” by adapting the exploit as it ran, while the original script failed under the same conditions. It introduces “dynamic weird machine programming” as customizing an exploit for a live target while assessing runtime state, and connects the work to a rough impact estimate: exploit reliability × number of exposed systems × system importance.

The post is a promotional summary; the supplied excerpt does not include trial counts, technical methodology, patch details, or independent validation. No community comments were available in the supplied item, so no public discussion is captured here.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/OpenAI/status/2118390190246879554">2026-11-06 — OpenAI Announces GPT-6 Cyber Security Model</a></li>
<li><a href="https://www.theinformation.com/newsletters/ai-agenda/openais-roadmap-making-cyber-bigger-coding-remains-blurry">2026-11-26 — OpenAI positions cybersecurity as bigger than coding, expands GPT-6 Cyber access</a></li>
<li><a href="https://openai.com/index/dynamic-weird-machine-programming/">Dynamic Weird Machine Programming | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#exploit automation`, `#vulnerability management`, `#OpenAI`

---

<a id="item-twitter-news-2"></a>
### [Anthropic survey reports Claude users see AI handling 44% of work tasks](https://x.com/AnthropicAI/status/2132984869160423438) ⭐️ 7.0/10

Anthropic said in a post dated Dec. 15, 2026 that its recent survey of Claude users found workers believe AI could autonomously complete 44% of their work tasks, up from 36% in April. The company also said workers were less optimistic than business owners that AI would have a positive effect on their pay, and that in external surveys workers tend to express heightened concern about job loss. The post is a brief summary of survey findings and does not include methodology, sample size, or a definition of autonomous task completion; it reflects Claude users rather than the general workforce. No community comments were available.

twitter · Anthropic · Dec 15, 23:43

**「Background」** Anthropic&\#x27;s post reports that, in its recent survey of Claude users, workers estimated AI could autonomously complete 44% of their work tasks, up from 36% in April. It also says workers were less optimistic than business owners that AI would positively affect their pay, and that in external surveys workers tend to express heightened concern about job loss. The post frames these as survey findings; it does not define &quot;autonomously,&quot; give a margin of error, or break out the respondent mix.

Anthropic&\#x27;s December 2026 Economic Index report provides relevant methodological context: it describes a sample of about 17,650 employed survey respondents from April to October 2026, linked to their Claude chat, Cowork, and Claude Code use from October 7 to November 13, 2026. That helps explain the basis for comparing April with later responses, though the post itself does not explicitly cite the report or detail how the 44% and 36% figures were calculated.

No community comments were available with the item, so there is no additional public discussion to summarize. The key context is that the headline number is a self-reported estimate of what AI &quot;could&quot; do, not a direct measurement of tasks actually completed autonomously.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/economic-index-december-2026-report">Anthropic Economic Index report: Undercurrents \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI`, `#labor market`, `#Anthropic`, `#survey`, `#future of work`

---

<a id="item-twitter-news-3"></a>
### [Anthropic: AI Has Not Yet Visibly Shifted US Unemployment or Pay](https://x.com/AnthropicAI/status/2132984866165723609) ⭐️ 7.0/10

Anthropic said that, so far, AI has not visibly affected US unemployment or hourly pay overall. In a post dated December 15, 2026, the company noted that occupations with both higher and lower exposure to AI have generally shown similar trends since 2022.

The post added a caveat: some indicators suggest a weaker job market for young college graduates in AI-exposed occupations. Anthropic did not provide further details in the post itself.

twitter · Anthropic · Dec 15, 23:43

**「Background」** Anthropic’s post reports a labor-market finding: so far, AI has not visibly affected overall US unemployment or hourly pay, and occupations with both more and less AI exposure generally show similar trends since 2022. The post adds a caveat that some indicators suggest a weaker job market for young college graduates in AI-exposed occupations.

The post is tied to Anthropic’s research on measuring “observed” AI exposure. That work argues AI is far from its theoretical capability, with actual coverage remaining a fraction of what is feasible, and notes that occupations with higher observed exposure are projected by the BLS to grow less through 2034 \(tool-1-1\). Anthropic’s December 2026 Economic Index report also tracks real hourly pay growth by occupation and AI exposure \(tool-1-2\). Outside commentary describes the underlying March 2026 paper by Maxim Massenkoff and Peter McCrory as finding that AI may be bending the entry-level hiring curve before it shows up as layoffs \(tool-1-3\).

No community comments were available with the item, so there is no community discussion to summarize.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/labor-market-impacts">Labor market impacts of AI : A new measure \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/research/economic-index-december-2026-report">Anthropic Economic Index report: Undercurrents \ Anthropic</a></li>
<li><a href="https://rogadigital.com/insights/anthropic-labour-market-hiring-signal/">The hiring signal in Anthropic &#x27;s labour - market paper · Roga Digital</a></li>

</ul>
</details>

**Tags**: `#AI labor market`, `#unemployment`, `#AI exposure`, `#research`, `#Anthropic`

---

<a id="item-twitter-news-4"></a>
### [Anthropic Economic Index: AI-exposed US industries show 20% productivity growth since 2022](https://x.com/AnthropicAI/status/2132984863087059173) ⭐️ 7.0/10

Anthropic&\#x27;s Economic Index reports that US industries more exposed to AI, such as software and banking, have become 20% more productive since 2022. Less-exposed industries saw only 3% productivity growth over the same period. Anthropic says AI is likely one cause of the shift among several. The post presents the headline comparison but does not include methodological detail.

twitter · Anthropic · Dec 15, 23:43

**「Background」** Anthropic’s Economic Index post summarizes a US comparison: workers in AI-exposed industries such as software and banking have become 20% more productive since 2022, while less-exposed industries recorded 3% productivity growth over the same period. The post presents AI as likely one cause among several, not as the sole explanation, and the post itself is brief and does not lay out methodology.

Background: the Anthropic Economic Index is an Anthropic research initiative that tracks how Claude is used across occupations, tasks, and geographies to study AI’s economic effects \(tool-2-2\). A LinkedIn post describing the initiative said it drew on millions of anonymized Claude conversations and found usage concentrated in software development and technical writing \(tool-2-3\). A related Anthropic Economic Index report page cited a longer-run comparison: labor productivity growth since 2012 was about 51% in AI-exposed industries and about 9% in others, with the gap widening to about 43 percentage points and running above 2012–2019 and 2020–2024 trends since 2025 \(tool-2-1\). That longer-run framing is context for the post’s 2022-onward comparison, not a restatement of the same figures.

Community discussion: no community comments were available at the time of collection.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/economic-index-december-2026-report">Anthropic Economic Index report: Undercurrents \ Anthropic</a></li>
<li><a href="https://aiwiki.ai/wiki/anthropic_economic_index">Anthropic Economic Index | AI Wiki</a></li>
<li><a href="https://www.linkedin.com/posts/mariusvetrici_introducing-the-anthropic-economic-index-activity-7340794051773849600-VvBd">Anthropic Economic Index : AI usage in occupations | LinkedIn</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI economics`, `#productivity`, `#research`, `#industry impact`

---

<a id="item-twitter-news-5"></a>
### [Google Lyria 4: Segment-Level Music Editing, Audio Input, and $0.10 API Requests](https://x.com/dotey/status/2132966147548983793) ⭐️ 7.0/10

According to the post, Google DeepMind announced Lyria 4 on December 15, a music model whose main advance over the previous generation is editable generation: after a song is created, users can rewrite a specific section, swap an instrument, or change the genre while preserving melody and vocals. It is available in Google Flow Music and the Gemini API, with an early preview in the Gemini App for Google AI Ultra subscribers.

Lyria 4 first produces an outline covering intro, verse, chorus, and bridge with timing, tempo, instruments, and lyrics. Users can then request changes to one section by chat while leaving the rest intact. Songs can range from 45 seconds to 5 minutes. Users can also start from their own audio—a drum beat, guitar fragment, or phone-recorded hum—and have Lyria 4 turn the hum into an instrument or build a full song around the recording. A lyrics-translation feature can convert a song into another language while keeping timbre and melody; the listed languages are English, Spanish, French, Italian, Portuguese, and Japanese, with no Chinese. The previous Lyria 3.5 could generate up to about 3 minutes in one pass and could not be edited afterward, but it could score images, which Lyria 4 cannot do.

For creators, Flow Music offers a free tier with daily credits and unlimited downloads, plus paid plans starting at $8 per month; Google AI Plus, Pro, and Ultra memberships each include a tier. Developers use the Gemini API or AI Studio, which has no free tier and charges $0.10 per request regardless of song length. Each edit also counts as a request: generating, editing a section, and extending would cost $0.30. Lyria 3.5 was priced at $0.08 per song. The API currently accepts only instrumental recordings and rejects singing, speech, or humming, which Google says is to prevent imitation of real voices. Ultra users are receiving the Gemini App preview in batches starting today, with editing features expected in the coming months.

On copyright, Google says training used YouTube and Google materials it had rights to use under service terms, agreements, and law, without specifying the material. Artist names in prompts are treated only as broad style references; in the API, requests mentioning certain artists or songs are blocked. Generated results are also compared against existing works and filtered. Every song carries an inaudible SynthID watermark that anyone can check by uploading audio to the Gemini App or the SynthID detection site. Flow Music terms state that Google does not claim ownership of the songs, but users are responsible for whether their use infringes.

The post compares Lyria 4 with Suno and ACE Music: Suno v6, released in September, already supports editing a section, changing a lyric, and using recordings as source material, but v6 is paid-only, with Pro at $10 per month and a maximum of 20 downloads per month. Google did not publish any audio-quality benchmark scores for Lyria 4. On Artificial Analysis&\#x27;s blind-listening leaderboard for vocal songs, Lyria 4 was not yet listed; Lyria 3.5 ranked seventh, behind ACE Music&\#x27;s cloud v1 and Suno v6. ACE Music open-sourced a locally runnable v1 Flash on December 11. On the same day, Google shut down the real-time music interface Lyria RealTime, so Lyria 4 cannot generate while someone plays; for real-time accompaniment, the post points to Magenta RealTime 3, open-sourced on December 8.

Google acknowledged that short local edits in dense arrangements, fine mixing, complex time signatures, and pronunciation in some languages still need improvement. Uploaded vocals vary by product and region, and the API does not support them for now. The post says Google did not specify how many Flow Music credits each Lyria 4 song costs or whether the free tier can use it; as of publication, the Flow Music homepage still listed Lyria 3.5. The post links to the official blog and API documentation and pricing.

twitter · 宝玉 · Dec 15, 22:28

**「Background」** Lyria 4 is the newest model in Google DeepMind&\#x27;s Lyria music-generation line. The item, a Chinese-language X post by @dotey, reports a December 15, 2026 launch and emphasizes a shift from one-shot generation to iterative editing: users can rewrite a section, swap an instrument, or change genre while preserving melody and vocals. Google&\#x27;s launch post confirms availability in Flow Music, AI Studio, the Gemini API, and the Gemini app, and describes the model as built to work like a collaborator in the studio \[tool-2-1\]. The official model page lists 48 kHz stereo output, songs up to five minutes, instrumental audio references, and iterative song and stem editing \[tool-2-3\].

The item frames Lyria 4 as an editing-first upgrade over Lyria 3.5, which it says topped out around three minutes, could not be revised after generation, and could generate from images, a capability the new model drops. API pricing is reported at $0.10 per request regardless of song length, with each edit billed as another request, compared with $0.08 per song for Lyria 3.5. Access is split between Flow Music for creators, the Gemini API and AI Studio for developers with no free tier, and an Ultra-only preview in the Gemini app. According to the item, the API initially accepts only instrumental audio references and rejects singing, speech, or humming.

The report also places Lyria 4 against Suno v6, which it says already offered section editing but only for paying users, and against ACE Music&\#x27;s models. It notes that Google published no quality benchmarks for Lyria 4 and that Artificial Analysis had not yet ranked it. On copyright, Google says training used YouTube and other material it was entitled to use, applies SynthID watermarking, and blocks some artist or song references in the API; Flow Music&\#x27;s terms reportedly do not claim ownership of generated songs but leave infringement liability with users.

No community comments were supplied with the item, so this background cannot reflect user reaction, independent hands-on testing, or community debate.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/">Lyria 4 : AI music generation and co-production</a></li>
<li><a href="https://aistudio.google.com/docs/models/lyria-4">Lyria 4 - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**Tags**: `#AI music`, `#Google DeepMind`, `#Lyria 4`, `#Gemini API`, `#generative AI`, `#product launch`

---

<a id="item-twitter-news-6"></a>
### [Anthropic moves Economic Index to monthly releases](https://x.com/AnthropicAI/status/2132984876642996438) ⭐️ 6.0/10

Anthropic announced that it is now releasing its Economic Index data on a monthly cadence, with data going back to 2024. The company said the change is intended to track how these effects change over time, and pointed readers to the latest data release via a link. The post itself is a brief update and does not include further methodological detail. No community comments were available.

twitter · Anthropic · Dec 15, 23:43

**「Background」** Anthropic said in the post that it is moving its Economic Index data to a monthly release cadence, with data going back to 2024, and pointed readers to the latest data release. The index is Anthropic’s public research effort to map AI adoption; a December 2026 data release page says the monthly series covers data through October 2026 \[tool-2-1\], while the index site describes tools for exploring Claude usage across US states and hundreds of occupations and for tracking whether work is augmented or automated \[tool-2-2\]. An earlier Economic Primitives report, dated January 15, 2026, discussed shifts between augmented and automated use on Claude.ai, including a move back toward augmentation in November 2025 data \[tool-2-3\]. No community comments were available on the post.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/economic-index-data-release-december-2026">Anthropic Economic Index data release: December 2026</a></li>
<li><a href="https://www.anthropic.com/economic-index">The Anthropic Economic Index \ Anthropic</a></li>
<li><a href="https://assets.claude.com/82fce012122e850bdfb7eecb1feb73800f01c213.pdf">The Anthropic Economic Index report: Economic Primitives</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI economics`, `#data release`, `#Economic Index`

---

<a id="item-twitter-news-7"></a>
### [Anthropic: AI beliefs may be shifting US college major choices](https://x.com/AnthropicAI/status/2132984872176157102) ⭐️ 6.0/10

Anthropic posted that beliefs about AI appear to be influencing students’ career plans. According to the post, enrollment in computing majors at four-year US colleges has fallen nearly 20% from its 2024 peak, while health and engineering majors have become more popular. The post frames this as students becoming less likely to choose majors that lead to jobs in AI-exposed industries. The tweet does not provide a source or further data for the enrollment figures, and no community comments were available.

twitter · Anthropic · Dec 15, 23:43

**「Background」** Anthropic&\#x27;s post is a short observation rather than a full study. It says students are becoming less likely to choose majors that lead to jobs in AI-exposed industries, citing a nearly 20% decline in computing enrollment at four-year US colleges since the 2024 peak, while health and engineering have become more popular. The same statistic appears in Anthropic&\#x27;s December 2026 Economic Index report, which says computing enrollment fell almost 20% since 2024 after years of growth and notes that 2026 data is preliminary. The tweet text itself does not substantiate the figure with underlying data or methodology, and its wording \(&\#x27;seem to shape&\#x27;\) frames the career shift as an observed association rather than a proven causal effect. No community comments were available. For broader context, separate coverage has documented wider enrollment pressures in US higher education: NPR reported a 15% decline in overall enrollment between 2010 and 2021 and fewer high-school seniors, while the New York Times reported a 10% drop in new science Ph.D. enrollment. Those trends do not by themselves explain the computing-major shift.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/11/20/us/phd-enrollment-sciences-declines.html">New Ph.D. Enrollment in the Sciences Dropped 10 Percent Under...</a></li>
<li><a href="https://www.npr.org/2025/01/08/nx-s1-5246200/demographic-cliff-fewer-college-students-mean-fewer-graduates">U . S . colleges face enrollment drop, fewer high school seniors : NPR</a></li>
<li><a href="https://www.anthropic.com/research/economic-index-december-2026-report">Anthropic Economic Index report: Undercurrents \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI-labor-market`, `#education`, `#career-trends`, `#anthropic`, `#industry-observation`

---

<a id="item-twitter-news-8"></a>
### [Anthropic Shares Seven Principles for Legislating Embedded Evaluators at Frontier AI Labs](https://x.com/AnthropicAI/status/2132954170550554648) ⭐️ 6.0/10

Anthropic posted that embedded evaluators can give labs a way to provide transparency about model safety and capabilities. The company said it is sharing seven principles intended to support policymakers in developing effective legislation that would mandate evaluators at frontier labs. The tweet links to an external document but does not itself detail the seven principles.

twitter · Anthropic · Dec 15, 21:41

**「Background」** Anthropic’s Dec. 15, 2026 post frames embedded evaluators as a transparency mechanism: outside evaluators embedded in a lab could give policymakers and the public a clearer view of model safety and capabilities. The company says it is publishing seven principles to help lawmakers design legislation that would mandate such evaluators at frontier labs. The post itself is short and links out for detail; it does not name the principles, define evaluator access, or specify how a mandate would be enforced.

Related precedents: An earlier Horizon digest \(Oct. 16, 2026; digest date\) summarized Anthropic saying it had committed to evaluator assessment of its safety practices and had given a METR team employee-like access \[tool-2-1\]. A later Horizon digest \(Oct. 23, 2026\) summarized OpenAI saying it had invited METR and Redwood Research to pilot an embedded evaluation of its internal monitoring system, with deep infrastructure access over three weeks \[tool-2-2\]. These are archived summaries, not independent verification, but they show the concept was already being tested in various forms before this post.

Policy context: Former OpenAI and Anthropic safety employees have been pushing lawmakers to slow frontier AI development, arguing competitive pressure inside labs has undermined safety efforts \[tool-1-1\]. Anthropic CEO Dario Amodei’s site lists a “Proposed Principles for AI Legislation” section alongside “Voluntary Actions Taken by Anthropic Towards These Principles” \[tool-1-2\]. The Guardian’s live coverage reported that Anthropic delayed its next model by at least six weeks to work on safety and security, and that Amodei outlined proposed principles for AI legislation \[tool-1-3\]. A separate Horizon digest dated Dec. 1, 2026 summarized Amodei saying Anthropic would not use a newly trained frontier model for successor research during its first 14 days and had delayed next-generation pretraining from November to January—at least six weeks—as a proactive safety measure, not because of an incident \[tool-2-3\].

Taken together, the post is best read as Anthropic’s contribution to an active debate over external scrutiny of frontier labs, not as a detailed legislative proposal in the tweet itself. The actual principles and any implementation details would need to be checked in the linked document, which is not included in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/">Ex-OpenAI and Anthropic safety insiders turn to... | TechCrunch</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://www.theguardian.com/business/live/2026/nov/30/stock-markets-worst-month-since-march-tech-stocks-nasdaq-ftse100-latest-news-updates">Anthropic delays next AI model to work on safety and... | The Guardian</a></li>
<li><a href="https://x.com/AnthropicAI/status/2110784662071398807">2026-10-16 — Anthropic grants METR employee-like access for third-party safety evaluation</a></li>
<li><a href="https://x.com/OpenAI/status/2113298833392496746">2026-10-23 — OpenAI announces METR and Redwood Research embedded evaluation</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">2026-12-01 — Anthropic Sets 14-Day Frontier-Model Limit and Delays Pretraining</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#AI safety`, `#evaluations`, `#Anthropic`, `#AI governance`

---