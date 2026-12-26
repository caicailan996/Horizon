---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 67 items, 17 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 Adds Broad Model, Attention, and KV-Cache Support](#item-tech-news-1) ⭐️ 8.0/10
2. [Backdoor found in Debian anacron packages 2.3-46 through 2.3-53](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 arrives as Rust rewrite of the P2P platform](#item-tech-news-3) ⭐️ 7.0/10
4. [ZeroTier Reports Unauthorized Access, Advises Rebuilding Networks](#item-tech-news-4) ⭐️ 7.0/10
5. [Japan Digital Agency Says Unauthorized Access May Expose Data on 300,000 People](#item-tech-news-5) ⭐️ 7.0/10
6. [The Grug Brained Developer Essay Reposted on Hacker News](#item-tech-news-6) ⭐️ 6.0/10
7. [NixOS user reports a backdoor disguised as a Nix update service](#item-tech-news-7) ⭐️ 6.0/10
8. [Building and releasing a Datasette plugin with cookiecutter and GitHub Actions](#item-tech-news-8) ⭐️ 6.0/10
9. [Ruby 4.1.0 released with PQC support and ZJIT gains](#item-tech-news-9) ⭐️ 6.0/10
10. [Hangzhou First People&\#x27;s Hospital performs Zhejiang&\#x27;s first Neuracle NEO implant](#item-tech-news-10) ⭐️ 6.0/10
11. [Eight AI Firms Commit to External Safety Reviews by Dec. 31, No Penalties](#item-tech-news-11) ⭐️ 6.0/10

**AI Open Source Projects**
1. [vLLM v0.36.0 Release Summary](#item-ai-projects-1) ⭐️ 10.0/10
2. [LMCache/LMCache released nightly-xpu](#item-ai-projects-2) ⭐️ 7.0/10
3. [LMCache Releases Nightly ROCm 7.2 Wheels for AMD Instinct](#item-ai-projects-3) ⭐️ 6.0/10
4. [LMCache nightly RBLN NPU wheel](#item-ai-projects-4) ⭐️ 5.0/10

**Twitter News**
1. [Open Artifacts: Open-Source Live Artifacts Platform for Cloudflare](#item-twitter-news-1) ⭐️ 7.0/10
2. [Deedy Criticizes Alleged AI-Generated CLAT 2027 Passages](#item-twitter-news-2) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 Adds Broad Model, Attention, and KV-Cache Support](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 is a new release of the open-source LLM inference engine, carrying 1,055 commits from 427 contributors, including 107 first-time contributors. It adds model and multimodal support across NVIDIA CUDA, AMD ROCm, and Intel XPU, including Qwen4 MoE on all three platforms, Amazon-FMR Ergo on NVIDIA and AMD hardware, Molmo3 multimodal, and Cohere Transcribe 2.0. Attention and KV-cache work includes native FP8-KV attention on Hopper SM90 through FlashAttention 4, an NVFP4 KV cache for full attention, and a CAKE attention backend; the release also expands speculative decoding, LoRA, and the Rust frontend/API with Anthropic /v1/messages and /v1/messages/render support, /v1/responses/render, and gRPC KV-cache event streaming. Default PyPI wheels target CUDA 13.2, while ROCm 10.1 and XPU installations require the separate wheel indexes listed in the release notes.

github · khluu · Dec 25, 10:21

**「Prior vLLM releases」** Horizon&\#x27;s December 9 digest reported that vLLM v0.35.0 moved its Docker images to Python 3.14 by default and set CUDA 13.2.1 and ROCm 10.1 as the build baseline, targets that v0.36.0 continues with its Python 3.14, CUDA 13.2, and ROCm 10.1 artifacts. Horizon&\#x27;s November 17 digest reported that v0.34.0 enabled vLLM&\#x27;s extensible KV cache by default; v0.36.0 now adds an XPU Extensible KV Cache on Intel hardware.

**「Impact」** Teams deploying vLLM should account for the platform-specific build targets when upgrading: the default PyPI package is a CUDA 13.2 build, while ROCm 10.1 and XPU users must install from the documented extra indexes or use the corresponding v0.36.0 Docker images.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/vllm-project/vllm/releases/tag/v0.35.0">2026-12-09 — vLLM v0.35.0 adds models and moves to Python 3.14, CUDA 13.2</a></li>
<li><a href="https://github.com/vllm-project/vllm/releases/tag/v0.34.0">2026-11-17 — vLLM v0.34.0: Extensible KV Cache by Default, Model Runner V1 Retired</a></li>

</ul>
</details>

**Tags**: `#vLLM`, `#LLM inference`, `#open source`, `#GPU acceleration`, `#KV cache`

---

<a id="item-tech-news-2"></a>
### [Backdoor found in Debian anacron packages 2.3-46 through 2.3-53](https://lwn.net/Articles/1116500/) ⭐️ 8.0/10

Charlie Schaezlein reported a backdoor in Debian&\#x27;s anacron packages affecting versions 2.3-46 through 2.3-53; a Google security team account says it was found during an audit of Debian packages and reported to Debian on December 23. The backdoor was added in December 2025 as a bug fix and can run a 4 KB payload with root privileges, though the payload&\#x27;s contents are unknown and it is suspected to load more code. An updated Ubuntu package \(2.3-50ubuntu1.1\) and a Python detection script are available, but no Debian Security Advisory or patched Debian package had been published as of the report.

rss · LWN.net · Dec 25, 17:18

**「Anacron and affected distributions」** Anacron is a Linux job scheduler for machines that are not running continuously, and the compromised builds reached Kali Linux and shipped with Ubuntu 26.10 Desktop, according to Tenable&\#x27;s analysis. Debian&\#x27;s stable releases and Ubuntu&\#x27;s LTS releases were not affected, and the issue is tracked as CVE-2026-159651.

**「Check installed package and update path」** Administrators should verify the installed version with \`dpkg -l anacron\` rather than rely on the distribution name: Debian stable and Ubuntu LTS are reported unaffected, but testing repositories and packages such as Ubuntu 26.10&\#x27;s 2.3-50ubuntu1 can be exposed, and while Ubuntu has an updated package, Debian still lacks a DSA or patched package in this report.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#debian`, `#vulnerability`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 arrives as Rust rewrite of the P2P platform](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has been released as a Rust rewrite of the long-running decentralized peer-to-peer platform, using a WebAssembly-based app model, according to the project and the Hacker News discussion around it. Commenters noted that the Freenet name now points to a separate codebase from the original Java implementation, which they said was renamed Hyphanet a few years ago while a project called Locutus took over the Freenet name. One commenter reported that \`freenet service uninstall\` and quitting the macOS app both left the service running, and that full removal required manually deleting root-owned symlinks the install had created.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** The Freenet name has been reused: the original Java-based anonymous distributed document store was renamed Hyphanet in 2023, while the current Freenet is a ground-up Rust redesign previously codenamed Locutus and is not backwards compatible with Hyphanet \(tool-1-1, tool-1-3\). This 1.0 release therefore comes from a separate codebase rather than the longstanding Java network.

**「Impact」** Users and operators trying Freenet 1.0 should verify that it is actually stopped and removed after uninstalling, since a commenter reported a persistent background service and root-owned symlinks surviving the standard uninstall commands; developers targeting the platform also face a bespoke WebAssembly ABI rather than a standard one their toolchains already support, a commenter noted.

**「Community discussion」** The central disagreement was whether anonymity is the whole point: one commenter argued that without strong anonymity Freenet has no real advantage over the internet it runs on, adding that anonymity enables both free speech and harmful content. Another praised the WebAssembly app model but criticized the fragmentation of host ABIs across platforms such as Shopify, Extism, Cloudflare, and Zed, which makes automatic toolchain support difficult.

<details><summary>References</summary>
<ul>
<li>Freenet reaches 1.0 after a year live, promising app compatibility | Global Eye 24</li>
<li>Idea: Freenet 1.0 support: open Freenet apps through a local peer (connect to existing peer first, optional bundled peer later) · Issue #1635 · solardev-xyz/freedom-browser · GitHub</li>

</ul>
</details>

**Tags**: `#p2p networking`, `#decentralized web`, `#privacy and anonymity`, `#Rust`, `#WebAssembly`

---

<a id="item-tech-news-4"></a>
### [ZeroTier Reports Unauthorized Access, Advises Rebuilding Networks](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier said it discovered unauthorized access to its systems on December 21, 2026, with the access believed to have occurred between December 18 and 22 and to have involved internal networks, databases, limited billing data, and possibly code repositories. The company said attackers may have accessed hosted controller keys, which could allow network configuration tampering, but it could not confirm whether the keys were accessed and reported no evidence of tampering. It advised users to create new networks and migrate devices, reset multi-factor authentication, and watch for account anomalies.

telegram · zaihuapd · Dec 25, 04:13

**「Background」** ZeroTier networks can be managed through a hosted controller, which holds the keys that authorize changes to a network&\#x27;s configuration. Because the advisory says those hosted controller keys may have been exposed—and such access could allow configuration tampering—the recommended remediation is to create new networks and migrate devices, since resetting account credentials alone would not address a potentially compromised network controller key.

**「Impact」** Users relying on ZeroTier&\#x27;s hosted controllers should treat existing network configurations as potentially untrusted and follow the vendor&\#x27;s guidance to rebuild networks and reset MFA. The advisory does not establish that controller keys were actually accessed or that tampering occurred.

**Tags**: `#ZeroTier`, `#security incident`, `#unauthorized access`, `#network security`, `#controller keys`

---

<a id="item-tech-news-5"></a>
### [Japan Digital Agency Says Unauthorized Access May Expose Data on 300,000 People](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

Japan&\#x27;s Digital Agency said on December 25 that unauthorized external access to its Mynaportal electronic application system and its corporate establishment one-stop service may have exposed the names and addresses of about 300,000 people, including My Number identifiers for roughly 9,000 of them and account numbers for about 11,000. The agency detected the anomaly on December 19 and suspended the affected services that same day. It says secondary damage has not been confirmed, that it aims to restore the services as early as possible in January, and that the figures may change as the investigation proceeds.

telegram · zaihuapd · Dec 25, 09:10

**「Background」** Mynaportal is the Japanese government&\#x27;s online portal for administrative procedures, and the two affected systems — an electronic application system and a one-stop corporate establishment service — are accessed through it. The Digital Agency says it detected the unauthorized access on December 19 and suspended the services the same day, with Japanese tech outlet ITmedia reporting that the suspension covered both systems.

**「Impact」** Both services have been unavailable since December 19, so individuals trying to file electronic applications through Mynaportal and companies registering a business through the one-stop service face continued disruption until the agency&\#x27;s planned January restoration. The roughly 9,000 people affected by the possible exposure of a My Number are dealing with a government identifier used in tax and social-security procedures rather than a credential that can simply be reissued or reset.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digital.go.jp/press/20261225_01">マイナポータルを利用した電子申請システム及び法人設立等ワンストッ...</a></li>
<li><a href="https://www.itmedia.co.jp/enterprise/articles/2612/25/news090.html">マイナポータル関連システムに不正アクセス、約30万人分漏えいか 中断...</a></li>

</ul>
</details>

**Tags**: `#security breach`, `#government digital services`, `#personal data`, `#Japan`, `#My Number`

---

<a id="item-tech-news-6"></a>
### [The Grug Brained Developer Essay Reposted on Hacker News](https://grugbrain.dev/) ⭐️ 6.0/10

A Hacker News repost points readers back to The Grug Brained Developer, a 2022 essay that argues for simplicity and warns against unnecessary complexity in software engineering. No new version, update, or accompanying release was posted with the link, so the item is a resurfacing of existing material rather than a new technical development. Commenters treated it as evergreen advice, with one calling it the first thing a junior programmer should read at a company.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**「Background」** The Grug Brained Developer is a 2022 essay hosted at grugbrain.dev that casts complexity as the &quot;spirit demon&quot; of software engineering and argues for holding it off with blunt heuristics, among them treating a good cut point as a narrow interface with the rest of the system that keeps complexity trapped inside. The essay had already become a widely shared reference point within months of publication: a July 29, 2022 blog post described its central message as fearing complexity and avoiding it wherever possible.

**「Community Discussion」** Commenters endorsed the essay&\#x27;s maxim that complexity is &quot;very, very bad&quot; and its expression complexity principle, with sean\_the\_geek advising juniors to write code for the person who will debug it in five years and vanyle recommending the piece for new programmers. vnorilo pushed back on the framing, arguing that most spaghetti codebases he has seen result from too many simple incremental additions and too little abstraction or architecture, not from too much. joshwarwick15 linked a self-written appendix applying the essay&\#x27;s ideas to LLM coding.

<details><summary>References</summary>
<ul>
<li>The Grug Brained Developer</li>
<li>The Grug Brained Developer (grugbrain.dev) | Tech Bytes</li>
<li>Blog: Grug Brained Developer Make Sense – Observations from Uppsala</li>

</ul>
</details>

**Tags**: `#software complexity`, `#software engineering`, `#programming practices`, `#developer culture`

---

<a id="item-tech-news-7"></a>
### [NixOS user reports a backdoor disguised as a Nix update service](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 6.0/10

A NixOS user reported finding a backdoor on their laptop disguised as a Nix update service in a post on the official NixOS forum. The item provides no technical specifics or source content, so it is not established whether the compromise involved official Nix channels or a separate malicious package or install script. Commenters suggested the payload may have been a statically linked Go binary that could infect other Linux systems just as well, and one raised the possibility of a dubious agent proxy, but neither claim is verified.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**「Nix Store vs. user-local binaries」** NixOS builds and tracks packages in the read-only Nix store, but directories under a user&\#x27;s home — such as ~/.local/share — remain ordinary writable paths that the store neither records nor checks, and NixOS does not by default prevent such binaries from running. The reported backdoor fits that pattern: the NixOS Discourse thread describes a 12 MB statically linked Go binary placed at ~/.local/share/nix/nix-update and disguised as a &quot;nix-update&quot; service, a form that, as commenters note, could run on any Linux distribution rather than depending on NixOS-specific behavior.

**「Audit scope」** For NixOS users, the reported compromise shows that reviewing the declarative configuration is not enough: the malicious install reportedly added a systemd user service and timer that the reporter&\#x27;s home-manager configuration did not manage, so persistence can sit in user-level units. Auditing should therefore cover unmanaged user services and timers as well as binaries installed outside the Nix store, rather than relying on antivirus alone; one commenter reports that ClamAV did not flag the backdoor.

**「Community discussion」** Commenters pushed back on implications that the incident shows NixOS itself is insecure, arguing that the user may simply have installed malicious software and that a statically linked binary would not be specific to NixOS. One reader reported that ClamAV did not detect it, while another asked whether execution of binaries outside the Nix store could be disabled with exceptions.

<details><summary>References</summary>
<ul>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>
<li>The Update Channel Is the Attack Surface: Inside Two Linux Supply-Chain Backdoors - DEV Community</li>

</ul>
</details>

**Tags**: `#NixOS`, `#Linux security`, `#backdoor`, `#supply-chain attacks`, `#package management`

---

<a id="item-tech-news-8"></a>
### [Building and releasing a Datasette plugin with cookiecutter and GitHub Actions](https://simonwillison.net/2026/Dec/25/building-datasette-plugins/) ⭐️ 6.0/10

Simon Willison published a video walkthrough of his process for building and releasing a Datasette plugin using the datasette-plugin cookiecutter template, GitHub Actions, and some assistance from Claude Code. The demonstrated plugin, datasette-sparklines, converts JSON arrays of numbers into inline charts and has been released on PyPI and made available to try in Datasette Lite. The post itself is primarily an announcement linking to the video, so the technical detail is contained in the walkthrough rather than the written item.

rss · Simon Willison · Dec 25, 11:31

**「Background」** Datasette plugins are Python packages installed into the same environment as Datasette, and once installed they can change how tables render — datasette-sparklines, for example, rewrites any table cell containing a JSON array of integers or floats as an inline chart. Simon Willison&\#x27;s datasette-plugin cookiecutter template is the starting point he uses to scaffold a new plugin repository. This video is Day 25 of the Datasette Advent series, whose earlier entries covered plugin releases including Datasette Paper on Day 17 and the Sign in with Bluesky plugin on Day 12.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/">2026-12-13 — Datasette adds Sign in with Bluesky through AT Protocol plugin</a></li>
<li><a href="https://simonwillison.net/2026/Dec/17/datasette-paper/">2026-12-18 — Datasette Paper plugin brings collaborative markdown and embedded tables</a></li>
<li><a href="https://pypi.org/project/datasette-sparklines/">datasette-sparklines · PyPI</a></li>
<li><a href="https://github.com/datasette/datasette-sparklines/tree/main/">GitHub - datasette/datasette-sparklines: Turn JSON arrays of ...</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#plugin-development`, `#github-actions`, `#claude-code`, `#python-packaging`

---

<a id="item-tech-news-9"></a>
### [Ruby 4.1.0 released with PQC support and ZJIT gains](https://lwn.net/Articles/1116502/) ⭐️ 6.0/10

The Ruby project has released Ruby 4.1.0 as its annual Christmas release. The update includes reduced memory usage, post-quantum cryptography support, improved parallel execution, and performance improvements to ZJIT, the just-in-time compiler introduced in Ruby 4.0 as the next generation of YJIT. The announcement points to the project&\#x27;s NEWS file for full details.

rss · LWN.net · Dec 25, 17:25

**「Background」** ZJIT first shipped in Ruby 4.0 as the successor to YJIT, Ruby&\#x27;s earlier JIT compiler. The ZJIT improvements in Ruby 4.1 therefore apply to the newer compiler rather than to YJIT itself.

**「Impact」** Teams running Ruby in production get lower memory use and further ZJIT performance work in 4.1, so applications that adopted ZJIT after its Ruby 4.0 introduction have a reason to re-benchmark. Because the announcement lists no algorithm names, defaults, or measured gains, developers planning post-quantum migration should confirm from the NEWS file which PQC primitives the runtime exposes and test ZJIT on their own workloads; NIST&\#x27;s 2024 standards define ML-KEM for key exchange and ML-DSA/SLH-DSA for signatures as the reference algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://sslcertificate.tr/post-quantum-cryptography-tls/">Post - Quantum Cryptography and SSL/TLS | SSLCertificate.tr</a></li>

</ul>
</details>

**Tags**: `#Ruby`, `#programming languages`, `#JIT compilation`, `#post-quantum cryptography`, `#software releases`

---

<a id="item-tech-news-10"></a>
### [Hangzhou First People&\#x27;s Hospital performs Zhejiang&\#x27;s first Neuracle NEO implant](https://finance.sina.com.cn/wm/2026-12-25/doc-inkfikuw0941552.shtml) ⭐️ 6.0/10

Hangzhou First People&\#x27;s Hospital, affiliated with Westlake University School of Medicine, has completed Zhejiang province&\#x27;s first clinical implantation of Neuracle&\#x27;s NEO hand-movement compensation system in a patient with high cervical spinal cord injury. The hospital reported that the patient&\#x27;s vital signs were stable after surgery. This was the system&\#x27;s first clinical use in Zhejiang since its market approval; it is intended for patients aged 18 to 60 with high cervical cord injury and quadriplegia, a disease course of more than one year, and some residual upper-limb function, to help restore partial hand-grasping ability. The hospital next plans decoding adjustments, rehabilitation training, and long-term follow-up.

telegram · zaihuapd · Dec 25, 07:55

**「Earlier NEO approval」** The system used in Hangzhou is Neuracle&\#x27;s NEO, which China&\#x27;s National Medical Products Administration approved for marketing in March 2026 for adults aged 18–60 with cervical spinal cord injury–related quadriplegia who retain some upper-arm function. It is described as a semi-invasive, epidural-implanted, fully wireless brain-computer interface that decodes brain signals to drive a pneumatic glove and assist hand movement.

**「Pricing framework and eligibility limits」** Zhejiang already has a billing path for this procedure: in its May 2025 notice the Zhejiang Medical Security Bureau added price items for invasive brain-computer interface implantation, removal, and non-invasive adaptation, with provincial public hospitals in Hangzhou applying trial prices for two years. That means the Hangzhou implant can be billed under an established state-set item rather than improvised, but use remains limited to the approved label — patients aged 18 to 60 with more than a year of disease course who retain some upper-limb function — and the hospital still has to fund and deliver decoding calibration, rehabilitation training, and long-term follow-up after surgery.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sohu.com/a/996131576_329768">中国首款侵入式脑机接口获批，博睿康NEO全球首发</a></li>
<li><a href="https://www.xinhuanet.com/politics/20260327/6f3a82630377465581223ea4af3aec45/c.html">新华网科技观察丨脑机接口NEO系统上市，如何让“意志”控制成真？-新华...</a></li>
<li><a href="https://ybj.zj.gov.cn/art/2025/5/16/art_1229113757_2555205.html">浙江省医疗保障局关于公布脑机接口相关医疗服务价格项目的通知</a></li>
<li><a href="http://ybj.zj.gov.cn/art/2025/5/16/art_1229667819_2555208.html">《关于公布脑机接口相关医疗服务价格项目的通知》政策解读</a></li>

</ul>
</details>

**Tags**: `#脑机接口`, `#神经工程`, `#医疗器械`, `#临床转化`, `#神经科技`

---

<a id="item-tech-news-11"></a>
### [Eight AI Firms Commit to External Safety Reviews by Dec. 31, No Penalties](https://www.siliconreport.com/trump-asked-frontier-model-forum-to-hire-lawyers-the-information-reports) ⭐️ 6.0/10

Eight AI developers, including OpenAI, Google, Meta and Nvidia, have committed to having external organizations assess their safety controls by Dec. 31, according to a Frontier Model Forum update issued Wednesday. The agreement is voluntary, and the update sets no penalties for missing the deadline. The agreement was launched by Trump in September, and The Information reported that his administration also asked the forum to hire outside lawyers to coordinate compliance.

telegram · zaihuapd · Dec 25, 16:00

**「Background」** The voluntary framework dates to 29 September, when President Trump signed a one-page AI safety agreement with Google, Anthropic, Meta, OpenAI, xAI and Nvidia — which Horizon&\#x27;s 1 October digest described as having only “moral binding force” — committing the signatories to independent external audits of their AI governance and independent board-level oversight. In early December, the administration&\#x27;s AI task force chairs and company leaders agreed to set deadlines for the accord&\#x27;s four central goals, including hiring external safety auditors by the end of that month. The Frontier Model Forum&\#x27;s update now extends the same 31 December deadline to eight developers, while still attaching no penalty for missing it.

**「Impact」** Organizations relying on these assessments as assurance have no stated remedy or penalty if a developer misses the Dec. 31 deadline, so compliance rests on the companies&\#x27; voluntary commitments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zaobao.com.sg/news/world/story20260930-9758185">2026-10-01 — Trump signs non-binding AI safety deal with six tech companies</a></li>
<li><a href="https://www.semafor.com/article/12/03/2026/trump-ai-task-force-sets-first-safety-control-deadlines-for-frontier-labs">Trump AI task force sets first safety control deadlines for ...</a></li>
<li><a href="https://thenextweb.com/news/ai-safety-auditors-deadline-trump-task-force-accord">AI labs agree to hire external safety auditors by 31 December</a></li>

</ul>
</details>

**Tags**: `#AI 安全`, `#AI 治理`, `#前沿模型`, `#科技政策`, `#行业动态`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [vLLM v0.36.0 Release Summary](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 10.0/10

vLLM v0.36.0 is a large inference-engine release adding native FP8/FP4 KV-cache paths, new attention backends, speculative decoding, broader model and accelerator coverage, and NVIDIA performance optimizations across 1,055 commits from 427 contributors.

github · khluu · Dec 25, 10:21

**「Problem Solved」** The release targets several serving bottlenecks: KV-cache memory and bandwidth pressure through FP8/NVFP4 cache paths and layered full-attention/sliding-window configurations; per-forward dequantization overhead through Humming WNA16 linear kernels, reported at 1.1–3.4x E2E throughput; sampler cost through a roughly 3x faster exact Triton top-k/top-p sampler; and accelerator fragmentation through added ROCm, Intel XPU, and CUDA SM80–SM121 kernels. It also fills API and feature gaps such as Anthropic \`/v1/messages\`, beam search, and expanded speculative decoding support.

**「Background and Impact」** vLLM is a widely used open-source LLM inference and serving engine, and this is a major version update with 1,055 commits from 427 contributors, including 107 new contributors. The release expands hardware coverage across NVIDIA CUDA, AMD ROCm, Intel XPU, and CPU; adds models such as Qwen4 MoE, Amazon-FMR Ergo, Molmo3, and SigLIP2 NaFlex; and advances the Rust frontend with Anthropic Messages, Responses rendering, gRPC streaming, and client-executed tool search. Packaging updates include CUDA 13.2 and ROCm 10.1 wheels, CPU/XPU images, and \`cp311-abi3\` wheel tagging.

**Tags**: `#vLLM`, `#LLM inference`, `#serving`, `#KV cache`, `#attention`, `#speculative decoding`, `#CUDA`, `#ROCm`, `#Intel XPU`, `#FP8`, `#NVFP4`, `#performance`

---

<a id="item-ai-projects-2"></a>
### [LMCache/LMCache released nightly-xpu](https://github.com/LMCache/LMCache/releases/tag/nightly-xpu) ⭐️ 7.0/10

Nightly LMCache Intel XPU wheels are published for use inside the vLLM XPU runtime image.

github · github-actions\[bot\] · Dec 25, 08:56

**Tags**: `#LMCache`, `#KV cache`, `#Intel XPU`, `#vLLM`, `#LLM inference`, `#nightly release`, `#wheels`

---

<a id="item-ai-projects-3"></a>
### [LMCache Releases Nightly ROCm 7.2 Wheels for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

LMCache published nightly ROCm 7.2 wheels built from dev for AMD Instinct gfx942 and gfx950 GPUs, ABI-matched to the upstream vLLM ROCm container with torch 2.13 and Python 3.12.

github · github-actions\[bot\] · Dec 25, 07:44

**「Problem Solved」** The release addresses packaging and platform compatibility for AMD Instinct deployments. Users can install LMCache into the upstream vLLM ROCm container using a matching wheel, avoiding mismatches in the ROCm, PyTorch, and Python ABI environment.

**「Background &amp; Impact」** LMCache is a KV cache management layer for LLM inference, built around cache reuse, offloading, compression, and serving optimization, and positioned as AI-native memory that can be stored, compressed, searched, and reused across a cluster \(tool-1-1, tool-1-2\). It plugs into vLLM&\#x27;s v1 architecture through a documented connector \(tool-1-3\), so keeping wheels ABI-matched to a specific vLLM container image is what makes adoption practical.

This nightly is a packaging and platform-support release rather than an architectural change: ROCm 7.2 wheels built from \`dev\` for AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\), matched to the upstream \`vllm/vllm-openai-rocm\` image \(torch 2.13, cp312\). That upstream image is now the canonical path for AMD users — official vLLM ROCm images ship on Docker Hub in stable and nightly tags, while the older AMD-maintained \`rocm/vllm\` images are deprecated \(tool-3-2\). Offering an installable LMCache wheel on the same ABI means AMD deployments no longer need to build from source to get KV cache reuse, and it follows an earlier ROCm 7.2 wheel for the same gfx942/gfx950 targets published for v0.6.0rc2 \(tool-2-2\).

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache / LMCache : LMCache : Supercharge Your LLM with...</a></li>
<li><a href="https://lmcache.ai/">LMCache – Building the foundation of AI memory tensor with KV ...</a></li>
<li><a href="https://landscape.jimmysong.io/projects/lmcache/">LMCache | AI Native Landscape</a></li>
<li>Release Release v0.6.0rc2 · ROCm (gfx942, gfx950) · LMCache/LMCache · GitHub</li>
<li><a href="https://builderai.tools/blog/running-llms-on-amd-and-apple-silicon-2026">Running LLMs Without Nvidia: ROCm and Apple Silicon in 2026</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#ROCm`, `#AMD Instinct`, `#vLLM`, `#nightly build`, `#LLM inference`, `#GPU support`

---

<a id="item-ai-projects-4"></a>
### [LMCache nightly RBLN NPU wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 5.0/10

A nightly prebuilt wheel of LMCache for Rebellions RBLN NPU environments, built from the dev branch against torch-rbln 0.12.0 and requiring RBLN dependencies to be installed on the host.

github · github-actions\[bot\] · Dec 25, 07:35

**「Problem Solved」** LMCache users on RBLN NPU systems need a compatible wheel tied to the current torch-rbln stack. This release provides that prebuilt distribution while leaving torch-rbln, rebel-compiler, and the RBLN driver host-owned rather than bundling them, so installation must target an environment where those dependencies already exist.

**「Background &amp; Impact」** This is a routine nightly packaging artifact from the dev branch, not evidence of core architectural changes or performance improvements. It extends LMCache&\#x27;s KV-cache distribution for LLM inference to the Rebellions RBLN NPU platform, with build constraints of torch-rbln 0.12.0 and torch 2.13.0+cpu.

**Tags**: `#LMCache`, `#LLM inference`, `#KV cache`, `#nightly build`, `#packaging`, `#RBLN NPU`, `#torch-rbln`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [Open Artifacts: Open-Source Live Artifacts Platform for Cloudflare](https://x.com/dotey/status/2136421321659523536) ⭐️ 7.0/10

宝玉 shared Open Artifacts, described as an open-source platform for live artifacts including whiteboards, docs, slides, sheets, and dashboards. The platform can be deployed to your own Cloudflare Worker so you control security and costs. Its stated architecture combines one Worker, D1, SQLite-backed Durable Objects, and hibernating WebSockets to support real-time human-to-human and human-to-agent collaboration. The post links to a GitHub document covering Cloudflare hosting. No community comments were available.

twitter · 宝玉 · Dec 25, 11:18

**「Background」** Open Artifacts is an open-source platform for live artifacts such as whiteboards, documents, slides, spreadsheets and dashboards. The announcement highlights a self-hosted deployment on Cloudflare Workers, with D1, SQLite-backed Durable Objects and hibernating WebSockets supporting real-time collaboration between humans and agents, and points readers to the project&\#x27;s Cloudflare hosting guide.

The project&\#x27;s GitHub repository describes a workflow in which coding agents produce a plain folder of files that people can open, edit and comment on. Its Cloudflare deployment documentation says the result is an Open Artifacts app on workers.dev, with each artifact served at its own subdomain and no server for the operator to maintain. A deployment note in the repository says the Cloudflare path had been followed against a real Cloudflare account on 2026-11-22, including D1 setup, deploys, secrets, a wildcard DNS record and publishing/sharing tests. The post itself is a brief link share; no community comments were available.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openartifactsai/open-artifacts">GitHub - openartifactsai/open-artifacts: Open, agent- and ...</a></li>
<li><a href="https://open-artifacts.ai/docs/hosting-cloudflare/">A site on Cloudflare - Open Artifacts</a></li>
<li><a href="https://github.com/openartifactsai/open-artifacts/tree/main/deploy/cloudflare">open-artifacts/deploy/cloudflare at main · openartifactsai ...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#cloudflare-workers`, `#durable-objects`, `#real-time-collaboration`, `#ai-agents`, `#self-hosting`, `#developer-tools`

---

<a id="item-twitter-news-2"></a>
### [Deedy Criticizes Alleged AI-Generated CLAT 2027 Passages](https://x.com/deedydas/status/2136433594147242325) ⭐️ 6.0/10

Deedy argues that the use of AI to generate exam passages is “slopifying” standardized testing. Citing India’s CLAT 2027 law entrance exam, he claims that 22 of 23 passages were fully AI-generated and that this produced severe grade inflation: more than 50 times as many students scored 100+/120 compared with the previous year. He also alleges that the redesign introduced a strong bias toward the longest multiple-choice answer being correct. While Deedy says it is not obvious that using AI to create large standardized tests is inherently problematic, he frames this as a case study in how careless exam design can harm candidates, calling the outcome unfair and damaging to institutional trust. The specific figures and grading-bias claims are presented in the post but are not independently verified in the supplied content.

twitter · Deedy · Dec 25, 12:07

**「Background」** In a December 25, 2026 post on X, Deedy criticizes the design of India’s CLAT 2027 law-entrance exam. He claims that 22 of 23 passages were fully AI-generated for an exam taken by roughly 100,000 students, and that this produced more than 50 times as many scores of 100+/120 as the prior year, along with a heavy bias toward the longest multiple-choice answer being correct. Those specific statistics and the AI-generation claim are asserted in the post and are not independently verified in the supplied material.

The surrounding controversy is reflected in reporting on the results. The Times of India reported that a petition signed by more than 500 people alleged the CLAT 2027 paper was AI-generated and error-filled, with a wrong answer key and unusually high cut-offs causing rank inflation \[tool-1-1\]. NDTV reported that the Consortium of NLUs declared the UG 2027 results and final answer key amid concerns over several answers, and that a grievance panel was set up \[tool-1-2\]. The Indian Express reported that candidates raised concerns about inflated marks and ranks, high cut-offs, errors in questions, and discrepancies in the results \[tool-1-3\].

Deedy frames the episode as a case study in how “laziness in exam design” can have real consequences for candidates and undermine trust in an institution. No community comments were supplied with the item.

<details><summary>References</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/city/bengaluru/bengaluru-students-allege-common-law-admission-test-2027-ai-generated-cut-offs-very-high/articleshow/136861782.cms">Bengaluru students allege Common Law Admission Test 2027 ‘AI ...</a></li>
<li><a href="https://www.ndtv.com/education/clat-2027-result-grievance-panel-set-up-ai-generated-paper-claims-8-500-score-above-100-12488129">CLAT 2027 Result: Grievance Panel Set Up; AI-Generated Paper ...</a></li>
<li><a href="https://indianexpress.com/article/education/clat-2027-results-raise-rank-discrepancy-concerns-aspirants-allege-ai-generated-paper-consortium-response-11012407/">CLAT 2027 scores rise as ranks take a plunge; students say ...</a></li>

</ul>
</details>

**Tags**: `#AI in education`, `#exam integrity`, `#generative AI`, `#standardized testing`, `#bias`

---