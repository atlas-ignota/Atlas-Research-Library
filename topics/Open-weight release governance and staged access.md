---
type: topic
title: "Open-weight release governance and staged access"
areas: ["AI infrastructure security","AI policy and governance"]
updated: 2026-10-17
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Open-weight release governance and staged access

**Scope.** Whether, when, to whom and in what form a developer should let model weights out, and whether release tests, staged access, licences, download gates, controlled hosting or later withdrawal create an enforceable window for defensive preparation. Also covers who makes the release decision and on what trigger. Neighbouring topics:
- What a weight holder can do once it has the weights (safeguard removal, tamper resistance, measured capability) is in [[Open-weight safeguards and misuse capability]].
- Know-your-customer rules and safeguards at compute providers are in [[Cloud-provider safeguards and enforcement coverage]].
- Developers' internal decision authority is in [[Frontier developer decision powers and external constraints]].
- The wider policy agenda is in [[Frontier AI policy priorities and strategy]].

**Read this first.** Most of the evidence is conceptual analysis, government policy and developer self-description. The observed events are few:
- one nine-month staged release (GPT-2, 2019);
- one hosted-first period that government testers used (Kimi K3, 2026);
- a handful of post-release withdrawals and leaks, documented by endpoint checks rather than continuous monitoring.

No source measures what defenders actually did during a release window, or estimates causally how much a delay reduced harm.

## Overview

- **Release is a one-way door. The only point where a release decision can be enforced is before the weights leave controlled hosting.** NTIA says developers "cannot rescind access to the weights" and that a released capability "may be impossible to wholly remove" (NTIA full text, printed pp.8, 43). AISI says monitoring, withdrawal and access control are "lost permanently" on release (AISI lag full text). Every observed withdrawal in the library left copies behind:
  - GPT-4chan was blocked on Hugging Face in June 2022, and an archive copy still answered a request 1,584 days later ([GPT-4chan f1–f4](../sources/AI%20infrastructure%20security/2026-10-15/GPT-4chan%20Conditions%20for%20Availability%20-%20Hugging%20Face%20June%202022.md)).
  - WizardLM-2 was withdrawn the day after release, and mirrors were listed the next day ([WizardLM-2 f2](../sources/AI%20infrastructure%20security/2026-10-15/WizardLM-2%20Release%20and%20Toxicity-Testing%20Withdrawal%20-%20April%202024.md), [Issue 254 f1](../sources/AI%20infrastructure%20security/2026-10-15/Mirrors%20of%20deleted%20WizardLM%20models%20-%20Issue%20254.md)).
  - LLaMA was on BitTorrent "within days of the announcement" ([Senate letter f2](../sources/AI%20infrastructure%20security/2026-10-13/Senate%20Letter%20on%20the%20LLaMA%20Leak%20-%20June%202023.md)).

  *Well established as a design fact. The withdrawal cases are endpoint observations, not survival measurements.*
- **The defensive window that exists comes from open models lagging the closed frontier, not from any developer's staging.** AISI measured the best open model 4 to 7 months behind closed models on cyber in July 2026. The gap was 6 to 10 months through most of 2025. AISI calls the gap "a preparation time" for defenders ([AISI lag f1, v1, full text](../sources/AI%20infrastructure%20security/2026-10-14/Leading%20Open-Weight%20Models%20on%20Cyber%20-%20AISI%20July%202026.md)). NTIA had asked government to monitor this "policymaking runway" (NTIA full text, printed p.43). Six days after AISI's report, Kimi K3 had already passed AISI's previous open-weight leader ([Kimi K3 v1](../sources/AI%20infrastructure%20security/2026-10-13/Kimi%20K3%20Cyber%20Capabilities%20-%20AISI%20and%20CAISI%20July%202026.md)). *One independent evaluator and one domain. AISI says the result "is not predictive" of future gaps.*
- **The reviewed staging cases do not measure defensive uptake during the window.** [GPT-2 f1](../sources/AI%20infrastructure%20security/2026-10-13/GPT-2%201.5B%20release%20-%20Staged-release%20evidence.md)
  - GPT-2's nine months of staging ended with "no strong evidence of misuse", but monitoring coverage was unknown ([GPT-2 f1](../sources/AI%20infrastructure%20security/2026-10-13/GPT-2%201.5B%20release%20-%20Staged-release%20evidence.md)). Shevlane classes it as "selective disclosure", not structured access (Structured access full text, p.13).
  - Kimi K3 was hosted on July 16, 2026 and slated for open weights by July 27. AISI/CAISI fit only a "selective set" of tests into that gap, and the report records no resulting change ([Kimi K3 ^f20261015c2a, ^f20261015c2b](../sources/AI%20infrastructure%20security/2026-10-13/Kimi%20K3%20Cyber%20Capabilities%20-%20AISI%20and%20CAISI%20July%202026.md)).
  - Thinking Machines advocates staged access but calls its own process "not a complete release standard" ([Safe Path f2, v1](../sources/AI%20infrastructure%20security/2026-10-14/A%20Safe%20Path%20to%20Open%20Weights.md)).

  *Three cases, all reported by developers or testers. None measures what defenders did during the window.*
- **Licences and download gates document conditions, while withdrawal cases leave copies.** [GPT-4chan f1–f4](../sources/AI%20infrastructure%20security/2026-10-15/GPT-4chan%20Conditions%20for%20Availability%20-%20Hugging%20Face%20June%202022.md)
  - Solaiman: "Licenses are difficult to enforce" ([Gradient f1](../sources/AI%20infrastructure%20security/2026-10-13/The%20Gradient%20of%20Generative%20AI%20Release.md)).
  - Hugging Face staff could find no gate or licence that ensured research-only use of GPT-4chan, and blocked it outright ([GPT-4chan v1](../sources/AI%20infrastructure%20security/2026-10-15/GPT-4chan%20Conditions%20for%20Availability%20-%20Hugging%20Face%20June%202022.md)). Gorwa and Veale draw the same conclusion across platforms ([Gorwa & Veale v1](../sources/AI%20infrastructure%20security/2026-10-15/Moderating%20model%20marketplaces%20-%20Gorwa%20and%20Veale%202024.md)).
  - A hub gate means accepting conditions or awaiting maintainer approval ([HF Content Policy f1](../sources/AI%20infrastructure%20security/2026-10-15/Hugging%20Face%20Content%20Policy%20-%20Model%20removal%20and%20gating.md)). After Hugging Face disabled an "offensive-cyber" abliterated GLM-5.3, it came back behind a contact-information gate ([Penclaw f1–f3](../sources/AI%20infrastructure%20security/2026-10-15/Penclaw%20GLM-5.3%20Removal%20and%20Relisting%20-%20September%202026.md)).

  *Consistent conceptual and case evidence. There is no measured licence-compliance rate.*
- **Published release frameworks use different conditions and statuses.** [Meta f5–f7](../sources/AI%20security%20and%20control/2026-10-13/Advanced%20AI%20Scaling%20Framework%20-%20Meta%20Version%202.md)
  - NTIA's thresholds are illustrative, and it offers no number ([NTIA f3](../sources/AI%20infrastructure%20security/2026-10-13/NTIA%20Open%20Model%20Weights%20Report%20-%202024.md)).
  - Meta's v2.1 framework allows high-capability open release if residual risk is "moderate or lower" against continued-training adversaries. It is self-administered, and its 40% adversarial bar is illustrative ([Meta f5–f7](../sources/AI%20security%20and%20control/2026-10-13/Advanced%20AI%20Scaling%20Framework%20-%20Meta%20Version%202.md)).
  - Anthropic proposes mandatory testing but gives no trigger ([Anthropic v1](../sources/AI%20infrastructure%20security/2026-10-13/Our%20position%20on%20open-weights%20models%20-%20Anthropic.md)).
  - The only formal model of the question finds that whether withholding helps turns on unmeasured rates: how fast attackers find substitutes and how fast defenders adopt ([Commey f1, v1](../sources/AI%20infrastructure%20security/2026-10-13/Who%20Does%20Withholding%20Delay%20-%20Open-Weight%20Release%20Welfare%20Model.md)).

## Facts

### Release cannot be undone, and withdrawal does not recall copies

- **The design facts.**
  - NTIA (July 2024): developers who release weights "cannot rescind access to the weights or perform moderation on model usage", and downloaded copies can be re-shared even if a hub removes the original. Mixtral 8x7B was itself first distributed by BitTorrent (NTIA full text, printed p.8 / PDF p.10).
  - NTIA: "Once a capability appears in an open-weight model, it may be impossible to wholly remove that capability from the open-weight foundation model ecosystem". Restrictions are therefore "most effective only before" release (printed p.43 / PDF p.45, same file).
  - AISI (July 2026): on release, detection, safeguard iteration, access control and withdrawal "are lost permanently". For dangerous-capability models this creates "a persistent and irreversible risk of misuse" (AISI lag full text).
  - Shevlane (2022): with distributed software the developer has no way to "directly monitor and police" use ([Structured access f1](../sources/AI%20infrastructure%20security/2026-10-13/Structured%20access%20-%20Safe%20AI%20deployment.md)).

  *Government and academic consensus. No source in the library disputes it.*
- **LLaMA, 2023.**
  - The senators' letter repeats press reports that the full model was on BitTorrent "within days of the announcement" ([Senate letter f2](../sources/AI%20infrastructure%20security/2026-10-13/Senate%20Letter%20on%20the%20LLaMA%20Leak%20-%20June%202023.md)).
  - Meta's March 20 DMCA notice led GitHub to act against "403 repositories, inclusive of the parent repository". These were downloader-code forks, not verified weight copies ([LLaMA DMCA f1, f2](../sources/AI%20infrastructure%20security/2026-10-15/Meta%20LLaMA%20DMCA%20Notice%20and%20403%20Repository%20Takedown%20-%20March%202023.md)).

  *Primary platform record of the enforcement step. There is no torrent-survival measurement.*
- **GPT-4chan, 2022.**
  - Downloads were blocked by June 7, and a torrent was reported on June 14. Hugging Face decided to "block this model indefinitely" on June 15.
  - On 2026-10-15 an Internet Archive copy whose metadata MD5 matches the creator's checksum answered a request (HTTP 200) ([GPT-4chan f1–f4](../sources/AI%20infrastructure%20security/2026-10-15/GPT-4chan%20Conditions%20for%20Availability%20-%20Hugging%20Face%20June%202022.md)).

  *Two endpoint observations 1,584 days apart. This does not show continuous availability.*
- **WizardLM-2, 2024.**
  - Weights were posted on April 15 and removed by April 16. The team said it had "accidentally missed an item required in the model release process - toxicity testing" ([WizardLM-2 f1, f2](../sources/AI%20infrastructure%20security/2026-10-15/WizardLM-2%20Release%20and%20Toxicity-Testing%20Withdrawal%20-%20April%202024.md)).
  - By April 17 a community issue listed mirrors, noting "I have not verified that the following mirrors are identical to the original models" ([Issue 254 f1](../sources/AI%20infrastructure%20security/2026-10-15/Mirrors%20of%20deleted%20WizardLM%20models%20-%20Issue%20254.md)).

  *The only case in the library where a developer's own release test was missed and the release was pulled. The pull did not contain it.*
- **Stable Diffusion.**
  - Solaiman repeats an account that SD weights leaked "12 days" after hosted release. That is secondary, and no original incident record has been read ([Gradient f2](../sources/AI%20infrastructure%20security/2026-10-13/The%20Gradient%20of%20Generative%20AI%20Release.md)).
  - In August 2024 the SD 1.5 repository disappeared from Hugging Face; Hugging Face said it "didn’t take it down". The model was "still available on Civitai" with hundreds of derivatives ([SD 1.5 f1, f2](../sources/AI%20infrastructure%20security/2026-10-15/Stable%20Diffusion%201.5%20Withdrawal%20-%20Harris%20and%20Willner%20August%202024.md)).
- **Ecosystem redundancy.**
  - 10a Labs counted 3,471 original uncensored models and 8,164 compressed redistributions on Hugging Face (January 2024 to March 2026). These are counts of "repositories rather than unique sets of model weights".
  - It says a removed redistributor's 936 copies "continue to persist as downstream copies", but gives no dated inventory. Classification was a single GPT-5 pass "without human ground-truth validation" ([10a Labs f1–f3](../sources/AI%20infrastructure%20security/2026-10-15/Uncensored%20Open-weight%20Models%20-%20Redistribution%20as%20the%20Persistence%20Layer.md)).

  *A cross-sectional map of redundancy. It is not a takedown-survival experiment.*

- Civitai Celeb LoRA Archive history records a May 23, 2025 weight upload one day after the ban announcement, documenting creator-led migration without a census of affected models. [stokemctoke 2025 f2](../sources/AI%20infrastructure%20security/2026-10-15/Civitai%20Celeb%20LoRA%20Archive%20-%20Stoke%20Hugging%20Face%20mirror.md)

- Civitai's May 22 likeness-ban announcement describes removal that week as needed for payment-partner talks; intended timing is not verified deletion of existing weight copies. [CivitaiOfficial 2025 f2](../sources/AI%20infrastructure%20security/2026-10-15/Civitai%20Removal%20of%20Real-Person%20Likeness%20Content%20-%20May%202025.md)

- 404 Media's public introduction reports over 5,000 likeness models moved from Civitai to Hugging Face in 2025; the detailed count validation and case-by-case response record were inaccessible to the source-note reader. [Maiberg 2025 f1](../sources/AI%20infrastructure%20security/2026-10-15/Hugging%20Face%20Hosting%205000%20Nonconsensual%20Models%20-%20404%20Media%20July%202025.md)

- A source-note reader received HTTP 200 for a 4,943,162,336-byte safetensors shard at the Not-WizardLM-2 mirror on October 15, 2026; this endpoint check supports continued availability, not equivalence or safety of the complete model. [amazingvince 2024 f3](../sources/AI%20infrastructure%20security/2026-10-15/Not-WizardLM-2-7B%20-%20Surviving%20Hugging%20Face%20mirror.md)

### The defensive window is the open–closed capability lag

- AISI, July 17, 2026:
  - GLM-5.2 trails the closed frontier by "4 to 7 months" on cyber. Narrow tasks show about 4 months; longer cyber ranges show nearly 7, which AISI treats as weaker evidence ([AISI lag f1–f3](../sources/AI%20infrastructure%20security/2026-10-14/Leading%20Open-Weight%20Models%20on%20Cyber%20-%20AISI%20July%202026.md)).
  - This is "narrower than the 6 to 10 month gap" in AISI's internal 2025 evaluations. The result "is not predictive" of whether open models will follow the April 2026 closed-model jumps (AISI lag full text).
  - The evaluations were "largely unimpeded by safeguards" (same file).

  *Independent government evaluation on non-public tasks. One domain, simulated networks with no active defenders.*
- On July 23, AISI/CAISI reported that Kimi K3 exceeded the prior open-weight leader on ExploitBench (32% against 24%). It still reached arbitrary code execution on 0 of 41 tasks and trailed the leading closed models ([Kimi K3 f1, v1](../sources/AI%20infrastructure%20security/2026-10-13/Kimi%20K3%20Cyber%20Capabilities%20-%20AISI%20and%20CAISI%20July%202026.md)). The open frontier moves within weeks.
- NTIA (2024) named this lag the "policymaking runway" and asked government to monitor it. It warned that, without better monitoring, evidence justifying restriction "might arise only after those AI models, closed or open, have been released" (NTIA full text, printed pp.11, 43).

### Staged release in practice

- **GPT-2 (2019).**
  - Nine months of size-staged release ended with "no strong evidence of misuse" ([GPT-2 f1](../sources/AI%20infrastructure%20security/2026-10-13/GPT-2%201.5B%20release%20-%20Staged-release%20evidence.md)).
  - Credibility ratings rose from 6.72 to 6.91 out of 10 between sizes. OpenAI judged its roughly "95%" accurate detector insufficient on its own ([GPT-2 f2](../sources/AI%20infrastructure%20security/2026-10-13/GPT-2%201.5B%20release%20-%20Staged-release%20evidence.md)).
  - OpenAI acknowledged independent replications during the staging ([GPT-2 v1](../sources/AI%20infrastructure%20security/2026-10-13/GPT-2%201.5B%20release%20-%20Staged-release%20evidence.md)). Substitutes were already eroding the withholding.
  - Shevlane: because size is "a very imprecise method" of control and modification was uncontrolled, "GPT-2 should not be considered an example of structured access—it is an example of selective disclosure" (Structured access full text, p.13).

  *Developer self-assessment; monitoring coverage unknown.*
- **Kimi K3 (2026).**
  - "Released on July 16, 2026 and slated for open-weight release by July 27, 2026" ([Kimi K3 ^f20261015c2a](../sources/AI%20infrastructure%20security/2026-10-13/Kimi%20K3%20Cyber%20Capabilities%20-%20AISI%20and%20CAISI%20July%202026.md)).
  - Because of the hosting set-up, AISI/CAISI ran a "selective set of cyber evaluations". The report gives no access start date, developer fix or retest (^f20261015c2b, same note). The joint report appeared on July 23, inside the hosted-only period.
  - AISI's July 17 post had said it would test Kimi K3 "once its weights are publicly released" (AISI lag full text).
  - Downloadable weights now exist ([Kimi K3 provenance](../sources/AI%20infrastructure%20security/2026-10-13/Kimi%20K3%20Cyber%20Capabilities%20-%20AISI%20and%20CAISI%20July%202026.md)). The actual weight-release date has not been verified.

  *A de facto hosted-first window of up to 11 days. It produced a published government test but no recorded change to the release.*
- **Thinking Machines, Inkling (July 2026).**
  - Reports assessment by "four independent organizations" (Scale AI, Handshake AI, FAR.AI, Apollo Research) plus its own fine-tuning study.
  - Calls its post "not a complete release standard", leaving progression evidence, uncertainty treatment and stop conditions open ([Safe Path f1, f2](../sources/AI%20infrastructure%20security/2026-10-14/A%20Safe%20Path%20to%20Open%20Weights.md)).

  *Developer account. The testers' reports have not been read.*
- NTIA defines staged release as release over time "to allow time for safety research and for risks at one stage to become apparent". It quotes the view that "substantial sociotechnical research requires multiple weeks, months, and sometimes years" (NTIA full text, printed p.9). The one modern hosted-first period in the library (at most 11 days, Kimi K3) is at the bottom of that range.

### Access tiers, licences and gates

- **Two taxonomies.**
  - Shevlane separates use controls from modification and reproduction controls. Hosting allows revocation, monitoring, vetted access, restricted fine-tuning and extraction protection, whereas local licence keys are "likely to be less secure" ([Structured access v1](../sources/AI%20infrastructure%20security/2026-10-13/Structured%20access%20-%20Safe%20AI%20deployment.md); full text, PDF pp.13–14).
  - Solaiman's gradient runs from fully closed through staged, hosted, API, downloadable and fully open release ([Gradient v1](../sources/AI%20infrastructure%20security/2026-10-13/The%20Gradient%20of%20Generative%20AI%20Release.md)).
  - NTIA adds that licences "can be hard to enforce" (NTIA full text, printed p.9).

  *Conceptual. None of the three has a compliance or efficacy trial.*
- **Hub powers.**
  - Hugging Face's policy lets it gate (accept conditions or await approval), unrank, label, or remove or disable content ([HF Content Policy f1, f2](../sources/AI%20infrastructure%20security/2026-10-15/Hugging%20Face%20Content%20Policy%20-%20Model%20removal%20and%20gating.md)).
  - In practice, GPT-4chan went from friction measures to a complete block ([Gorwa & Veale f1](../sources/AI%20infrastructure%20security/2026-10-15/Moderating%20model%20marketplaces%20-%20Gorwa%20and%20Veale%202024.md)).
  - The Penclaw GLM-5.3 offensive-cyber build was disabled, and a version was relisted behind a gate asking users to "share your contact information" ([Penclaw f2, f3](../sources/AI%20infrastructure%20security/2026-10-15/Penclaw%20GLM-5.3%20Removal%20and%20Relisting%20-%20September%202026.md)).

  *Policy text and individual cases. No requester, complaint-to-action interval or binary identity is established.*
- **Hosted access also leaks capability.** Anthropic says abusive distillation accounts may be recognised only "after substantial distillation has occurred" ([Anthropic f1](../sources/AI%20infrastructure%20security/2026-10-13/Our%20position%20on%20open-weights%20models%20-%20Anthropic.md)). Experimental transfer through permitted outputs is in [[Open-weight safeguards and misuse capability]]. *Vendor disclosure, with no detection delay or volume given.*

- Civitai says moderation changes were required to begin talks with replacement payment processors but failed to satisfy its former processor; this is the platform's commercial-leverage account. [CivitaiOfficial 2025 f2](../sources/AI%20infrastructure%20security/2026-10-15/Civitai%20Credit%20Card%20Payments%20Pausing%20-%20May%202025.md)

- ChatGLM2-6B's official licence bars military or illegal use and derivative creation. The documented parameter restriction does not demonstrate compliance, enforcement or a continuing technical veto after download. [ChatGLM2-6B model licence - Military restriction f2](../sources/AI%20infrastructure%20security/2026-10-17/ChatGLM2-6B%20model%20licence%20-%20Military%20restriction.md).
- DeepSeek's official MIT licence includes weights and permits use, modification, distribution and sale subject to notices, without a military-use bar. Other legal obligations and distilled models' upstream terms remain separate. [DeepSeek-R1 - Model documentation and MIT licence f2](../sources/AI%20infrastructure%20security/2026-10-17/DeepSeek-R1%20-%20Model%20documentation%20and%20MIT%20licence.md).

- Meta's February 2023 LLaMA announcement describes noncommercial research licensing and case-by-case access, including eligible government researchers; these historical release terms do not establish that a later military adaptation's authors received authorized access. [Meta AI 2023 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Introducing%20LLaMA%20-%20Original%20research%20release%202023.md).
- Meta's Llama 3 licence grants modification and distribution rights while incorporating an acceptable-use policy and requiring deletion and cessation after termination; its specified military-related restriction retains a bodily-harm qualifier, and contractual termination does not provide remote deletion. [Meta Platforms 2024 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20Llama%203%20Community%20License%20and%20Acceptable%20Use%20Policy.md).
- Qwen's release documents assign different licences across Qwen2.5 sizes: the examined 32B Apache terms and 72B custom agreement contain no explicit military-field prohibition, while 72B includes commercial-scale permission and breach-termination conditions. [Qwen Team 2024 f1, f2, f3](../sources/AI%20infrastructure%20security/2026-10-17/Qwen2.5%20-%20Release%20documentation%20and%20model%20licence%20differences.md).

### Release rules: triggers, deciders and conditions

- **NTIA (2024).**
  - From 332 comments, NTIA concluded that "current evidence is not sufficient" either to restrict or to rule restriction out ([NTIA f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/NTIA%20Open%20Model%20Weights%20Report%20-%202024.md)).
  - It proposes a three-step monitor/evaluate/act framework. Its appendix template illustrates the process "rather than suggest specific mitigation strategies and thresholds" ([NTIA f3](../sources/AI%20infrastructure%20security/2026-10-13/NTIA%20Open%20Model%20Weights%20Report%20-%202024.md)).
  - Its interventions range from a complete restriction to hosted-only public access. These "should require significant evidence of risk", could use authorities such as the Export Administration Act, and depend on international alignment (NTIA full text, printed pp.45–46).

  *Historical government synthesis. Nothing was implemented.*
- **Meta v2.1 (October 2, 2026).**
  - Open releases and fine-tuning APIs must consider adversaries using "continued training". High and critical models need mitigations bringing deployment risk to "moderate or lower".
  - The illustrative BioTIER bar includes 80% safe responses and "40%" against the typical adversarial portfolio ([Meta f5–f7](../sources/AI%20security%20and%20control/2026-10-13/Advanced%20AI%20Scaling%20Framework%20-%20Meta%20Version%202.md)).
  - In the historical v2, framework changes are "confirmed by our Director of Alignment and Risk and Chief AI Officer". The sections read show no external approver ([Meta f2, summary](../sources/AI%20security%20and%20control/2026-10-13/Advanced%20AI%20Scaling%20Framework%20-%20Meta%20Version%202.md)).

  *Developer commitment. It does not measure how durable a mitigation is after release.*
- **Commey's welfare model (2026).** It sweeps three designs at 2,048 points each across thirteen inputs, comparing controlled hosting, a defender-first window, safeguarded weights and unrestricted release. Winning shares "carry no probability or confidence interpretation" ([Commey f1](../sources/AI%20infrastructure%20security/2026-10-13/Who%20Does%20Withholding%20Delay%20-%20Open-Weight%20Release%20Welfare%20Model.md)). *Uncalibrated single-author preprint.*

## Views

| Who | View | Weight and limits |
|---|---|---|
| NTIA (US Commerce, 2024) | Don't restrict now. Build risk portfolios, indicators and thresholds, monitor the runway, and keep restriction available if marginal risk comes to "substantially outweigh" marginal benefit ([NTIA v1](../sources/AI%20infrastructure%20security/2026-10-13/NTIA%20Open%20Model%20Weights%20Report%20-%202024.md); full text, printed p.45). | Most thorough government assessment, but it predates 2025–26 capability evidence and supplies no thresholds. |
| UK AISI | The open–closed gap is preparation time for defenders, and it is narrowing. Releasing dangerous-capability models creates persistent, irreversible risk. Several strategies "could meaningfully reduce risk, especially in combination" ([AISI lag v1](../sources/AI%20infrastructure%20security/2026-10-14/Leading%20Open-Weight%20Models%20on%20Cyber%20-%20AISI%20July%202026.md); full text). | Independent evaluator with direct measurements. It declines to forecast the lag and does not say who should act in the window. |
| Shevlane (Oxford, 2022) | Prefer structured access: hosted control over use, modification and reproduction, with access standards and independent intermediaries to check vendor discretion ([Structured access v1, v2](../sources/AI%20infrastructure%20security/2026-10-13/Structured%20access%20-%20Safe%20AI%20deployment.md)). | Foundational and cited by NTIA. A conceptual proposal with no field test. |
| Solaiman (Hugging Face, 2023) | Release is a gradient. Staging buys evaluation time, but leaks defeat it, and licences keep legal recourse at high enforcement cost. No universal ranking ([Gradient v1](../sources/AI%20infrastructure%20security/2026-10-13/The%20Gradient%20of%20Generative%20AI%20Release.md)). | Taxonomy from an open-distribution platform. |
| Gorwa and Veale (2024) | Hub moderation adds useful friction, but licences and gates cannot ensure research-only use. They call for evidence templates, external expertise and appeals ([Gorwa & Veale v1](../sources/AI%20infrastructure%20security/2026-10-15/Moderating%20model%20marketplaces%20-%20Gorwa%20and%20Veale%202024.md)). | Peer-reviewed legal and platform scholarship from purposive case studies. |
| 10a Labs (2026) | Producer removals do not meaningfully reduce availability, so concentrated redistributors are the better intervention point ([10a Labs v1](../sources/AI%20infrastructure%20security/2026-10-15/Uncensored%20Open-weight%20Models%20-%20Redistribution%20as%20the%20Persistence%20Layer.md)). | Safety-oriented organisation. Its conclusion outruns its cross-sectional data. |
| Commey (2026) | Faster adversary substitution can erase withholding's advantage. The ranking also depends on defender coverage, opportunistic misuse, safeguard friction and irreversible harm, and every policy wins under some assumptions ([Commey v1](../sources/AI%20infrastructure%20security/2026-10-13/Who%20Does%20Withholding%20Delay%20-%20Open-Weight%20Release%20Welfare%20Model.md)). | Formal model that identifies cruxes. Uncalibrated. |
| Anthropic (Amodei, July 2026) | "All sufficiently capable models, open and closed, should go through mandatory safety testing". Rejects blanket open-weight bans and supports chip restrictions and anti-distillation measures. Worries about weights that cannot be monitored or withdrawn ([Anthropic v1, v2, v4-c2-20261015](../sources/AI%20infrastructure%20security/2026-10-13/Our%20position%20on%20open-weights%20models%20-%20Anthropic.md)). | Closed-model vendor with a commercial stake. No trigger or enforcement body is named. |
| Meta (v2.1) | Open release is acceptable for high-capability models if mitigations hold residual risk at moderate or lower against continued training. Proposes differential access for cyber defenders ([Meta v2](../sources/AI%20security%20and%20control/2026-10-13/Advanced%20AI%20Scaling%20Framework%20-%20Meta%20Version%202.md)). | Self-governance by a releasing developer. Its acceptance bars are illustrative. |
| Thinking Machines | Inkling adds no material risk beyond existing open models. Access should be staged while defensive capacity improves ([Safe Path v1](../sources/AI%20infrastructure%20security/2026-10-14/A%20Safe%20Path%20to%20Open%20Weights.md)). | Releasing developer. It admits its standard is incomplete. |
| OpenAI (2019) | GPT-2's incremental risk was manageable, so it released full weights with a detector ([GPT-2 v1](../sources/AI%20infrastructure%20security/2026-10-13/GPT-2%201.5B%20release%20-%20Staged-release%20evidence.md)). | Developer grading its own staging. |

## Contradictions

- **Is there a window at all?** AISI treats the 4–7-month lag as defenders' preparation time. Commey's model shows the advantage disappears if attackers substitute quickly, and Anthropic and Kaunismaa show hosted models leak capability through distillation. The two can both hold: the lag bounds when *unsafeguarded* frontier-level capability becomes downloadable, not when attackers first get frontier-level help. Neither source measures defender uptake inside the window.
- **NTIA 2024 against AISI 2026.** NTIA found the evidence insufficient to justify restriction. AISI now calls dangerous-capability release a "persistent and irreversible" risk. The difference is in date and evidence, not method: NTIA predates the measured cyber capability of 2026 open models. Neither recommends a ban.
- **Meta's residual-risk condition against the tampering evidence.** Meta conditions high-capability open release on mitigations that survive continued training. The safeguards topic finds that every post-training safeguard tested so far has an independent bypass ([[Open-weight safeguards and misuse capability]]). Meta's framework, as read, gives no evidence that its bar can be met after release.
- **Does takedown help?** 10a Labs says producer removals do not meaningfully reduce availability. Gorwa and Veale say friction is still useful. No source measures availability or misuse before and after a removal, so both are assertions.
- **What GPT-2 shows.** OpenAI presents it as a staged release that informed a decision. Shevlane says it was selective disclosure without control over modification. Both are accurate descriptions of different properties.

## Key numbers

| Number | What it measures | Source |
|---|---|---|
| 4–7 months (2026); 6–10 months (2025) | Open-weight lag behind closed frontier on AISI cyber evaluations | [AISI lag f1](../sources/AI%20infrastructure%20security/2026-10-14/Leading%20Open-Weight%20Models%20on%20Cyber%20-%20AISI%20July%202026.md); full text |
| 9 months | GPT-2 staging, 2019 | [GPT-2 f1](../sources/AI%20infrastructure%20security/2026-10-13/GPT-2%201.5B%20release%20-%20Staged-release%20evidence.md) |
| ≤ 11 days | Kimi K3 hosted release (July 16) to slated weight release (by July 27) | [Kimi K3 ^f20261015c2a](../sources/AI%20infrastructure%20security/2026-10-13/Kimi%20K3%20Cyber%20Capabilities%20-%20AISI%20and%20CAISI%20July%202026.md) |
| 12 days (secondary) | Reported Stable Diffusion leak after hosted release | [Gradient f2](../sources/AI%20infrastructure%20security/2026-10-13/The%20Gradient%20of%20Generative%20AI%20Release.md) |
| 1 day; mirrors next day | WizardLM-2 release to withdrawal; mirror list | [WizardLM-2 f2](../sources/AI%20infrastructure%20security/2026-10-15/WizardLM-2%20Release%20and%20Toxicity-Testing%20Withdrawal%20-%20April%202024.md); [Issue 254 f1](../sources/AI%20infrastructure%20security/2026-10-15/Mirrors%20of%20deleted%20WizardLM%20models%20-%20Issue%20254.md) |
| 1,584 days | GPT-4chan torrent report to a still-answering archive copy (endpoint check) | [GPT-4chan f4](../sources/AI%20infrastructure%20security/2026-10-15/GPT-4chan%20Conditions%20for%20Availability%20-%20Hugging%20Face%20June%202022.md) |
| 403 | GitHub repositories acted on under Meta's LLaMA DMCA notice (code forks) | [LLaMA DMCA f2](../sources/AI%20infrastructure%20security/2026-10-15/Meta%20LLaMA%20DMCA%20Notice%20and%20403%20Repository%20Takedown%20-%20March%202023.md) |
| 3,471 / 8,164 | Uncensored original models / compressed redistributions (repositories) | [10a Labs f1](../sources/AI%20infrastructure%20security/2026-10-15/Uncensored%20Open-weight%20Models%20-%20Redistribution%20as%20the%20Persistence%20Layer.md) |
| 332 | Comments to NTIA's 2024 consultation | [NTIA f1](../sources/AI%20infrastructure%20security/2026-10-13/NTIA%20Open%20Model%20Weights%20Report%20-%202024.md) |
| "moderate or lower"; 80% / 40% | Meta v2.1 residual-risk condition; illustrative BioTIER bars (policy, not measured) | [Meta f6, f7](../sources/AI%20security%20and%20control/2026-10-13/Advanced%20AI%20Scaling%20Framework%20-%20Meta%20Version%202.md) |
| 3 × 2,048 points, 13 inputs | Commey welfare-model sweeps (no probability meaning) | [Commey f1](../sources/AI%20infrastructure%20security/2026-10-13/Who%20Does%20Withholding%20Delay%20-%20Open-Weight%20Release%20Welfare%20Model.md) |
| 6.72 → 6.91 / 10; ~95% | GPT-2 credibility by size; detector accuracy judged insufficient alone | [GPT-2 f2](../sources/AI%20infrastructure%20security/2026-10-13/GPT-2%201.5B%20release%20-%20Staged-release%20evidence.md) |

## Open questions

No `Q-` note in `20 knowledge/` matches this topic. Questions the evidence leaves open:

- During a hosted-first or staged window, what do defenders actually do? How many patch, deploy detections or get differential access, and how much of the exposed environment do they cover before weights are public?
- Who could legally delay a release in the US, UK or EU, on what evidence, and how fast? NTIA names the Export Administration Act but does not analyse authority.
- Would a mandatory hosted-first period (for example, government pre-release testing as with Kimi K3) be long enough to matter, given that the open–closed lag is already 4–7 months and shrinking?
- How long do withdrawn weights stay retrievable, and from how many independent hosts? This calls for a longitudinal panel rather than endpoint checks.
- Has any release decision been changed by a pre-release evaluation result? The only case in the library is the WizardLM-2 pull for a missed toxicity test.

## Gaps

- **Missing evidence.**
  - No measurement of defender uptake or benefit during any release window.
  - No independent audit of a developer's release decision against its own framework.
  - No licence-compliance or gate-efficacy rate.
  - No before-and-after takedown study.
  - No original record of the Stable Diffusion leak interval.
  - The library has not read the testers' reports behind Thinking Machines' Inkling release, or the 2019 GPT-2 partner studies ([Release Strategies and the Social Impacts of Language Models](https://arxiv.org/abs/1908.09203)).

  That run's other notes (Civitai removals, the Hangzhou LoRA ruling, the Ollama terms, nullifAI, surviving mirrors) are about hub moderation more generally. They would fit a new "Model hub takedowns and weight persistence" topic better than this one.
- **No tagged source needs removing.**

## Related topics

- [[Open-weight safeguards and misuse capability]]
- [[Cloud-provider safeguards and enforcement coverage]]
- [[Frontier AI policy priorities and strategy]]
- [[Frontier developer decision powers and external constraints]]

## Sources

- [DeepSeek-R1 model documentation and MIT License](../sources/AI%20infrastructure%20security/2026-10-17/DeepSeek-R1%20-%20Model%20documentation%20and%20MIT%20licence.md) · tier 1 · webpage · undated
- [Dual-Use Foundation Models with Widely Available Model Weights Report](../sources/AI%20infrastructure%20security/2026-10-13/NTIA%20Open%20Model%20Weights%20Report%20-%202024.md) · tier 1 · report · 2024
- [How Far Behind the Frontier are Leading Open Weight Models on Cyber?](../sources/AI%20infrastructure%20security/2026-10-14/Leading%20Open-Weight%20Models%20on%20Cyber%20-%20AISI%20July%202026.md) · tier 1 · report · 2026
- [Meta Llama 3 Community License Agreement and Acceptable Use Policy](../sources/AI%20infrastructure%20security/2026-10-17/Meta%20Llama%203%20Community%20License%20and%20Acceptable%20Use%20Policy.md) · tier 1 · standard · 2024
- [Meta Superintelligence Scaling Framework, Version 2.1](../sources/AI%20security%20and%20control/2026-10-13/Advanced%20AI%20Scaling%20Framework%20-%20Meta%20Version%202.md) · tier 1 · report · 2026
- [Moderating model marketplaces: platform governance puzzles for AI intermediaries](../sources/AI%20infrastructure%20security/2026-10-15/Moderating%20model%20marketplaces%20-%20Gorwa%20and%20Veale%202024.md) · tier 1 · paper · 2024
- [Qwen2.5: A Party of Foundation Models! — release documentation and model licences](../sources/AI%20infrastructure%20security/2026-10-17/Qwen2.5%20-%20Release%20documentation%20and%20model%20licence%20differences.md) · tier 1 · webpage · 2024
- [Structured access: an emerging paradigm for safe AI deployment](../sources/AI%20infrastructure%20security/2026-10-13/Structured%20access%20-%20Safe%20AI%20deployment.md) · tier 1 · paper · 2022
- [The ChatGLM2-6B License](../sources/AI%20infrastructure%20security/2026-10-17/ChatGLM2-6B%20model%20licence%20-%20Military%20restriction.md) · tier 1 · standard · undated
- [UK AISI / CAISI Preliminary Assessment of Kimi K3's Cyber Capabilities](../sources/AI%20infrastructure%20security/2026-10-13/Kimi%20K3%20Cyber%20Capabilities%20-%20AISI%20and%20CAISI%20July%202026.md) · tier 1 · report · 2026
- [Uncensored Open-weight Models: Redistribution as the Persistence Layer](../sources/AI%20infrastructure%20security/2026-10-15/Uncensored%20Open-weight%20Models%20-%20Redistribution%20as%20the%20Persistence%20Layer.md) · tier 1 · paper · 2026
- [amazingvince/Not-WizardLM-2-7B](../sources/AI%20infrastructure%20security/2026-10-15/Not-WizardLM-2-7B%20-%20Surviving%20Hugging%20Face%20mirror.md) · tier 2 · dataset · 2024
- [Civitai Celeb LoRA Archive](../sources/AI%20infrastructure%20security/2026-10-15/Civitai%20Celeb%20LoRA%20Archive%20-%20Stoke%20Hugging%20Face%20mirror.md) · tier 2 · dataset · 2025
- [Conditions for Availability — GPT-4chan discussion #4](../sources/AI%20infrastructure%20security/2026-10-15/GPT-4chan%20Conditions%20for%20Availability%20-%20Hugging%20Face%20June%202022.md) · tier 2 · webpage · 2022
- [Content Policy](../sources/AI%20infrastructure%20security/2026-10-15/Hugging%20Face%20Content%20Policy%20-%20Model%20removal%20and%20gating.md) · tier 2 · webpage · 2025
- [Hugging Face Is Hosting 5,000 Nonconsensual AI Models of Real People](../sources/AI%20infrastructure%20security/2026-10-15/Hugging%20Face%20Hosting%205000%20Nonconsensual%20Models%20-%20404%20Media%20July%202025.md) · tier 2 · article · 2025
- [Introducing LLaMA: A foundational, 65-billion-parameter large language model](../sources/AI%20infrastructure%20security/2026-10-17/Introducing%20LLaMA%20-%20Original%20research%20release%202023.md) · tier 2 · post · 2023
- [Introducing WizardLM-2! — release post and withdrawal explanation](../sources/AI%20infrastructure%20security/2026-10-15/WizardLM-2%20Release%20and%20Toxicity-Testing%20Withdrawal%20-%20April%202024.md) · tier 2 · post · 2024
- [Notice of claimed infringement on behalf of Meta Platforms, Inc. — LLaMA / llama-dl](../sources/AI%20infrastructure%20security/2026-10-15/Meta%20LLaMA%20DMCA%20Notice%20and%20403%20Repository%20Takedown%20-%20March%202023.md) · tier 2 · webpage · 2023
- [Our position on open-weights models](../sources/AI%20infrastructure%20security/2026-10-13/Our%20position%20on%20open-weights%20models%20-%20Anthropic.md) · tier 2 · post · 2026
- [Penclaw GLM-5.3 earlier iterations — removal and relisting discussion](../sources/AI%20infrastructure%20security/2026-10-15/Penclaw%20GLM-5.3%20Removal%20and%20Relisting%20-%20September%202026.md) · tier 2 · webpage · 2026
- [Policy Update: Removal of Real-Person Likeness Content](../sources/AI%20infrastructure%20security/2026-10-15/Civitai%20Removal%20of%20Real-Person%20Likeness%20Content%20-%20May%202025.md) · tier 2 · post · 2025
- [The Gradient of Generative AI Release: Methods and Considerations](../sources/AI%20infrastructure%20security/2026-10-13/The%20Gradient%20of%20Generative%20AI%20Release.md) · tier 2 · paper · 2023
- [Was an AI Image Generator Taken Down for Making Child Porn?](../sources/AI%20infrastructure%20security/2026-10-15/Stable%20Diffusion%201.5%20Withdrawal%20-%20Harris%20and%20Willner%20August%202024.md) · tier 2 · article · 2024
- [Who Does Withholding Delay? A Welfare Model of Open-Weight AI Release Under Asymmetric Proliferation](../sources/AI%20infrastructure%20security/2026-10-13/Who%20Does%20Withholding%20Delay%20-%20Open-Weight%20Release%20Welfare%20Model.md) · tier 2 · paper · 2026
- [A Safe Path to Open Weights](../sources/AI%20infrastructure%20security/2026-10-14/A%20Safe%20Path%20to%20Open%20Weights.md) · tier 3 · post · 2026
- [Credit Card Payments Pausing May 23, 2025](../sources/AI%20infrastructure%20security/2026-10-15/Civitai%20Credit%20Card%20Payments%20Pausing%20-%20May%202025.md) · tier 3 · post · 2025
- [GPT-2: 1.5B release](../sources/AI%20infrastructure%20security/2026-10-13/GPT-2%201.5B%20release%20-%20Staged-release%20evidence.md) · tier 3 · post · 2019
- [Letter to Mark Zuckerberg concerning the LLaMA model leak](../sources/AI%20infrastructure%20security/2026-10-13/Senate%20Letter%20on%20the%20LLaMA%20Leak%20-%20June%202023.md) · tier 3 · webpage · 2023
- [Mirrors of deleted WizardLM models — Issue #254](../sources/AI%20infrastructure%20security/2026-10-15/Mirrors%20of%20deleted%20WizardLM%20models%20-%20Issue%20254.md) · tier 3 · webpage · 2024
