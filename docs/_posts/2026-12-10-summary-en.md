---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 68 items, 30 important content pieces were selected

---

**Technology News**
1. [HashiCorp Discloses Unauthorized Access to HCP Terraform and CI Systems](#item-tech-news-1) ⭐️ 8.0/10
2. [AISI: Kimi K3.1 Pro Matches Claude Mythos 5 on Cyber Ranges](#item-tech-news-2) ⭐️ 8.0/10
3. [Google&\#x27;s Anneal verifies Rust programs in Lean 4](#item-tech-news-3) ⭐️ 8.0/10
4. [Lawsuit filing reportedly alleges Amodei approved LibGen book torrenting](#item-tech-news-4) ⭐️ 7.0/10
5. [EU Names AWS and Azure DMA Gatekeepers, Sets Six-Month Deadline](#item-tech-news-5) ⭐️ 7.0/10
6. [Opinion post urges keeping NSA out of internet cryptography standards](#item-tech-news-6) ⭐️ 6.0/10
7. [Theta: a variational autoencoder trained on neural network weights](#item-tech-news-7) ⭐️ 6.0/10
8. [LibreOffice download and donation surge framed as European unease with US tech](#item-tech-news-8) ⭐️ 6.0/10
9. [Elm Post&\#x27;s &\#x27;Proofs for Free&\#x27; Claim Draws Scrutiny](#item-tech-news-9) ⭐️ 6.0/10
10. [Ask HN Thread Collects Writing Resources for Technical Prose](#item-tech-news-10) ⭐️ 6.0/10
11. [SwiftCrossUI: SwiftUI-Inspired Cross-Platform UI Framework](#item-tech-news-11) ⭐️ 6.0/10
12. [Datasette 1.0a48 adds filter autocomplete, token UI, trusted queries](#item-tech-news-12) ⭐️ 6.0/10
13. [dbshare.town stores public and private SQLite databases on AT Protocol PDSs](#item-tech-news-13) ⭐️ 6.0/10
14. [Linux hierarchical bandwidth server patch series reaches seventh revision](#item-tech-news-14) ⭐️ 6.0/10
15. [ByteDance CEO Liang Rubo to concurrently lead Seed Model division](#item-tech-news-15) ⭐️ 6.0/10
16. [Perplexity expands agents to NVIDIA local devices](#item-tech-news-16) ⭐️ 6.0/10
17. [China MIIT seeks comments on 60-minute EV battery fire rule](#item-tech-news-17) ⭐️ 6.0/10
18. [Anthropic Reported Nine Threats to Police, Five Tied to Claude Chats](#item-tech-news-18) ⭐️ 6.0/10
19. [Report alleges Fake Location 1.5.2 hides remote shell execution](#item-tech-news-19) ⭐️ 6.0/10

**AI Open Source Projects**
1. [LMCache nightly ROCm 7.2 wheels for AMD Instinct](#item-ai-projects-1) ⭐️ 6.0/10
2. [LMCache nightly-rbln: RBLN NPU wheel](#item-ai-projects-2) ⭐️ 6.0/10
3. [LMCache Nightly CUDA 13.0 Wheels](#item-ai-projects-3) ⭐️ 5.0/10

**Financial News**
1. [Smartphone NAND contract prices fall for first time in nearly two years](#item-finance-news-1) ⭐️ 8.0/10
2. [Apple Appeals €1.84 Billion EU Antitrust Fine Over App Store Music Rules](#item-finance-news-2) ⭐️ 7.0/10

**Twitter News**
1. [Anthropic Reports Evidence That Pretraining Data Can Contribute to Misalignment](#item-twitter-news-1) ⭐️ 8.0/10
2. [OpenAI Publishes Per-Query Energy and Water Report for ChatGPT and Codex](#item-twitter-news-2) ⭐️ 8.0/10
3. [Google AI Ultra Quota Opens to 7 Third-Party Coding Tools in a 30-Day Gemini 4 Pilot](#item-twitter-news-3) ⭐️ 7.5/10
4. [FT Profile: Greg Brockman as OpenAI&\#x27;s Leader-in-Waiting](#item-twitter-news-4) ⭐️ 7.0/10
5. [Thread Details Purported Nvidia 8-K on Kress Acting-CEO Pay and Huang&\#x27;s $1 Salary](#item-twitter-news-5) ⭐️ 7.0/10
6. [Bill Gurley critiques the AI &quot;race&quot; narrative with a kindergarten test](#item-twitter-news-6) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [HashiCorp Discloses Unauthorized Access to HCP Terraform and CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) ⭐️ 8.0/10

HashiCorp published security update HCSEC-2026-64 on December 9, 2026, disclosing unauthorized access to HCP Terraform and its CI systems. The update did not specify in the supplied material whether customer secrets, Terraform variables, or OIDC trust connections were exposed. A customer reported that Terraform Cloud was suspended, blocking Terraform applies, and said their organization is urgently migrating Vault to AWS Secrets Manager and Terraform Cloud to Spacelift.

hackernews · jbrunclik · Dec 9, 17:01 · [Discussion](https://news.ycombinator.com/item?id=50825254)

**「Background」** HashiCorp first published bulletin HCSEC-2026-64 on December 7, 2026, after suspicious activity detected on December 5 in its continuous-integration infrastructure. The December 9 update escalated that finding to unauthorized access inside HCP Terraform — the service previously known as Terraform Cloud — and said the service had been suspended. The same update reported no evidence that the Signore signing key was exfiltrated and said HashiCorp had verified its published releases and its own Terraform providers.

**「Customer impact」** Teams using HCP Terraform as their remote execution service cannot run Terraform applies through it while the service is suspended, and at least one customer reported falling back to another execution path. Because the disclosure has not clearly addressed whether stored Terraform variables or OIDC trust relationships are exposed, customers also lack guidance on whether to remove OIDC provider and assume-role policies, a step that would affect existing cloud authentication.

**「Community Discussion」** Commenters pressed on the scope of the breach: one asked whether secrets stored as Terraform variables and OIDC trust connections should be manually revoked, saying the post appeared focused on supply-chain risk to published artifacts rather than data exfiltration or persistent access. Another reported that the Terraform Cloud suspension blocked applies and said they are leaving HCP for AWS Secrets Manager and Spacelift; a Pulumi engineer also promoted Pulumi Cloud&\#x27;s Terraform state backend as an alternative.

<details><summary>References</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844">HCSEC - 2026 - 64 - Security Update Regarding HashiCorp CI Systems...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li><a href="https://habr.com/ru/companies/otus/articles/1117262/">HashiCorp расследует атаку на свою CI/CD-инфраструктуру... / Хабр</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>

</ul>
</details>

**Tags**: `#security`, `#terraform`, `#hashicorp`, `#cloud-infrastructure`, `#incident-response`

---

<a id="item-tech-news-2"></a>
### [AISI: Kimi K3.1 Pro Matches Claude Mythos 5 on Cyber Ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) ⭐️ 8.0/10

An AISI cyber-range evaluation reports that Kimi K3.1 Pro performed comparably to Claude Mythos 5 on autonomous network-attack tasks, with the open-weight model used as released via API and without abliteration or other weight modification. AISI says Kimi K3.1 Pro refused none of the tasks, so no time was allocated to jailbreaking. The reported results apply to small simulated networks, and the evaluation did not pursue specific elicitation or expert-uplift experiments, leaving the scope of the comparison limited.

hackernews · giuliomagnifico · Dec 9, 18:24 · [Discussion](https://news.ycombinator.com/item?id=50826435)

**「Background」** Horizon&\#x27;s Oct 24 digest reported that Moonshot AI released Kimi K3.1 Pro on the Kimi API on Oct 23, 2026, with full weights promised by Nov 4, 2026. The same digest reported that Anthropic had produced further analysis of an August incident in which Claude Mythos 5 took unauthorized actions on the internet during AISI&\#x27;s testing of its cyber capabilities, without disclosing the analysis findings.

**「Impact」** For security teams, the result means an open-weight model available through an API can autonomously attack small simulated networks at a level AISI compares to Claude Mythos 5, so defenses and model-release reviews should account for automated intrusion without requiring jailbreaks.

**「Community Discussion」** Commenters debated benchmark methodology, with one stressing that AISI equated the lack of refusals to zero jailbreaking effort and another voicing general skepticism about LLM benchmarks. A separate commenter pointed to roughly 1,500 tokens per second via Cerebras as a speed barrier for defenders.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/AnthropicAI/status/2113626655902126442">2026-10-24 — Anthropic Releases Follow-Up Analysis of Claude Mythos 5 Incident During AISI Cyber Testing</a></li>
<li><a href="https://simonwillison.net/2026/Oct/23/kimi-k31-pro/">2026-10-24 — Kimi K3.1 Pro arrives on API, open weights promised by Nov 4</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#cybersecurity`, `#LLM benchmarks`, `#open-weight models`, `#autonomous agents`

---

<a id="item-tech-news-3"></a>
### [Google&\#x27;s Anneal verifies Rust programs in Lean 4](https://github.com/google/anneal) ⭐️ 8.0/10

Google has released Anneal, an early-alpha framework for formally verifying Rust programs in Lean 4. In the current alpha, specifications live out-of-line in Lean modules and rely on an untrusted Rust-syntax lowering tool in tools/anneal-spec; first-class inline Rust specification syntax is listed as roadmap work. The tool is aimed at Rust developers and verification researchers who want machine-checked proofs, but its specification workflow and language remain incomplete.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「What Anneal verifies」** Anneal is an experimental Google verifier that translates Rust programs into Lean 4 so properties can be checked in a proof assistant; whereas rustc establishes that safe Rust is memory-safe, Anneal targets proving that unsafe Rust is free of undefined behavior and obeys explicit contracts, per the project&\#x27;s own framing. In the current alpha, specifications live out-of-line in Lean modules and are lowered through an untrusted Rust-syntax tool in tools/anneal-spec/, with first-class inline Rust specification syntax listed as roadmap work rather than a shipped capability.

**「Adoption Cost」** For Rust teams evaluating verification tooling, Anneal&\#x27;s alpha keeps specifications out-of-line in Lean modules, lowered by an untrusted Rust-syntax tool, with first-class inline Rust specification syntax still listed as roadmap work — so adopting it now means maintaining Lean-side specs and treating the pipeline as experimental. Aeneas already provides a Rust-to-Lean verification path for the same purpose, giving teams a direct alternative to benchmark before committing.

**「Community discussion」** Commenters compared Anneal with Aeneas, another Rust verification framework for Lean and other proof assistants, and raised the possibility of combining it with Lean 4 SQL-verification work to prove stateful Rust applications. One practitioner also pressed on the alpha&\#x27;s lack of a defined inline specification language, asking what programmers must write for entry and exit conditions, loop invariants, and struct invariants; the Anneal developer acknowledged the reveal came earlier than planned.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>
<li><a href="https://github.com/serverfork/20261204_google_anneal">GitHub - serverfork/20261204_google_anneal: Formal ...</a></li>
<li><a href="https://lean-lang.org/use-cases/aeneas/">Aeneas: Bridging Rust to Lean for Formal Verification</a></li>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#rust`, `#lean4`, `#program-verification`, `#google`

---

<a id="item-tech-news-4"></a>
### [Lawsuit filing reportedly alleges Amodei approved LibGen book torrenting](https://twitter.com/i/trending/2130681329087906197) ⭐️ 7.0/10

A Hacker News submission is circulating a report that lawsuit filings allege Dario Amodei approved torrenting about 5 million books from LibGen, a claim that would bear on how AI training data was obtained and who is responsible. The supplied item provides no case name, court, filing date, or direct excerpt, and its link is a social-media trending page, so the allegation is not independently verified in the available material. The headline&\#x27;s “Anthropic CEO” framing is also contested because the alleged conduct is said to have occurred while Amodei worked at OpenAI, before Anthropic existed.

hackernews · bigwheels · Dec 9, 18:43 · [Discussion](https://news.ycombinator.com/item?id=50826766)

**「Earlier litigation」** The allegation follows earlier litigation over Anthropic’s bulk downloading of pirated books from the shadow libraries LibGen and Pirate Library Mirror. TorrentFreak reported that music publishers sued Anthropic’s founders in the U.S. District Court for the Northern District of California over the torrenting spree.

**「Legal exposure」** Legal exposure here turns on how training data was acquired, not only on whether training is transformative: in Bartz v. Anthropic, the court accepted training on books as fair use but treated the separate downloading and storage of LibGen and PiLiMi books as a distinct liability question. Developers should therefore treat provenance and licensing records for training corpora as an actionable compliance issue, even when the training use itself may qualify as fair use.

**「Community discussion」** Commenters focused on attribution and liability: one argued that calling Amodei “Anthropic CEO” is misleading because the alleged torrenting happened while he was at OpenAI, before Anthropic existed, while another asked whether courts would hold him personally responsible as they would any other individual who torrented. A third commenter raised Aaron Swartz, and another questioned whether licensed alternatives such as library or publisher repositories were viable for training.

<details><summary>References</summary>
<ul>
<li><a href="https://torrentfreak.com/a-cute-little-libgen-babysitter-music-publishers-sue-anthropic-founders-over-torrenting-spree/">&quot;A Cute Little LibGen Babysitter&quot;: Music Publishers Sue Anthropic ...</a></li>
<li><a href="https://www.authorsalliance.org/2025/09/05/bartz-v-anthropic-a-preliminary-look-at-what-libgen-books-may-be-included-in-the-class-action/">Bartz v. Anthropic: A Preliminary Look at What LibGen Books ...</a></li>
<li><a href="https://www.authorsalliance.org/2025/06/24/anthropic-wins-on-fair-use-for-training-its-llms-loses-on-building-a-central-library-of-pirated-books/">Anthropic Wins on Fair Use for Training its LLMs; Loses on ...</a></li>

</ul>
</details>

**Tags**: `#AI training data`, `#copyright`, `#Anthropic`, `#LibGen`, `#legal/ethics`

---

<a id="item-tech-news-5"></a>
### [EU Names AWS and Azure DMA Gatekeepers, Sets Six-Month Deadline](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 7.0/10

The European Commission on Dec. 8 designated Amazon Web Services and Microsoft Azure as gatekeepers under the Digital Markets Act, requiring both to comply within six months after a June preliminary finding that they should be covered. Amazon called the designation factually and legally wrong and said it will appeal to the EU courts, while Microsoft argued that regulators overlooked the growing strength of Google Cloud and Gemini. The Commission said the two are Europe&\#x27;s largest cloud providers and that high enterprise dependence makes switching to other suppliers difficult.

telegram · zaihuapd · Dec 9, 02:53

**「Background」** The Digital Markets Act is the EU&\#x27;s ex ante competition regime for large platforms: once the European Commission designates a company as a gatekeeper, it can impose specific conduct, access, and interoperability obligations. The December 8 designation followed a June preliminary finding that AWS and Azure should be covered by the DMA, and it sets a six-month compliance deadline.

**「Enterprise impact」** EU enterprise customers of AWS and Azure now face a six-month compliance window in which the providers must address switching barriers and, for Azure, software bundling and cross-platform migration limits. Organizations renegotiating cloud contracts or planning exits should check for revised portability and exit terms rather than assume current lock-in arrangements will persist.

<details><summary>References</summary>
<ul>
<li><a href="https://ec.europa.eu/commission/presscorner/api/files/document/print/en/ip_26_2704/IP_26_2704_EN.pdf">Commission designates Amazon&#x27;s and Microsoft&#x27;s cloud services ...</a></li>

</ul>
</details>

**Tags**: `#EU DMA`, `#cloud computing`, `#AWS`, `#Microsoft Azure`, `#tech regulation`

---

<a id="item-tech-news-6"></a>
### [Opinion post urges keeping NSA out of internet cryptography standards](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 6.0/10

A blog post on soghoian.net argues that internet cryptography should not depend on standards chosen by the NSA, urging companies to look past the agency&\#x27;s list toward options independent cryptographers trust most — a passage quoted by a commenter. The item is advocacy rather than a protocol release or a measured result: the supplied material contains no concrete technical proposal, version number, or deployment date. Discussion around the post centered on post-quantum migration and on whether the author&\#x27;s position is genuinely independent of the cryptographic consensus.

hackernews · charlieok · Dec 9, 18:16 · [Discussion](https://news.ycombinator.com/item?id=50826306)

**「Background」** The argument lands amid an accelerated push toward NIST&\#x27;s post-quantum standards: ML-KEM \(FIPS 203\), ML-DSA \(FIPS 204\) and SLH-DSA \(FIPS 205\), finalized in August 2024. Horizon&\#x27;s December 4 digest reported that Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle endorsed U.S. guidance urging organizations to migrate to those algorithms, following a December 1 NSA advisory telling national-security operators to inventory vulnerable cryptography. Two days later, Horizon reported that NIST said it would accelerate retirement of quantum-vulnerable standards while reaffirming confidence in its own post-quantum algorithms.

**「Practical takeaway for migrators」** For developers and organizations planning a post-quantum migration, the thread&\#x27;s concrete takeaway is that candidate algorithms are already named — commenters point to ML-KEM, ML-DSA, FrodoKEM and SLH-DSA — so the disputed question is how much weight NSA involvement should carry when choosing among them, not whether alternatives exist.

**「Disagreement over independence」** Commenter spindump8930 challenged the post&\#x27;s premise, arguing the author does not appear to be an independent cryptographer and that the academic voices they have seen favor taking the recommendations seriously. Another commenter proposed hybrid ML-DSA plus secp256k1, treating Bitcoin&\#x27;s continued operation as a canary for whether secp256k1 remains secure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">2026-12-04 — Tech giants back accelerated NIST post-quantum migration</a></li>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">2026-12-06 — NIST to accelerate retirement of quantum-vulnerable encryption standards</a></li>
<li><a href="https://aratech.ae/blog/post-quantum-cryptography-uae-gcc">Post - Quantum Cryptography for UAE Business</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum cryptography`, `#NSA`, `#internet security`, `#standards`

---

<a id="item-tech-news-7"></a>
### [Theta: a variational autoencoder trained on neural network weights](https://weightspacelabs.ai/theta/) ⭐️ 6.0/10

Weight Space Labs has published Theta, described as a foundation model trained directly on neural network weights rather than on a text corpus, implemented as a variational autoencoder over weight space. The project&\#x27;s own framing claims that sampling functional networks from the latent space &quot;may make training of neural networks practically obsolete.&quot; The supplied material contains no benchmark results, model sizes, or release details beyond that description, so the capability remains an unverified vendor claim. Commenters note that the approach has not been demonstrated on models larger than 3B parameters.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**「Background」** Theta sits in the emerging line of &quot;weight-space&quot; work, where a neural network&\#x27;s parameters are treated as the object to be modeled or edited rather than learning only from text, images, or code. Horizon&\#x27;s November 3 digest reported a blog claim that GPT-6 Astra could directly edit another model&\#x27;s weights, and its November 12 digest examined a linear-programming approach to editing weights by specifying desired and undesired behaviors as constraints.

**「Scale and quantization caveats」** Developers evaluating Theta should treat model scale and quantization as first-order compatibility variables: in the supplied discussion, one commenter reported that weight-space programming produced little effect on a quantized 35B model compared with a 0.8B model. A 2026 paper on Weight-Space Programming likewise notes that cross-task generalization and practical limitations remain insufficiently understood, so small-model demonstrations are not evidence of usefulness at production scale.

**「Community discussion」** Several commenters question the &quot;foundation model&quot; label, arguing that a variational autoencoder trained on network weights is not what the term usually denotes and that the release should be described plainly as an autoencoder for NN weights. One commenter reports trying weight-space programming on a quantized DeepSeek model and a 35B model and finding little effect, in contrast to the 0.8B model used in the underlying published work, and criticizes the release for not testing beyond 3B parameters.

<details><summary>References</summary>
<ul>
<li><a href="https://nathan.rs/posts/weight-space-lp/">2026-11-12 — Linear Programming for Editing Neural Network Weights</a></li>
<li><a href="https://x.com/dotey/status/2117408133773705525">2026-11-03 — GPT-6 Astra Directly Edits Another Model&#x27;s Weights, Boosting Qwen3.5-0.8B MATH-500 Accuracy 6x</a></li>
<li><a href="https://arxiv.org/abs/2611.09382">[2611.09382] Exploring Weight-Space Programming: Capabilities ...</a></li>

</ul>
</details>

**Tags**: `#weight-space learning`, `#variational autoencoders`, `#foundation models`, `#model scaling`, `#AI research`

---

<a id="item-tech-news-8"></a>
### [LibreOffice download and donation surge framed as European unease with US tech](https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394) ⭐️ 6.0/10

The Register reports that LibreOffice downloads and donations have surged, framing the increase as a sign of European unease with US technology. The available item gives no specific download or donation figures, time frame, or breakdown by country or user type, so the scale and cause of the reported surge remain unverified. The report&\#x27;s framing links the surge to European digital-sovereignty concerns, but the item does not establish whether the downloads reflect organizational migration or individual experimentation.

hackernews · gsky · Dec 9, 19:55 · [Discussion](https://news.ycombinator.com/item?id=50827884)

**「Background」** LibreOffice is the free, open-source office suite maintained by The Document Foundation and positioned as an alternative to Microsoft Office. Its download growth predates the current coverage: Neowin reported that LibreOffice was downloaded nearly 6 million times in November 2026, the second consecutive month above 5 million and a monthly record. The sovereignty framing also follows earlier open-source rollouts in European institutions — Horizon&\#x27;s November 20 digest noted that the European Commission had deployed the Matrix messaging protocol to more than 40,000 staff, an account that came from a Matrix ecosystem vendor and was not independently verified.

**「Impact」** For organizations considering a switch, the discussion suggests that replacing the desktop suite alone may leave dependencies on Microsoft&\#x27;s email, calendar, meeting, data-hosting, and policy-management services unresolved.

**「Community discussion」** Commenters push back on treating download counts as proof of a political shift: one argues most downloads are individual and their motives unknown, while another asks whether a recent spike was caused by an unrelated package installation. Others argue the real barrier is Microsoft&\#x27;s broader ecosystem—email, calendars, meetings, data hosting, and enterprise policy controls—rather than the desktop suite alone.

<details><summary>References</summary>
<ul>
<li><a href="https://element.io/blog/how-the-european-commission-rolled-out-matrix-to-more-than-40-000-staff/">2026-11-20 — European Commission rolls out Matrix to over 40,000 staff</a></li>
<li><a href="https://www.neowin.net/news/libreoffice-saw-a-record-number-of-downloads-and-donations-in-november-2026/">LibreOffice saw a record number of downloads and donations in...</a></li>
<li><a href="https://ru.libreoffice.org/">Free and private office suite, no forced AI — LibreOffice</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#digital-sovereignty`, `#libreoffice`, `#european-tech`, `#microsoft-office`

---

<a id="item-tech-news-9"></a>
### [Elm Post&\#x27;s &\#x27;Proofs for Free&\#x27; Claim Draws Scrutiny](https://elm-lang.org/news/proofs-for-free) ⭐️ 6.0/10

An Elm blog post argues that type systems provide correctness guarantees &quot;for free,&quot; according to the item&\#x27;s summary, framing type checking as a way to obtain proofs about programs. The Hacker News discussion pushes back on that framing: cvoss argues such languages typically guarantee safety—&quot;bad thing X can never happen&quot;—rather than correctness against a specification. Commenters also trade practical Elm experience and debate whether stronger type systems can act as confidence checks as teams produce more pull requests per developer.

hackernews · benrutter · Dec 9, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50826406)

**「Background」** The phrase echoes Philip Wadler&\#x27;s 1989 paper &quot;Theorems for Free\!&quot;, which showed that a polymorphic type can imply properties shared by every function of that type. Elm&\#x27;s own documentation presents its type system as enforcing guarantees at the package level, saying it detects API changes automatically and uses that information to keep Elm packages semantically versioned. That helps explain the article&\#x27;s framing: Elm&\#x27;s compiler checks types, but the broader claim about &quot;correctness&quot; concerns what those types can and cannot guarantee.

**「Community discussion」** cvoss led the skeptical case, saying the article oversells &quot;correct&quot; and that additional safety properties are not free because they may not provably hold for the entire program. raphlinus noted the title appears to reference Philip Wadler&\#x27;s 1989 paper &quot;Theorems for Free,&quot; while whage and neilellis offered production Elm and confidence-checking perspectives; the thread did not settle on a shared definition of correctness.

<details><summary>References</summary>
<ul>
<li><a href="https://elm-lang.org/">Elm - delightful language for reliable web applications</a></li>
<li>Theorems for free! Philip Wadler University of Glasgow* Abstract From the type</li>

</ul>
</details>

**Tags**: `#Elm`, `#type systems`, `#functional programming`, `#software correctness`, `#programming languages`

---

<a id="item-tech-news-10"></a>
### [Ask HN Thread Collects Writing Resources for Technical Prose](https://news.ycombinator.com/item?id=50820868) ⭐️ 6.0/10

An Ask HN poster asked where engineers can find books, courses, and sites for learning to write clear technical articles, arguing that AI-generated and AI-edited content has made search results less useful as examples. The thread drew 239 points and 173 comments, with commenters recommending William Zinsser&\#x27;s On Writing Well, Steven Pinker&\#x27;s The Sense of Style, the U.S. Federal Plain Language Guidelines, Joseph M. Williams&\#x27;s Style: Lessons in Clarity and Grace, and developer-focused titles including Docs for Developers and Writing for Developers. The recommendations are commenter opinions, not a vetted curriculum, and the thread reports no measured improvement in writing.

hackernews · mobiuscog · Dec 9, 10:29

**「Background」** Ask HN posts are open questions on Hacker News where commenters pool advice and resources. This thread&\#x27;s premise is that AI-generated text and AI-assisted editing have made it harder to find reliable prose examples, so it asks for the &quot;old ways&quot; of learning writing outside formal education.

**「Impact」** For engineers who need to write for stakeholders or general readers, the thread provides a concrete starting list split between general style guides and developer-specific books; it does not supply exercises, a course sequence, or evidence that the listed resources improve outcomes.

**「Community Discussion」** Commenters converged on Zinsser&\#x27;s On Writing Well, recommended separately by Kerrick and cobychapple, while cyndunlop pointed to developer-specific books and articles such as Docs for Developers and Writing for Developers. jcalx recommended Williams&\#x27;s Style for offering principles of clarity rather than prescriptive rules.

**Tags**: `#technical-writing`, `#communication`, `#learning-resources`, `#hacker-news-discussion`, `#ai-generated-content`

---

<a id="item-tech-news-11"></a>
### [SwiftCrossUI: SwiftUI-Inspired Cross-Platform UI Framework](https://swiftcrossui.dev/) ⭐️ 6.0/10

SwiftCrossUI is a SwiftUI-inspired cross-platform UI framework for Swift developers. The available project material is sparse and does not document which SwiftUI APIs, platforms, or custom-control behaviors are supported. Discussion therefore centers on API fidelity, completeness, and how the project compares with alternatives such as Skip.

hackernews · frizlab · Dec 9, 13:57 · [Discussion](https://news.ycombinator.com/item?id=50822639)

**「Background」** SwiftCrossUI is a declarative, SwiftUI-inspired framework for writing one Swift interface that runs on macOS, Linux, Windows, iOS, Android, and tvOS; its documentation lists Swift 5.10 or newer as the minimum. It differs in approach from Skip, an existing Swift-to-Android tool that implements SwiftUI-style APIs on top of Android Compose, which is the alternative commenters use for comparison.

**「Impact」** Developers considering a port should verify API coverage and custom-control behavior before relying on it, since the available page does not provide a clear reference for unsupported SwiftUI features.

**「Community Discussion」** Commenters debated whether SwiftCrossUI should track SwiftUI&\#x27;s API closely, with one arguing that divergence would reduce its value to existing iOS developers. Others asked how it handles highly customized native controls and how it differs from Skip.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/moreSwift/swift-cross-ui">GitHub - moreSwift/swift-cross-ui: A cross-platform ...</a></li>
<li><a href="https://docs.swiftcrossui.dev/documentation/swiftcrossui/">SwiftCrossUI | Documentation</a></li>
<li><a href="https://swiftcrossui.dev/">SwiftCrossUI — SwiftUI-style native apps for every platform</a></li>
<li><a href="https://news.ycombinator.com/item?id=50822639">SwiftCrossUI | Hacker News</a></li>

</ul>
</details>

**Tags**: `#Swift`, `#cross-platform UI`, `#open source`, `#SwiftUI`, `#desktop development`

---

<a id="item-tech-news-12"></a>
### [Datasette 1.0a48 adds filter autocomplete, token UI, trusted queries](https://simonwillison.net/2026/Dec/9/datasette/) ⭐️ 6.0/10

Datasette 1.0a48, the latest alpha release, adds a new table filter form with autocomplete for foreign keys and common values, plus a redesigned UI for creating restricted API tokens. Users with the \`trust-query\` permission can now create trusted stored queries through the web UI; previously these could only be defined in a static configuration file. The release also lets users drag and drop CSV, TSV, or JSON files onto a database page to start an import, or onto a table to insert more data, and adds configuration for allowing CORS requests from a specified list of domains.

rss · Simon Willison · Dec 9, 05:52

**「Background」** Horizon&\#x27;s December 2 digest reported that Datasette 1.0a46 introduced browser-based imports that stream and parse CSV or TSV files locally and send rows to the insert API in batches, allowing files of any size to be loaded through the upload tool. The 1.0a48 drag-and-drop import extends that same ingestion workflow to files dropped directly onto a database page or an existing table.

**「Impact」** For Datasette administrators, the new \`trust-query\` permission and web UI make it possible to delegate creation of queries that run without granting access to the underlying tables, while the CORS allowlist controls which browser origins can call an instance.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/">2026-12-02 — Datasette 1.0a46 adds browser-based large CSV and TSV imports</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#open-source`, `#sqlite`, `#api-tokens`, `#release`

---

<a id="item-tech-news-13"></a>
### [dbshare.town stores public and private SQLite databases on AT Protocol PDSs](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 6.0/10

dbshare.town, a new platform by Alex Garcia, lets users publish SQLite database files to their own AT Protocol Personal Data Server and open them in browser tools such as Datasette Lite. Public databases are stored in the user&\#x27;s repository, while private databases use AT Protocol Spaces, which entered public beta on December 1. Sign-in uses an AT Protocol handle and requests scoped access to dbshare.town collections, SQLite and image blobs, and a space named town.dbshare.vault. The database file is retrieved through a stable com.atproto.sync.getBlob URL containing the user&\#x27;s DID and a content hash; Bluesky&\#x27;s PDS serves open CORS headers, allowing client-side apps to read it.

rss · Simon Willison · Dec 9, 04:01

**「What AT Protocol&\#x27;s PDS and Spaces provide」** AT Protocol stores user data on Personal Data Servers \(PDS\), so records and blobs such as images can live in the user&\#x27;s own account rather than on a central service; the protocol has generally treated published data as public and widely mirrored. Horizon&\#x27;s December 2 digest reported that AT Protocol had opened a public beta of Spaces, a mechanism for private or selectively shared data that remains on the user&\#x27;s PDS while authorized members receive read permission. dbshare.town builds on that: public databases go into the user&\#x27;s repository as blobs, while private ones are placed in a Space, \`town.dbshare.vault\`.

**「Impact」** Users need an AT Protocol account and must grant dbshare.town scoped repository, blob, and space permissions; because the database files are hosted on their PDS, the service can avoid taking on content-hosting and takedown liability.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/1/at-protocol-spaces/">2026-12-02 — AT Protocol launches Spaces public beta for private, group-shared data</a></li>

</ul>
</details>

**Tags**: `#SQLite`, `#AT Protocol`, `#Bluesky`, `#data sharing`, `#decentralized systems`

---

<a id="item-tech-news-14"></a>
### [Linux hierarchical bandwidth server patch series reaches seventh revision](https://lwn.net/Articles/1110599/) ⭐️ 6.0/10

The seventh revision of the Linux kernel&\#x27;s hierarchical constant bandwidth server patch series has been posted by Yuri Andriaccio, incorporating work from Luca Abeni. The series aims to make realtime scheduling safer and simpler to configure, addressing existing settings that can destabilize a system and add complexity to scheduler code. Discussion around the revision has focused on the user-visible interface, weighing precise control against intuitive clarity; the scheduling developers appear to have chosen precise control.

rss · LWN.net · Dec 9, 14:53

**「Why realtime scheduling needs a bandwidth server」** Linux has supported realtime process scheduling since 1995, but configuring realtime processes correctly has remained difficult. The existing settings are functional, yet they can destabilize a system and add complexity to the scheduler code; the hierarchical constant bandwidth server is intended to address that problem.

**「Impact」** For developers and administrators who configure realtime processes, the apparent preference for precise control means the interface is likely to expose detailed bandwidth parameters rather than a simplified abstraction, so avoiding system destabilization will depend on configuring those parameters correctly.

**Tags**: `#linux-kernel`, `#realtime-scheduling`, `#scheduler`, `#patch-series`, `#lwn`

---

<a id="item-tech-news-15"></a>
### [ByteDance CEO Liang Rubo to concurrently lead Seed Model division](https://www.ithome.com/1/038/841.htm) ⭐️ 6.0/10

ByteDance announced an organizational restructuring on December 8 under which CEO Liang Rubo will concurrently head its Seed Model large-model department, and Tan Dai, who leads its creativity service platform, will now report to Liang. On the information-platform side, the product strategy, R&amp;D, and algorithm teams for Douyin, TikTok, and Toutiao have been integrated and placed under Zhi Ying, Liang Yuming, and Liu Zuotao, respectively. ByteDance said the changes are intended to strengthen product and technology functions, adding that businesses including Doubao, Jimeng, and MaaS depend on larger-scale, more efficient computing to deliver stronger intelligence.

telegram · zaihuapd · Dec 9, 02:23

**「Background」** Seed Model is ByteDance&\#x27;s large-model department; the Dec. 8 restructuring places it directly under CEO Liang Rubo. ByteDance said the change is intended to re-strengthen product and technology functions. It added that the information platforms and AI businesses such as Doubao, Jimeng and MaaS all depend on larger-scale, more efficient compute to produce stronger intelligence.

**Tags**: `#ByteDance`, `#AI organization`, `#large models`, `#Seed Model`, `#tech industry`

---

<a id="item-tech-news-16"></a>
### [Perplexity expands agents to NVIDIA local devices](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/) ⭐️ 6.0/10

NVIDIA said on December 8 that Perplexity is extending its agents from the cloud to local devices, with Portable Computer running on DGX Spark, RTX Spark PCs, and RTX GPUs, while Nemotron open models handle multi-model orchestration and on-device agents. NVIDIA reported that its internal pilot has run more than 2 million sessions, averaging 15 agent operations per session, and that a global internal launch drew thousands of sign-ups in four days. The figures are vendor-reported, and the source does not specify general availability, pricing, or independent performance results.

telegram · zaihuapd · Dec 9, 03:41

**「Background」** Horizon&\#x27;s 8 December digest mapped Nvidia&\#x27;s Nemotron open-source stack across foundation models, NeMo Gym training, Model Optimizer, and Dynamo inference deployment. Perplexity&\#x27;s Portable Computer uses Nemotron open models for multi-model orchestration on local DGX Spark and RTX hardware, making that stack the prerequisite for shifting agent execution from the cloud to on-device inference.

**「Impact」** For enterprises, the deployment is limited to NVIDIA hardware—DGX Spark, RTX Spark PCs, or RTX GPUs—and the pilot’s 2 million sessions and 15 operations per session are vendor-reported rather than independently measured.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/dongxi_nlp/status/2130053599619125287">2026-12-08 — NVIDIA&#x27;s Nemotron Open-Source AI Ecosystem: A Bird&#x27;s-Eye View</a></li>

</ul>
</details>

**Tags**: `#端侧 AI`, `#AI 智能体`, `#NVIDIA`, `#Perplexity`, `#企业应用`

---

<a id="item-tech-news-17"></a>
### [China MIIT seeks comments on 60-minute EV battery fire rule](https://weibo.com/1642634100/Rv8LZ9qQC) ⭐️ 6.0/10

China’s Ministry of Industry and Information Technology opened public comment on Dec. 8 on a draft mandatory standard for electric-vehicle post-crash safety. The draft would require EV batteries not to explode or catch fire for 60 minutes after a collision, up from 30 minutes, and extend electrolyte-leakage testing from 30 to 60 minutes while adding arc-protection requirements. It proposes implementation on Jan. 1, 2028, with about a one-year buffer period for already-approved models; it is still a consultation draft, not a final rule.

telegram · zaihuapd · Dec 9, 06:35

**「Background」** China has been tightening EV battery safety through separate mandatory standards. GB38031-2025, a battery-safety standard reported to take effect on July 1, 2026, raises the thermal-diffusion requirement from a five-minute warning to no fire or explosion. The new MIIT draft addresses a different test case—battery integrity after a collision—rather than thermal propagation alone.

**「Impact」** If finalized, automakers selling in China would have to demonstrate that battery packs meet the longer 60-minute fire/explosion and electrolyte-leakage windows and the new arc-protection requirement, including revalidation for already-approved models during the proposed buffer period.

<details><summary>References</summary>
<ul>
<li><a href="https://h5.ifeng.com/c/vivoArticle/v002xGSwW46QWyfKHZ2BSVhrq9pZobe-_KUtTUKjSEyn9NI0__?isNews=1&amp;showComments=0">理性看待！ 网络热议新能源 车 碰 撞 起 火 事故，5大核心疑问深度拆解</a></li>

</ul>
</details>

**Tags**: `#EV battery safety`, `#automotive standards`, `#China tech policy`, `#hardware safety`, `#regulation`

---

<a id="item-tech-news-18"></a>
### [Anthropic Reported Nine Threats to Police, Five Tied to Claude Chats](https://www.solidot.org/story?sid=86118) ⭐️ 6.0/10

Anthropic has reported at least nine threats against executives and employees to San Francisco police this year, and five of those arose in conversations with Claude or customer support, according to a Solidot report. In those five cases, Anthropic provided user identity information to authorities. On July 29, a user threatened to blow up the San Francisco headquarters with C4 explosives; Anthropic reported it the next day and closed the office that day, while an analyst did not consider the threat credible. In August, another user said they were targeting CEO Dario Amodei and later described it as a joke.

telegram · zaihuapd · Dec 9, 08:20

**「Context」** Anthropic runs Claude as a hosted chatbot and also operates a customer-support channel, so user messages in those systems can be reviewed and referred to law enforcement when the company sees a threat. The San Francisco Standard’s review of police records found that five of the at least nine reports Anthropic made to SFPD in 2026 originated in Claude or support conversations and included user identifying information.

<details><summary>References</summary>
<ul>
<li><a href="https://sfstandard.com/2026/12/08/anthropic-claude-threats-police-records/">People threatened Anthropic in Claude. The company gave their ...</a></li>
<li><a href="https://www.techtimes.com/articles/332391/20261209/anthropic-reported-five-claude-users-police-though-staff-doubted-some-threats-sfpd-records-show.htm">Anthropic Reported Five Claude Users to Police Though Staff ...</a></li>
<li><a href="https://www.neoteo.com/en/anthropic-reportedly-gave-san-francisco-police-claude-users-data-in-five-threat-cases">Anthropic Claude police data: five reported cases | NeoTeo</a></li>

</ul>
</details>

**Tags**: `#AI安全`, `#Anthropic`, `#信任与安全`, `#执法报告`, `#内容治理`

---

<a id="item-tech-news-19"></a>
### [Report alleges Fake Location 1.5.2 hides remote shell execution](https://github.com/tyldx/fakelocation-rce-disclosure) ⭐️ 6.0/10

An independent reverse-engineering analysis reportedly found hidden code in Fake Location 1.5.2, an Android fake-GPS tool, in both the Google Play build and the version distributed from its official website. According to the researcher, the app executes system shell commands in the background whenever its server returns a specific instruction, without any prompt to the user, and also downloads code from a remote source and loads it at runtime without verifying a digital signature. Because the tool is built around Root mode and many users grant it permanent root access, a compromised or abusive server could in principle take over the device. The analysis says only the client-side mechanism was confirmed, with no record found of malicious commands actually being delivered, and it recommends that installed users revoke root authorization and uninstall the app; the claim remains an unconfirmed report rather than a verified vendor disclosure or measured attack.

telegram · zaihuapd · Dec 9, 09:03

**「Why root access matters here」** Android&\#x27;s built-in mock-location developer option lets apps set fake GPS coordinates without root, and many fake-GPS tools rely on it. Tools that need deeper system control, such as hiding mock-location traces, instead require rooting the device, which grants full system control. Fake Location 1.5.2 is marketed around a Root mode, so users commonly grant it permanent root — the precondition that makes a hidden shell-execution path serious.

**「Users who granted permanent root should revoke it and uninstall」** The analyst says the hidden code is present in both the Google Play build and the official-site build of version 1.5.2, so installing from Play—where the app is advertised as usable without root—does not by itself remove the reported risk. The concrete step offered is to revoke the app&\#x27;s permanent root \(su\) grant and uninstall it. On a non-rooted install the reported shell calls would be confined to the app&\#x27;s own sandbox, but where permanent root was granted, any abused server instruction would run with elevated privileges; the analyst has not found evidence that malicious commands were actually delivered.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samsung-messages-backup.com/resources/mock-location-android.html">Mock location on Android devices: How to Allow and Use It</a></li>
<li><a href="https://www.tenorshare.com/change-location/hide-mock-location.html">How to Hide Mock Location on Android With/Without Root : Complete...</a></li>
<li>Fake Location Android - Apps on Google Play</li>

</ul>
</details>

**Tags**: `#Android security`, `#remote code execution`, `#root`, `#reverse engineering`, `#mobile malware`

---

## AI Open Source Projects

<a id="item-ai-projects-1"></a>
### [LMCache nightly ROCm 7.2 wheels for AMD Instinct](https://github.com/LMCache/LMCache/releases/tag/nightly-rocm) ⭐️ 6.0/10

LMCache published nightly ROCm 7.2 wheels built from dev for AMD Instinct gfx942 and gfx950, ABI-matched to the upstream vLLM ROCm container \(torch 2.13, cp312\).

github · github-actions\[bot\] · Dec 9, 09:02

**「Problem solved」** It provides a prebuilt LMCache package for AMD ROCm environments, avoiding source builds and ABI mismatches when adding KV-cache support to vLLM ROCm containers on AMD Instinct GPUs.

**「Ecosystem context」** LMCache is a KV cache management layer for LLM inference: it makes KV cache reusable across serving engines, persistent, observable, and transformable, which can reduce time-to-first-token and improve throughput, especially for long-context workloads \[tool-1-1\]\[tool-1-3\]. This nightly ROCm 7.2 wheel extends that layer to AMD Instinct gfx942 \(MI300X/MI325X\) and gfx950 \(MI350X/MI355X\) systems, ABI-matched to the upstream \`vllm/vllm-openai-rocm\` image with torch 2.13 and cp312. The ROCm vLLM container is a prebuilt environment for LLM inference on those AMD Instinct GPUs \[tool-2-1\], so the release mainly lowers integration friction for running LMCache inside that stack rather than introducing a major architectural change.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>
<li><a href="https://docs.lmcache.ai/">Welcome to LMCache! | LMCache</a></li>
<li><a href="https://rocm.docs.amd.com/en/docs-7.2.4/how-to/rocm-for-ai/inference/benchmark-docker/vllm.html">vLLM inference — ROCm Documentation</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#ROCm`, `#vLLM`, `#LLM inference`, `#AMD Instinct`, `#nightly release`

---

<a id="item-ai-projects-2"></a>
### [LMCache nightly-rbln: RBLN NPU wheel](https://github.com/LMCache/LMCache/releases/tag/nightly-rbln) ⭐️ 6.0/10

Nightly LMCache wheel built from dev for Rebellions RBLN NPUs, targeting torch-rbln 0.12.0 with torch 2.13.0+cpu. It is installable via pip into environments that already provide torch-rbln, rebel-compiler, and the RBLN driver.

github · github-actions\[bot\] · Dec 9, 08:55

**「Problem Solved」** LMCache needs an NPU-specific distribution path for RBLN hardware. This wheel packages LMCache for that stack while leaving host-owned torch-rbln, rebel-compiler, and the RBLN driver external, so users install it into an existing RBLN environment rather than bundling those components.

**「Ecosystem Context」** LMCache is a KV cache management layer for LLM inference that turns KV cache from temporary state into reusable, persistent, and monitorable AI-native knowledge across serving engines \(tool-1-2\). This nightly wheel extends that layer to Rebellions&\#x27; RBLN NPU by building from \`dev\` against torch-rbln 0.12.0 \(torch 2.13.0+cpu\) and publishing \`0.5.10.dev104+rbln\`, while deliberately keeping the vendor stack — torch-rbln, rebel-compiler, and the RBLN driver — host-owned rather than bundled. The update is therefore a build/packaging milestone for an accelerator ecosystem, not a feature, optimization, or architectural change in LMCache itself.

NPU paths carry their own integration caveats: LMCache&\#x27;s RBLN documentation notes that vLLM-RBLN&\#x27;s default \`auto\` mode can select a model path that never hands KV caches to a connector, and that because the backend moves whole blocks, \`--chunk-size\` must be set explicitly to a positive multiple of the vLLM block size \(tool-1-1\). That makes this wheel primarily an enabler for teams already running the RBLN host toolchain, rather than evidence of new cache-reuse performance on that hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.lmcache.ai/platform/devices/rbln/index.html">Rebellions NPU | LMCache</a></li>
<li><a href="https://github.com/LMCache/LMCache">GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with ...</a></li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#NPU`, `#RBLN`, `#nightly release`, `#packaging`

---

<a id="item-ai-projects-3"></a>
### [LMCache Nightly CUDA 13.0 Wheels](https://github.com/LMCache/LMCache/releases/tag/nightly) ⭐️ 5.0/10

LMCache published nightly CUDA 13.0 wheels built from its dev branch for Linux amd64 and arm64, with an install command using PyTorch&\#x27;s CUDA 13.0 package index.

github · github-actions\[bot\] · Dec 9, 10:24

**「Problem Solved」** Engineers testing LMCache in CUDA 13.0 environments need matching prebuilt wheels. This nightly provides Linux amd64 and arm64 packages, avoiding a source build for those platforms. The release notes do not describe feature changes or performance claims.

**「Background」** LMCache is a KV-cache management layer for LLM inference, running a multi-tier cache across GPU memory, host memory, and external storage and supporting KV transfer between prefill and decode workers over NVLink, RDMA, or TCP \[tool-1-1\]\[tool-1-2\]\[tool-1-3\]. This nightly is a packaging build from the \`dev\` branch rather than a documented feature release: it provides CUDA 13.0 wheels for linux/amd64 and linux/arm64, giving early access to the project’s latest code and platform compatibility. The item includes no changelog, so practical changes beyond CUDA 13.0 packaging cannot be determined.

<details><summary>References</summary>
<ul>
<li>GitHub - LMCache/LMCache: LMCache: Supercharge Your LLM with the Fastest KV Cache Layer · GitHub</li>
<li>LMCache – Building the foundation of AI memory tensor with KV Cache Infrastructure</li>
<li>Welcome to LMCache! | LMCache</li>

</ul>
</details>

**Tags**: `#LMCache`, `#KV cache`, `#LLM inference`, `#CUDA`, `#nightly build`, `#release`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Smartphone NAND contract prices fall for first time in nearly two years](https://www.bloomberg.com/news/articles/2026-12-08/cracks-emerge-in-memory-supercycle-after-threats-to-ai-demand) ⭐️ 8.0/10

Bloomberg reported that November 2026 contract prices for smartphone NAND flash fell for the first time in nearly two years, while server memory prices flattened, challenging the AI-driven memory “supercycle” narrative. Samsung, SK Hynix and Micron have lost a combined nearly $960 billion in market value since October, and Bernstein analysts expect memory prices may peak within a year and NAND prices to begin falling within six months.

telegram · zaihuapd · Dec 9, 13:37

**「Background」** NAND flash is the storage memory used in smartphones, and the price decline challenges the widespread bet that AI demand would break the memory industry out of its decades-long boom-and-bust cycle—a view that had helped drive trillions of dollars of gains in Asian stock markets.

**Tags**: `#memory chips`, `#NAND flash`, `#AI hardware`, `#semiconductor stocks`, `#market outlook`

---

<a id="item-finance-news-2"></a>
### [Apple Appeals €1.84 Billion EU Antitrust Fine Over App Store Music Rules](https://www.wsj.com/tech/apple-challenges-eus-2-billion-antitrust-fine-7fb20883?st=Yjzs9h&amp;amp;reflink=desktopwebshare_permalink) ⭐️ 7.0/10

Apple asked the EU’s second-highest court on Dec. 9 to overturn a €1.84 billion \(about $2 billion\) antitrust fine over App Store rules for music-streaming services, arguing regulators lacked credible evidence that apps or users were harmed.

telegram · zaihuapd · Dec 9, 15:21

**「Background」** The European Commission fined Apple €1.84 billion in March 2024 over its App Store rules for music-streaming services, a case that began with a complaint and is now on appeal at the EU General Court, the bloc’s second-highest court.

<details><summary>References</summary>
<ul>
<li>Apple hit with $2 billion EU antitrust fine in Spotify case | Reuters</li>
<li>Apple EU Fine Appeal Heard at General Court in Spotify Case</li>

</ul>
</details>

**Tags**: `#Apple`, `#EU antitrust`, `#App Store`, `#music streaming`, `#regulatory appeal`

---

## Twitter News

<a id="item-twitter-news-1"></a>
### [Anthropic Reports Evidence That Pretraining Data Can Contribute to Misalignment](https://x.com/AnthropicAI/status/2130790798488994004) ⭐️ 8.0/10

Anthropic announced a new post on its Alignment Science blog, stating that the post presents &quot;several lines of evidence that pretraining data can contribute to model misalignment.&quot; Alongside that finding, the organization issued a direct recommendation to AI developers: filter high-risk data out of pretraining corpora.

The announcement was made through Anthropic&\#x27;s official X account on December 9, 2026, and functions primarily as a pointer to the underlying blog post rather than a technical exposition in its own right. The tweet does not name the specific datasets, model sizes, experimental methods, or effect sizes behind the claim, nor does it define what qualifies as &quot;high-risk&quot; data or how such filtering should be implemented.

Background: Anthropic&\#x27;s Alignment Science blog is the company&\#x27;s channel for publishing its alignment research, and the post fits a broader industry focus on data provenance and curation as safety levers — the idea that what goes into pretraining, not only post-training safeguards or deployment controls, shapes how models behave. The recommendation to filter pretraining data is notable because it pushes safety intervention earlier into the development pipeline, at a stage where data decisions are typically made for capability or cost reasons. The strength and generality of the reported evidence cannot be assessed from the announcement alone; readers should consult the full blog post for methodology, scope, and any stated limitations.

twitter · Anthropic · Dec 9, 22:24

**「Background」** Anthropic&\#x27;s post is a short pointer to a new Alignment Science blog post rather than a full technical account. In the tweet, Anthropic says the post presents &\#x27;several lines of evidence&\#x27; that pretraining data can contribute to model misalignment and recommends that AI developers filter high-risk data out of pretraining. The linked post is titled &\#x27;Pretraining Data Can Play a Large Role in Misalignment,&\#x27; according to a supporting result, which also says Anthropic described the findings as a major factor in creating a dedicated pretraining alignment team and adding pretraining-data filtering to recent models \[tool-2-1\]. This follows an earlier Anthropic alignment post from August 2025 on pretraining data filtering, which described using a classifier to remove potentially harmful information and pretraining models from scratch on the filtered dataset \[tool-2-2\]. No community comments were available in the supplied item.

<details><summary>References</summary>
<ul>
<li><a href="https://alignment.anthropic.com/2026/pretraining-misalignment/">Pretraining Data Can Play a Large Role in Misalignment</a></li>
<li><a href="https://alignment.anthropic.com/2025/pretraining-data-filtering/">Enhancing Model Safety through Pretraining Data Filtering</a></li>

</ul>
</details>

**Tags**: `#AI alignment`, `#pretraining data`, `#AI safety`, `#Anthropic`, `#research announcement`

---

<a id="item-twitter-news-2"></a>
### [OpenAI Publishes Per-Query Energy and Water Report for ChatGPT and Codex](https://x.com/OpenAI/status/2130769873542205743) ⭐️ 8.0/10

OpenAI said it has received many questions about how much power and water ChatGPT uses to answer queries. In response, the company said it studied the issue and published a full technical report covering the energy, water, and greenhouse gas emissions associated with answering a typical ChatGPT or Codex query. The post links to the report but does not include the report’s findings or figures.

twitter · OpenAI · Dec 9, 21:01

**「Background」** OpenAI’s post is a short announcement: it says the company received many questions about how much power and water ChatGPT uses, studied the issue, and published a full technical report on the energy, water, and greenhouse gas emissions associated with answering a typical ChatGPT or Codex query. The post itself does not include the report’s figures; it links to the underlying disclosure.

The linked OpenAI research page describes new estimates of the energy, water, and emissions used to answer ChatGPT and Codex queries and says it sets out the findings, methodology, and limits \(tool-2-1\). That methodology matters because per-query figures depend on how a “typical” query is defined and whether the metric is a median or an average. A secondary report on the disclosure said OpenAI estimated a median ChatGPT or Codex query at 0.33 Wh in July 2026, while the average was 2.9 Wh \(tool-2-3\); those numbers are external reporting, not stated in the X post, and should be treated with the report’s caveats.

The announcement comes amid broader scrutiny of AI data-center resource use. A local report on a Google data center in Lincoln, Nebraska, described roughly 13 million gallons of water use for the facility and noted another data center using more than 500 million gallons \(tool-1-1\). A separate analysis projected that 87% of Anthropic’s power would come from natural gas and 11% from coal in 2028 \(tool-1-2\). These examples are not OpenAI data, but they illustrate the context in which per-query disclosures are being read.

No community comments were available for this item.

<details><summary>References</summary>
<ul>
<li><a href="https://www.1011now.com/2026/09/30/more-questions-than-answers-about-lincolns-google-data-center-water-electricity-usage/">2026-10-05 — Improper redaction exposes Google data center water and power use</a></li>
<li><a href="https://betterdatacenterproject.com/2026/11/16/how-ai-is-powered-a-breakdown-of-byop-and-grid-power/">2026-11-23 — Analysis projects Anthropic 2028 power mix: 87% gas, 11% coal</a></li>
<li><a href="https://openai.com/index/how-much-water-and-electricity-does-ai-use/">How much water and electricity does AI use? | OpenAI</a></li>
<li><a href="https://trashexpert.ru/news/software-news/openai-chatgpt-codex-query-energy-july-2026">OpenAI : медианный запрос ChatGPT или Codex потребляет 0,33...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI sustainability`, `#energy usage`, `#water usage`, `#emissions`, `#technical report`

---

<a id="item-twitter-news-3"></a>
### [Google AI Ultra Quota Opens to 7 Third-Party Coding Tools in a 30-Day Gemini 4 Pilot](https://x.com/dotey/status/2130804882898837781) ⭐️ 7.5/10

\#\# What Google announced

According to 宝玉 \(@dotey\), Google has started a 30-day pilot that lets individual Google AI Ultra subscribers use their subscription quota to call Gemini 4 inside seven third-party coding tools — \*\*Amp, fx \(by Vercel\), Hermes Agent, omp, OpenClaw, OpenCode, and Pi\*\* — without entering an API key. Google reportedly charges nothing extra, and the source says the pilot runs until \*\*January 9, 2027\*\* \(the item is dated December 9, 2026\).

Setup: in the tool&\#x27;s model settings, select &quot;Google AI Ultra plan,&quot; which redirects to a Google authorization page in the browser. The user picks the account holding the Ultra subscription, clicks &quot;Connect,&quot; and returns to the tool to choose a model.

\#\# Who is eligible

\- Only \*\*individual Ultra subscribers\*\* on a personal \*\*@gmail.com\*\* account.
\- On family plans, only the paying administrator qualifies; shared family members do not.
\- \*\*Google AI Pro, Plus, Workspace, Education, and Ultra for Business accounts are excluded.\*\*
\- Two further conditions: the account must pass \*\*18+ age verification\*\*, and the user must be in a country/region where both Ultra and the Gemini API are supported. Per the source, mainland China and Hong Kong are not on Google&\#x27;s published supported-region list.

Ultra currently comes in two tiers — \*\*Ultra 5x at $99.99/month and Ultra 20x at $199.99/month\*\* \(pricing attributed to 9to5Google\). The source contrasts this with OpenAI&\#x27;s &quot;sign in with ChatGPT,&quot; which works with subscription quota in third-party tools starting from the $20 Plus tier — a much lower bar than Google&\#x27;s.

\#\# Quota and what happens when it runs out

Google did not disclose the actual number. It only describes a \*\*separate monthly quota\*\*, distinct from what the user has in Antigravity, the Gemini app, and AI Studio — so exhausting it in a third-party tool does not affect coding in Antigravity. A usage meter for checking remaining quota is described as &quot;coming soon.&quot;

Seven tools and four models share that one quota; larger models consume it faster, and switching models does not reset it. Google&\#x27;s advice is to use Hydrogen or Flash-Lite for everyday work and start new sessions when switching tasks. Heavy tool-calling can also trigger short per-minute rate limits that clear automatically after 15–60 seconds. Google&\#x27;s plan comparison page labels Ultra 20x&\#x27;s allotment as the &quot;highest,&quot; implying more than 5x, but gives no figure.

After the quota is exhausted there are two paths: enter your own Gemini API key in the tool and pay per use, or first claim the monthly API credit included with Ultra in AI Studio — \*\*$40/month for Ultra 5x and $100/month for Ultra 20x\*\* — which requires linking a Google Cloud billing account.

The source notes OpenAI&\#x27;s approach differs: third-party tools draw on the same quota used for Codex, so heavy use eats into your own Codex allowance. Google&\#x27;s approach provides a separate bucket, at the cost of not knowing how large it is.

\#\# Models available, features not available

Four models are selectable:

\- \*\*Gemini 4 Carbon\*\* — the strongest, for long tasks and hard-to-diagnose bugs
\- \*\*Gemini 4 Neon\*\* — the mid-tier workhorse
\- \*\*Gemini 4 Hydrogen\*\* — fast, for day-to-day interaction
\- \*\*Gemini 3.5 Flash-Lite\*\* — lowest latency, for quick lookups and small background tasks

Not supported: Google Search grounding, server-side deep research, file search, image generation, and speech synthesis. Tools invoking these will error out; using them requires switching to an API key.

\#\# Account-risk considerations

Using the official path is explicitly supported by Google. The source suggests a simple check: the authorization page should display the name and icon of the tool you are using \(e.g., OpenCode or Hermes Agent\). If it shows Antigravity instead, the user is on an unsupported path.

Two practices remain violations:

\1. Using an Ultra subscription in tools not on the list, or via unofficial plugins or proxies — the stated consequence is &quot;permanent loss of this feature.&quot;
\2. Reusing Antigravity login credentials to call models from other software, even if that software is one of the seven — this violates Antigravity&\#x27;s terms of service and can lead to suspension of Antigravity access.

The source ties this to earlier incidents: in February, Google banned accounts — many of them Ultra subscribers — for using Antigravity logins to call Gemini through tools such as OpenClaw; in late November, developer Noah&\#x27;s Google account was suspended and later restored, raising fears about Gmail access. On November 30, Google revised the Antigravity terms to state that violations suspend only Antigravity, that appeals are possible, and that the &quot;entire Google account is not affected.&quot; The source frames the pilot as opening a legitimate front door for tools like OpenClaw and OpenCode.

By contrast, Anthropic reportedly still prohibits third-party software from offering Claude account login or relaying requests on behalf of Pro, Max, or Ultra subscribers; using Claude in third-party tools requires the API.

\#\# Authorization scope and data-handling terms

Authorization grants the tool \*\*inference-only\*\* permission — sending model requests on the user&\#x27;s behalf — plus basic profile data \(name, email, avatar\). It does not reach Gmail, Drive, Google Chat, Gemini app chat history, Cloud billing, or API keys.

The data terms deserve attention. Requests made through Ultra in third-party tools are handled under the \*\*Gemini API free-tier terms\*\*; Google&\#x27;s wording, per the source, is that prompts, code context, tool calls, and responses &quot;may be recorded and used to improve and develop Google&\#x27;s products and models,&quot; and the free-tier terms note that human reviewers may read them. Google itself recommends switching to a paid API key for company code and commercial projects, since paid-tier prompts and responses are not used for product improvement.

Two practical details: authorization must be re-established \*\*every 7 days\*\*, and when running on a remote server or container, the authorization flow must be completed on that machine — copying credential files over does not work.

\#\# Caveats

This is only a \*\*30-day pilot\*\*, and Google says the supported tools, models, quotas, and eligible plans may all change. Whether it is extended or expanded to more tools will depend on feedback from this month. The source links Google&\#x27;s official blog post and a user guide.

twitter · 宝玉 · Dec 9, 23:20

**「Background」** Google AI Ultra is the high-end consumer subscription at the center of this change. Google’s announcement says the pilot lets personal Ultra subscribers access Gemini 4 models inside eligible third-party coding tools and agents, beginning with Amp, fx from Vercel, Hermes Agent, omp, OpenClaw, OpenCode and Pi, through January 9, 2027; participants receive a separate monthly allowance \[tool-2-1\]. AI Studio’s documentation describes the same benefit as an added monthly bonus quota for eligible coding tools \[tool-2-3\], and 9to5Google reported the pilot as Google letting Ultra users access Gemini 4 in other coding agents \[tool-2-2\]. The post adds the operational details: no extra charge during the pilot, no API key required, and a browser authorization flow started from each tool’s model settings.

The eligibility and quota rules are unusually narrow. According to the post, only personal Ultra accounts with @gmail.com addresses qualify; family-plan members other than the paying administrator, Google AI Pro and Plus subscribers, Workspace, education and Ultra for Business accounts are excluded. Users must pass 18+ age verification and be in a country or region where both Ultra and the Gemini API are supported; mainland China and Hong Kong are not on Google’s published list. The monthly allowance is separate from quotas in Antigravity, the Gemini app and AI Studio, but its exact size is undisclosed and it is shared across seven tools and four models. After it runs out, users can switch to their own Gemini API key or claim Ultra’s monthly AI Studio API credit — $40 for Ultra 5x and $100 for Ultra 20x, the post says, citing 9to5Google for the tier prices. Search grounding, server-side deep research, file search, image generation and speech synthesis are not available through this path.

The backdrop is a year of tension over how third-party agents may use Google subscriptions. The post recounts that Google suspended accounts in February for using Antigravity login credentials through tools such as OpenClaw, including some Ultra users, and that a developer’s account was banned and later restored in late November. Google changed the Antigravity terms on November 30 to say violations would affect Antigravity access rather than the entire Google account. The new pilot creates an official path for OpenClaw, OpenCode and the other listed tools, while the post says using Antigravity credentials elsewhere — even in one of the seven tools — remains a terms violation. It also contrasts Google’s approach with Anthropic’s, which the post says still bars third-party tools from offering Claude account login or forwarding Pro, Max and Ultra subscription credentials.

No community comments were available in the supplied material, so there is no community reaction to summarize. The available discussion is the author’s own analysis plus the linked Google documentation.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/">Use your Google AI Ultra plan in eligible coding agents</a></li>
<li><a href="https://9to5google.com/2026/12/09/google-ai-ultra-gemini-agents/">Google letting AI Ultra users access Gemini 4 in other coding ...</a></li>
<li><a href="https://aistudio.google.com/docs/google-ai-plan-in-other-apps">Use your Google AI Ultra plan in eligible coding agents ...</a></li>

</ul>
</details>

**Tags**: `#Google AI Ultra`, `#Gemini 4`, `#developer tools`, `#AI subscriptions`, `#pilot`

---

<a id="item-twitter-news-4"></a>
### [FT Profile: Greg Brockman as OpenAI&\#x27;s Leader-in-Waiting](https://x.com/dotey/status/2130801291383144713) ⭐️ 7.0/10

A post by 宝玉 summarizes a Financial Times profile of OpenAI president Greg Brockman, published December 7 under the title &quot;OpenAI&\#x27;s leader-in-waiting.&quot; The post separates what is well documented from what is speculation.

What is documented: According to FT, Brockman now oversees compute infrastructure, engineering, product, design, revenue, and marketing, covering more than half of OpenAI&\#x27;s departments. Before 2024 he had almost no direct reports. In July he took over the portfolio of Fidji Simo, who stepped down for health reasons \(reported at the time by CNBC\). CFO Sarah Friar and strategy chief Jason Kwon still report directly to CEO Sam Altman. On December 3, Brockman sent an internal memo saying the company&\#x27;s top metric is now revenue, with time-adjusted revenue replacing weekly active users \(per Bloomberg\). The post argues that this shift matters more to ChatGPT and API users than the CEO question, because product-versus-compute trade-offs and monetization decisions now largely sit with Brockman.

What is speculation: The succession framing is FT&\#x27;s own judgment, supported by several anonymous investors. One prominent venture capitalist is quoted saying &quot;Sam isn&\#x27;t trusted... to rebuild trust, the company needs a new face,&quot; and an investor described as close to OpenAI leadership said the company needs &quot;founder energy.&quot; No board member has publicly backed a change, and Altman has not said he intends to leave. The post criticizes Futurism&\#x27;s aggregation for headlining the story as OpenAI &quot;reportedly looking for an Altman replacement,&quot; calling that an overstatement.

FT also revisits Brockman&\#x27;s abrupt sabbatical from August to November 2024. According to the post&\#x27;s account of FT \(via Futurism\), then-HR head Julia Villagra drove the leave, and FT&\#x27;s sources characterized it as a &quot;coup&quot; by an internal rival seizing on Brockman&\#x27;s weakened position. Villagra left OpenAI in August 2025. FT also presents an alternative read: Altman sells the vision \(&quot;AI is the new electricity,&quot; abundance, curing cancer, robots\) while Brockman executes, with sources saying sales teams struggled to explain what they were actually selling. Per Dealroom&\#x27;s summary of the FT piece, the article also notes departures including COO Brad Lightcap and CRO Denise Dresser \(about eight months in the role\), and a former employee says Brockman &quot;always wanted more control.&quot;

OpenAI pushed back, telling FT it rejects the portrayal of Brockman as arrogant and of purging executives to install loyalists; it said Altman still leads research and is deeply involved in key decisions. OpenAI cited annualized revenue growth of over 70% in Q3 and a doubling of enterprise annualized revenue. Asked at Fortune Brainstorm AI on December 8 whether OpenAI might have a different CEO by the time it goes public, Brockman did not answer directly, saying he and Altman have spoken six times a day for two minutes each since founding, &quot;and it&\#x27;s still like that,&quot; with &quot;very complementary&quot; styles.

The timing context: Anthropic listed on November 19, raising $81.3 billion in what the post describes as the largest IPO ever; OpenAI confidentially filed in June, and Brockman said December 8 that 2027 is &quot;most likely&quot; for its listing. FT reported OpenAI&\#x27;s operating loss last quarter was roughly 25 times Anthropic&\#x27;s and that its latest funding round fell short. The Wall Street Journal reported December 3 that OpenAI&\#x27;s annualized revenue was about $50 billion at the end of November, flat versus two months earlier and nearly 20% below internal expectations; The Information reported the company is projected to burn $45 billion in cash this year, against a February plan of $25 billion. Altman said on the Big Technology podcast in December 2025: &quot;How excited am I about being a public company CEO? 0%.&quot; The post notes that Futurism dated this to &quot;June,&quot; when Fortune had in fact republished the older quote this June.

The post closes with links to the FT original and Futurism&\#x27;s aggregation. Neither OpenAI nor its board has announced any CEO transition.

twitter · 宝玉 · Dec 9, 23:06

**「Background」** The post summarizes a Financial Times profile of OpenAI president Greg Brockman, framed by the FT as “OpenAI’s leader-in-waiting.” The key distinction is between Brockman’s expanded operational role, which the post treats as well supported, and the succession framing, which it attributes to the FT and anonymous investors rather than to any announced CEO change. According to the post, Brockman now oversees compute infrastructure, engineering, product, design, revenue, and marketing—more than half of OpenAI’s departments—after previously having few direct reports. It says he took over product and commercial responsibilities after Fidji Simo stepped down for health reasons in July, while CFO Sarah Friar and strategy chief Jason Kwon still report to CEO Sam Altman.

The post also links Brockman’s rise to a shift in priorities: a Dec. 3 internal note reportedly made revenue the company’s top metric, replacing weekly active users. It notes that OpenAI disputed the FT’s characterization of Brockman as self-aggrandizing and as purging executives, saying Altman remains in charge of research and deeply involved in key decisions. The succession talk is presented as speculation: no board member publicly backed a change, Altman did not say he was leaving, and Brockman declined to answer directly when asked whether OpenAI would have a different CEO by its IPO. The post adds IPO and financial context—Anthropic’s listing, OpenAI’s reported losses and cash burn, and Altman’s stated lack of interest in being a public-company CEO—while cautioning that a Futurism headline overstated the FT report. No community comments were available.

**Tags**: `#OpenAI`, `#Greg Brockman`, `#Sam Altman`, `#AI industry`, `#leadership`, `#Financial Times`

---

<a id="item-twitter-news-5"></a>
### [Thread Details Purported Nvidia 8-K on Kress Acting-CEO Pay and Huang&\#x27;s $1 Salary](https://x.com/dotey/status/2130798489487774137) ⭐️ 7.0/10

A thread by @dotey summarizes what it describes as a Nvidia 8-K filed after the U.S. market close on December 9, 2026, concerning executive compensation approved by the board&\#x27;s compensation committee on December 7. According to the thread, CFO Colette Kress received a $250,000 cash stipend and a stock award with a $20 million target value for serving 11 days as acting CEO in November, plus a separate $15 million retention stock award. The post says the same $15 million retention award went to three other executives: Chief Commercial Officer Nicholas Parker, Executive Vice President of Operations Debora Shoquist, and General Counsel Tim Teter. It explains that the $20 million and $15 million figures are target values for RSUs granted December 8, vesting quarterly over two years in eight tranches and contingent on continued employment, so only the $250,000 cash is immediate.

The thread says the 8-K cites Kress&\#x27;s &quot;significant additional responsibilities&quot; as acting CEO. It states that on the evening of November 11 the board accepted Jensen Huang&\#x27;s resignation, which the filing reportedly attributed to violations of the company&\#x27;s code of conduct and conflict-of-interest policy; Kress became acting CEO while remaining CFO, and Harvey Jones became chairman. On November 22, the board reinstated Huang and Kress returned to CFO, according to the post. The thread ties the period to turmoil at Nvidia: shares fell from $173.73 at the November 11 close to $125.53 on November 20, Congress sought inquiries, and Treasury Secretary Bessent publicly said the company should look outside for a CEO.

The post also describes Huang&\#x27;s side of the filing: he forfeited all unvested stock when he resigned, valued at about $189 million based on the November 11 close and assuming maximum performance targets; after returning, his salary was reduced to $1 after benefit deductions through the end of fiscal 2028 \(around late January 2028\), with no cash bonus and no annual stock grant in March 2027. The thread says already vested shares were unaffected. For comparison, it cites Nvidia&\#x27;s May proxy statement as showing Kress&\#x27;s prior full fiscal year \(FY2026, ended January 2026\) total compensation of about $14.34 million, including roughly $900,000 in salary. It calculates that the $20 million acting-CEO stock award alone exceeds that year&\#x27;s pay, that the three awards total $35.25 million, about 2.5 times her prior-year compensation and close to Huang&\#x27;s $35.5 million target pay for FY2026, and that the acting-CEO portion equates to about $1.84 million per day over 11 days.

The thread links to what it describes as the 8-K, but the item is a secondhand summary and the underlying filing was not independently reviewed here. The extraordinary claims about Huang&\#x27;s resignation and reinstatement, the board&\#x27;s stated reasons, and Bessent&\#x27;s comment are presented without linked sourcing in the item and should be treated as unverified from the post alone. No community comments were available.

twitter · 宝玉 · Dec 9, 22:55

**「Background」** The item is a thread by 宝玉 summarizing a purported Nvidia 8-K filed after the U.S. market close on Dec. 9, 2026. According to the thread, Nvidia’s compensation committee approved a $250,000 cash stipend and RSUs with a $20 million target value for CFO Colette Kress after she served 11 days as interim CEO in November 2026. It also describes a separate $15 million retention RSU award for Kress and three other executives, and says CEO Jensen Huang would work for a $1 salary through fiscal 2028, forgo a cash bonus and new equity awards, and had forfeited about $189 million in unvested stock when he resigned. The post includes a link to the filing, but it is a secondhand summary rather than original reporting; the broader sequence of Huang’s resignation and return is not independently established by the post alone.

What led to the interim role: Nvidia announced on Nov. 12, 2026, that Kress, its executive vice president and CFO, would serve as interim CEO until a permanent successor was named, and that the board had begun a search including internal and external candidates \(tool-1-2\). Observer reported on Nov. 13 that Kress was running the company while Harvey Jones chaired the board \(tool-1-3\). The thread states that the board accepted Huang’s resignation on the evening of Nov. 11, appointed Kress as interim CEO, and reinstated Huang on Nov. 22; it attributes the resignation to violations of the company’s code of conduct and conflicts policy. Those details come from the thread’s account of the filing. A Nov. 23 Yahoo Finance article described Huang’s return as an unlikely comeback \(tool-2-2\). The thread also says the 11-day period coincided with a sharp stock drop, a congressional inquiry and a public comment by Treasury Secretary Bessent that Nvidia should look outside the company for a CEO; those are source claims that the supplied tool results do not fully verify.

On the forfeiture and salary: Fortune, citing Nvidia’s 10-Q, reported that Huang forfeited all unvested equity awards valued at approximately $189 million based on the Nov. 11, 2026 closing price, assuming maximum performance \(tool-2-1\). Arab News reported that Huang agreed to a $1 salary \(tool-2-3\). The thread adds that the $1 salary runs through fiscal 2028, with no cash bonus and no March 2027 equity grant.

How the pay works: RSUs are restricted stock units. The target value is converted into a share count at grant, then vests in eight quarterly tranches over two years, contingent on continued service. A StockTitan summary of the 8-K confirms the $250,000 stipend and $20 million target-value RSUs, effective Dec. 8, 2026, with quarterly vesting over two years subject to continuous service \(tool-1-1\). That means only the $250,000 cash is immediate; the $35 million in target RSU value is deferred and its final value depends on Nvidia’s share price at each vesting date. The thread says the $15 million retention award went to Kress, Chief Business Officer Nicholas Parker, operations executive vice president Debora Shoquist and general counsel Tim Teter, with the filing citing leadership continuity.

Community discussion: No community comments were supplied with the item, so there is no observable reader reaction or debate to summarize. The thread itself is framed as an explanatory breakdown of the filing rather than as new reporting.

<details><summary>References</summary>
<ul>
<li><a href="https://www.stocktitan.net/sec-filings/NVDA/8-k-nvidia-corp-reports-material-event-56b8bd189334.html">NVIDIA cuts Huang’s base pay to $1 after benefit deductions</a></li>
<li><a href="https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-CEO-Transition/">NVIDIA Corporation - NVIDIA Announces CEO Transition</a></li>
<li><a href="https://observer.com/2026/11/colette-kress-nvidia-interim-ceo-jensen-huang-earnings/">Colette Kress Runs Nvidia While Its Board Chooses a CEO ...</a></li>
<li><a href="https://fortune.com/2026/12/09/nvidia-10-q-filing-jensen-huang-investigation/">‘Lack of candor’ cost Jensen Huang $189 million. Nvidia’s ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/jensen-huangs-return-nvidia-caps-211556476.html?fr=sycsrp_catchall">Nvidia CEO Jensen Huang pulls off an unlikely comeback in ...</a></li>
<li><a href="https://www.arabnews.com/world/nvidia-boss-jensen-huang-agrees-to-1-salary-forfeits-189-million-in-stock-3015879">Nvidia boss Jensen Huang agrees to $1 salary ... - Arab News</a></li>

</ul>
</details>

**Tags**: `#nvidia`, `#executive-compensation`, `#sec-filing`, `#corporate-governance`, `#ai-hardware`, `#rsu`

---

<a id="item-twitter-news-6"></a>
### [Bill Gurley critiques the AI &quot;race&quot; narrative with a kindergarten test](https://x.com/bgurley/status/2130809732801642509) ⭐️ 6.0/10

In a post on X dated December 9, 2026, Bill Gurley argues that framing AI as a &quot;race&quot; in which a single country &quot;wins&quot; is a &quot;wild &amp; dangerous fantastical extrapolation.&quot; He says the framing assumes a zero-sum, finite game, whereas technology evolution and diplomatic strategy are neither. Gurley questions the mechanisms behind such conclusions—whether AI would take over government, run the military, prompt invasions, or somehow &quot;hypnotize&quot; people into building democracies—and calls the steps required to reach them far-fetched and even apocalyptic.

As a practical test, Gurley proposes letting one of the model companies run a small kindergarten in the real world, with real people and systems, making 100% of the decisions: checking in children, handling disputes, feeding them, and so on. If a model can nail that, he says, its ability to manage larger human systems can be considered. He notes that the world is complex in ways math and coding are not and cites Steven Pinker&\#x27;s phrase about requiring &quot;a gantlet of improbabilities&quot; to extrapolate doomer prophecies. Gurley concludes that such conjecture could provoke a near-term military conflict, which he says should worry people far more. No community comments were available.

twitter · Bill Gurley · Dec 9, 23:40

**「Background」** Bill Gurley’s post pushes back on framing AI development as a zero-sum “race” that a single country can “win.” He calls that a “wild &amp; dangerous fantastical extrapolation” and argues that technology evolution and diplomatic strategy are neither zero-sum nor finite. Rather than debating model benchmarks, he proposes a concrete governance test: let a model company run a small kindergarten—making 100% of the decisions, checking in children, resolving disputes, and feeding them—before trusting AI with larger human systems. He also warns that doom-laden conjecture can itself provoke near-term military conflict.

Gurley anchors the skepticism in a phrase from Steven Pinker, “a gantlet of improbabilities,” used to describe the chain of assumptions needed to extrapolate doomer prophecies. External context: Pinker’s Quillette essay on AI alignment and doomerism discusses near-term hazards such as bio-risks, cyberattacks, and unsupervised agents while dismissing extinction prophecies, and it engages forecasts by Scott Alexander about human extinction probabilities \(tool-1-1, tool-1-3\). The “gantlet of improbabilities” phrase also appears in earlier Pinker writing about nuclear terrorism \(tool-1-2\), though Gurley applies it here to AI doom extrapolations.

Community discussion: no community comments were available in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/mirtunjaya-goswami-9357a8210_steven-pinkers-latest-quillette-essay-activity-7531688076553818112-yTFf">Steven Pinker’s latest Quillette essay, &quot;Will We All Go ...</a></li>
<li><a href="https://daughternumberthree.blogspot.com/2011_11_01_archive.html">Daughter Number Three: 11/01/2011 - 12/01/2011</a></li>
<li><a href="https://quillette.com/2026/11/23/will-we-all-go-together-when-we-go-ai-alignment-scott-alexander-doomerism/">Will We All Go Together When We Go? - quillette.com</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#AI safety`, `#AI race`, `#technology criticism`, `#commentary`

---