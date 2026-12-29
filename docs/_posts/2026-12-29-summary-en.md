---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 69 items, 19 important content pieces were selected

---

**Technology News**
1. [Reported Breach of Ansible Galaxy Registry Prompts Collection Integrity Checks](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 ships large bug-fix batch and early classical-crypto response](#item-tech-news-2) ⭐️ 8.0/10
3. [CCC Talk Details Hacking the Starlink User Terminal](#item-tech-news-3) ⭐️ 8.0/10
4. [China’s First AI Law Draft Submitted for Initial Review](#item-tech-news-4) ⭐️ 8.0/10
5. [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](#item-tech-news-5) ⭐️ 8.0/10
6. [Linux man-pages reported unmaintained due to lack of funding](#item-tech-news-6) ⭐️ 7.0/10
7. [Umber-Finch-check tests for reported Claude-linked executable](#item-tech-news-7) ⭐️ 7.0/10
8. [Translated Essay on DeepSeek Engineer&\#x27;s Mindset Draws Hacker News Debate](#item-tech-news-8) ⭐️ 7.0/10
9. [Claude Desktop Trojan Claim Centers on Remotely Unlockable Encrypted Binary](#item-tech-news-9) ⭐️ 7.0/10
10. [China&\#x27;s CVERC reports Windows trojan targeting AI dev environments](#item-tech-news-10) ⭐️ 7.0/10
11. [QBasically Virtual QBASIC Environment Draws Nostalgia, Compatibility Reports](#item-tech-news-11) ⭐️ 6.0/10
12. [Linux Proposal Adds Restrictive Seals to File Descriptors](#item-tech-news-12) ⭐️ 6.0/10
13. [Japan Exempts Driverless Vehicles From Steering Wheel and Pedal Rules](#item-tech-news-13) ⭐️ 6.0/10
14. [Unitree open-sources Dex5-S pen-spinning and vision teleoperation skills](#item-tech-news-14) ⭐️ 6.0/10

**Technology Blog**
1. [Serving MAGI-2&\#x27;s 482B MoE Diffusion Model with vLLM-Omni](#item-tech-blog-1) ⭐️ 8.0/10

**AI Open Source Projects**
1. [LMCache 发布 Nightly RBLN NPU 构建包](#item-ai-projects-1) ⭐️ 6.0/10
2. [LMCache Nightly ROCm 7.2 Wheels](#item-ai-projects-2) ⭐️ 5.0/10
3. [LMCache Nightly: CUDA 13.0 Wheels for Linux amd64 and arm64](#item-ai-projects-3) ⭐️ 5.0/10

**Twitter News**
1. [@dotey Recommends Open Artifacts Podcast-Digest Template for Text Podcast Summaries](#item-twitter-news-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported Breach of Ansible Galaxy Registry Prompts Collection Integrity Checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A reported breach of Ansible&\#x27;s official Galaxy registry has prompted guidance that organizations verify the integrity of collections downloaded since December 7, the date given for the attack in the report as quoted in the discussion. The advice covers downloads made directly, through a mirror, or from a cache, so installations picked up indirectly are also in scope for verification. The supplied item consists only of the headline and community comments rather than the full report, so the mechanism and scope of the compromise, and any confirmation from Ansible or Galaxy maintainers, are not established here.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry from which Ansible collections are downloaded directly or through CI/CD pipelines, mirrors, and caches. Lava&\#x27;s reports say the registry was compromised through a zero-day on December 7, 2026, but the breach was not discovered until December 26, when the site was taken offline.

**「Exposure checks for Galaxy users」** Organizations that pulled collections from Ansible Galaxy on or after December 7, including through mirrors or caches, should inventory what is installed \(versions, paths, sources, and download dates\) and verify integrity rather than trust cached copies; a commenter has published such inventory steps on the Ansible forum. StepSecurity reports that the attacker&\#x27;s uploads targeted Galaxy credentials and users&\#x27; GitHub OAuth tokens and that it verified 1,026 collection versions, so exposure checks should cover credential rotation as well as collection integrity.

**「Community discussion」** Commenters pointed readers to a cross-posted guide on the Ansible forum for identifying which collections and roles are installed, including their versions, paths, sources, and dates, after an earlier comment containing code snippets was lost. One commenter argued that package repositories are currently the highest-risk target, while others raised general concerns about self-hosted services exposed outside a VPN and about AI-era attacks; those remarks were broad and not specific to Galaxy.

<details><summary>References</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy compromise on 7 December 2026, collections to check</li>
<li>Ansible Galaxy Compromise Tied to Zero-Day, Site Offline</li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>

</ul>
</details>

**Tags**: `#supply chain security`, `#Ansible`, `#open source security`, `#DevOps`, `#security incident`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 ships large bug-fix batch and early classical-crypto response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 contains what its release notes call an unprecedented number of bug fixes, some with security impact; the project says more changes were committed in the 2.5 months between openssh-10.6 and 10.7 than in all of 2025. The notes also describe the release as OpenSSH&\#x27;s initial response to growing uncertainty about classical cryptography, naming finite-field cryptography and elliptic-curve cryptography in 256-bit prime fields, though the supplied excerpt cuts off before detailing that response. Anyone running SSH servers or clients is affected, and because SSH is negotiated between two endpoints, the fixes only take effect once both sides are upgraded.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** Horizon&\#x27;s October 7 digest covered OpenSSH 10.6, which enabled the hybrid ssh-mldsa44-ed25519 post-quantum signature algorithm and disabled the LZ77 dictionary coder in ssh and sshd to mitigate side-channel leaks — early steps in the project&\#x27;s move beyond classical cryptography. Horizon&\#x27;s December 6 digest reported a merged openssh-portable commit making ECDSA P-384 the default key type generated by ssh-keygen, though it did not state which release would ship it.

**「Compression removal and upgrade planning」** OpenSSH 10.7 warns that SSH compression support will be removed in a future release, with reports saying the first step will be disabling it by default on the server, so operators who rely on SSH-level compression over slow or metered links should plan to move compression to another layer or pin an older release. Newly added post-quantum key agreement and ML-DSA-87 composite signature support only take effect when negotiated by both endpoints, so mixed-version fleets will keep falling back to existing algorithms until client and server are upgraded together.

**「Community discussion」** Commenters welcomed leaving compression behind at this layer, with OneManHorde calling it a separation-of-concerns violation long before it turned out to have cryptographic implications. yayachiken asked whether moving back to ECDSA revives nonce-reuse risk and whether non-obvious operational guidance \(such as ensuring VMs have virtio-rng\) is still warranted, while ashvardanian noted that even simple security patches take months to reach some distributions and that both endpoints must upgrade. throw0101c pointed to Ubuntu 24.04 post-quantum PPAs, including an openssh-pq package at 10.6p2.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/1098980/">2026-10-07 — OpenSSH 10.6 adds post-quantum signatures, deprecates scp -R</a></li>
<li><a href="https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8">2026-12-06 — OpenSSH changes ssh-keygen default key type to ECDSA P-384</a></li>
<li>OpenSSH 10.7 ships unprecedented bug fixes and post-quantum defaults | LavX News</li>
<li>OpenSSH 10.7 logs 274 Anthropic scanner fixes, speeds up releases | MLQ.ai</li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#SSH`, `#release notes`

---

<a id="item-tech-news-3"></a>
### [CCC Talk Details Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A Chaos Computer Club conference talk presents security research into the Starlink user terminal, including a reported same-day fix for a TFTP daemon issue after disclosure to SpaceX. Commenters say SpaceX paid $100,000 and brought two students to Redmond to help harden the software stack with PAC, MDWE, and seccomp, but those remediation details come from the discussion rather than the linked source and are not independently verified.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Context」** A Starlink user terminal is the embedded, subscriber-side hardware that maintains the radio link to the satellite constellation and sits inside a customer&\#x27;s network, making it an internet-exposed Linux-class device rather than a purely passive modem. The published description for the 40C3 talk \(39 minutes, delivered December 27\) frames the research around that exposure, noting that &quot;due to recent conflicts Starlink has become a major target for nation-state actors trying to disrupt, disable, or&quot; attack the service.

**「Impact」** Starlink terminal owners should confirm their hardware has received the firmware containing the patched sxtftpd daemon and the added defenses, including seccomp sandboxing, AppArmor, stack canaries, and pointer authentication. Because CVE-2026-90478 and the associated local-network chain allowed root access to the terminal, unpatched units remain exposed; the additional hardening is defense in depth, not a substitute for the fix.

**「Community Discussion」** Commenters praised SpaceX&\#x27;s response, with one contrasting it to most IoT and router vendors that would not reply to an initial report for nine months, while another questioned why the researchers reported the issue to SpaceX rather than the Ukrainians. A participant also noted that the talk says the TFTP daemon was fixed on the same calendar day as the report.

<details><summary>References</summary>
<ul>
<li>A SpaceX Odyssey: Hacking the Starlink User Terminal - media.ccc.de</li>
<li>Starlink User Terminal (Dishy) sxtftpd Stack Overflow (CVE-2026-90478) Chained with Linux io_uring CVE-2025-40364 for Local-Network Root (Patched)</li>
<li>40C3: Researchers demonstrate root access to Starlink user terminal | heise online</li>
<li>Researchers Achieve Full Root Control of a Starlink Dish Over the Network — Chip Dispatch</li>

</ul>
</details>

**Tags**: `#security research`, `#embedded systems`, `#hardware hacking`, `#responsible disclosure`, `#satellite internet`

---

<a id="item-tech-news-4"></a>
### [China’s First AI Law Draft Submitted for Initial Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China’s draft Artificial Intelligence Law was submitted on December 28 for its first review by the 26th session of the 14th National People’s Congress Standing Committee. The draft contains six chapters and 81 articles covering AI development, governance, and international cooperation, while leaving institutional room for sector-specific applications. It calls for a coordination mechanism, a safety-risk prevention system covering the full AI lifecycle, tiered and classified governance, and an adaptive regulatory system, and it sets out legal liability for failing safety duties or causing serious consequences. The text is a draft under initial review, not enacted law.

telegram · zaihuapd · Dec 28, 08:18

**「背景」** 此前的中国人工智能治理主要通过部门层面和针对具体场景的措施推进，没有一部覆盖全领域的基础性法律。据新华社报道，这部草案被定位为中国人工智能领域“基础性、综合性立法”，立足人工智能发展形势、国内治理需求和全球治理能力建设，全面阐述自主创新、应用牵引、生态协同、开放共赢等原则。此次提请全国人大常委会初次审议，意味着该法进入立法程序的第一步，后续还需经过审议和表决才能生效。

**「Impact」** If enacted, the law would require AI developers and deployers in China to operate under tiered, risk-based governance and full-lifecycle safety obligations, with liability for failing safety duties; the source does not specify which systems fall into each tier or when the requirements would take effect, so organizations would need to track the implementing rules.

<details><summary>References</summary>
<ul>
<li><a href="https://www1.xinhuanet.com/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">人大常委会丨人工智能法草案提请全国人大常委会会议初次审议-新华网</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China`, `#AI governance`, `#legislation`, `#tech policy`

---

<a id="item-tech-news-5"></a>
### [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical vulnerability in Cacti versions 1.2.0 through 1.2.31 lets unauthenticated attackers create permanent administrator accounts when nginx forwards requests to PHP-FPM without first checking whether the requested file exists. The flaw is rated 9.8, has no patch or CVE identifier yet and is tracked as GHSA-qpc4-4j9q-wc9g; proof-of-concept code is public, though no attacks have been confirmed. Researchers reproduced it in a lab and identified three configurations that block exploitation. Recommended mitigations include restricting access to Cacti, adding a file-existence check to the PHP location, setting cgi.fix\_pathinfo=0, and auditing administrator accounts and SNMP strings.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti&\#x27;s web console is a PHP application, so nginx deployments typically pass its requests to a PHP-FPM process. Normal hardening relies on nginx checking that the requested file exists before forwarding it and on PHP&\#x27;s \`cgi.fix\_pathinfo\` setting; when those checks are absent, a crafted path can reach PHP code through an unintended route, which is the precondition for this bypass.

**「Action Required」** Because no fixed release exists and proof-of-concept code is public, operators running Cacti 1.2.0 through 1.2.31 must apply the workaround themselves: add a file-existence check to every nginx PHP location or set cgi.fix\_pathinfo=0. Configurations with that check already in place block the attack, so auditing nginx settings first and then reviewing Cacti accounts for any administrator account you did not create is the practical sequence, since an account created through the flaw is permanent.

<details><summary>References</summary>
<ul>
<li><a href="https://dailysecurityreview.com/resources/cacti-login-bypass-has-public-exploit-and-no-patched-release/">Cacti Login Bypass Has Public Exploit and No Patched Release</a></li>
<li><a href="https://blog.ostorlab.co/cacti-auth-bypass-ghsa-qpc4-4j9q-wc9g.html">Cacti Auth Bypass Creates Admin Account (GHSA-qpc4-4j9q-wc9g)</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Linux man-pages reported unmaintained due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is reported to be no longer maintained because of insufficient funding, according to a mailing-list post linked by LWN. The report concerns a widely used core Linux documentation resource, but the supplied item provides no details on the maintainer&\#x27;s plans, scope, or timing.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Funding shortfall」** Linux man-pages is the project that maintains the manual pages documenting Linux system calls and C library interfaces. In late December 2026, maintainer Alejandro Colomar announced that he would temporarily and indefinitely stop working on both the Linux man-pages project and the shadow project, with reports saying sponsorship had fallen from five sponsors to three. The reports attribute the halt to insufficient funding.

**「Impact」** Users and developers who rely on man pages for command and API documentation cannot assume future updates, and the supplied report identifies no successor or replacement maintainer.

**「Community discussion」** Commenters debated AI&\#x27;s role in documentation: wqtz argued that technical-writing roles have been hit especially hard by AI, while jesol said models should not write human-facing or design-defining documentation. NordSteve reported that an LLM-assisted documentation project produced a mix of useful material and poorly organized content requiring substantial human guidance, while protortyp praised the clear style of maintained man pages.

<details><summary>References</summary>
<ul>
<li>Linux man-pages are no longer maintained due to lack of funding | Tech Bytes</li>
<li>Linux man-pages maintainer halts work after sponsors fall from five to three | MLQ.ai</li>
<li>Linux man-pages maintainer stops work as sponsors fall from five to three</li>

</ul>
</details>

**Tags**: `#linux`, `#open-source`, `#documentation`, `#software-maintenance`, `#funding`

---

<a id="item-tech-news-7"></a>
### [Umber-Finch-check tests for reported Claude-linked executable](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A GitHub project called Umber-Finch-check offers a way to check whether a reportedly suspicious Claude-related executable ran on a device. The item presents a detection checker, not evidence that such an executable exists or that Anthropic distributed it; the underlying allegation is contested. Hacker News discussion focused on privacy, telemetry, and legal implications, including whether the behavior differs from ordinary call-home telemetry.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Background」** The checker follows reports that Claude Desktop bundled an encrypted device-inspection module named &quot;umber-finch,&quot; which was reported to collect hardware, open-port, and keypress data without users&\#x27; knowledge or consent. Anthropic was subsequently reported to have disabled the component, and researchers said stable release 20.3155.2 removed it on Windows and macOS; these are reports about the module and its removal, not findings verified by the checker itself.

**「Impact」** For users trying to assess exposure, the checker can provide a local signal, but the supplied item includes no repository details or independent confirmation, so its result cannot establish that the executable is malicious or that the claim is true.

**「Community discussion」** Commenters disagreed over whether the alleged behavior is exceptional: one asked how it differs from ordinary call-home telemetry, and another argued such collection is normal on modern operating systems. Others said undisclosed collection could be illegal under a privacy policy and argued that detection tools should document the steps and affected locations so users do not have to audit a downloaded script themselves.

<details><summary>References</summary>
<ul>
<li>Claude Desktop device-scanning module sparks spyware claims | Cybernews</li>
<li>Claude Desktop update drops &#x27;umber-finch&#x27; device check, researchers say | MLQ.ai</li>
<li>Anthropic disables hidden Claude Desktop device-inspection test following &#x27;spyware&#x27; accusations — &#x27;Umber Finch&#x27; component could tally keypresses, check open ports, and scan hardware to detect misuse | Tom&#x27;s Hardware</li>

</ul>
</details>

**Tags**: `#security`, `#privacy`, `#Anthropic Claude`, `#telemetry`, `#detection tool`

---

<a id="item-tech-news-8"></a>
### [Translated Essay on DeepSeek Engineer&\#x27;s Mindset Draws Hacker News Debate](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A translated essay titled &quot;The Mind of a DeepSeek Engineer,&quot; published on fredgao.com and shared on Hacker News on December 28, 2026, offers a rare window into the research culture and mindset at the Chinese AI lab. It is analysis and commentary rather than a technical release or product announcement, and the item as supplied does not include the essay text itself. Readers on Hacker News focused their discussion on the fidelity of the English translation, the case for open AI models, and whether current LLMs are on a path toward human-level or self-improving intelligence.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**「Background」** The item is Fred Gao&\#x27;s English translation and introduction of a year-end essay by DeepSeek engineer Liu Shengyu, who writes GPU kernels—the low-level programs that perform much of an AI model&\#x27;s math. In the essay, Liu reflects on the China-US AI race and the future of humanity, and describes coding agents moving from side tasks into design and implementation work he previously did by hand.

**「Community debate」** Commenter dwohnitmok argued the translation softens a key line, noting the original Chinese calls the &quot;golden age of humanity&quot; an illusion \(错觉\) rather than something the author could &quot;almost believe,&quot; and caminanteblanco characterized the attached translation as opinionated enough to warrant posting an alternative Gemini-generated version. On substance, Xunjin argued that open models good enough to run locally for simple tasks would reduce reliance on large data centers, while ozgrakkurt questioned whether LLMs, discounting knowledge, currently exceed average human intelligence and therefore whether self-improving AI is near.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://intelligentartifact.com/posts/inside-the-mind-of-a-deepseek-engineer/">Inside the Mind of a DeepSeek Engineer — Fred Gao</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#AI research culture`, `#open-source AI`, `#translation analysis`, `#Hacker News discussion`

---

<a id="item-tech-news-9"></a>
### [Claude Desktop Trojan Claim Centers on Remotely Unlockable Encrypted Binary](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Claude Desktop users are weighing an unverified claim, attributed to an Anthropic engineer and discussed on Hacker News, that the app ships an encrypted component Anthropic can unlock remotely and use to send an encrypted report back. According to a commenter’s account, the component is a 255 KB file at resources/umber-finch.bin with ciphertext and no local decryption key; when Anthropic enables it server-side, the key is delivered in /device\_check\_token and a second encrypted report is sent to Anthropic. The item includes no primary technical documentation or Anthropic response, so the “trojan” characterization, the report’s contents, and whether the mechanism has actually been activated remain unconfirmed.

hackernews · stefan\_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**「Background」** The component, reported as a roughly 255 KB \(about 256 KB\) encrypted binary named Umber Finch, was surfaced in December 2026 by a developer, LiteLoaderCC, after reverse-engineering Claude Desktop; it contained ciphertexts with no local decryption key and was reported to wait for a server-side enablement signal before scanning the machine and sending an encrypted report back. Reports after the disclosure said Anthropic disabled Umber Finch, and Addy Osmani described it as a test intended to catch account farms and resellers, though reporting notes the company has not clarified what data was actually collected or how the module was meant to be governed.

**「What administrators should do」** Organizations that ran Claude Desktop on Windows or macOS during the undisclosed test should treat those installations as having executed an undeclared system-inspection module: it shipped as an encrypted binary whose purpose was only established by outside reverse engineering, and Anthropic now acknowledges the module existed and has been turned off. Because the unlock and disable were controlled from Anthropic&\#x27;s servers rather than by a client update, administrators reviewing endpoint telemetry or procurement records should confirm the disable applies to their accounts and identify which desktop builds carried the module.

**「Community Discussion」** Commenters treated the mechanism as a serious trust problem even absent evidence of a malicious payload: one said that encrypted code and a server-delivered key make outbound data uninspectable, while another argued it reflects a broader willingness to trust Anthropic’s stated good intentions. A third commenter argued that the risk is not unique to Claude Desktop, saying any harness connected to a third-party inference provider—Claude Code included—can receive shell-command tool calls from a compromised provider.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>
<li><a href="https://www.makeuseof.com/claude-desktop-ran-153-hidden-checks-on-pcs-in-a-secret-anthropic-test/">Claude Desktop ran 153 hidden checks on PCs in a secret ... - MUO</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Claude Desktop`, `#privacy`, `#reverse engineering`, `#supply chain`

---

<a id="item-tech-news-10"></a>
### [China&\#x27;s CVERC reports Windows trojan targeting AI dev environments](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China&\#x27;s National Computer Virus Emergency Response Center and other institutions reported the discovery in China of a Windows trojan targeting AI development environments. According to the report, the malware masquerades as a Windows system service, uses delayed sleep and anti-debugging techniques to evade detection, and can run seven mining programs for more than 30 cryptocurrencies while using CPU and GPU resources. It also steals saved login credentials from AI coding assistants including Claude Code and Cursor IDE, messaging apps including Telegram and Discord, and 18 browsers, potentially causing sensitive-information leaks and financial losses.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** The National Computer Virus Emergency Response Center is the Chinese body that issued this alert and technical analysis, so the report describes a newly discovered trojan rather than a measured infection count. On Windows, services are background processes that can run without an interactive login, which is the mechanism the malware abuses to remain resident.

**「Impact」** Because the trojan specifically harvests credentials stored by Claude Code, Cursor IDE, Telegram, Discord, and 18 browsers, any AI developer whose Windows machine was infected should treat login credentials saved in those tools as compromised and rotate them. The same report notes that the malware also consumes CPU and GPU capacity for mining, so unexplained resource usage is a second signal worth checking on affected AI development workstations.

**Tags**: `#security`, `#malware`, `#AI development tools`, `#credential theft`, `#Windows`

---

<a id="item-tech-news-11"></a>
### [QBasically Virtual QBASIC Environment Draws Nostalgia, Compatibility Reports](https://www.qbasically.com/) ⭐️ 6.0/10

QBasically is a virtual QBASIC environment that has drawn Hacker News discussion around nostalgia and programming education. Commenters report compatibility limits: a developer building a separate virtual QBASIC environment says QBasically has problems with \`PRINT USING\` commands and does not hoist \`AS\` clauses, while another user reports that opening the \`SNAKE.BAS\` example throws an uncaught \`TypeError\`.

hackernews · mysterydip · Dec 28, 15:40 · [Discussion](https://news.ycombinator.com/item?id=51089265)

**「Background」** QBasic is an integrated development environment and interpreter for BASIC dialects based on the QuickBASIC compiler and interpreter. QBasically runs that environment in a browser, including the classic blue editor, graphics, sound, and QB64 extras, plus lessons, with no installation or account required.

**「Community Discussion」** One commenter disputed the common claim that BASIC is a poor first language, arguing that it builds beginners&\#x27; confidence before they encounter C or C++ syntax and tooling; other commenters shared formative QBasic memories from school and early home computing.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/QBasic">QBasic - Wikipedia</a></li>
<li><a href="https://www.qbasically.com/">QBasically: basically QBasic, in your browser</a></li>

</ul>
</details>

**Tags**: `#QBASIC`, `#retro-computing`, `#programming-education`, `#emulators`, `#developer-tools`

---

<a id="item-tech-news-12"></a>
### [Linux Proposal Adds Restrictive Seals to File Descriptors](https://lwn.net/Articles/1114754/) ⭐️ 6.0/10

Josef Bacik has proposed a Linux kernel mechanism, posted as a third-version patch series, that lets a file descriptor&\#x27;s holder attach &quot;seals&quot; limiting what recipients may do with that descriptor. LWN reports that the seals are intended to restrict operations beyond ordinary read/write access, including reopening with different access modes, ioctl\(\) calls, and socket rebinding when descriptors cross trust boundaries. The available excerpt gives the motivation and patch-series version but no design details, API specifics, or indication of kernel uptake.

rss · LWN.net · Dec 28, 16:15

**「Why file-descriptor capabilities matter」** In Unix-like systems a file descriptor is a process-unique handle for an open file, pipe, or network socket, and the kernel lets the holder perform many operations on it beyond plain reads and writes. The proposal before LWN is a version 3 patch series in which seals can be applied either at open time through openat2\(\), which returns a descriptor that carries them from the start, or added to an already-open file.

**「Impact」** For developers passing file descriptors between processes that do not fully trust one another, such seals would provide a proposed kernel-level way to limit the recipient&\#x27;s capabilities beyond the access mode chosen when the file was opened.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/File_descriptor">File descriptor - Wikipedia</a></li>
<li><a href="https://patchew.org/linux/20261218-b4-ofd-seals-v3-0-93593b025d9b@bacik.io/">[v3] fs: add seals to open files | Patchew</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#file descriptors`, `#security`, `#open source`, `#LWN`

---

<a id="item-tech-news-13"></a>
### [Japan Exempts Driverless Vehicles From Steering Wheel and Pedal Rules](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 6.0/10

Japan&\#x27;s Ministry of Land, Infrastructure, Transport and Tourism announced on December 25 that, from December 27, driverless autonomous vehicles without a driver&\#x27;s seat will be exempt from requirements for steering wheels, pedals, and mirrors. The exemption is limited to vehicles with a manual driving speed of no more than 6 km/h, and the crash occupant-protection waiver applies only to driverless trucks; passenger cars and buses must still comply. The revision also incorporates UN Level 3 and Level 4 automated driving standards, requiring safety no lower than that of a capable and careful human driver. The standards apply to new vehicles from January 30, 2027, and to models continuing in production from September 1, 2028.

telegram · zaihuapd · Dec 28, 02:34

**「Background」** Japan&\#x27;s vehicle safety standards were written around human-driven designs, requiring a driver&\#x27;s seat together with a steering wheel, pedals and mirrors — hardware that purpose-built driverless vehicles do not have. The ministry&\#x27;s revision, announced on December 25 and effective December 27, removes those assumptions for qualifying vehicles and brings in the UN&\#x27;s Level 3/4 automated driving standards, which set safety at least equivalent to a capable and careful human driver.

**「Impact」** Vehicle makers can now design seat-less driverless models without steering wheels, pedals, or mirrors, and Japan&\#x27;s shift from case-by-case certification to common safety standards is meant to make mass production easier, according to reporting on the revision. The limits still bind: the exemption is confined to vehicles whose manual driving speed does not exceed 6 km/h, and the crash occupant-protection waiver applies only to driverless trucks, so passenger cars and buses must still meet those standards. New models must also satisfy the UN Level 3/4 requirements from January 30, 2027 \(existing production models from September 1, 2028\), and the equipment waiver alone does not settle software or operational approvals for vehicles such as Tesla&\#x27;s Cybercab.

<details><summary>References</summary>
<ul>
<li><a href="https://teslanewswire.com/articles/japan-mlit-driverless-vehicles-exempt-steering-wheel-pedal-rules-december-27-cybercab-dec-2026">Japan Exempts Driverless Cars From Steering Wheel Rules Dec. 27</a></li>
<li><a href="https://auto.timesofindia.com/news/cars/japan-relaxes-rules-for-driverless-cars-is-tesla-cybercab-coming-next/articleshow/137107110.cms">Japan Relaxes Rules for Driverless Cars: Is Tesla Cybercab ...</a></li>
<li><a href="https://autos.yahoo.com/ev-and-future-tech/articles/japan-drops-steering-wheel-pedal-151000353.html;_ylt=A2RQcFavCDNrkgIAaHlXNyoA;_ylu=Y29sbwN1cy13ZXN0LTIEcG9zAzEEdnRpZAMEc2VjA3Ny">Japan Drops Steering-Wheel and Pedal Rules for Driverless ...</a></li>
<li><a href="https://www.ajupress.com/view/20261103162870686">Japan Advances Production of Steering Wheel-Free Autonomous ...</a></li>

</ul>
</details>

**Tags**: `#autonomous vehicles`, `#vehicle safety standards`, `#Japan regulation`, `#UN ADS standards`, `#transport policy`

---

<a id="item-tech-news-14"></a>
### [Unitree open-sources Dex5-S pen-spinning and vision teleoperation skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 6.0/10

Unitree said on December 28 that it has fully open-sourced two skills for its Dex5-S dexterous hand: pen spinning and vision-based teleoperation, with the code hosted in two separate GitHub repositories. In the accompanying demo, the teleoperation skill uses a camera to capture a human hand skeleton and map it in real time onto the 22-DoF robotic hand, with device feedback latency stated at 2–3 ms; the interface also supports calibration, pausing, recording, and switching cameras. Unitree describes both skills as easy to use with good results, but the announcement includes no repository links, benchmark results, or licensing terms, and the latency and performance figures are vendor claims from the demo rather than independent measurements.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** The released repositories fill in how the announced skills are implemented. The pen-spinning project uses reinforcement learning, built on the SuperMimic pipeline, in which a differentiable world model learns from GPU-accelerated Isaac Lab and Newton rollouts to predict motion and hand–pen contacts for policy optimization. The vision-teleoperation repository states that it does not include Unitree&\#x27;s closed-source hardware bridge \(dex5\_lonicera\) or per-unit calibration files, so users must supply or adapt those components themselves.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_vision_teleop">Unitree Dex5-S Vision Teleoperation - GitHub</a></li>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin">GitHub - unitreerobotics/unitree_dex5s_pen_spin: Dexterous ...</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#open source`, `#dexterous manipulation`, `#teleoperation`, `#Unitree`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving MAGI-2&\#x27;s 482B MoE Diffusion Model with vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is a 482.26B-parameter diffusion transformer that jointly denoises video and stereo audio, with 463.86B parameters in routed experts across 36 MoE layers; vLLM-Omni must fit 864 GiB of BF16 weights and dense attention over 226,800 video tokens across GPUs.

**「Solution」** The design shards experts by routing head: with eight-way Ulysses, each worker owns two of 16 heads and their 512 experts, while all-to-all exchanges pass only one 512-element vector per head per token in each direction around local top-8 evaluation. FlashInfer batches rows by expert; on eight B300s, NVFP4 cut peak allocation from 173.42 to 89.41 GiB \(48.4%\) while generation went from 113.36 to 111.58 seconds—a single-run gap the author says is not a reliable speedup—with RGB error rising from 1.44 to 7.23 and audio/lip sync unscored. For attention, Sol-Attn approximates most video-video blocks but keeps audio, text and reference blocks dense, reaching 3.55× and 3.33× over dense FlashAttention-2 at 93,795 tokens on RTX PRO 6000 and RTX 5090 at operator level. Offload tests expose the tension: on four B300s, distributed layerwise offload hid nearly all 71.61 GiB per step of copies, but faster Sol-Attn on H100 let compute outrun prefetch, leaving 6.25% of copies in flight on a 4 s clip even as server time fell from 62.16 to 39.81 s; in a three-step B200 trace, 22 resident layers saved 0.9% of a 40-layer pass while adding 608.7 ms of initial copies.

**「Takeaway」** The work maps where MAGI-2&\#x27;s serving cost lies: expert precision, sparse attention and offload can move memory and latency substantially, while output fidelity and repeatability remain configuration-dependent.

**Tags**: `#mixture-of-experts`, `#diffusion inference`, `#quantization`, `#GPU memory offload`, `#distributed serving`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache 发布 Nightly RBLN NPU 构建包](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 6.0/10

LMCache 于 2026-12-28 发布实验性 Nightly 轮子，基于 dev 分支针对 Rebellions RBLN NPU 构建（torch-rbln 0.12.0、torch 2.13.0+cpu），将 torch-rbln 等 RBLN 依赖交由宿主环境管理。

github · github-actions\[bot\] · Dec 28, 07:35

**「解决的痛点」** 过去在 RBLN NPU 上部署 LMCache 需要从源码自行编译，缺少可直接安装的二进制包。该轮子提供预构建制品，并把 torch-rbln、rebel-compiler 和 RBLN 驱动保留在宿主侧，避免在轮子中重复打包驱动与编译器，减少依赖冲突和镜像体积；安装方只需在已具备 torch-rbln 与 rebel-compiler 的环境中通过 --find-links 拉取对应版本（0.5.10.dev229+rbln）。需注意这是 nightly 实验构建，来源未描述任何推理、KV cache 或性能层面的改动。

**「Background &amp; Impact」** LMCache is a KV cache management layer for LLM inference, designed to store, compress, search, and reuse KV caches across workers, engines, and memory tiers such as GPU, CPU DRAM, and local disk. That positions it as infrastructure for reducing redundant prefill work and enabling cache sharing in distributed serving.

This nightly RBLN wheel is a hardware-backend packaging step: Rebellions NPUs are accessed through the torch-rbln PyTorch extension, with rebel-compiler and the RBLN driver installed separately from the vendor stack. By publishing an RBLN-tagged LMCache build while keeping those dependencies host-owned, the project signals support for a third-party NPU environment alongside its existing serving integrations.

The release itself is built from dev and describes no core inference, KV-cache, or performance changes. It is therefore best read as a nightly integration artifact for RBLN environments, not as a feature or performance release.

<details><summary>References</summary>
<ul>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://landscape.jimmysong.io/projects/lmcache/">LMCache | AI Native Landscape</a></li>
<li><a href="https://rebellions.ai/developers/">Developers - Rebellions</a></li>
<li><a href="https://pypi.org/project/torch-rbln/">torch - rbln · PyPI</a></li>
<li><a href="https://github.com/RBLN-SW/torch-rbln">RBLN -SW/ torch - rbln : PyTorch extension for Rebellions NPU · GitHub</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#LLM inference`, `#KV cache`, `#RBLN NPU`, `#nightly release`, `#packaging`

---

<a id="item-ai-projects-2"></a>
### [LMCache Nightly ROCm 7.2 Wheels](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 5.0/10

Nightly ROCm 7.2 wheels for LMCache, built from the dev branch, targeting AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\) and ABI-matched to upstream vLLM ROCm containers.

github · github-actions\[bot\] · Dec 28, 07:48

**「Problem Addressed」** These prebuilt wheels simplify installing LMCache into the upstream vllm/vllm-openai-rocm container by providing an ABI-matched package for torch 2.13 and cp312, avoiding a source build and reducing mismatch risk. This is routine nightly packaging with no new features described.

**「Background and impact」** LMCache positions itself as KV-cache infrastructure for LLM serving, focused on storing, compressing, searching, and reusing KV cache across a cluster \(tool-1-2, tool-1-3\). AMD&\#x27;s ROCm ecosystem has also explored LMCache-based quantized KV offload \(tool-1-1\). Against that backdrop, nightly-rocm is not a feature release but a CI packaging artifact: it publishes ROCm 7.2 wheels built from dev for AMD Instinct gfx942/gfx950, ABI-matched to the upstream vllm/vllm-openai-rocm image \(torch 2.13, cp312\). Its impact is practical—simplifying installation of LMCache inside upstream vLLM ROCm containers—while no new features, optimizations, or architectural changes are described in this release.

<details><summary>References</summary>
<ul>
<li><a href="https://rocm.blogs.amd.com/software-tools-optimization/4bit-KV-LMcache/README.html">4-bit KV Caching in LMCache : Offloading Quantized... — ROCm Blogs</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#vLLM`, `#AMD Instinct`, `#KV cache`, `#nightly build`, `#wheels`

---

<a id="item-ai-projects-3"></a>
### [LMCache Nightly: CUDA 13.0 Wheels for Linux amd64 and arm64](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

LMCache published a nightly release containing CUDA 13.0 wheels built from the \`dev\` branch on 2026-12-28 for linux/amd64 and linux/arm64. The release is a distribution artifact, installed via \`uv pip install lmcache --pre\` with a PyTorch cu130 extra index and the nightly release assets as a find-links source.

github · github-actions\[bot\] · Dec 28, 09:48

**「Problem Solved」** It removes the need for users and CI pipelines to compile LMCache from source to run on CUDA 13.0, and it extends prebuilt coverage to both x86 and ARM Linux hosts. Spreading builds across two architectures matters because KV-cache offloading infrastructure sits on the critical path of LLM inference, where a missing or mismatched wheel usually means a stalled install rather than a degraded one. Note the scope: this is packaging and distribution only — the source item reports no feature, performance change, or bug fix.

**「Background」** LMCache is a vendor-neutral KV cache management layer for LLM inference, positioned as a cache layer across serving engines, inference frameworks, hardware vendors, storage systems, and infrastructure providers \[tool-1-1\]. Its broader ambition is to treat KV cache as AI-native memory that can be stored, compressed, searched, and reused across a cluster \[tool-1-2\].

This nightly release is a packaging and distribution update from the \`dev\` branch, publishing CUDA 13.0 wheels for Linux amd64 and arm64 with an install path through the PyTorch cu130 index. In practice, it makes the development branch easier to evaluate on CUDA 13.0 Linux environments; as a nightly build, it should not be read as a stable feature release. Prebuilt wheels for both architectures lower friction for testing KV-cache infrastructure alongside CUDA/PyTorch stacks in the broader inference ecosystem.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#CUDA 13.0`, `#nightly release`, `#wheels`, `#LLM inference`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [@dotey Recommends Open Artifacts Podcast-Digest Template for Text Podcast Summaries](https://x.com/dotey/status/2137684072419696924) ⭐️ 6.0/10

@dotey shared a workflow tip for users who prefer reading text summaries of podcast videos: use the Open Artifacts podcast-digest template. After installing the Open Artifacts plugin, users enter the provided prompt and replace the placeholder with a YouTube URL. The tweet says results are best with Antigravity plus Gemini Neon.

The template generates two documents by default: a highlights summary and a full transcript. It also automatically captures screenshots from the video and places them in the document, with slide content usually captured, and can add infographics. The tweet includes the reference prompt \`/open-artifacts podcast-digest@open-artifacts 【Video URL, subtitle or transcript】 Output language: Simplified Chinese\`, plus links to the Open Artifacts plugin repository and a sample document.

twitter · 宝玉 · Dec 28, 22:56

**「Background」** @dotey \(宝玉\) posted a practical workflow tip recommending the Open Artifacts \`podcast-digest\` template for people who prefer reading podcast video content rather than watching it. After installing the Open Artifacts plugin, a user supplies a prompt of the form \`/open-artifacts podcast-digest@open-artifacts 【Video URL, subtitle or transcript】 Output language: Simplified Chinese\`, replacing the placeholder with a YouTube URL. The post says the template produces a condensed digest and a separate full transcript, and that it automatically captures screenshots of the video into the body text — especially slide content — and can add infographics. The author states that results are best when combining Antigravity with Gemini Neon, and links to the GitHub project and a sample output document.

The recommendation is a follow-on to the author&\#x27;s earlier promotion of Open Artifacts: a 2026-12-26 archived post described it as an open-source platform for live artifacts such as whiteboards, docs, slides, sheets and dashboards, deployable to a user&\#x27;s own Cloudflare Worker to control security and costs, with an architecture of one Worker plus D1 and SQLite-backed Durable Objects using hibernating WebSockets for real-time human-to-human and human-to-agent collaboration \[tool-1-2\]. Project sources describe Open Artifacts as agent- and model-agnostic, saving artifacts locally as plain files that can be edited, commented on and exported, and installing via a desktop app or the CLI into supported agent applications \[tool-2-1\]\[tool-2-3\].

No community comments are available for the item, so there is no discussion thread to draw on. The claims about slide capture and output quality are the author&\#x27;s own description in the post; they are not independently verified here.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/dotey/status/2136421321659523536">2026-12-26 — Open Artifacts: Open-Source Live Artifacts Platform for Cloudflare</a></li>
<li><a href="https://github.com/openartifactsai/open-artifacts">GitHub - openartifactsai / open - artifacts : Open , agent- and...</a></li>
<li><a href="https://open-artifacts.ai/">Open Artifacts : artifacts your agent makes and you can edit</a></li>

</ul>
</details>

**Tags**: `#AI tools`, `#Open Artifacts`, `#summarization`, `#prompt engineering`, `#podcast`, `#YouTube`, `#workflow`

---