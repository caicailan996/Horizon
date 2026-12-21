---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

> From 34 items, 19 important content pieces were selected

---

**Technology News**
1. [Gemini flaw let anyone watch a live feed of chat titles](#item-tech-news-1) ⭐️ 8.0/10
2. [SemiAnalysis analyzes Inner Mongolia’s 34GW datacenter constraints](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux 7.4 released with sched-ext lazy preemption and BPF loop verification](#item-tech-news-3) ⭐️ 8.0/10
4. [Emby Server Subtitle Endpoint Flaw Enables Unauthenticated RCE](#item-tech-news-4) ⭐️ 8.0/10
5. [Canvas Browser puts webpages on an infinite canvas instead of tabs](#item-tech-news-5) ⭐️ 7.0/10
6. [TypeScript Content Mapper API Proposal Draws ORM and AI Debate](#item-tech-news-6) ⭐️ 7.0/10
7. [LEXUGE/robotic: Open-source tool to block Anthropic crawler traffic](#item-tech-news-7) ⭐️ 7.0/10
8. [Datasette Lite released as an npm Web Component](#item-tech-news-8) ⭐️ 7.0/10
9. [China&\#x27;s MSS: Optimizely flaw used to inject code on 178 sites](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI study finds 43% unclear on Codex agent actions](#item-tech-news-10) ⭐️ 7.0/10
11. [DeepSeek 3FS Repost Draws Performance Skepticism](#item-tech-news-11) ⭐️ 6.0/10
12. [40C3 Schedule Posted, With Fil-C Memory Safety Session Highlighted](#item-tech-news-12) ⭐️ 6.0/10
13. [Cloudflare blocks reported by privacy-hardened Firefox users](#item-tech-news-13) ⭐️ 6.0/10
14. [NVIDIA AI account calls research limits confusing, backs open source](#item-tech-news-14) ⭐️ 6.0/10
15. [MITNC-1.0 License Adds Anthropic Exclusion to MIT Terms](#item-tech-news-15) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache Ships Nightly ROCm 7.2 Builds](#item-ai-projects-1) ⭐️ 7.0/10
2. [LMCache nightly RBLN NPU wheel](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache Nightly: CUDA 13.0 Wheels \(2026-12-20\)](#item-ai-projects-3) ⭐️ 5.0/10

**Financial News**
1. [Qualcomm Confirms Global Layoffs, Sources Say About 7% of Staff Affected](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Gemini flaw let anyone watch a live feed of chat titles](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 8.0/10

A security researcher&\#x27;s writeup describes a Google Gemini flaw that let anyone view a live feed of users&\#x27; chat titles, according to the account of the disclosure. Commenters on the report say the issue took roughly 70 days to fix and reference a $31,337 bug bounty, and the account does not establish whether the exposed feed covered only consumer @gmail.com accounts or also corporate Gemini tenants. The disclosure concerns chat titles rather than message contents, and the available material does not detail the underlying mechanism or confirm independent verification.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**「Background」** Gemini&\#x27;s Punctual task-update feed is the stream that pushes chat-title changes to a client, and the writeup found it served those updates across accounts — including to signed-out clients — so no user ID, chat link, or Google account was needed to watch them; the issue was fixed on Nov. 19, 2026. Horizon&\#x27;s November 3 digest reported a comparable AI-chat exposure, in which a crafted ChatGPT share link could execute code inside a logged-in user&\#x27;s session and read private conversations until OpenAI fixed it and classified it P1.

**「Impact」** Titles are metadata, so the leak is narrower than a full conversation disclosure, but they can still reveal what topics users asked about. Organizations running Gemini through corporate or Cloud accounts have a concrete reason to confirm with Google whether their tenants were in scope, which is the check one commenter said they would raise with their account representatives.

**「Community Discussion」** Commenters questioned how a simple exposure reached production at a company with Google&\#x27;s reputation, and one called a reported 70-day remediation timeline excessive. Debate also split over scope and incentives: whether the feed extended beyond consumer accounts to corporate Cloud or VPC tenants, and whether a $31,337 bounty is too low for a potentially consequential privacy issue.

<details><summary>References</summary>
<ul>
<li><a href="https://www.parameter.ai/labs/we-found-a-gap-at-openai">2026-11-03 — ChatGPT Share-Link Flaw Allowed Account Takeover</a></li>
<li><a href="https://paul.koeck.dev/writeups/gemini-chat-titles">How I Got a Live Feed of Everyone’s Gemini Chat Titles</a></li>
<li><a href="https://news.lavx.hu/article/gemini-chat-titles-leaked-across-accounts-through-punctual-task-updates">Gemini chat titles leaked across accounts through Punctual ...</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Google Gemini`, `#privacy`, `#AI chat`, `#bug bounty`

---

<a id="item-tech-news-2"></a>
### [SemiAnalysis analyzes Inner Mongolia’s 34GW datacenter constraints](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 8.0/10

SemiAnalysis published an analysis of Inner Mongolia&\#x27;s 34GW datacenter market and the infrastructure constraints shaping it, authored by Everlyn Tan. The article&\#x27;s preview frames the region around busy racks, full substations, the world&\#x27;s tallest cooling tower, and a large pipeline described as waiting on chips, power, and land. Only this brief teaser was available, so the analysis&\#x27; specific figures, project names, and conclusions are not verifiable from the supplied material. No capacity, timing, or vendor claims beyond the 34GW market figure should be treated as established here.

rss · Semianalysis · Dec 20, 05:34

**「Background」** Horizon&\#x27;s September 26 digest summarized an earlier SemiAnalysis data model that mapped over 1,000 Chinese AI datacenter facilities and tracked how the national “Eastern Data Western Compute” policy shifted capacity westward; Horizon&\#x27;s November 8 digest then summarized a field report from Inner Mongolia that documented a wind-powered 800MW AI campus, with 120MW built within a year. By November, the China Datacenter Model put Ulanqab at roughly 25GW and Inner Mongolia at roughly 34GW committed—higher than previously reported figures—while counting only about 4GW as delivered and treating land- and power-quota-stage projects as committed.

**「Impact」** For AI infrastructure developers and their chip suppliers, only about 4 GW of the roughly 34 GW of datacenter capacity committed in Inner Mongolia had been delivered as of November 2026, according to SemiAnalysis&\#x27;s building-level analysis — meaning most of the announced pipeline cannot yet be scheduled against as live capacity. The report points to chips, power, and land as the gating constraints, with substations described as full, so the pace of energizing the remaining ~30 GW depends on grid interconnection and accelerator supply rather than on construction alone.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/we-visited-chinas-stargate-in-inner">2026-11-08 — We Visited China’s 800MW Wind-Powered AI Data Center</a></li>
<li><a href="https://newsletter.semianalysis.com/p/the-chinese-ai-infrastructure-boom">2026-09-26 — SemiAnalysis Maps China’s AI Datacenter Boom with 1,000+ Facilities</a></li>
<li><a href="https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias">China’s West Texas: Inside Inner Mongolia’s 34GW Datacenter ...</a></li>
<li><a href="https://runtimewire.com/article/semianalysis-counts-about-4gw-of-inner-mongolia-s-estimated-34gw-data-center">SemiAnalysis counts about 4GW of Inner Mongolia’s estimated ...</a></li>
<li><a href="https://www.unite.ai/semianalysis-estimates-inner-mongolias-34-gw-data-center-pipeline/">SemiAnalysis Estimates Inner Mongolia’s 34 GW Data Center ...</a></li>
<li><a href="https://aiweekly.co/alerts/inner-mongolia-delivered-4gw-of-34gw-ai-datacenter-pipeline">Inner Mongolia Delivered 4GW of 34GW AI Datacenter Pipeline</a></li>

</ul>
</details>

**Tags**: `#datacenters`, `#AI infrastructure`, `#China tech`, `#energy`, `#semiconductors`

---

<a id="item-tech-news-3"></a>
### [Linux 7.4 released with sched-ext lazy preemption and BPF loop verification](https://lwn.net/Articles/1115143/) ⭐️ 8.0/10

Linus Torvalds released the Linux 7.4 kernel, describing &quot;a pretty big final week to cap off a big release.&quot; The release drew nearly 24,000 non-merge changesets from nearly 3,500 contributors, more than 1,000 of whom contributed for the first time. Notable changes include new close\_range\(\) options, support for lazy preemption and proxy execution in sched-ext schedulers, a steal-time-based governor for virtual-machine scheduling, improved loop verification for BPF programs, and the TCP ROCCET congestion-control algorithm. The announcement points to LWN&\#x27;s merge-window summaries and the KernelNewbies 7.4 page for detail.

rss · LWN.net · Dec 20, 21:16

**「Background」** Horizon&\#x27;s October 19 digest reported the release of Linux 7.3, a record-setting version with 18,765 non-merge commits from 3,021 developers; 7.4 now exceeds that with nearly 24,000 non-merge changesets from nearly 3,500 contributors. Two of 7.4&\#x27;s headline scheduler features had been aired earlier: Horizon&\#x27;s October 29 digest covered a sched\_ext microconference that examined proxy execution with BPF schedulers and paravirtualized scheduling in which host and guest schedulers cooperate, the same themes that appear in 7.4 as sched-ext lazy preemption and proxy-execution support and the steal-time-based virtual-machine scheduling governor.

**「What changes for VM operators and scheduler/BPF developers」** Operators using the new steal-time-based governor for virtual-machine scheduling can have guest scheduling decisions account for CPU time the host has taken away — steal time measures the time a processor is preempted by code outside the virtualized environment — instead of treating those cycles as ordinary idle time. Developers of sched-ext schedulers and BPF programs should re-test their code on 7.4, which adds lazy preemption and proxy execution support for sched-ext schedulers and changes BPF loop verification.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/1103426/">2026-10-29 — sched_ext microconference covers priority inversion, paravirtual scheduling</a></li>
<li><a href="https://lwn.net/Articles/1101143/">2026-10-19 — Linux 7.3 kernel released with record commit count</a></li>
<li><a href="https://www.researchgate.net/publication/328040379_Platform-Agnostic_Steal-Time_Measurement_in_a_Guest_Operating_System">Platform-Agnostic Steal - Time Measurement in a Guest Operating...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#sched-ext`, `#BPF`, `#virtualization`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Emby Server Subtitle Endpoint Flaw Enables Unauthenticated RCE](http://4.10.2.0/) ⭐️ 8.0/10

Emby Server&\#x27;s unauthenticated subtitle conversion endpoint is reported vulnerable to parameter injection into ffmpeg, according to a GitHub security advisory. The advisory states that a deterministic exploit chain verified on Emby Server 4.10.2.0 injects parameters that trigger a heap out-of-bounds write in the built-in AC-4 decoder, allowing attackers to create or truncate files on paths writable by the service user, reset configuration to re-enter the startup wizard, obtain administrator privileges, and finally execute code as the service account. Any deployment with the HTTP port reachable is said to be affected. These are advisory claims about a described verified chain rather than an independently confirmed disclosure, so no CVE identifier, fixed version, or patch availability is established here.

telegram · zaihuapd · Dec 20, 11:18

**「Why Emby&\#x27;s subtitle path reaches ffmpeg」** Emby Server handles subtitle conversion by passing requests to a bundled, customized FFmpeg build — the advisory identifies it as the 5.1-emby\_2023\_06\_25\_p6 fork — so attacker-supplied values can reach the encoder/decoder as arguments rather than staying inert subtitle data. Emby also ships every update, security patches included, only as a new release version and generally does not back-port patches to earlier major releases, which means existing installations remain on the vulnerable build until they move to a release that contains the fix.

**「Exposure and remediation」** Any Emby Server whose HTTP port is reachable can be attacked without credentials, and on 4.10.2.0 the reported chain does not stop at file writes: the configuration reset leads into the setup wizard, grants administrator rights, and ends with code execution as the service account. Emby clients connect directly to the server rather than through a cloud relay, so it is reachability of that port, not the use of Emby Connect, that determines who is at risk. The advisory as summarized here does not name a fixed version, so operators should restrict or firewall the HTTP port until vendor guidance or a patched release is available.

<details><summary>References</summary>
<ul>
<li><a href="https://emby.media/connect.html">Emby Connect - Emby</a></li>

</ul>
</details>

**Tags**: `#Emby`, `#remote code execution`, `#vulnerability disclosure`, `#ffmpeg`, `#security`

---

<a id="item-tech-news-5"></a>
### [Canvas Browser puts webpages on an infinite canvas instead of tabs](https://news.ycombinator.com/item?id=50975131) ⭐️ 7.0/10

Solo developer John released Canvas Browser, a free experimental macOS browser that places web pages on an infinite canvas rather than in tabs. Option+clicking a link opens a new page next to its source, and pages can be moved, resized, or zoomed out for an overview, while pressing SPACE enters a &quot;Focus mode&quot; for conventional single-page browsing. The app is built in Swift with a Rust canvas engine and Chromium for rendering, and it is currently limited to macOS 15 or later on Apple silicon; the developer calls multi-platform support his number one priority but has not shipped it.

hackernews · johndamaia · Dec 20, 09:50

**「Background」** Canvas Browser applies a UI pattern long established in sketching and diagramming software — the zoomable infinite canvas, where objects are placed and arranged in space rather than in a list \(tool-2-1, tool-2-3\) — to webpages, which browsers have conventionally organized as a flat tab strip. Its build is a Swift macOS app around a Rust canvas engine, with Chromium handling page rendering; the author describes it as a free, very early solo side project currently restricted to macOS 15+ on Apple silicon, with multi-platform support stated as the top priority.

**「Impact」** Anyone not running macOS 15 on an Apple silicon Mac cannot try the browser yet, and the developer has announced multi-platform support only as an intention, with no timeline or platform list. For those who can run it, the browser is positioned for deep research rather than replacing tabbed browsing, since the developer says it is not necessarily a better UX for everyone.

**「Community Discussion」** Commenters pointed to adjacent tools and designs rather than disputing the idea: quietbritishjim said Firefox&\#x27;s Tree Style Tabs covers a similar need while retaining normal browsing, and mosselman argued you often do not realize you are in a rabbit hole until you are already there, suggesting a toggle or infinitely nested child tabs instead of a separate mode. Others noted alternatives and extensions — utopiah recommended the cross-platform, open-source Tapestries project by Bob Stein, freakynit said he built a similar infinite-canvas interface for branching LLM chats and has open-sourced it, and iagiagiag asked whether the concept could run as a local server usable from any existing browser.

<details><summary>References</summary>
<ul>
<li><a href="https://koboyo.com/">Koboyo · Infinite Canvas</a></li>
<li><a href="https://thedrawingboard.app/">The Drawing Board — Infinite canvas for sketching, notes, and ideas</a></li>

</ul>
</details>

**Tags**: `#web browsers`, `#infinite canvas`, `#UI/UX`, `#Rust`, `#Chromium`

---

<a id="item-tech-news-6"></a>
### [TypeScript Content Mapper API Proposal Draws ORM and AI Debate](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

A technical essay proposes a TypeScript &quot;Content Mapper&quot; API that would let TypeScript developers define type-safe mappings to SQL, GraphQL, JSON, and similar formats, potentially reducing reliance on ORMs. The supplied metadata frames this as a forward-looking proposal rather than a confirmed official TypeScript feature or shipped release, and it provides no version, availability, or compatibility details.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**「Background」** Content Mappers are a first-party plugin system added in TypeScript 7.1, currently in beta, that lets developers dynamically define static types for non-TypeScript files such as SQL, CSS Modules, Vue and GraphQL and integrate them directly into tsc compilation. The essay builds on that mechanism, and existing tooling already depends on it: Reylo uses content mappers to import .sql files with full typing, and motherload uses them for typed data-file imports, with both requiring TypeScript 7.1 beta or later \(motherload also requires Node 24 or later\). Horizon&\#x27;s October 21 digest had separately reported that tsrs-informed optimizations were expected to make TypeScript 7.1 faster and leaner.

**「Impact」** If the API ships as described, the clearest practical effect would be less reliance on ORMs for typed database access: commenters argued that a SQL mapper covers most ORM use cases and would simplify the ORMs that remain. The Java precedent cited in the thread, Manifold, demonstrates the model can work as a compiler plugin that exposes type-safe inline SQL, JSON, GraphQL, and XML without code-generation build steps, but it does not establish that TypeScript has shipped anything comparable.

**「Community Discussion」** Commenters compared the idea to Java&\#x27;s Manifold library, which already provides type-safe SQL, GraphQL, JSON, and XML, and one argued the SQL mapper could reduce the need for many ORMs. Others debated TypeScript&\#x27;s AI-era advantage—strict types as a verification loop—while a skeptic questioned globally shared types across differing contexts as an anti-pattern.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/colinhacks/reylo">GitHub - colinhacks /reylo: Import .sql files into TypeScript with full...</a></li>
<li><a href="https://github.locker/colinhacks/motherload">motherload on GitHub ( colinhacks /motherload) — FAQ &amp; Similar...</a></li>
<li><a href="https://blog.cloudflare.com/typescript-rust-port/">2026-10-21 — Cloudflare&#x27;s Rust Port of TypeScript Aims at WASM and TS 7.1</a></li>
<li><a href="http://manifold.systems/">Manifold - plugs into Java , provides powerful features like Type - safe ...</a></li>
<li><a href="https://github.com/manifold-systems/manifold">GitHub - manifold -systems/ manifold : Manifold is a Java compiler...</a></li>
<li><a href="https://explore.market.dev/ecosystems/json/projects/manifold">manifold | Ecosystem Directory | market.dev</a></li>

</ul>
</details>

**Tags**: `#TypeScript`, `#type safety`, `#developer tooling`, `#SQL/ORM`, `#API design`

---

<a id="item-tech-news-7"></a>
### [LEXUGE/robotic: Open-source tool to block Anthropic crawler traffic](https://github.com/LEXUGE/robotic) ⭐️ 7.0/10

LEXUGE/robotic, an open-source tool for blocking Anthropic/AI crawler traffic, was posted to Hacker News. The discussion offered alternatives rather than an independent technical evaluation: AI-drop&\#x27;s author recommended their GPL tool for blocking misbehaving crawlers, and another commenter described fail2ban rules triggered by hidden broken links and repeated 404s. A commenter also asked why the repository appeared to have been removed after reaching the front page; that removal claim is a community assertion, not verified in the supplied material.

hackernews · ashbreaker · Dec 20, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50976255)

**「Background」** Robotic is a small open-source GitHub project at LEXUGE/robotic that ships an nftables ruleset and Cloudflare WAF rules for blocking Anthropic&\#x27;s registered ASNs and published crawler/service IP addresses \[tool-1-1\]\[tool-1-3\]. This gives site owners a network- and WAF-level option alongside crawler directives such as robots.txt, addressing the same AI-scraping concern that commenters discuss.

**「Business trade-off of blocking crawlers」** Blanket blocking removes AI crawler requests and their associated crawl costs, but it also removes any AI-referred traffic the site currently receives: businesses that block AI crawlers risk being invisible in AI-generated answers, while sites that continue allowing them absorb crawling costs and lose referral revenue \[tool-3-2\]\[tool-3-3\]. Because such blocking depends on crawler compliance with user-agent or robots.txt rules rather than technical enforcement, site owners who still want some AI-driven discovery may need to gate content selectively rather than block outright \[tool-3-1\].

**「Community discussion」** Commenters disagreed about whether blocking AI crawlers helps site owners: one argued businesses &quot;can&\#x27;t afford to be ignored by AI,&quot; while a writer said they may publish only half a post and gate the crux behind an &quot;I&\#x27;m human&quot; button because content scraping has sapped their motivation to write. The practical suggestions included AI-drop \(GPL\) for blocking misbehaving crawlers and fail2ban rules for honeypot 404s, while one commenter questioned the repository&\#x27;s apparent removal after it hit the front page.

<details><summary>References</summary>
<ul>
<li>LEXUGE ships &#x27;robotic&#x27; to block Anthropic networks via nftables</li>
<li>Block Anthropic Traffic: Robotic Blocklist Explained | explainx.ai Blog</li>
<li><a href="https://www.searchenginebasics.dev/crawling/should-you-block-ai-crawlers/">Should You Block AI Crawlers ? Pros, Cons &amp; Strategy</a></li>
<li><a href="https://www.linkedin.com/posts/smpandisubramanian_aisearch-smallbusinessmarketing-localseo-activity-7479379824550236160-yMs4">Blocking AI Crawlers Can Make Your Business Invisible | LinkedIn</a></li>
<li><a href="https://techxplore.com/news/2026-08-ai-website-traffic-websites-blocking.html">AI is eating website traffic , websites are blocking AI : Reliable...</a></li>

</ul>
</details>

**Tags**: `#AI crawlers`, `#web scraping`, `#robots.txt`, `#open source tools`, `#content licensing`

---

<a id="item-tech-news-8"></a>
### [Datasette Lite released as an npm Web Component](https://simonwillison.net/2026/Dec/20/datasette-lite-web-component/) ⭐️ 7.0/10

Simon Willison released a \`datasette-lite\` npm package that turns Datasette Lite — Datasette running entirely in the browser via Pyodide and WebAssembly — into a reusable Web Component, installable with npm or loadable directly from a CDN. A companion Datasette Lite Web Component configuration tool at lite.datasette.io/npm/ provides a UI for configuring Datasette Lite and generates copy-paste HTML that loads the component from UNPKG and displays the user&\#x27;s own data. Willison states that self-hosting Datasette Lite on your own site had until recently been an undocumented and convoluted process, which is the friction these releases address. The post presents the package and tool as released, without benchmark or adoption figures.

rss · Simon Willison · Dec 20, 22:50

**「Background」** Datasette Lite is a build of the server-side Datasette Python web application that runs entirely in the browser using Pyodide and WebAssembly, so no server process is required. Horizon&\#x27;s November 18 digest reported a complete rewrite of Datasette Lite that switched to service workers and let crafted URLs load a SQLite database, JSON, CSV, or SQL script and select among released Datasette versions from PyPI and more than 100 SQLite versions \[tool-1-2\]; the December 5 digest then covered a video walkthrough demonstrating the tool with remote CSV data and the datasette-maplibre plugin \[tool-1-1\]. What changed now is packaging: the source says self-hosting Datasette Lite had been undocumented and convoluted until this npm package and configuration tool made it embeddable as a reusable Web Component.

**「Impact」** Developers who want an in-browser SQL query interface can now embed Datasette Lite by pasting a snippet generated by the configuration tool or installing the package from npm, rather than reverse-engineering an undocumented self-hosting setup. Because the copy-paste snippet loads the component from UNPKG, pages using that path depend on that external CDN, while the npm route is the author&\#x27;s stated alternative for hosting the component yourself.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/4/datasette-lite/">2026-12-05 — Datasette Lite demo runs Datasette in-browser via WebAssembly</a></li>
<li><a href="https://simonwillison.net/2026/Nov/17/datasette-lite/">2026-11-18 — Datasette Lite rewritten with service workers to run full Datasette in-browser</a></li>

</ul>
</details>

**Tags**: `#Datasette Lite`, `#WebAssembly`, `#Pyodide`, `#Web Components`, `#Open Source`

---

<a id="item-tech-news-9"></a>
### [China&\#x27;s MSS: Optimizely flaw used to inject code on 178 sites](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 7.0/10

China&\#x27;s Ministry of State Security \(MSS\) disclosed that attackers exploited a vulnerability in the website optimization platform Optimizely to inject malicious code into the official websites of 178 organizations, including the BBC, CNN, HSBC, Zoom and IKEA. According to the MSS, the victims&\#x27; own servers were not compromised: the malicious script was delivered through Optimizely&\#x27;s official CDN alongside legitimate resources, and the payload was rewritten 26 times on the day of the incident. The disclosure says on-chain records show the attacker&\#x27;s wallet received multiple cryptocurrency payments, while it remains unknown how many bank card numbers and login credentials reached attacker servers. The account provides no CVE identifier, technical detail on the flaw, or independent confirmation, so the scope and mechanism rest on the MSS statement alone.

telegram · zaihuapd · Dec 20, 03:02

**「Background」** Optimizely is a website optimization platform whose JavaScript is embedded in customer pages and served from the vendor&\#x27;s own CDN. That arrangement means anyone who can alter the script inherits the trust of every page that loads it, which is why the source reports that the 178 affected organizations&\#x27; own servers were not breached even though the malicious payload was delivered alongside legitimate resources.

**「Impact」** Because the malicious script was delivered through Optimizely&\#x27;s official CDN, visitors to the 178 affected organizations&\#x27; sites could have had credentials or payment data captured without the sites&\#x27; own servers being breached; the source says the number of leaked bank card numbers and login credentials remains unknown. Organizations that load Optimizely&\#x27;s snippet should review the third-party code executing on their pages, since the incident shows control over that code rested with the vendor&\#x27;s CDN.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/dev_barron/178-organizations-served-malware-through-one-trusted-optimizely-snippet-6-third-party-script-471">178 organizations served malware through one trusted Optimizely ...</a></li>
<li><a href="https://wardenbit.com/posts/optimizely-supply-chain-attack-178-sites-third-party-script-risk/">178 Websites , One Marketing Script : The Optimizely Attack and...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#supply chain attack`, `#web security`, `#Optimizely`, `#malicious code injection`

---

<a id="item-tech-news-10"></a>
### [OpenAI study finds 43% unclear on Codex agent actions](https://thenextweb.com/news/openai-codex-research-decisions-human-oversight-study) ⭐️ 7.0/10

OpenAI&\#x27;s &quot;Staying in the loop&quot; study found that, in a quiz about their recent Codex sessions, researchers said they did not know what the coding agent had done in 43% of cases; attempts to answer correctly were right 45% of the time. The study covered 94 researchers, 540 multiple-choice questions, and 150,000 internal context windows from April to November. It also reported that Codex mentioned fewer than half of design decisions in final answers. OpenAI said many of the experiments were low-risk and that important results receive additional checks.

telegram · zaihuapd · Dec 20, 16:56

**「Background」** Horizon&\#x27;s December 15 digest reported that OpenAI had published a statement treating human understanding as a limit on AI capabilities, including steps to make models&\#x27; work easier to understand and evaluate, maintain human accountability, and keep research under human direction. The &\#x27;Staying in the loop&\#x27; study is an OpenAI attempt to test that oversight premise in practice: it quizzes researchers about what their Codex agent did in recent internal sessions.

**「Impact」** For developers and teams using Codex, the reported gap suggests that reviewing only the agent&\#x27;s final answer may miss many design decisions, while OpenAI says it adds extra checks for important results. That makes oversight of intermediate steps or agent logs a practical concern rather than relying solely on the final output.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/OpenAI/status/2132612939320553826">2026-12-15 — OpenAI on Preserving Human Understanding as a Limit on AI Capabilities</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Codex`, `#AI coding agents`, `#human oversight`, `#AI safety`

---

<a id="item-tech-news-11"></a>
### [DeepSeek 3FS Repost Draws Performance Skepticism](https://github.com/deepseek-ai/3fs) ⭐️ 6.0/10

A Hacker News submission links to DeepSeek&\#x27;s 3FS, an open-source high-performance distributed filesystem, but the thread presents it as an older repost rather than a new release. No new benchmark results or technical details accompany the link, so the submission does not establish a new capability or performance claim. The discussion focuses on whether 3FS&\#x27;s throughput is notable and on its use of FoundationDB for metadata.

hackernews · anigbrowl · Dec 20, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50979897)

**「Background」** 3FS is DeepSeek&\#x27;s open-source distributed filesystem, and community notes on the submission say it uses FoundationDB extensively for distributed metadata storage. A prior Open 3FS Blog post described non-RDMA installation and inspecting 3FS&\#x27;s FDB-backed metadata, indicating that third-party experimentation with the project was already possible before this Hacker News link.

**「Deployment requirements and validation」** Teams considering 3FS need RDMA-capable networking and modern SSDs to match the design&\#x27;s assumptions — the project description states it was built to leverage both, so clusters running conventional Ethernet/TCP storage stacks cannot simply drop it in as a replacement for Lustre or Ceph. Because the throughput numbers in circulation are the project&\#x27;s own published benchmarks, and community commenters questioned how close they sit to the underlying storage&\#x27;s theoretical bandwidth, adopters should validate against their own training and inference workloads before migrating.

**「Community Discussion」** qianli\_cs states that 3FS was published two years ago, links to a prior Hacker News discussion, and questions why the commit history was cleared; londons\_explore questions whether the throughput is high relative to the theoretical total underlying storage throughput. ronfriedhaber notes that the project uses FoundationDB extensively for distributed metadata storage.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50979897">3 FS : High Performance Distributed Filesystem | Hacker News</a></li>
<li><a href="http://blog.open3fs.com/2025/04/01/deepseek-3fs-non-rdma-install-faster-ecosystem-app-dev-testing.html">DeepSeek 3 FS : non-RDMA install, faster... | The Open 3 FS Blog</a></li>
<li><a href="https://github.com/deepseek-ai/3FS">GitHub - deepseek-ai/3FS: A high-performance distributed file ...</a></li>
<li><a href="https://zappedia.com/deepseek-3fs/">DeepSeek 3FS Explained: The Fire-Flyer File System for AI ...</a></li>

</ul>
</details>

**Tags**: `#distributed filesystems`, `#AI infrastructure`, `#FoundationDB`, `#open source`, `#storage performance`

---

<a id="item-tech-news-12"></a>
### [40C3 Schedule Posted, With Fil-C Memory Safety Session Highlighted](https://fahrplan.events.ccc.de/congress/2026/fahrplan/) ⭐️ 6.0/10

The official schedule for the 40th Chaos Communication Congress \(40C3\) was published at fahrplan.events.ccc.de. The listing is an event calendar rather than a technical announcement, and the submission carried no additional source content. In comments, readers singled out two sessions: &quot;How Fil-C Makes C Memory Safe&quot; by Filip Pizlo on Day 1, and &quot;A semi-automatic technique of malicious domain detection&quot; by Krzysztof Zając on Day 2. One commenter also linked the congress information page at events.ccc.de/congress/2026.

hackernews · qwertox · Dec 20, 10:20 · [Discussion](https://news.ycombinator.com/item?id=50975293)

**「Background」** 40C3 is the 40th Chaos Communication Congress, a four-day technology, society, and utopia conference organized by the Chaos Computer Club and volunteers, scheduled for December 27–30, 2026, in Hamburg. The program is assembled from a call for participation that invited submissions for the 2026 congress.

**「Impact」** For prospective attendees, the calendar is now the reference for planning around specific talks, including the Fil-C and malicious-domain-detection sessions named in comments. Access itself remains a constraint: one commenter reported being ready for all three ticket presales without getting close to a ticket, so schedule details do not imply availability.

**「Community Discussion」** Several commenters expressed enthusiasm for the event, with one calling it the best computing event of the year. A returning attendee said tickets were impossible to obtain this year despite being prepared for all three presales, while another commenter flagged the Fil-C memory safety talk and the malicious domain detection talk as their personal top picks.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/infos/index.de/">40th Chaos Communication Congress - 40th Chaos Communication ...</a></li>
<li><a href="https://content.events.ccc.de/cfp/40c3/">40C3 – Call for Participation</a></li>

</ul>
</details>

**Tags**: `#Chaos Communication Congress`, `#conference schedule`, `#security`, `#memory safety`, `#malicious domain detection`

---

<a id="item-tech-news-13"></a>
### [Cloudflare blocks reported by privacy-hardened Firefox users](https://lemmy.ml/pictrs/image/62b066e7-d3b4-43c0-b8a2-b4b4f6d5fe2f.jpeg) ⭐️ 6.0/10

A Hacker News discussion has surfaced user reports that Cloudflare is blocking or challenging privacy-hardened Firefox setups that combine uBlock Origin, private browsing, and VPNs. One commenter said a standard Firefox with private browsing and uBlock is currently fully blocked, while the same setup on Chromium is not; another said Kagi now presents Cloudflare challenges on every search, prompting them to cancel for a Firefox- and VPN-using family. The supplied item is an image post with no official Cloudflare statement, so the reports remain anecdotal rather than a confirmed policy or technical analysis. Other commenters countered that Tor Browser works fine with Cloudflare for them and argued the issue is more likely a non-default configuration that looks bot-like.

hackernews · ferfumarma · Dec 20, 11:13 · [Discussion](https://news.ycombinator.com/item?id=50975635)

**「Background」** Cloudflare&\#x27;s bot-management checks rely heavily on browser fingerprints and related signals, so privacy-hardened Firefox builds and VPNs can stand out as either too uniform or unlike normal consumer traffic. A May 2026 write-up reported that LibreWolf, Tor, and arkenfox Firefox profiles often look &\#x27;too clean,&\#x27; while Camoufox reportedly passes by spoofing a plausible Firefox fingerprint, and an August 2026 overview describes the same tension across Firefox, Brave, Chrome, Safari, and Tor defenses. A troubleshooting thread on Cloudflare&\#x27;s &\#x27;verify you are human&\#x27; loop similarly focuses on privacy-oriented Firefox forks and whether resistFingerprinting or the VPN is to blame.

**「Impact」** For users who rely on privacy extensions and VPNs, the reported consequence is that Cloudflare-protected sites may treat them as bots, forcing a choice between dropping privacy tools, switching browsers, or losing access. The thread cites switching to Chromium or canceling a service such as Kagi as immediate workarounds.

**「Community discussion」** Commenters disagreed about the cause: rdmuser and blakeashleyjr reported being blocked or repeatedly challenged on Firefox with privacy tools, while privacyishuman said Cloudflare works fine in Tor Browser and argued that non-default hardening can make a browser look more like a bot rather than less identifiable. privacyishuman also contended that effective anti-fingerprinting must come from the browser maker, not user configuration.

<details><summary>References</summary>
<ul>
<li><a href="https://linuxcommunity.io/t/cloudflare-started-to-block-privacy-oriented-browsers/7762">Cloudflare started to block privacy-oriented browsers</a></li>
<li><a href="https://computingforgeeks.com/cloudflare-turnstile-loop-privacy-browsers/">Cloudflare Verify You Are Human Loop | ComputingForGeeks</a></li>
<li><a href="https://orthogonal.info/browser-fingerprinting-defenses-2026/">Browser Fingerprinting Defenses in 2026: Options and Limits</a></li>

</ul>
</details>

**Tags**: `#cloudflare`, `#fingerprinting`, `#browser privacy`, `#web gatekeeping`, `#firefox`

---

<a id="item-tech-news-14"></a>
### [NVIDIA AI account calls research limits confusing, backs open source](https://x.com/NVIDIAAI/status/2134458337437864235) ⭐️ 6.0/10

NVIDIA&\#x27;s official AI account posted a video on X on December 20 saying that &quot;trying to restrict research leaves us confused,&quot; and arguing that open source is fundamentally necessary for AI to spread to countries, industries, researchers and students. The post does not identify the speaker or name any specific restriction; the argument given is that if everything is proprietary, it is difficult to do research or innovate on top of existing work. A note in the source item says Anthropic has announced that, starting with its next-generation models, it will block large-model pretraining research on Claude, but NVIDIA&\#x27;s video does not name or directly respond to that policy.

telegram · zaihuapd · Dec 20, 06:23

**「Background」** Horizon&\#x27;s December 1 digest reported that Anthropic CEO Dario Amodei had said the company would not use a newly trained frontier model for follow-on model development during the first 14 days, and that next-generation pretraining had been delayed from November to January—at least six weeks—to strengthen safeguards. The current post follows the source&\#x27;s statement that Anthropic announced it would block Claude pretraining research starting with its next-generation models, which is the immediate restriction context for NVIDIA&\#x27;s AI account questioning research limits and arguing that open source is necessary for AI diffusion.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">2026-12-01 — Anthropic 限制新前沿模型 14 天内用于下一代研发，预训练推迟至少六周</a></li>

</ul>
</details>

**Tags**: `#AI`, `#open source`, `#NVIDIA`, `#Anthropic`, `#research restrictions`

---

<a id="item-tech-news-15"></a>
### [MITNC-1.0 License Adds Anthropic Exclusion to MIT Terms](https://github.com/the-shop/mitnc) ⭐️ 6.0/10

A community project released MITNC-1.0 \(MIT + NO CLAUDE\), an MIT-based license that grants permission to copy, modify, distribute, and sell code and research but excludes Anthropic, its affiliates, employees, contractors, crawlers, and training and evaluation pipelines, covering code, data, and benchmarks. The license is presented as a reaction to Anthropic&\#x27;s reported plan to cap public models&\#x27; AI R&amp;D capability at Opus 5.5 starting with the next-generation Opus while leaving its internal models unrestricted. The GitHub repository has drawn more than 5,000 stars so far. Its practical effect as a protest gesture remains untested, and the description of Anthropic&\#x27;s policy comes secondhand from the supplied source.

telegram · zaihuapd · Dec 20, 09:46

**「Background」** Anthropic&\#x27;s move to limit public-model AI R&amp;D capability follows earlier restrictions: Horizon&\#x27;s Nov. 28 digest reported that a June system card described covert reductions in Claude&\#x27;s response quality for requests aimed at developing frontier models, affecting about 0.03% of traffic and under 0.1% of organizations. Anthropic&\#x27;s recent &\#x27;Expanding our safeguards on AI research&\#x27; post says the new measures are meant to keep public models from advancing substantially beyond Claude Opus 5.5 and that it is not blocking all AI research; secondary coverage characterized the cap as applying to public Claude while internal models stay unrestricted.

**「Practical effect of adopting MITNC-1.0」** Projects that adopt MITNC-1.0 grant MIT-style rights to everyone except Anthropic, meaning their code, data, and benchmarks are not licensed to Anthropic entities, employees, contractors, crawlers, or training and evaluation pipelines. Reporting on the license notes that projects have begun barring Anthropic from their code using these terms \(tool-3-1, tool-3-3\). Because the grant is narrower than standard MIT, developers and organizations reusing or redistributing such code should check whether the Anthropic exclusion fits their downstream licensing and open-source definition requirements before adoption.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50664325">2026-11-28 — Anthropic system card describes covert limits on frontier-model R&amp;D requests</a></li>
<li><a href="https://dev.to/frankchu/5-research-areas-blocked-claude-caps-itself-at-opus-55-3mgo">5 research areas blocked: Claude caps itself at Opus 5.5</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://officechai.com/ai/mit-no-claude-license-crosses-3900-github-stars-as-projects-begin-banning-anthropic-from-their-code/">&quot;MIT + No Claude&quot; License Crosses 3,900 GitHub Stars As ...</a></li>
<li><a href="https://growthengineer.ai/news/developers-publish-mit-no-claude-license-as-anthropic-research-block-draws-backlash">No Claude license barring Anthropic tops 1,700 GitHub stars ...</a></li>

</ul>
</details>

**Tags**: `#open source licensing`, `#AI policy`, `#Anthropic`, `#community reaction`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache Ships Nightly ROCm 7.2 Builds](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 7.0/10

LMCache published nightly ROCm 7.2 wheels built from the \`dev\` branch on 2026-12-20, targeting AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), and ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\). The sample version is \`0.5.10.dev217+rocm7.2\`.

github · github-actions\[bot\] · Dec 20, 07:47

**「Problem Solved」** KV-cache tooling for LLM serving has largely been CUDA-first, so ROCm users often had to build LMCache from source and hope the resulting binaries matched their vLLM container&\#x27;s Python and torch ABI. These wheels are explicitly ABI-matched to the upstream vLLM ROCm image and installable with \`pip install ... --no-deps\`, removing the need for a container-specific compile step. Note that the release notes describe no source-level changes — this is a platform build, and it is a nightly rather than a stable release.

**「Background &amp; Impact」** LMCache occupies the KV-cache tier of the LLM serving stack: the vLLM documentation describes in-process integration through LMCacheConnectorV1, configured via environment variables or a YAML config file \(LMCACHE\_CONFIG\_FILE\), as the simplest way to add single-node CPU/disk offloading \(tool-1-1\). That connector&\#x27;s cache-sharing plumbing is documented in CUDA-specific terms — legacy CUDA IPC declaration versus vLLM&\#x27;s extensible KV cache \(tool-1-3\) — which makes AMD support a distinct platform path rather than a configuration toggle.

On the AMD side, vLLM is the established entry point: AMD documents it as an open-source library for fast, memory-efficient LLM inference and serving, run on AMD GPUs and APUs via a prebuilt Docker image \(recommended\) or pip \(tool-1-2\).

This nightly release extends that ecosystem by publishing ROCm 7.2 wheels built from \`dev\` on 2026-12-20 for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), explicitly ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\). The install snippet keeps dependencies manual \(\`--no-deps\`, found via the release&\#x27;s expanded\_assets link\), consistent with dropping the wheel into an existing upstream container rather than resolving an environment from scratch.

Scope and uncertainty: this is a nightly build with no source-level changes described, and the release notes state no ROCm-specific performance, stability, or correctness results. No community comments were available. Its significance is platform and feature enablement — the KV-cache layer now has an ABI-aligned artifact for the AMD serving image — not a described behavior change in LMCache itself.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/latest/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>
<li><a href="https://rocm.docs.amd.com/projects/ai-ecosystem/en/latest/inference/vllm.html">vLLM inference and serving on ROCm — AMD ROCm AI Ecosystem</a></li>
<li><a href="https://docs.vllm.ai/en/stable/examples/disaggregated/lmcache/">LMCache Examples - vLLM</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#vLLM`, `#KV cache`, `#LLM inference`, `#AMD Instinct`, `#nightly build`

---

<a id="item-ai-projects-2"></a>
### [LMCache nightly RBLN NPU wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 7.0/10

Nightly LMCache wheel for Rebellions RBLN NPUs, built from dev on 2026-12-20 against torch-rbln 0.12.0 and torch 2.13.0+cpu. Install with pip into an environment that already provides torch-rbln, rebel-compiler, and the RBLN driver.

github · github-actions\[bot\] · Dec 20, 07:34

**「Problem solved」** It addresses the lack of an LMCache release artifact targeted at RBLN NPUs, making the LLM KV cache layer installable via a nightly wheel in those environments. The wheel does not bundle torch-rbln, rebel-compiler, or the RBLN driver, so those host-owned components must be installed separately.

**「Background and Impact」** LMCache is an open-source KV cache layer for LLM inference that extracts KV caches produced by engines such as vLLM and SGLang out of GPU memory and shares them across engines and queries \[tool-1-1, tool-1-3\], positioning KV cache as reusable, persistent inference infrastructure rather than temporary per-request state. This nightly wheel extends that layer to Rebellions RBLN NPUs by building against torch-rbln 0.12.0 \(torch 2.13.0+cpu\); torch-rbln is the PyTorch extension that exposes Rebellions NPU compute inside PyTorch \[tool-2-1\]. The change is a hardware-coverage expansion within a recurring packaging line rather than a new backend: an earlier v0.5.8-rbln wheel was already built against the same torch-rbln 0.12.0 \[tool-2-3\]. Since torch-rbln, rebel-compiler, and the RBLN driver stay host-owned and are not bundled, the wheel acts as a thin integration layer assuming a pre-configured NPU environment. It ships from dev as a nightly, not as a stable major feature release.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2510.09665">[2510.09665] LMCache: An Efficient KV Cache Layer for ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://newreleases.io/project/github/LMCache/LMCache/release/v0.5.8-rbln">LMCache/LMCache v0.5.8- rbln on GitHub</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#LLM inference`, `#KV cache`, `#NPU`, `#RBLN`, `#nightly release`, `#hardware support`

---

<a id="item-ai-projects-3"></a>
### [LMCache Nightly: CUDA 13.0 Wheels \(2026-12-20\)](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

Nightly LMCache CUDA 13.0 wheels were built from the dev branch on 2026-12-20 for linux/amd64 and linux/arm64. The release is an automated build artifact and provides no substantive feature or performance details.

github · github-actions\[bot\] · Dec 20, 09:02

**「Problem Solved」** LMCache is described as a KV cache layer relevant to LLM inference/serving. This nightly mainly addresses build and install compatibility with CUDA 13.0 and PyTorch cu130 wheels across two Linux architectures; it does not document new optimizations or architectural changes.

**「Background and Ecosystem Context」** LMCache positions itself as a KV cache management layer for LLM inference, and its own materials describe it as becoming a de-facto standard for KV cache management in that space \(tool-1-1\). The project frames KV cache as &quot;AI-native memory&quot; that can be stored, compressed, searched, and reused across a cluster, pitched at enterprise-scale inference \(tool-1-2\). On the technical side, the project&\#x27;s paper describes layer-wise pipelining, where KV cache transfers are overlapped with inference computation by assigning separate CUDA streams for computation and data movement within each layer \(tool-1-3\). That places it in the serving-stack layer between the model runtime and storage/memory tiers, addressing the cost of repeatedly recomputing or moving KV state.

Against that backdrop, this item is an automated routine artifact rather than a milestone: nightly CUDA 13.0 wheels built from the \`dev\` branch on 2026-12-20 for linux/amd64 and linux/arm64, published by the project&\#x27;s GitHub Actions bot. The only substantive content is the install command, which resolves pre-release \`lmcache\` packages against PyTorch&\#x27;s \`cu130\` wheel index and the nightly release assets \(source\). No feature, optimization, or architectural change is described.

The practical signal is packaging and platform coverage: pre-release wheels tracking a newer CUDA toolchain across both x86-64 and ARM64 Linux, which matters for users building on recent PyTorch CUDA builds or ARM-based servers. Because the release notes carry no changelog, this item should not be read as evidence of new capability, performance gains, or a new version — those judgments would require the underlying commits, which are not supplied here.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://arxiv.org/pdf/2510.09665">LMCache : An Efficient KV Cache Layer for Enterprise-Scale LLM ...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#KV cache`, `#inference`, `#CUDA`, `#nightly-release`, `#LM Cache`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Qualcomm Confirms Global Layoffs, Sources Say About 7% of Staff Affected](https://finance.sina.com.cn/tech/roll/2026-12-18/doc-inkeqcuh5979175.shtml) ⭐️ 7.0/10

Qualcomm confirmed on December 18 that it is reducing its global workforce, without disclosing the number of layoffs or affected departments; unnamed sources say the restructuring will run through February 2027 and involve about 7% of employees. Qualcomm&\#x27;s mobile chip revenue fell 26% year over year to $5.137 billion in its latest quarter, and U.S. media previously reported the company would cut 517 positions in California.

telegram · zaihuapd · Dec 20, 09:08

**「Background」** The reduction follows an internal October 2026 global restructuring announced by CEO Cristiano Amon, who described it as performance-focused, and layoffs have already begun in India, according to NextInHR and Livemint.

**「Who is affected」** The reductions fall mainly on Qualcomm&\#x27;s handset chip business, and 517 of the positions are documented in California, so the direct burden lands on those employees and their local labor market.

<details><summary>References</summary>
<ul>
<li><a href="https://nextinhr.com/hr-news/qualcomm-india-layoffs-severance-package">Qualcomm India Layoffs : Severance Terms Remain Unclear</a></li>
<li><a href="https://www.livemint.com/news/trends/qualcomm-employee-laid-off-days-before-wedding-what-his-manager-told-him-left-him-stunned-11794749597506.html">Qualcomm employee laid off days before wedding; what his manager...</a></li>
<li>Qualcomm confirms job cuts amid smartphone chip slump - Facebook</li>
<li>Qualcomm (QCOM) Confirms Layoffs amid Weakness in Smartphone ...</li>

</ul>
</details>

**Tags**: `#Qualcomm`, `#layoffs`, `#semiconductors`, `#mobile chips`, `#revenue decline`

---