---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 72 items, 17 important content pieces were selected

---

**Technology News**
1. [OpenAI releases GPT-6.3 Astra with direct audio token processing](#item-tech-news-1) ⭐️ 8.0/10
2. [Security article examines passport, visa, and immigration system flaws](#item-tech-news-2) ⭐️ 8.0/10
3. [Trail of Bits reports unpatched critical orjson vulnerabilities](#item-tech-news-3) ⭐️ 8.0/10
4. [GPT-6.3 Astra trails Claude Fable 5.2 by 1 point at ~4x lower cost](#item-tech-news-4) ⭐️ 7.0/10
5. [arXiv paper explores evolution strategies for LLM fine-tuning](#item-tech-news-5) ⭐️ 7.0/10
6. [Cryptography Researchers Issue Statement on AI Access](#item-tech-news-6) ⭐️ 7.0/10
7. [Qais Yousef posts Linux patch series for heterogeneous CPU responsiveness](#item-tech-news-7) ⭐️ 7.0/10
8. [Home Assistant 2026.12.2 fixes critical orjson auth bypass](#item-tech-news-8) ⭐️ 7.0/10
9. [Nvidia to retain ownership of some overseas AI chips to curb smuggling](#item-tech-news-9) ⭐️ 7.0/10
10. [jank renamed ClojureNative after official Clojure dialect nod](#item-tech-news-10) ⭐️ 6.0/10
11. [IBM Reportedly Bars Communications on Unspecified HashiCorp Incident](#item-tech-news-11) ⭐️ 6.0/10
12. [Charmbracelet&\#x27;s terminal AI coding agent Crush reaches v1.0](#item-tech-news-12) ⭐️ 6.0/10
13. [OpenWrt drops support for prior major releases](#item-tech-news-13) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](#item-ai-projects-1) ⭐️ 6.0/10
2. [LMCache Publishes Nightly RBLN NPU Wheel](#item-ai-projects-2) ⭐️ 5.0/10

**Financial News**
1. [China and Macau to launch cross-border payment link on December 14](#item-finance-news-1) ⭐️ 7.0/10

**Twitter News**
1. [Paul Graham: Being Dismissed by the Clueless Is Essential for Startups](#item-twitter-news-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI releases GPT-6.3 Astra with direct audio token processing](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 8.0/10

OpenAI has released GPT-6.3 Astra, a new frontier model. The announcement states that ChatGPT Plus, Pro, and Business users get 3x the usage allowance compared with GPT-6.2 Astra, that API speeds are being increased, and that the model can process sound directly as tokens to pick up on speaker tone and background sounds a transcript might miss. Early users quoted in the discussion report substantial gains in writing clarity, audiovisual generation, and coding, along with a new &quot;persistent&quot; effort mode that can run for up to 24 hours—described as fairly expensive and not always better, so best reserved for problems that benefit from it. Critics say reasoning-trace visibility remains too limited, showing only short reasoning titles rather than traces that would let users diagnose when the model is heading in the wrong direction.

hackernews · sfkgtbor · Dec 11, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50857431)

**「Prior GPT-6 line」** Horizon&\#x27;s November 18 digest covered OpenAI&\#x27;s introduction of GPT-6.2 Astra and Sol as an update to the GPT-6 model line, though the item supplied then did not confirm availability, official pricing, or compatibility. Three days later, Horizon&\#x27;s November 21 digest reported — citing a Telegram report — that OpenAI had added a background API mode running long requests asynchronously, with 2-hour or 8-hour completion windows priced 30% and 40% below standard token rates, then in beta on GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra and GPT-6 Luna. GPT-6.3 Astra is therefore a step up within a line that was already iterating on long-running, asynchronous work rather than a new product family.

**「Usage limits and API speed」** OpenAI is tripling GPT-6.3 Astra usage for ChatGPT Plus, Pro, and Business subscribers compared with GPT-6.2 Astra and raising API speeds, according to a comment quoting the launch post, so heavier users can run more work before hitting limits. For developers, the practical trade-off is that the model still exposes only brief reasoning titles rather than detailed traces; one commenter described that lack of visibility as a dealbreaker for steering and debugging long-running tasks.

**「Community discussion」** Commenters debated the model&\#x27;s transparency: one user called the lack of substantive reasoning traces a &quot;dealbreaker&quot; and said Anthropic&\#x27;s side offers more steerability, while another reported that Astra is a &quot;big leap in usability&quot; over 6.2 with better intent understanding and reduced laziness. A separate commenter pointed to a personal one-file game benchmark where all current models saturate the test, framing Astra as part of a year of visible progress rather than a qualitative jump.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-2-astra-sol/">2026-11-18 — OpenAI introduces GPT-6.2 Astra and Sol</a></li>
<li><a href="https://developers.openai.com/api/docs/guides/background">2026-11-21 — OpenAI background API mode offers 8-hour tasks and token discounts</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#large language models`, `#AI model release`, `#coding assistants`, `#reasoning traces`

---

<a id="item-tech-news-2"></a>
### [Security article examines passport, visa, and immigration system flaws](https://eaton-works.com/2026/12/10/god-mode-at-the-border/) ⭐️ 8.0/10

A security article published at eaton-works.com examines vulnerabilities in global passport, visa, and immigration systems; the supplied item contains no article text, so the specific affected systems, contractors, countries, vulnerability classes, and remediation status are not established. The available discussion focuses on government procurement and disclosure rules rather than a verified count of affected agencies or documents.

hackernews · matteason · Dec 11, 08:17 · [Discussion](https://news.ycombinator.com/item?id=50850084)

**「Background」** The findings accompany a Black Hat Europe 2026 presentation by Eaton Zveare titled &quot;God Mode at the Border,&quot; which examined border-control, visa, and immigration systems in Nigeria, Ethiopia, Fiji, Sri Lanka, Zambia, and Ghana. Reporting on the talk says the flaws exposed millions of application records and, in Ethiopia and Ghana, allowed unauthorized users to change visa decisions. Zveare&\#x27;s earlier public research focused on automotive and gaming exploits, which he describes as the foundation for his later web-application security work.

**「Impact」** Travelers whose passport and visa records were exposed now have sensitive document identifiers in third-party systems, creating a concrete risk of identity theft and targeted phishing. The UK government says it is urgently investigating a potential breach of British nationals’ data, while similar vulnerabilities reportedly affected immigration systems in Ethiopia, Fiji, Sri Lanka, Zambia, and Ghana.

**「Community Discussion」** Commenters debated accountability for government contractors, with one arguing that procurement rules often push agencies toward the lowest bidder even when agencies have little control, and another contending that responsible-disclosure threats mainly deter domestic researchers while unpatched flaws remain available to foreign adversaries. Other comments highlighted a passport entry listing “His Royal Highness” as a surname and “The Duke of Sussex” as a given name, and linked to reports that the UK was investigating a breach; those claims were not independently verified in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://eaton-works.com/2026/12/10/god-mode-at-the-border/">God Mode at the Border: Compromising Global Passport, Visa ...</a></li>
<li><a href="https://i.blackhat.com/BH-EU-26/Presentations+and+Whitepapers/BHEU26-Zveare-God-Mode-at-the-Border-Slides-REV02.pdf">GOD MODE AT THE BORDER - i.blackhat.com</a></li>
<li><a href="https://cybersecuritynews.com/critical-border-control-flaws/">Critical Border Control Flaws Exposed Millions of Passports ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/11/uk-urgently-investigating-claims-passport-details-royals-world-leaders-exposed">UK urgently investigating claims passport details of... | The Guardian</a></li>
<li><a href="https://techcrunch.com/2026/12/10/government-immigration-systems-around-the-world-exposed-millions-of-peoples-passports-and-travel-data/">Government immigration systems around the world... | TechCrunch</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#vulnerability disclosure`, `#government systems`, `#identity documents`, `#responsible disclosure`

---

<a id="item-tech-news-3"></a>
### [Trail of Bits reports unpatched critical orjson vulnerabilities](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

Trail of Bits reports critical vulnerabilities in the orjson Python/C JSON parsing library and says the maintainer did not release a patched version. It advises anyone using orjson to handle JSON from untrusted sources to remove the library or switch to the new meteorjson fork. The package has 227 million monthly PyPI downloads and is a dependency of projects including vLLM, AutoGPT, Streamlit, and DSPy, so users should also check for transitive dependencies.

rss · Simon Willison · Dec 11, 08:30

**「Background」** orjson is a Python JSON parsing library built around a C extension, which is why it is chosen where parsing speed matters and why a fix depends on the maintainer publishing a new release rather than on users patching installed code. According to gitranks it ranks 155th among PyPI packages with 227 million monthly downloads, and its dependents include vLLM, AutoGPT, Streamlit and DSPy, so it frequently arrives as a transitive dependency rather than a deliberate direct choice — the reason the advice extends to auditing what else in a stack pulls it in.

**「Impact」** Applications that keep orjson in paths parsing untrusted JSON remain exposed until the dependency is removed or replaced, and teams need to audit transitive dependencies because updating orjson itself is not an available fix.

**Tags**: `#security`, `#vulnerabilities`, `#Python`, `#open source`, `#JSON`

---

<a id="item-tech-news-4"></a>
### [GPT-6.3 Astra trails Claude Fable 5.2 by 1 point at ~4x lower cost](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) ⭐️ 7.0/10

Artificial Analysis published a comparison placing GPT-6.3 Astra one point behind Claude Fable 5.2 on its intelligence ranking while costing roughly one-quarter as much per task, or about 4x cheaper. The article frames Astra as the new number two rather than a new capability tier. The submitted item carries no primary methodology, so the benchmark configuration and cost measurement behind those two figures are not verifiable from the material available here.

hackernews · waximabbax · Dec 11, 21:12 · [Discussion](https://news.ycombinator.com/item?id=50859326)

**「Background」** Artificial Analysis&\#x27;s Intelligence Index scores frontier models and pairs each score with a measured cost per task; Horizon&\#x27;s November 10 digest reported Claude Fable 5.2 as the leader at 65, while noting that its output tokens per task had risen from 118,000 in Fable 5.1 to 274,000, raising cost per task even with a claimed price cut, and a separate post framed the release as +10% intelligence for +164% cost \[tool-1-1\]\[tool-1-2\]. GPT-6.3 Astra&\#x27;s list pricing is $8 per million input and $40 per million output tokens below 272K input tokens, unchanged from GPT-6.2 Astra \[tool-2-1\].

**「Practical impact」** Teams choosing between the two models should treat the roughly 4x lower cost per task for GPT-6.3 Astra as a benchmark figure rather than a guaranteed bill reduction: commenters on paid plans report that Astra can exhaust weekly quotas in a single workday, while Fable 5.2 lasts two to three days, so the effective cost depends on subscription limits as much as per-task pricing.

**「Community Discussion」** Commenters largely set the score aside and argued over practical constraints instead. drusepth reported that on the $200 plans for both vendors, Astra exhausts an entire weekly limit in a single workday while Fable stretches two to three days, which they said is the opposite of what a 4x lower per-task cost would imply if quotas were equal; Fordec called Fable not cost competitive and too limited, while xianshou countered that Astra is better on frontier-intelligence, exact-result, and multi-agent work when intent is stated precisely, and gnfargbl asked which model trips guardrails least often without a privileged account.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/claude-fable-5-2">2026-11-10 — Claude Fable 5.2 Scores 65 on Artificial Analysis, Highest So Far</a></li>
<li><a href="https://x.com/ding_liam/status/2119922378264436741">2026-11-10 — Fable 5.2: +10% Intelligence, +164% Cost</a></li>
<li><a href="https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence">OpenAI&#x27;s GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ...</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#LLM benchmarks`, `#model cost`, `#Hacker News`, `#AI industry`

---

<a id="item-tech-news-5"></a>
### [arXiv paper explores evolution strategies for LLM fine-tuning](https://arxiv.org/abs/2509.24372) ⭐️ 7.0/10

An arXiv paper \(2509.24372\) examines evolution strategies as an alternative to reinforcement learning and backpropagation for fine-tuning large language models at scale. It frames ES as a compute-heavy but highly parallelizable approach that could reduce cross-device communication and optimizer memory, with the discussion centered on fine-tuning rather than pretraining. The available material does not give hardware requirements for the training runs or independent measurements, so the potential infrastructure advantages remain unverified.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Background」** Evolution strategies are a gradient-free optimization family that perturbs parameters, evaluates each variant, and moves toward better-performing perturbations. As the paper&\#x27;s abstract frames it, ES &quot;has largely been overlooked due to the widespread belief that it does not scale to modern model sizes,&quot; which is why post-training of LLMs has instead centered on reinforcement learning and backpropagation. The authors position their work as testing that scaling assumption directly, reporting that ES scales to fine-tuning large language models and serves as a basis for a fine-tuning direction beyond current RL techniques.

**「Impact」** For developers weighing fine-tuning infrastructure, ES is a research option rather than a drop-in replacement: it may avoid optimizer-state VRAM and much of the interconnect traffic of backpropagation, but it requires many parallel perturbations and substantial compute, and the paper&\#x27;s missing hardware baselines prevent reliable capacity planning.

**「Community Discussion」** Commenters focused on fine-tuning, where weights are already close to final values; janalsncm argued ES could hill-climb without storing an optimizer and thus use less VRAM, while anonymousd3vil said ES is compute-heavy but easier to parallelize than RL, which they said needs more cycles to converge. Animats criticized the lack of hardware details and noted that any savings in interconnect—or distribution across ordinary data-center or consumer GPUs—remain speculative.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">[ 2509 . 24372 ] Evolution Strategies at Scale : LLM Fine - Tuning ...</a></li>
<li><a href="https://huggingface.co/papers/2509.24372">Paper page - Evolution Strategies at Scale : LLM Fine - Tuning ...</a></li>
<li><a href="https://nn.cs.utexas.edu/?qiu:arxiv25">Evolution Strategies at Scale : LLM Fine - Tuning Beyond...</a></li>

</ul>
</details>

**Tags**: `#evolution strategies`, `#LLM fine-tuning`, `#reinforcement learning`, `#training efficiency`, `#arXiv`

---

<a id="item-tech-news-6"></a>
### [Cryptography Researchers Issue Statement on AI Access](https://cryptography-letter.ai/) ⭐️ 7.0/10

A collective statement attributed to cryptography researchers has drawn Hacker News discussion about AI access, open-weight models, and government influence in security research. The signatory list reportedly includes more than half of cirg.org’s members, making the statement a notable advocacy intervention rather than a technical result. The available item does not include the statement text, so its specific demands and conditions remain unverified.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「What prompted the letter」** Horizon&\#x27;s 8 December 2026 digest reported that Reuters, citing two people familiar with the matter, said the U.S. National Security Agency was weighing restrictions on AI-enabled cryptography research, including security-clearance requirements for researchers and priority NSA access to major findings, and that Google, OpenAI, and Anthropic had paused such work at the agency&\#x27;s request. The researchers&\#x27; statement is addressed to that situation: it calls on Anthropic and OpenAI specifically to restore cryptography-community access to state-of-the-art models under narrow safeguards against misuse, rather than to the NSA directly.

**「Research access」** The immediate consequence falls on university and independent cryptography researchers: a safeguarded access channel from OpenAI and Anthropic would let them use frontier models to probe cryptographic weaknesses, while continued restrictions would leave that work dependent on whatever access the labs choose to grant. The signatories are specifically asking for controls against misuse rather than unrestricted release, making the labs’ willingness to create a research exception the practical test.

**「Community discussion」** Commenters compared the episode to the 1990s Crypto Wars and argued that open-weight models are a safeguard against control, while another said researchers should pool resources and build their own models. One commenter said U.S. government pressure is moving toward restricting cryptography research internally and requiring clearances to use AI models.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/">2026-12-08 — NSA Weighs AI Cryptography Limits as Major Labs Pause Work</a></li>
<li><a href="https://www.theregister.com/ai-and-ml/2026/12/11/crypto-wizards-beg-openai-and-anthropic-for-access-to-latest-super-models/5316228">Crypto-wizards beg OpenAI and Anthropic for access to latest ...</a></li>
<li><a href="https://casrai.org/news/cryptographers-controlled-access-frontier-ai-open-letter-december-2026">Cryptographers seek controlled frontier AI access — CASRAI</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/11/40-cryptographers-urge-openai-anthropic-to-ease-ai-limits-amid-post-quantum-push/">40+ Cryptographers Urge OpenAI, Anthropic to Ease AI Limits ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI policy`, `#open-weight models`, `#security research`, `#Hacker News discussion`

---

<a id="item-tech-news-7"></a>
### [Qais Yousef posts Linux patch series for heterogeneous CPU responsiveness](https://lwn.net/Articles/1112689/) ⭐️ 7.0/10

Qais Yousef has posted a Linux kernel patch series intended to improve responsiveness on heterogeneous CPUs by ensuring latency-sensitive tasks run on the correct CPU and at the right frequency. The series focuses on how tasks run, not only which task the scheduler selects, supplementing prior scheduler work including RSDL, CFS, EEVDF, and sched\_ext. LWN&\#x27;s introduction does not provide implementation details or performance results; the substantive analysis is behind a paywall.

rss · LWN.net · Dec 11, 15:04

**「Why placement and frequency matter」** Heterogeneous \(asymmetric\) CPUs pair fast cores with slower, more power-efficient ones, as in Arm big.LITTLE or Intel P-core/E-core designs, so a latency-sensitive task can still be delayed even when the scheduler picks it promptly — if it lands on a slow core or executes at a low frequency. LWN sets the new series against two decades of scheduler work — Con Kolivas&\#x27;s rotating staircase deadline scheduler, the completely fair scheduler, EEVDF, and sched\_ext — all of which concentrated on which task to run rather than where and how fast it runs. Yousef has worked this seam before: in a 2023 linux-kernel mailing-list thread he described patches to generalize the load balancer&\#x27;s &quot;misfit&quot; path, motivated by latency-sensitive tasks ending up on the same CPU and suffering as a result.

**「Impact」** For systems engineers, the proposal targets task placement and frequency selection for latency-sensitive work on asymmetric CPUs, areas that existing scheduler designs do not fully address. The series is a posted proposal rather than a shipped mainline capability, so adoption would depend on kernel review and testing.

<details><summary>References</summary>
<ul>
<li><a href="https://lkml.org/lkml/2023/5/31/1257">Qais Yousef : Re: [ PATCH 00/15] sched: EEVDF and latency -nice...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#CPU scheduler`, `#heterogeneous computing`, `#latency`, `#patch series`

---

<a id="item-tech-news-8"></a>
### [Home Assistant 2026.12.2 fixes critical orjson auth bypass](https://lwn.net/Articles/1113166/) ⭐️ 7.0/10

Home Assistant 2026.12.2 has been released to fix a critical orjson vulnerability that could let a remote attacker bypass authentication and access a system. The update replaces the affected library with a temporary branch maintained by a security company, and users are told to upgrade both Core and Supervisor to 2026.12.2. Nabu Casa remote access has been disabled for all unpatched systems, though it can be re-enabled temporarily from the account page. An update does not appear to be available for installations using the deprecated “core” or “supervised” methods.

rss · LWN.net · Dec 11, 14:45

**「Why orjson matters here」** orjson is a widely used Python library for serializing and parsing JSON, and Home Assistant depends on it. On December 10, 2026, researchers at Trail of Bits and OpenAI disclosed critical, then-unpatched orjson vulnerabilities that allow arbitrary code execution when serializing untrusted data and let attackers alter what an application reads when parsing untrusted JSON; both teams demonstrated code execution in tests.

**「Impact」** Users running 2026.12.1 or earlier lose Nabu Casa cloud remote access until they update; they can restore it temporarily from the Nabu Casa account page or use local access to upgrade and then re-enable remote access. For deprecated core or supervised installations, the absence of an update means the documented fix may not be available, so those users should not assume the normal upgrade path protects them.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution/">Unpatched critical orjson Python library flaws allow code ...</a></li>

</ul>
</details>

**Tags**: `#Home Assistant`, `#security vulnerability`, `#authentication bypass`, `#orjson`, `#open source`

---

<a id="item-tech-news-9"></a>
### [Nvidia to retain ownership of some overseas AI chips to curb smuggling](https://www.reuters.com/business/us-lawmakers-grill-nvidia-ceo-classified-intelligence-briefing-2026-12-10/) ⭐️ 7.0/10

Nvidia CEO Jensen Huang told a closed-door U.S. House hearing on December 10 that the company plans to retain ownership of AI chips delivered to some overseas cloud service providers and to inspect them periodically, according to a Reuters report, in order to stop the hardware from being diverted to China. The plan is a stated intention rather than a confirmed, shipping policy, and the report does not specify which customers, countries, or chip lines would be covered or when checks would begin. It follows investigations by U.S. and Singapore authorities into whether Nvidia&\#x27;s former customer Megaspeed smuggled advanced chips into China. Representative Jim Himes, the ranking Democrat on the House Intelligence Committee, said Nvidia&\#x27;s measures come too late and are not strong enough.

telegram · zaihuapd · Dec 11, 01:56

**「Earlier Megaspeed scrutiny」** Horizon&\#x27;s November 18 digest reported that the US Commerce and Justice departments had issued a joint statement on their export-control and criminal investigation into Singapore-based Megaspeed, noting that Nvidia placed the company on a no-sale list in June 2025. Horizon&\#x27;s November 25 digest then reported that Singapore Prime Minister Lawrence Wong said Singapore would not serve as a conduit for evading US chip controls, after US authorities added Megaspeed and six other Southeast Asian firms to a trade blacklist.

**「Impact on overseas cloud providers」** For overseas cloud providers, the reported arrangement would make Nvidia the owner of the installed AI systems: operators could avoid upfront capital outlays, but they would have less control over financing, equipment, and customer access, and would face periodic Nvidia checks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-24/singapore-won-t-be-conduit-to-skirt-us-chip-curbs-wong-says">2026-11-25 — Singapore Will Not Be a Conduit for US Chip Control Evasion, PM Says</a></li>
<li><a href="https://www.commerce.gov/sites/default/files/2026-11/DOC-DOJ-Joint-Statement.pdf">2026-11-18 — US Commerce and DOJ issue joint statement on Megaspeed export-control investigation</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-10/nvidia-says-it-will-control-where-chips-are-used-keep-ownership">Nvidia (NVDA) Says It Will Control Where Chips Are Used, Keep ...</a></li>
<li><a href="https://www.techtarget.com/news/nvidia-to-retain-ownership-of-ai-systems-sold-to-regional-cloud-providers/877117/">Nvidia to retain ownership of AI systems sold to regional ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#chip smuggling`, `#US policy`

---

<a id="item-tech-news-10"></a>
### [jank renamed ClojureNative after official Clojure dialect nod](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 6.0/10

jank, a Clojure dialect that compiles natively and offers C++ interop, is being renamed ClojureNative, according to a December 11, 2026 project blog post. The change follows Rich Hickey approaching jank&\#x27;s creator at Clojure Conj 2026 and offering the Clojure name, which the project is framing as recognition as the official native Clojure dialect. The announcement itself contains no roadmap, benchmarks, or migration details, so the practical scope of the rename beyond the name is not yet documented.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**「Background」** jank was already known as a Clojure dialect that compiles to native code and interoperates with C++, rather than running on the JVM. The rename follows Rich Hickey&\#x27;s offer of the Clojure name at Clojure Conj 2026, which the project&\#x27;s author described in the announcement thread.

**「Impact」** Developers who followed jank will need to use the ClojureNative name when looking for the project, because the blog states that Rich Hickey offered the Clojure name and the project accepted it to keep the community united under Clojure. The available announcement describes only the renaming; it does not say whether package coordinates, repository URLs, or API identifiers change, so existing build files and documentation should not be assumed to be unaffected until the project confirms.

**「Community discussion」** Commenters welcomed the change, with creator Jeaye saying the official welcome outweighed his affection for the old name, while aquariusDue pointed readers to a related talk and stmonty described receiving mentorship from Jeaye as a contributor. The supplied comments were congratulatory and did not debate the technical merits of the rename.

<details><summary>References</summary>
<ul>
<li><a href="https://jank-lang.org/blog/2026-12-11-clojurenative/">jank is being renamed to ClojureNative</a></li>

</ul>
</details>

**Tags**: `#Clojure`, `#programming languages`, `#open source`, `#native compilation`, `#language ecosystems`

---

<a id="item-tech-news-11"></a>
### [IBM Reportedly Bars Communications on Unspecified HashiCorp Incident](https://twitter.com/GergelyOrosz/status/2131474363119800642) ⭐️ 6.0/10

A tweet shared on Hacker News claims that IBM is banning communications about an incident involving HashiCorp, which IBM acquired. The supplied material contains no verified details about the incident itself — no affected products, scope, severity, timeline, or official statement from IBM or HashiCorp — so the nature of any security event remains unconfirmed. The claim rests on a single social media post rather than a published advisory, and readers should treat the incident&\#x27;s existence and extent as unverified until an official disclosure appears.

hackernews · rdl · Dec 11, 20:17 · [Discussion](https://news.ycombinator.com/item?id=50858627)

**「Background」** Horizon&\#x27;s Dec. 9 digest reported that HashiCorp had published a security update about its CI systems but gave no affected products, versions, or remediation details; the Dec. 10 digest then identified HCSEC-2026-64 and said it disclosed unauthorized access to HCP Terraform and CI systems without specifying whether customer secrets or Terraform variables were exposed. HashiCorp&\#x27;s Dec. 11 bulletin update says a small subset of customers were affected and were notified directly, and that HCP Terraform services continue.

**「Migration planning without incident details」** Because the supplied material contains no official advisory, scope, or affected-version information, Vault and Terraform operators are acting on precaution: commenters say they have already rotated every secret in their environments and are prioritizing OpenTofu and OpenBao migrations. Migration guidance cautions that Vault and OpenBao diverge over time, so teams should pin versions and migrate from a Vault release that has a clean OpenBao counterpart \[tool-3-1\]; OpenBao is also building a dedicated Terraform/OpenTofu provider as a soft-fork of the Vault provider \[tool-3-2\]. OpenBao itself began as an open-source Vault fork with IBM listed as user sponsor \[tool-3-3\].

**「Community Discussion」** Commenters reacted to the reported silence by treating it as a warning sign: one said the team had already rotated every secret in its environment as a precaution, and another said OpenTofu migration had become their top priority. Several pointed to alternatives, with one calling OpenBao a solid replacement for Vault with a better license and another arguing that all HashiCorp products have strong substitutes. These are individual reactions and migration intentions, not evidence of a confirmed breach or of how widely affected customers are.

<details><summary>References</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844">HCSEC-2026-64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844">2026-12-10 — HashiCorp Discloses Unauthorized Access to HCP Terraform and CI Systems</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844">2026-12-09 — HashiCorp CI security update draws reports of stolen release keys</a></li>
<li><a href="https://offvendor.com/iac-secrets/vault-to-openbao/">HashiCorp Vault to OpenBao Migration : Cost &amp; Plan... | OffVendor</a></li>
<li><a href="https://openbao.org/community/rfcs/dedicated-tf-provider/">Dedicated OpenBao OpenTofu /Terraform Provider | OpenBao</a></li>
<li><a href="https://www.techtarget.com/it-infrastructure/news/366563095/IBM-engineers-hatch-Linux-Foundation-HashiCorp-Vault-fork">IBM engineers hatch Linux Foundation HashiCorp Vault ... | TechTarget</a></li>

</ul>
</details>

**Tags**: `#HashiCorp`, `#IBM`, `#Vault`, `#OpenTofu`, `#security incident`

---

<a id="item-tech-news-12"></a>
### [Charmbracelet&\#x27;s terminal AI coding agent Crush reaches v1.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) ⭐️ 6.0/10

Charmbracelet published a v1.0.0 release tag for Crush, its open-source, terminal-based AI coding agent, on GitHub. The linked release carries no changelog or release notes in the supplied material, so what v1.0 adds over earlier versions — or what stability commitment the version number implies — cannot be verified from the source. The Hacker News submission drew roughly 162 points and 112 comments, but discussion centered on user experience, Charmbracelet&\#x27;s branding, and comparisons with Claude Code and OpenCode rather than on release contents.

hackernews · andreynering · Dec 11, 18:05 · [Discussion](https://news.ycombinator.com/item?id=50856699)

**「Background」** Crush is Charmbracelet&\#x27;s terminal-based agentic coding tool, and its repository describes multi-model support: users can choose among a range of LLMs or add their own via OpenAI- or Anthropic-compatible APIs, and switch models mid-session while preserving context \(tool-2-1\). Hacker News discussed an earlier version of Crush in July 2025, and one commenter in the current thread said the tool began as an OpenCode effort brought to Charmbracelet — the same OpenCode project whose 2.0 release Horizon&\#x27;s October 15 digest covered, noting an agent loop re-architected around Effect plus automatic reloading of skills and plugins \(tool-1-3\).

**「Impact」** Because the v1.0 tag is not accompanied by release notes in the supplied material, developers evaluating Crush for adoption have no documented account of what changed or what the 1.0 designation guarantees, leaving the repository itself and trial use as the only basis for a migration decision.

**「Community discussion」** The most-asked question was what a terminal coding agent like Crush offers beyond Claude Code and similar &quot;harness&quot; projects, with commenters complaining that such tools rarely explain the practical difference. One commenter said the UI did not suit their taste but found Crush felt more robust than OpenCode, adding that Crush originated as OpenCode brought to Charm; another said the cute naming and branding attracted attention but did not make the tools stick in their projects.

<details><summary>References</summary>
<ul>
<li><a href="https://anoma.ly/notes/opencode-2-0/">2026-10-15 — OpenCode 2.0 improves usability for LLM coding agents</a></li>
<li><a href="https://github.com/charmbracelet/crush">GitHub - charmbracelet / crush : Glamourous agentic coding for all</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#developer tools`, `#terminal UI`, `#open source`, `#Charmbracelet`

---

<a id="item-tech-news-13"></a>
### [OpenWrt drops support for prior major releases](https://lwn.net/Articles/1112900/) ⭐️ 6.0/10

OpenWrt announced on its mailing list that it will stop supporting each major release once the next major release ships. Under the new policy, only the current release receives project maintenance. OpenWrt cited the limited time of a small volunteer release-management team and said it prefers transparency over promising support it cannot reliably provide. It suggested that companies needing longer support fund an arrangement like Debian&\#x27;s long-term support service.

rss · LWN.net · Dec 11, 14:06

**「Background」** OpenWrt is a Linux-based firmware distribution for routers and embedded devices, and its release management is handled by a small group of volunteers working in their spare time. Under the new policy, each major release will be supported only until the next major release ships, ending support for previous major releases.

**「Upgrade planning」** Organizations relying on OpenWrt for routers or embedded devices must plan to upgrade with each major release, or arrange and fund their own extended maintenance, because older releases will no longer receive project support after the next major release ships.

**Tags**: `#OpenWrt`, `#security policy`, `#release lifecycle`, `#open source maintenance`, `#embedded Linux`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache Nightly ROCm 7.2 Wheels for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

LMCache published nightly ROCm 7.2 wheels for AMD Instinct gfx942/gfx950, built from dev and ABI-matched to the upstream vLLM ROCm OpenAI image \(torch 2.13, cp312\).

github · github-actions\[bot\] · Dec 11, 07:51

**「Problem Solved」** It reduces integration friction for using LMCache&\#x27;s KV cache with vLLM on AMD ROCm: users can install a matching wheel into the upstream vLLM ROCm container instead of building or aligning dependencies themselves. This is a platform-specific nightly packaging release, not a new architecture.

**「Fit in the AI inference ecosystem」** LMCache sits beside the inference engine as a KV-cache layer rather than a model or serving stack of its own. Its most visible integration point is vLLM, where LMCache has reported 3–10× improvements on AMD Instinct MI300X GPUs across community models such as Qwen3, Llama3, and Qwen-VL \(tool-1-1, tool-1-2\). Architecturally the project also supports a multiprocess mode in which one LMCache server per node serves multiple vLLM pods, giving process isolation, shared caching, and independent resource scaling \(tool-1-3\).

This nightly artifact is a small but telling piece of that picture. It is built from the \`dev\` branch for gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\) and deliberately ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image on torch 2.13 / cp312, with install instructions targeting that container. In practice the wheel exists so users can drop LMCache into an unmodified upstream vLLM ROCm container instead of rebuilding either component.

The broader signal is cadence alignment on the AMD side: rather than shipping only CUDA-first builds, LMCache is tracking vLLM&\#x27;s ROCm image toolchain closely enough to publish matching nightlies. That lowers the integration cost for AMD Instinct deployments, where KV-cache offloading and reuse matter most for long-context and multi-turn workloads.

Caveats: this is a \`0.5.10.dev126+rocm7.2\` nightly, not a stable release, and the source provides only build metadata — no changelog, benchmarks, or regression notes. Any performance expectation should be read from LMCache&\#x27;s own published MI300X figures \(tool-1-1, tool-1-2\), not inferred from this packaging release.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.lmcache.ai/en/2026/01/09/amd-x-lmcache-amd-gpu-acceleration-with-lmcache/">AMD × LMcache: AMD GPU Acceleration with LMcache</a></li>
<li><a href="https://lmcache.ai/en/">Building the Foundation of AI Memory Tensor with KV Cache ...</a></li>
<li><a href="https://docs.lmcache.ai/mp/index.html">Overview | LMCache</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#KV cache`, `#vLLM`, `#AMD Instinct`, `#LLM inference`, `#nightly`

---

<a id="item-ai-projects-2"></a>
### [LMCache Publishes Nightly RBLN NPU Wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

A nightly LMCache wheel \(lmcache 0.5.10.dev126+rbln\) built from the \`dev\` branch on 2026-12-11, packaging LMCache for Rebellions RBLN NPUs against torch-rbln 0.12.0 on torch 2.13.0+cpu. It adds a hardware-backend distribution path rather than new KV-cache functionality.

github · github-actions\[bot\] · Dec 11, 07:39

**「Problem Solved」** Deploying LMCache on non-NVIDIA accelerators normally means resolving backend-specific dependencies by hand. This wheel pre-packages the RBLN variant so it installs with a single pip command into an environment that already has the required runtime. The trade-off is deliberate: torch-rbln, rebel-compiler, and the RBLN driver remain host-owned and unbundled, keeping the wheel small and avoiding duplication of vendor toolchains, at the cost of requiring users to provision those pieces themselves.

**「Context and impact」** LMCache is a KV-cache management layer for LLM inference, designed to make cached attention state storable, searchable, and reusable across serving engines and clusters \(tool-1-1, tool-1-2, tool-1-3\). This nightly wheel adds a Rebellions RBLN NPU packaging path: the source says it is built from \`dev\` against torch-rbln 0.12.0 and torch 2.13.0+cpu, while torch-rbln, rebel-compiler, and the RBLN driver remain host-owned and unbundled. RBLN refers to Rebellions inference accelerators; torch-rbln is a PyTorch extension for using that NPU, and rebel-compiler is required separately via the RBLN package index and an RBLN Portal account \(tool-2-1, tool-2-2, tool-2-3\). The impact is a new hardware-backend distribution path rather than a described core KV-cache change; as a nightly pre-release, stability and production readiness remain unverified.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://opendeer.net/en/repo/lmcache/lmcache">lmcache · OpenDeer - Open Source Project Discovery</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://rebellions.ai/developers/">Developers - Rebellions</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#RBLN`, `#nightly build`, `#release`, `#packaging`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China and Macau to launch cross-border payment link on December 14](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

The People&\#x27;s Bank of China and Macau&\#x27;s monetary authority announced on December 11 that a mainland-Macau cross-border payment link will launch on December 14, 2026, connecting the two payment systems to provide residents with real-time remittances in RMB and Macau patacas.

telegram · zaihuapd · Dec 11, 14:32

**「Background」** The service works by connecting the mainland&\#x27;s online payment interbank clearing system with Macau&\#x27;s fast payment system — the two places&\#x27; everyday retail payment networks — so participating banks can process remittances directly in real time.

**Tags**: `#cross-border payments`, `#Macau`, `#PBOC`, `#payment infrastructure`, `#RMB`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [Paul Graham: Being Dismissed by the Clueless Is Essential for Startups](https://x.com/paulg/status/2131516397906006161) ⭐️ 6.0/10

In a short post on X, startup investor and essayist Paul Graham argues that having a new startup dismissed by &quot;the clueless&quot; is not merely harmless but essential. He says this view has become a heuristic he sometimes uses when generating ideas, framed as a question: &quot;What could you make that would be dismissed?&quot;

The post presents this as a mental model for founders and idea generation rather than a data-backed finding. It reframes contrarian dismissal—often treated as a warning sign—as a possible signal that an idea is non-obvious enough to be worth pursuing. No supporting examples, evidence, or engagement metrics were included in the supplied material.

twitter · Paul Graham · Dec 11, 22:28

**「Context and significance」** Paul Graham’s post offers a compact startup idea-generation heuristic: rather than treating dismissal by people who do not understand a new idea as merely tolerable, he argues it is essential for a new startup. He turns that observation into a question founders can use: “What could you make that would be dismissed?” The implication is that ideas obvious to informed contemporaries may be crowded, while ideas that provoke uninformed rejection may contain room for a startup.

The post is an opinion and mental model, not a research finding or a detailed framework. Graham does not define “the clueless,” give examples, or explain how founders should distinguish useful contrarian dismissal from legitimate criticism. That ambiguity matters: the heuristic is best read as a prompt for generating and stress-testing ideas, not as proof that any dismissed idea is valuable.

No community comments were available, so there is no public discussion thread to summarize alongside the post.

**Tags**: `#startups`, `#idea-generation`, `#contrarian`, `#founder-advice`, `#mental-models`

---