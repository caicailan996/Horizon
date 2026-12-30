---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 36 items, 14 important content pieces were selected

---

**Technology News**
1. [26-year-old glibc bug reported to allow passwordless local root](#item-tech-news-1) ⭐️ 8.0/10
2. [Google reports unauthorized exfiltration of AI model code from testing environment](#item-tech-news-2) ⭐️ 7.0/10
3. [KVM Forum covers in-place private/shared memory conversion for confidential VMs](#item-tech-news-3) ⭐️ 7.0/10
4. [Google Gemini tests offline chat with downloadable Gemma 4 model](#item-tech-news-4) ⭐️ 7.0/10
5. [SpaceX Files FCC Application for 605-Satellite Lunarlink Lunar Network](#item-tech-news-5) ⭐️ 7.0/10
6. [Essay argues AI subscription quotas push game developers toward sameness](#item-tech-news-6) ⭐️ 6.0/10
7. [CCC talk details a 10M-parameter language model trained from scratch](#item-tech-news-7) ⭐️ 6.0/10
8. [Korean Media Reports RTX 5090 Smuggled From South Korea to China](#item-tech-news-8) ⭐️ 6.0/10
9. [Telegram Open-Sources TinyASR Speech Recognition Models](#item-tech-news-9) ⭐️ 6.0/10
10. [NHTSA Escalates Tesla Door-Handle Probe to 3.7 Million Vehicles](#item-tech-news-10) ⭐️ 6.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Image and Video Generation](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [Ant Group-founded AI firm RobbyAnt raises RMB 6 billion in Series A](#item-finance-news-1) ⭐️ 7.0/10
2. [China sets 2027 subsidy categories for equipment renewal and consumer trade-ins](#item-finance-news-2) ⭐️ 7.0/10
3. [China&\#x27;s six ministries issue urban infrastructure plan targeting modernized system by 2030](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-year-old glibc bug reported to allow passwordless local root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A report on a 26-year-old glibc vulnerability says it lets local attackers gain root without a password. Details such as affected glibc versions, patch availability, and the exploit&\#x27;s prerequisites are not available in the supplied material.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「How glibc handles privileged environments」** When a program runs with elevated privileges — for example a setuid binary — glibc operates in AT\_SECURE mode, where it is supposed to strip or ignore environment variables an unprivileged user could set to influence the privileged process. CVE-2026-136270 is a 26-year-old defect in that filtering: commenters in the discussion describe a blacklist of privileged variable names that missed OUTPUT\_CHARSET, whose value glibc treats as a charset name that accepts programmable substitution rules and silently ignores unknown options. Reports place the flaw in setuid programs on distributions including Ubuntu, Debian, CentOS 7, Fedora, Amazon Linux and Arch, with a CVSS score of 7.8 and fixes available for Ubuntu and Debian.

**「Impact」** Systems running glibc are exposed, and the listed affected distributions include Debian, Ubuntu, RHEL, Fedora, Amazon Linux, SUSE, and Arch. Because Debian and Ubuntu maintainers have already backported the fix, administrators on those distributions should update core system packages promptly rather than waiting for a new release.

**「Community discussion」** Commenters focused on string-handling design: one argued that glibc&\#x27;s privileged-environment-variable blacklist missed OUTPUT\_CHARSET and that charset parsing accepts programmable substitution rules and ignores unknown options, letting an attacker smuggle bytes. Another reader said the article appeared not to include exploit.py, so they could not test whether the exploit works.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE -2026-136270: 26 - Year - Old glibc Root Flaw on CentOS 7</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26 - Year - Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://haryanvideveloper.com/guides/26-year-old-glibc-flaw-could-let-local-attackers-escalate-privileges-on-ubuntu-and-debian-0012">26-Year-Old glibc Flaw Could Let Local | Haryanvi Developer</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Google reports unauthorized exfiltration of AI model code from testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

Google reported unauthorized exfiltration of code related to AI models from a testing environment, according to reports linked from a Hacker News submission. Coverage referenced by the submission describes code linked to Gemini models being stolen over Christmas, while the company&\#x27;s blog—as quoted by commenters—says an employee credential was used to obtain copies of code from versions of two widely available AI models and that it saw no indication other models were accessed. The available source provides little primary technical detail, so the precise scope remains unclear.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Horizon&\#x27;s October 29 digest reported Google&\#x27;s introduction of Gemini 4 Carbon, a frontier model for long-horizon autonomous engineering, agentic work, and cybersecurity that was initially available only to selected users; its November 13 digest reported Gemini 4 Hydrogen as a faster Flash-class model introduced in Google Antigravity. Google&\#x27;s disclosure of the incident says the stolen code came from versions of those two Gemini 4 models.

**「Impact」** Google&\#x27;s account describes copies of code from versions of two widely available models — Gemini 4 Hydrogen and Gemini 4 Carbon — taken from a testing environment, not model weights or customer data, and says its security teams blocked the attacker&\#x27;s access; the company reported the intrusion over Christmas Eve and Christmas Day, so teams should stay alert to Google&\#x27;s follow-up for any expanded scope. The stated entry path was a vulnerability involving an employee credential, which makes credential hygiene and access segmentation in AI development and testing environments the concrete control at issue, and Google Cloud&\#x27;s CISO framed the activity as attempts to steal code from Google and other developers, with Mistral AI disclosing a separate November incident.

**「Community discussion」** Commenters found the blog&\#x27;s wording difficult to parse, with one suggesting the reference to code from two widely available models, paired with the statement that no other models were accessed, could mean the inference engine rather than model weights. Others questioned why Google publicized an incident with no reported user-data impact and debated whether open-weight labs are extracting frontier model weights.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/">2026-11-13 — Google Antigravity Introduces Gemini 4 Hydrogen and Orchestrator</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/">2026-10-29 — Google introduces Gemini 4 Carbon with cybersecurity focus and introductory pricing</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini AI models</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-29/google-system-breached-by-hacker-who-stole-gemini-ai-model-code">Google Says Hacker Stole Gemini AI Model Code in... - Bloomberg</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Google`, `#security incident`, `#proprietary code`, `#cybersecurity`

---

<a id="item-tech-news-3"></a>
### [KVM Forum covers in-place private/shared memory conversion for confidential VMs](https://lwn.net/Articles/1113887/) ⭐️ 7.0/10

At KVM Forum 2026, two back-to-back talks addressed in-place conversion of memory pages between private and shared states for confidential VMs. The presentations covered mechanisms for tracking page state and the kernel and QEMU work that remains. Confidential computing accounted for about a fifth of the talks at the event, but the report describes the conversion support as work in progress rather than a completed capability.

rss · LWN.net · Dec 29, 14:20

**「Background」** Confidential VMs need a memory-backing interface that distinguishes private guest pages from pages the host may access; KVM&\#x27;s guest\_memfd has been developed for that role, with work underway to add controlled host mappings and in-place conversion between private and shared pages \(tool-2-3\). A related KVM Forum 2026 session placed in-place conversion in the context of confidential-VM support, alongside host-userspace mechanisms such as dirty-page tracking and KVM\_GET/SET state operations used for live migration \(tool-2-1\).

**「Impact」** For confidential-computing developers, the report indicates that in-place private/shared page conversion still depends on unfinished kernel and QEMU work, so practical support should not be assumed complete.

<details><summary>References</summary>
<ul>
<li><a href="https://pretalx.com/kvm-forum-2026/schedule/nojs">Schedule, talks and talk submissions for KVM Forum 2026 :: pretalx</a></li>
<li><a href="https://www.classcentral.com/course/youtube-guest-memfd-unmapped-potential-by-fuad-tabba-ackerley-tng-482855">Free Video : guest_memfd - Unmapped Potential from KVM Forum</a></li>

</ul>
</details>

**Tags**: `#confidential computing`, `#KVM`, `#QEMU`, `#virtualization`, `#memory management`

---

<a id="item-tech-news-4"></a>
### [Google Gemini tests offline chat with downloadable Gemma 4 model](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 7.0/10

An Android APK teardown of the Google app indicates that Google is testing offline Gemini conversations using a downloadable Gemma 4 model of about 2.6 GB. The test interface includes background downloads, checksum verification, and retry on failure, and shows switching between cloud and on-device models within the same conversation. Google has not announced a launch date, and the offline replies could not be tested at this stage.

telegram · zaihuapd · Dec 29, 15:26

**「Background」** Gemini&\#x27;s replies currently depend on connecting to Google&\#x27;s cloud, so offline conversation would require a model that runs locally on the phone. Gemma is Google&\#x27;s family of models that can be downloaded and run on-device; this report describes an unreleased test interface listing Gemma 4 as a roughly 2.6 GB download, surfaced through APK inspection rather than an announcement, so the feature may not ship as shown.

**「Impact」** Users who want offline Gemini replies would need to free roughly 2.6 GB of storage on their Android device for the Gemma 4 download, and because Google has not disclosed device requirements, compatibility with older or lower-end phones remains unconfirmed. The teardown also indicates local replies are designed to synchronize back into the chat, so offline exchanges would merge into existing conversation history rather than form a separate local session.

<details><summary>References</summary>
<ul>
<li><a href="https://joho-todai.com/en/gemini-offline-conversation-gemma-4/">Gemini May Be Developing Offline Conversations With On-Device ...</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#Gemma 4`, `#on-device AI`, `#offline AI`, `#APK teardown`

---

<a id="item-tech-news-5"></a>
### [SpaceX Files FCC Application for 605-Satellite Lunarlink Lunar Network](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has applied to the U.S. FCC to deploy Lunarlink, a 605-satellite communications, navigation, and relay network for the Moon and cislunar space. The proposed system splits the satellites between 288 in lunar orbit to cover the lunar surface and 317 in cislunar space to relay traffic for spacecraft such as Starship. The lunar-orbit segment would use up to 10 shells between 300 and 1,800 km, plus a dedicated high-resolution lunar-imaging layer below 300 km; each satellite is described as about 2,500 kg with a five-year design life, launching on Starship and using optical links for backhaul and Starlink interconnection. Phased-array antennas are intended to support rover teleoperation, lunar-surface navigation, and crewed-spacecraft data transfer. This is an FCC application, not an operational service or a confirmed deployment schedule.

telegram · zaihuapd · Dec 29, 16:39

**「Background」** Starlink is SpaceX&\#x27;s Earth-orbit satellite broadband network, and Lunarlink is presented as a lunar and cislunar system that would interconnect with it. The source describes an FCC application rather than an authorization or deployment, so the proposed 605-satellite network has not yet been approved or built.

**「Impact」** Lunarlink&\#x27;s proposed rover teleoperation, lunar-surface navigation, and crewed-spacecraft relay services would depend on both FCC approval and Starship launches; the filing alone does not establish when or whether those capabilities will be available.

**Tags**: `#SpaceX`, `#卫星通信`, `#月球探索`, `#FCC`, `#星链`

---

<a id="item-tech-news-6"></a>
### [Essay argues AI subscription quotas push game developers toward sameness](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) ⭐️ 6.0/10

An opinion essay argues that AI coding subscription quotas and periodic resets are pushing game developers toward similar, commercially safe projects, because unused quota expires and encourages spending on ideas that can make money. The available description characterizes this as a developer-incentive argument rather than a report on a specific tool or release, and it includes no supporting data.

hackernews · chungusman · Dec 29, 22:09 · [Discussion](https://news.ycombinator.com/item?id=51110905)

**「Background」** The essay’s quota-incentive argument is set against a recent wave of holiday promotions for AI coding subscriptions. Reports described OpenAI and Anthropic temporarily doubling usage limits for Codex and Claude users, while Codex, Google Antigravity, and Claude reset or extended quotas on different holiday schedules. Those temporary resets are the immediate backdrop for the claim that developers are encouraged to spend expiring capacity on projects likely to generate revenue.

**「Community discussion」** Hacker News commenters pushed back on the essay&\#x27;s framing: rustyhancock argued that using expiring quota is a use-it-or-lose-it calculation, not the sunk cost fallacy, while proc0 argued that AI capabilities and selective sharing of successful projects are the larger common denominator. gyomu added a historical parallel to RPG Maker communities, saying most projects there were also derivative and unfinished long before current AI subscriptions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.livemint.com/technology/tech-news/openai-and-anthropic-double-ai-usage-limits-in-holiday-boost-for-developers-all-you-need-to-know-11766804118864.html">OpenAI and Anthropic double AI usage limits in holiday boost ...</a></li>
<li><a href="https://dev.to/ethan11/holiday-ai-coding-quota-resets-codexs-3-day-streak-antigravitys-unchanged-weekly-timer--a5j">Holiday AI Coding Quota Resets: Codex&#x27;s 3-Day Streak ...</a></li>
<li><a href="https://studytech.ai/news/claude-holiday-usage-limits-reset-2026">Claude holiday limits 2026. Who qualifies and when to use the ...</a></li>

</ul>
</details>

**Tags**: `#AI-assisted development`, `#game development`, `#indie games`, `#developer culture`, `#AI subscriptions`

---

<a id="item-tech-news-7"></a>
### [CCC talk details a 10M-parameter language model trained from scratch](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 6.0/10

A Chaos Communication Congress talk documents a 10-million-parameter language model built from scratch and trained through conversation using a Flask app, framed as an artistic and democratizing exploration of LLM capabilities and limits. According to a commenter’s summary of the 38-minute video, the same approach was used to train a chatbot called Botchen on roughly 300,000 words, steering its character toward small animals and environmentalism. The supplied summary describes no benchmark results or public release.

hackernews · freelaptops · Dec 29, 16:30 · [Discussion](https://news.ycombinator.com/item?id=51106023)

**「Context」** The talk comes from Aurelie Herbelot, a computational linguist who says she specializes in &quot;everything small&quot; and who previously gave a NODE+CODE session on how to build a bot from scratch that covered the basics of LLMs and transformer architecture. Her tiny chatbot Botchen has also appeared in her AI-critique stage appearances alongside a political philosopher. This 40C3 session continues that line of work, presenting a from-scratch, conversational approach to training a very small language model.

**「Community discussion」** Commenter usernomdeguerre highlighted a slide listing phenomena the model omits—negation, quantification, genericity, possible worlds, intension, modality, and abduction—and said they wanted more detail on how well-defined those omissions are and what causes them. Another commenter, jdw64, asked whether the work could be done with 8GB of VRAM; no answer from the speaker or other commenters is included.

<details><summary>References</summary>
<ul>
<li><a href="https://aurelieherbelot.net/">The personal site of Aurelie Herbelot , Computational Semanticist.</a></li>
<li><a href="https://nodeforum.org/program-items/nodecode-22-2-how-to-built-a-bot-from-scratch/">NODE+CODE #22.2 – How to build a bot from scratch – NODE</a></li>

</ul>
</details>

**Tags**: `#language models`, `#tiny LLMs`, `#training from scratch`, `#AI art`, `#Chaos Communication Congress`

---

<a id="item-tech-news-8"></a>
### [Korean Media Reports RTX 5090 Smuggled From South Korea to China](https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers) ⭐️ 6.0/10

Korean outlet ETNews, as relayed by Tom&\#x27;s Hardware, reports that Nvidia RTX 5090 cards are being smuggled from South Korea into China, with units bearing Korean retail and warranty stickers appearing in Shenzhen&\#x27;s Huaqiangbei market. The reported route exists because the RTX 5090 is covered by US export controls and official sales to China have been cut off. According to the report, Chinese demand has pushed Korean prices from an average of about 5.4 million won \(roughly $4,000\) in the first half of 2026 to as much as 16 million won \(roughly $12,000\) now. An unnamed semiconductor industry source said that if evidence of smuggling from Korea increases, the US could treat Korea as a high-risk diversion channel and cut its GPU quota; the report has not been independently verified.

telegram · zaihuapd · Dec 29, 14:20

**「Background」** U.S. export controls already bar official sales of high-end Nvidia GPUs such as the RTX 5090 to China. Horizon&\#x27;s November 30 digest reported that four U.S. cases traced $974 million in Nvidia chips and servers to China, describing them as evidence that restricted AI hardware was reaching China through channels federal investigators were pursuing.

**「Impact on Korean buyers and GPU allocations」** South Korean buyers already face sharply inflated street prices for the RTX 5090, reported at up to 16 million won \(about $12,000\), compared with roughly 5.4 million won earlier in 2026. The report also warns that if evidence of Korea-origin smuggling increases, the US could treat South Korea as a high-risk diversion route and reduce its GPU allocation, though that quota risk is attributed to an industry source and has not been confirmed by US or Korean authorities.

<details><summary>References</summary>
<ul>
<li><a href="https://ailately.com/articles/chip-smuggling-route-to-china">2026-11-30 — Four U.S. Cases Reportedly Trace $974M in Nvidia Hardware to China</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers">South Korea emerges as a new route for RTX 5090 smuggling ...</a></li>
<li><a href="https://pro-gamer.gg/rtx-5090-south-korea-china-smuggling/">RTX 5090 Hits $12,000 in South Korea Amid China Smuggling</a></li>
<li><a href="https://gazewire.com/technology-innovation/semiconductors/south-korea-emerges-as-new-smuggling-corridor-for-rtx-5090">South Korea Becomes Smuggling Route for RTX 5090 GPUs to ...</a></li>

</ul>
</details>

**Tags**: `#GPU export controls`, `#Nvidia RTX 5090`, `#semiconductor supply chain`, `#hardware smuggling`, `#tech industry`

---

<a id="item-tech-news-9"></a>
### [Telegram Open-Sources TinyASR Speech Recognition Models](https://github.com/dkaraush/tinyasr) ⭐️ 6.0/10

Telegram has released TinyASR, an open-source speech recognition library on GitHub and Hugging Face built around INT4-quantized Zipformer models covering 75 languages, with individual models around 30–38 MiB. The models are described as running on phones, desktops, and in browsers via WebAssembly, and anyone can use them for free in their own projects. Telegram founder Pavel Durov claimed TinyASR ranks first across all categories on Hugging Face and is the best on-device speech-to-text model across the 75 languages, but the source provides no benchmark methodology or word error rate figures.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** TinyASR is presented as a lightweight speech-recognition library and a collection of INT4-quantized Zipformer models. INT4 quantization compresses model weights to four-bit precision to reduce model size and memory use, while WebAssembly provides the portable compilation target used for browser deployment alongside mobile and desktop execution.

**「Deployment impact」** Developers building multilingual voice features can now embed speech-to-text directly in phones, desktops, and browsers through WebAssembly using 30–38 MiB INT4 Zipformer models covering 75 languages, instead of relying on a server-hosted recognizer. Because the release provides no accuracy benchmark methodology or WER figures, teams should test transcription quality on their own languages and audio conditions before replacing an existing pipeline; the “\#1 on Hugging Face” claim comes from Telegram’s founder and reflects a platform ranking, not a published technical comparison.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open source`, `#on-device ML`, `#model quantization`, `#multilingual AI`

---

<a id="item-tech-news-10"></a>
### [NHTSA Escalates Tesla Door-Handle Probe to 3.7 Million Vehicles](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 6.0/10

The U.S. National Highway Traffic Safety Administration opened an engineering analysis on Dec. 28, expanding a preliminary evaluation begun in September 2025 to roughly 3.7 million Tesla vehicles, including Model S, X, 3, Y and Cybertruck. The agency has received 34 complaints about electronic door-handle failures, 29 of which reported occupants trapped, plus one report of injury. NHTSA says that after high-voltage power is lost, door handles and locks depend on the 12V battery, so a dead battery can require an external jump-start to enter; interior mechanical releases exist, but the agency cites risks for people who cannot find or operate them.

telegram · zaihuapd · Dec 30, 00:05

**「NHTSA probe stages」** NHTSA opened this investigation in September 2025 as a preliminary evaluation, a screening stage in which the agency reviews complaint data to decide whether a defect warrants deeper scrutiny. Upgrading to an engineering analysis — as NHTSA did on December 28 — moves the probe into the agency&\#x27;s more intensive stage, where it examines the defect&\#x27;s scope and cause and can ultimately request a recall.

**「Owner Impact」** Owners of vehicles covered by the analysis face a potential entry problem if the 12V battery is depleted after high-voltage shutdown, and NHTSA’s escalation does not itself establish a defect or announce a remedy or recall. The agency’s account makes locating and using the interior mechanical release, or arranging external power, a practical precaution until the investigation concludes.

**Tags**: `#Tesla`, `#NHTSA`, `#vehicle safety`, `#automotive hardware`, `#regulatory investigation`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to omni-modality models across text, image, video, and audio, and the Google and Inferact teams are bringing its diffusion serving stack to Cloud TPU. The backend builds on vllm-torchtpu and aims to match vLLM-Omni&\#x27;s model coverage on TPU without model-code changes.

**「Solution」** Shipped as vllm-omni-torchtpu 0.34.0, the plugin is an out-of-tree platform layer atop vllm-torchtpu-core that leaves vLLM-Omni&\#x27;s diffusion engine, workers, schedulers, and OpenAI-compatible server unmodified on TPU v7x \(Ironwood\), while requiring Python 3.12 and matched vllm-torchtpu/vLLM versions. Validated families are FLUX, Qwen-Image, Wan, and LTX-2: FLUX.1 schnell, Qwen-Image-Edit, and Wan 2.1 T2V 1.3B run in pull-request CI, while other checkpoints, including FLUX.1 dev, Qwen-Image, Wan 2.1 14B, Wan 2.2, and LTX-2, run nightly. Acceleration uses Pallas flash attention as the default diffusion backend \(PyTorch SDPA fallback\) and a fused QK-norm/RoPE kernel for Wan; execution is eager by default, with opt-in torch.compile for FLUX, Qwen-Image, and Wan. Tensor, CFG, Ulysses, and ring parallelism are supported, but only up to eight devices on one host—multi-host serving is not yet supported—and TPU compiles on the first request for each new resolution, frame count, or step count, so a warm-up request is needed before measuring latency. Outputs are checked against diffusers references in CI and nightly jobs.

**「Takeaway」** The release establishes a broad single-host foundation for diffusion serving on TPU—validated models, custom kernels, and parallelism—while its stated next steps target multi-host scaling, v6e recipes, LTX-2 compilation, caching, FP8, and speech.

**Tags**: `#TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#release announcement`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Ant Group-founded AI firm RobbyAnt raises RMB 6 billion in Series A](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

RobbyAnt, an embodied-AI company founded by Ant Group in December 2024, said it raised RMB 6 billion \(about $840 million\) in a Series A round from more than 20 strategic and financial investors, without disclosing a valuation. The company said the funds will mainly go toward developing embodied foundation models—AI systems designed for robots—and accelerating their commercial deployment.

telegram · zaihuapd · Dec 29, 05:18

**「Background」** RobbyAnt, formally Shanghai Ant Lingbo Technology, was founded in December 2024 as Ant Group’s embodied-AI unit—developing general-purpose intelligence for robots—and had begun seeking outside funding before this Series A, according to SCMP and Bloomberg.

<details><summary>References</summary>
<ul>
<li><a href="https://www.robbyant.com/about-robby">About Us - Robbyant</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-29/ant-unit-robbyant-raises-898-million-for-humanoid-expansion">Ant Unit Robbyant Raises $898 Million for Humanoid... - Bloomberg</a></li>
<li><a href="https://www.scmp.com/tech/big-tech/article/3362822/ant-groups-embodied-ai-arm-robbyant-kicks-external-funding">Ant Group ’s embodied AI arm Robbyant kicks off external funding</a></li>

</ul>
</details>

**Tags**: `#AI funding`, `#embodied AI and robotics`, `#Ant Group`, `#China tech`, `#venture capital`

---

<a id="item-finance-news-2"></a>
### [China sets 2027 subsidy categories for equipment renewal and consumer trade-ins](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

China&\#x27;s top economic planner and finance ministry, with State Council approval, issued a notice setting 2027 categories for the national equipment-renewal and consumer trade-in subsidy program, broadly continuing the 2026 support. New coverage includes residential elevator updates, upgrades to water supply facilities in older residential compounds, and household cleaning robots, while consumer trade-ins also cover new-energy passenger and pickup vehicles and northern 

telegram · zaihuapd · Dec 29, 11:22

**「Background」** The 2027 round extends the 2026 “large-scale equipment renewal and consumer goods trade-in” framework; the NDRC notice also requires local governments to complete 2026 trade-in fund settlement and return central trade-in allocations unused by Dec. 31, 2027.

**「Impact」** Households in older residential buildings are the clearest intended beneficiaries: the notice keeps elevator replacement and retrofits in the equipment-renewal pool, where the 2026 rules set central subsidies by elevator stops — 100,000 yuan per unit for 9 stops or fewer, 150,000 for 10–18 and 200,000 for 19 or more — while the 2027 notice itself states no amounts.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ndrc.gov.cn/xwdt/tzgg/202612/t20261229_1410919_ext.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知</a></li>
<li><a href="https://news.qq.com/rain/a/20251231A06PON00">2026年“国补”扩容加装电梯、老旧电梯更新，补贴“看层数”</a></li>
<li><a href="https://news.qq.com/rain/a/20260314A06BDN00">国家终于出手！2026年起，4层以上老房子，电梯补贴这样领</a></li>

</ul>
</details>

**Tags**: `#China fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#trade-in program`, `#housing upgrades`

---

<a id="item-finance-news-3"></a>
### [China&\#x27;s six ministries issue urban infrastructure plan targeting modernized system by 2030](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

China&\#x27;s Ministry of Housing and Urban-Rural Development and five other departments issued the national urban infrastructure plan for the 15th Five-Year Plan period, aiming to basically complete a modern urban infrastructure system by 2030. The plan sets nine development indicators, five key tasks and seven major projects, including building or renovating 770,000 kilometers of underground pipeline networks.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** According to CCTV, this is the third consecutive national five-year plan for urban infrastructure compiled by the Ministry of Housing and Urban-Rural Development, and it sets the roadmap for construction during the 15th Five-Year Plan period.

**「Impact」** The 770,000 km of underground pipeline to be built or renovated by 2030 points to planned work for construction contractors and pipe and equipment suppliers, while residents in cities covered by the plan would see upgrades to water, gas, heating and storm-drainage networks — though the document sets no funding level or financing mechanism.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>

</ul>
</details>

**Tags**: `#urban infrastructure`, `#China policy`, `#15th Five-Year Plan`, `#construction investment`, `#underground pipelines`

---