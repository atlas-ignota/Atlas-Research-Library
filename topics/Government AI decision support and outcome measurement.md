---
type: topic
title: "Government AI decision support and outcome measurement"
areas: ["AI policy and governance"]
updated: 2026-10-17
written-by: gpt-6
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Government AI decision support and outcome measurement

**Scope.** Government AI advice and drafting, public-service risk scores, organizational discretion, perceived control, evaluation design and observed outcomes. [[AI adoption in government]] covers mandates and inventories; [[Government AI procurement and audit]] covers purchasing and assurance records.

**Read this first.** These are attributed readings from library source notes, including their edition, sampling and verification limits. Source-specific study results, proposals, specifications and self-reports retain their stated status; this organization does not recheck original documents or reproduce experiments.

## Overview

- **Anthropic.** GOV.UK Chat runs on Anthropic's Claude models ([GOV.UK Chat f6](../sources/AI%20policy%20and%20governance/2026-10-12/5%20things%20we%20learned%20testing%20GOV.UK%20Chat%20-%20an%20AI%20assistant%20for%20government.md)), and one of the Lawfare agenda's authors works at Anthropic. This note was written by an Anthropic model, so it states those facts only.

- **JudgeGPT trial design.** "We randomized 1,559 judges serving across 118 courts" into AI access with targeted training, AI access with generic training on technology and law, or generic training without access. The sample is "roughly half of the country's trial judges and 70 percent of its district courts"; at baseline only about 25% of judges were familiar with LLMs. The design was pre-specified in the AEA RCT Registry (AEARCTR-0012906). · [Courts f1](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md); Courts of Tomorrow Evidence from a Nationwide Rollout of Generative AI - Full text PDF pp. 1–3 · Individual randomisation; author working paper (August 2026, CEPR DP21783); built with Pakistan's judiciary by the authors

- **Court throughput.** Moving a district from zero to median exposure (0.20) to targeted-training judges "is associated with a 6.3 percent increase in resolved cases", about 1,848 more cases per district-year. Outcomes were measured in December 2024, "roughly nine months after treatment". · [Courts f2](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md); Full text PDF p. 4 and §4.3 · District-level difference-in-differences on aggregated assignment, one post-treatment year; not a per-judge uplift

## Facts

- **Anthropic.** GOV.UK Chat runs on Anthropic's Claude models ([GOV.UK Chat f6](../sources/AI%20policy%20and%20governance/2026-10-12/5%20things%20we%20learned%20testing%20GOV.UK%20Chat%20-%20an%20AI%20assistant%20for%20government.md)), and one of the Lawfare agenda's authors works at Anthropic. This note was written by an Anthropic model, so it states those facts only.

- **JudgeGPT trial design.** "We randomized 1,559 judges serving across 118 courts" into AI access with targeted training, AI access with generic training on technology and law, or generic training without access. The sample is "roughly half of the country's trial judges and 70 percent of its district courts"; at baseline only about 25% of judges were familiar with LLMs. The design was pre-specified in the AEA RCT Registry (AEARCTR-0012906). · [Courts f1](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md); Courts of Tomorrow Evidence from a Nationwide Rollout of Generative AI - Full text PDF pp. 1–3 · Individual randomisation; author working paper (August 2026, CEPR DP21783); built with Pakistan's judiciary by the authors

- **Court throughput.** Moving a district from zero to median exposure (0.20) to targeted-training judges "is associated with a 6.3 percent increase in resolved cases", about 1,848 more cases per district-year. Outcomes were measured in December 2024, "roughly nine months after treatment". · [Courts f2](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md); Full text PDF p. 4 and §4.3 · District-level difference-in-differences on aggregated assignment, one post-treatment year; not a per-judge uplift

- **Quality and cost claims.** The authors find appeals "if anything, decline slightly" and little change in writing quality or gender and religious bias in judicial language. They put the salary-equivalent value at "approximately $41.90 for each dollar spent", at least $10 on conservative benchmarks. · Full text PDF p. 4; limits in the [Courts note](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md) (Methods and limits) · Weak: appeals measure contestation, not reversal, and the decline weakens after multiplicity correction; writing quality uses LLM ratings of selected, unequally submitted opinions; the cost ratio omits development, support and training labour

- **Refugee matching trial.** In a double-blind Swiss trial with "identical but separate" quotas in each arm, GeoMatch recommendations raised the mean share of months employed over three years by 2.19 points (95% CI .05–4.33) from 22.3% in control, across 2,000 complete cases. Officers kept final authority. · [Matching f1, f2](../sources/AI%20policy%20and%20governance/2026-10-13/AI-based%20matching%20improves%20refugee%20employment%20in%20a%20double-blind%20randomized%20trial.md) · arXiv preprint, September 2026; predictive trees plus constrained optimisation, not generative AI; registered after launch; cohort and horizon contrasts not prespecified; employment is one welfare dimension

- **AI training for senior officials.** 301 Pakistani deputy ministers were randomised to AI-benefits, AI-costs or placebo macroeconomics workshops. Pooled AI training raised the probability of an actual digitisation funding request by .136 (SE .0589) and the amount by PKR 69,560 (SE 34,052). · [AI training f1](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md) · Author working paper, June 2024; single cohort; the two AI arms were pooled after similar results; sharpened q-values about .07–.08

- **…which reading moved the other way.** Assigning O'Neil's *Weapons of Math Destruction* rather than Smith's *The Promise of Artificial Intelligence* lowered the probability of a digitisation request by .380 (SE .0521; mean .608). · [AI training f4](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md) · Same; compares one book with another, not with no reading

- **Implementation is unobserved.** The authors cannot determine whether individual ministers computerised land records. Citizen-portal outcomes cover only the 95 of 301 ministers matched by name. · [AI training f2, f3](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md) · Same; the land-record mechanism is suggestive

- **GOV.UK Chat pilots.** In the web pilot, 10,136 users asked 23,838 questions; in the app pilot, 641 people asked 2,670 questions in 4 weeks, on different versions and with different users. · [GOV.UK Chat f1](../sources/AI%20policy%20and%20governance/2026-10-12/5%20things%20we%20learned%20testing%20GOV.UK%20Chat%20-%20an%20AI%20assistant%20for%20government.md) · Product-team blog, March 2026

- **Chat accuracy, coverage and satisfaction.** Accuracy rose "from 76%" to "90%" (an answer counts only if it meets all the standards of published content; sample not given). The in-scope answer rate of 88% measures coverage, not correctness. 73% of surveyed app users found it useful and 64% were satisfied, apparently on 45 responses. · [GOV.UK Chat f2, f3, f4](../sources/AI%20policy%20and%20governance/2026-10-12/5%20things%20we%20learned%20testing%20GOV.UK%20Chat%20-%20an%20AI%20assistant%20for%20government.md) · Same; experts plus automated tools; bases small or undisclosed

- **Chat guardrails, stack and next steps.** All 508 jailbreak attempts observed during the pilots were blocked (not a red-team test). The latest version runs on Amazon Bedrock and Anthropic's Claude models; answers took 10.7 seconds on average. Next: all GOV.UK app users, website testing "later in 2026", and agentic AI experiments. · [GOV.UK Chat f5, f6, f7](../sources/AI%20policy%20and%20governance/2026-10-12/5%20things%20we%20learned%20testing%20GOV.UK%20Chat%20-%20an%20AI%20assistant%20for%20government.md) · Same

- **Cross-government Copilot trial.** 20,000 employees in twelve organisations used Microsoft 365 Copilot from 30 September to 31 December 2024; 7,115 survey responses; usage data on 14,500 users. · [Copilot x-gov f1, f2](../sources/AI%20policy%20and%20governance/2026-10-12/Microsoft%20365%20Copilot%20Experiment%20-%20Cross-Government%20Findings%20Report.md) · GDS self-evaluation, June 2025; no external evaluator

- **How the 26 minutes was built.** Users picked a time-saved range; GDS averaged midpoints and counted "more than an hour" as 60 minutes. How saved time was used is unknown. · [Copilot x-gov f4, f5](../sources/AI%20policy%20and%20governance/2026-10-12/Microsoft%20365%20Copilot%20Experiment%20-%20Cross-Government%20Findings%20Report.md) · Same; no comparison group

- **Loose adoption measure, narrow set-up, high sentiment.** "Active" meant one interaction in 30 days; on that definition adoption peaked at 83%. Most organisations kept internet access off; Copilot Agents were out of scope; policy teams "struggled with nuance". 82% would not go back; satisfaction averaged 7.7 of 10. · [Copilot x-gov f3, f6, f7, f8](../sources/AI%20policy%20and%20governance/2026-10-12/Microsoft%20365%20Copilot%20Experiment%20-%20Cross-Government%20Findings%20Report.md) · Same; respondents self-selected

- **HMRC's arm.** 3,000 staff were randomly allocated licences, 500 more directly. 1,364 answered the survey (45% of the random group). They reported saving 2–3% of the working week, about 60 minutes, after a cut of about 20% for non-use and response bias; HMRC calls this "a baseline estimate". · [HMRC f1, f2, f3](../sources/AI%20policy%20and%20governance/2026-10-12/Evaluating%20the%20Impact%20of%20Microsoft%20Copilot%20in%20HMRC.md) · Department self-evaluation, July 2026; randomisation decided who got a licence, not the estimate

- **HMRC's projection and limits.** Up to 50,000 licences would yield "around £50m" a year of capacity, not cash. 83% of allocated staff used Copilot; satisfaction 7.1 of 10. 46% of non-users cited security and data privacy; use was limited to material below Official Sensitive. · [HMRC f4, f5, f6](../sources/AI%20policy%20and%20governance/2026-10-12/Evaluating%20the%20Impact%20of%20Microsoft%20Copilot%20in%20HMRC.md) · Same; the projection's "March 28" is unexplained

- **AI-assisted consultation analysis.** The Independent Water Commission received 50,114 responses, about 96% through four campaigns, and used DSIT's Consult tool to theme open-text answers. A check against human reviewers is reported with no sample size or agreement figure; policy experts read long stakeholder submissions. · [Water f1, f2, f3, f4](../sources/AI%20policy%20and%20governance/2026-10-12/Independent%20Water%20Commission%20Call%20for%20Evidence%20-%20Final%20Summary%20of%20Responses.md) · The Commission's own account, July 2025

- **Treasury's evaluation standard.** The guidance covers programme outcomes, not benchmarks. Few AI impact evaluations exist, so AI interventions often need more evaluation than routine ones. It lists randomising access, timing or encouragement, then matching, regression discontinuity, difference-in-differences or synthetic control; name the model, record business-as-usual before rollout, repeat. · [HMT f1, f2, f3, f4, f5](../sources/AI%20policy%20and%20governance/2026-10-12/Guidance%20on%20the%20Impact%20Evaluation%20of%20AI%20Interventions.md) · Central guidance, December 2024 (page updated May 2026)

- **Misalignment and invented numbers.** Effects can differ between groups through "misalignment", where the tool pursues its objective with unintended impacts. Annex A.2's worked numbers describe a hypothetical intervention. · [HMT f6, f7](../sources/AI%20policy%20and%20governance/2026-10-12/Guidance%20on%20the%20Impact%20Evaluation%20of%20AI%20Interventions.md) · Never cite Annex A.2 as results

### Policy drafting and evidence support

- The legislative AI-adoption study surveys 45 legislators recruited through offices in 30 states; its purposive sample and initial co-design do not establish policy impact. [Crowley / Wright 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/A%20Mixed-Methods%20Study%20of%20Policymakers%E2%80%99%20Adoption%20of%20AI%20to%20Support%20Use%20of%20Research%20Evidence.md).

- The Harvard policymaking report calls its output-utility assessments subjective and qualitative; its selected simulation results do not supply a reproducible policy-quality measure. [Weinberg / Evans 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Exploring%20the%20Role%20and%20Limitations%20of%20Generative%20AI%20in%20Policymaking%20Initial%20Findings%20and.md).

- The government drafting study allocates forty officials per arm through departmental priorities, explicitly quasi-experimental rather than randomized; quality measurement was not fully inspected. [Kim 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Generative%20AI%20in%20public%20administration%20A%20quasi-experimental%20analysis%20of%20bureaucratic.md).

- The policy-briefing study fine-tunes gpt-4o-mini on 384 grounded examples; artifact ratings without a matched base-model test do not isolate fine-tuning gains. [Nzobonimpa / Savard 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Generative%20AI%20in%20public%20administration%20evaluating%20a%20fine-tuned%20large%20language%20model%20for.md).

- Nanjing's data bureau reports local deployment of full-size DeepSeek-R1 for Jiangning government knowledge queries, analysis and report generation; the March 2025 installation claim provides no measured task performance or experimental evidence of better government decisions. [南京市数据局 2025 f1, f2](../sources/AI%20infrastructure%20security/2026-10-17/Jiangning%20government%20-%20DeepSeek-R1%20671B%20local%20deployment%202025.md).

### Perceived control and legitimacy

- The legitimacy-perceptions study analyzes 842 administrators and 3,245 citizens surveyed in different years, 2023 and 2024; attitudes are not observed accountability outcomes. [Hillo / Vento 2025 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Algorithmic%20Governance%20Experimental%20Evidence%20on%20Citizens'%20and%20Public%20Administrators'%20Legitim.md).

- Raviv reports algorithmic implementation lowers stated support for policing/child welfare by 14.3/12.1 points, raises education support by 13.7 points, and gives an inconclusive 10.7-point housing estimate. [When Do Citizens Resist the Use of AI Algorithms in Public Policy? Theory and Evidence f2](../sources/AI%20policy%20and%20governance/2026-10-14/When%20Do%20Citizens%20Resist%20the%20Use%20of%20AI%20Algorithms%20in%20Public%20Policy%20Theory%20and%20Evidence.md)

- The perceived-control experiment retains 1,198 stratified UK Prolific participants; it is not a random population draw or a measurement of institutional control. [Wuttke / Jungherr 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Artificial%20intelligence%20in%20government%20why%20people%20feel%20they%20lose%20control.md).

### Risk scores and public-service decisions

- The welfare-state risk-scoring analysis covers 1,028,074 investigations in 121 counties across eight states; its large observational scope does not alone identify causal effects. [Eiermann 2024 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Algorithmic%20Risk%20Scoring%20and%20Welfare%20State%20Contact%20Among%20US%20Children.md).

- The pretrial advice experiment analyzes 1,891 first-hearing cases with twelve-month follow-up from its first assignment year; causal interpretations retain the study's counterfactual assumptions. [Imai / Jiang 2023 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Experimental%20evaluation%20of%20algorithm-assisted%20human%20decision-making%20application%20to.md).

- The multistage child-protection study tracks 519,056 calls and 291 screeners, with 189,677 screened-in calls reaching investigators; gains at one stage do not measure total-system gains. [Baron / Dobbie 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Human%20Decisions%20and%20Machine%20Predictions%20in%20Multistage%20Systems.md).

- The child-protection score trial changes visibility after screening, preserves supervisor discretion and analyzes 4,752 child referrals, 2,422 families and 34 investigators. [Baron / Ghosh 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Predictive%20Risk%20Scores%20in%20the%20Public%20Sector%20Experimental%20Evidence%20from.md).

### Discretion and organizational practice

- Binding the Future studies rule-based public-agency allocation using 29 interviews, documents and observation in a unit with 60 workers and two managers; it is not an ML deployment study. [Lammi 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Binding%20the%20Future%20Participatory%20Algorithmic%20Configuration%20and%20the%20Narrowing%20of.md).

### Inventories and observation windows

- OECD's two hundred government-AI cases span eleven functions and are explicitly not generalisable; a case inventory does not establish adoption rates. [OECD 2025 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Governing%20with%20Artificial%20Intelligence.md).

- Government Unstuck receives 42 country responses on arrangements as of January 1, 2026, coordinated by officials; these differ from the separately discussed citizen-trust survey. [OECD 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/Government%20Unstuck%20The%20Next%20Frontier%20of%20Government%20Transformation.md).

- SBA OIG's review ends April 30, 2026 and excludes testing AI systems; September publication does not supply a later observation window or operational-performance test. [U.S. Small Business Administration Office of Inspector General 2026 f1](../sources/AI%20policy%20and%20governance/2026-10-14/SBA%E2%80%99s%20Progress%20on%20Implementing%20Federal%20Artificial%20Intelligence%20Requirements.md).

## Views

- Mehmood, Goessmann and Ash · Generative AI "can raise public-sector productivity", but gains may depend on targeted training that steers use to tasks the tool suits. The library's reader counters that this is context-specific output evidence, insufficient to show fairness, correctness or litigant welfare unchanged. · Randomised, near-national; authors built the tool; one year of outcomes · [Courts v1, v2](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md); Full text PDF p. 1

- Bansak and colleagues · Favour wider deployment of algorithmic matching and predict larger gains if constraints are relaxed. The library reader counters that those extensions need testing and employment is not overall welfare. · Developers; strong design for the tested claim only · [Matching v1, v2](../sources/AI%20policy%20and%20governance/2026-10-13/AI-based%20matching%20improves%20refugee%20employment%20in%20a%20double-blind%20randomized%20trial.md)

- Mehmood, Naseer, Chen · AI training influences officials' attitudes and public-service capacity; the land-record mechanism is suggestive. · Randomised; one team; working paper · [AI training v1](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md)

- Dub and McDonald (GDS) · The evidence supports opening GOV.UK Chat more widely; it beats consumer assistants on government questions (no comparison data given). · Product team on its own service · [GOV.UK Chat v1](../sources/AI%20policy%20and%20governance/2026-10-12/5%20things%20we%20learned%20testing%20GOV.UK%20Chat%20-%20an%20AI%20assistant%20for%20government.md)

- GDS (Copilot trial) · Copilot shows "potential for significant time savings"; benefits depend on training and constant human oversight; the trial's limitations did not change the outcome (no analysis given). · Implementer on its own programme · [Copilot x-gov v1, v2, v3](../sources/AI%20policy%20and%20governance/2026-10-12/Microsoft%20365%20Copilot%20Experiment%20-%20Cross-Government%20Findings%20Report.md)

- HMRC · Its lower figure reflects a "deliberately cautious methodology"; results were "largely positive"; tailored training is the main gap. · Department planning wider rollout · [HMRC v1, v2](../sources/AI%20policy%20and%20governance/2026-10-12/Evaluating%20the%20Impact%20of%20Microsoft%20Copilot%20in%20HMRC.md)

- HM Treasury and Evaluation Task Force · Evaluators should "strongly consider" experiments, since digital delivery controls who gets AI and when; evaluation must be built in and repeated. · Central evaluation function; no commercial interest · [HMT v1, v2](../sources/AI%20policy%20and%20governance/2026-10-12/Guidance%20on%20the%20Impact%20Evaluation%20of%20AI%20Interventions.md)

- Independent Water Commission · Its AI tool's outputs aligned well enough with human analysis to use it (no figures). · Body defending its own process · [Water v1](../sources/AI%20policy%20and%20governance/2026-10-12/Independent%20Water%20Commission%20Call%20for%20Evidence%20-%20Final%20Summary%20of%20Responses.md)

- Reddy and Panicker (Takshashila) · Beneficial diffusion needs four conditions: task reliability, service access, complementary capital and permissions. Falling inference prices cannot supply local data, interfaces, integration or redress. Trials should compare current practice, workflow reform without AI, and reform with AI, to separate the model's effect from ordinary reorganisation. They favour accredited evaluators, migration rights and open-weight procurement. · Think-tank proposal; no Indian trial or cost-effectiveness ranking · [India f1, f2, v1](../sources/AI%20policy%20and%20governance/2026-10-13/Why%20and%20How%20India%20Should%20Accelerate%20AI%20Diffusion.md)

- Pozniak (Belfer Center) · Statecraft splits into six overlapping task families (setup, research, analysis, strategy, execution, monitoring); representation, inference and evaluation are distinct problems because institutions change, counterparts hide preferences and success is contested. The task-to-method mapping is "a set of hypotheses". · Conceptual; first output of a new project; no deployment · [Statecraft f1, f2, v1](../sources/AI%20policy%20and%20governance/2026-10-13/A%20Conceptual%20Framework%20for%20AI-Augmented%20Statecraft.md)

## Contradictions

- **Copilot time saved: 26 minutes a day or 60 minutes a week?** GDS reports 26 minutes a day ([Copilot x-gov f4](../sources/AI%20policy%20and%20governance/2026-10-12/Microsoft%20365%20Copilot%20Experiment%20-%20Cross-Government%20Findings%20Report.md)); HMRC, whose Phase III was part of the same trial, about 60 minutes a week ([HMRC f3](../sources/AI%20policy%20and%20governance/2026-10-12/Evaluating%20the%20Impact%20of%20Microsoft%20Copilot%20in%20HMRC.md)). Organizer arithmetic: 26 minutes a day over five days is about 130 minutes, roughly twice HMRC's figure. HMRC credits its cautious method ([HMRC v1](../sources/AI%20policy%20and%20governance/2026-10-12/Evaluating%20the%20Impact%20of%20Microsoft%20Copilot%20in%20HMRC.md)). Both are self-reports without a comparison group.

- **Same 83%, different measures.** Cross-government "adoption peaked at 83%" counts anyone with one interaction in 30 days ([Copilot x-gov f3](../sources/AI%20policy%20and%20governance/2026-10-12/Microsoft%20365%20Copilot%20Experiment%20-%20Cross-Government%20Findings%20Report.md)); HMRC's 83% is staff who used their licence at all ([HMRC f5](../sources/AI%20policy%20and%20governance/2026-10-12/Evaluating%20the%20Impact%20of%20Microsoft%20Copilot%20in%20HMRC.md)).

- **Did the JudgeGPT gains cost quality?** The authors say appeals "if anything, decline slightly" and writing quality held (Full text PDF p. 4). The library note records that appeals measure contestation rather than reversal, that the decline weakens after multiplicity correction, and that reversals may take years to observe ([Courts note](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md), Methods and limits).

- The Water Commission asserts "a high level of alignment" but reports no figures ([Water v1, f3](../sources/AI%20policy%20and%20governance/2026-10-12/Independent%20Water%20Commission%20Call%20for%20Evidence%20-%20Final%20Summary%20of%20Responses.md)).

- The cross-government Copilot report counts respondents across 14 professions against 15 in the trial ([Copilot x-gov note](../sources/AI%20policy%20and%20governance/2026-10-12/Microsoft%20365%20Copilot%20Experiment%20-%20Cross-Government%20Findings%20Report.md), Methods and limits).

- The Pakistan training paper puts the citizen-rating gain at about 15% on p. 24 and 10% in its conclusion ([AI training note](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md), Methods and limits). Its title says "State Capacity", but its checked outcomes are funding requests ([AI training f2](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md)).

## Key numbers

- JudgeGPT trial · 1,559 judges, 118 courts, ~half of Pakistan's trial judges · [Courts f1](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md); Full text pp. 1–2

- Court cases resolved at median district exposure · +6.3% (~1,848 per district-year), one year · [Courts f2](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md); Full text p. 4

- Refugee matching, months employed · +2.19 points (95% CI .05–4.33) on a 22.3% control mean; 2,000 cases · [Matching f2](../sources/AI%20policy%20and%20governance/2026-10-13/AI-based%20matching%20improves%20refugee%20employment%20in%20a%20double-blind%20randomized%20trial.md)

- AI training on digitisation requests (Pakistan) · Probability +.136 (SE .0589); amount +PKR 69,560 (SE 34,052); n = 301 · [AI training f1](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md)

- GOV.UK Chat · 10,136 web users, 23,838 questions; accuracy 76% → 90% (base not given); 508 jailbreak attempts blocked · [GOV.UK Chat f1, f3, f5](../sources/AI%20policy%20and%20governance/2026-10-12/5%20things%20we%20learned%20testing%20GOV.UK%20Chat%20-%20an%20AI%20assistant%20for%20government.md)

- Cross-government Copilot trial · 20,000 employees, 12 organisations, Sep–Dec 2024; 26 minutes a day self-reported · [Copilot x-gov f1, f4](../sources/AI%20policy%20and%20governance/2026-10-12/Microsoft%20365%20Copilot%20Experiment%20-%20Cross-Government%20Findings%20Report.md)

- HMRC Copilot · ~60 minutes a week self-reported; ~£50m a year of capacity from up to 50,000 licences · [HMRC f3, f4](../sources/AI%20policy%20and%20governance/2026-10-12/Evaluating%20the%20Impact%20of%20Microsoft%20Copilot%20in%20HMRC.md)

- Water Commission responses · 50,114 · [Water f1](../sources/AI%20policy%20and%20governance/2026-10-12/Independent%20Water%20Commission%20Call%20for%20Evidence%20-%20Final%20Summary%20of%20Responses.md)

## Open questions

No existing shared Q-note directly covers this subject. Which decision-support effects persist when measured with administrative outcomes and explicit welfare assumptions?

## Gaps

Advice accuracy, perceived control, case selection and administrative outcomes differ across studies; effects on public welfare and lawful discretion require their own measurements.

## Sources

- [AI Education as State Capacity: Experimental Evidence from Pakistan](../sources/AI%20policy%20and%20governance/2026-10-12/AI%20Education%20as%20State%20Capacity%20-%20Pakistan.md) · tier 1 · paper · 2024
- [Courts of Tomorrow: Evidence from a Nationwide Rollout of Generative AI](../sources/AI%20policy%20and%20governance/2026-10-13/Courts%20of%20Tomorrow%20Evidence%20from%20a%20Nationwide%20Rollout%20of%20Generative%20AI.md) · tier 1 · paper · 2026
- [Experimental evaluation of algorithm-assisted human decision-making: application to pretrial public safety assessment*](../sources/AI%20policy%20and%20governance/2026-10-14/Experimental%20evaluation%20of%20algorithm-assisted%20human%20decision-making%20application%20to.md) · tier 1 · paper · 2023
- [Governing with Artificial Intelligence](../sources/AI%20policy%20and%20governance/2026-10-14/Governing%20with%20Artificial%20Intelligence.md) · tier 1 · report · 2025
- [Predictive Risk Scores in the Public Sector: Experimental Evidence from Child-Protection Investigations](../sources/AI%20policy%20and%20governance/2026-10-14/Predictive%20Risk%20Scores%20in%20the%20Public%20Sector%20Experimental%20Evidence%20from.md) · tier 1 · paper · 2026
- [A Conceptual Framework for AI-Augmented Statecraft](../sources/AI%20policy%20and%20governance/2026-10-13/A%20Conceptual%20Framework%20for%20AI-Augmented%20Statecraft.md) · tier 2 · report · 2026
- [A Mixed-Methods Study of Policymakers’ Adoption of AI to Support Use of Research Evidence: Implications for Artificial Intelligence in Prevention Policy](../sources/AI%20policy%20and%20governance/2026-10-14/A%20Mixed-Methods%20Study%20of%20Policymakers%E2%80%99%20Adoption%20of%20AI%20to%20Support%20Use%20of%20Research%20Evidence.md) · tier 2 · paper · 2026
- [AI-based matching improves refugee employment in a double-blind randomized trial](../sources/AI%20policy%20and%20governance/2026-10-13/AI-based%20matching%20improves%20refugee%20employment%20in%20a%20double-blind%20randomized%20trial.md) · tier 2 · paper · 2026
- [Algorithmic Governance: Experimental Evidence on Citizens' and Public Administrators' Legitimacy Perceptions of Automated Decision‐Making](../sources/AI%20policy%20and%20governance/2026-10-14/Algorithmic%20Governance%20Experimental%20Evidence%20on%20Citizens'%20and%20Public%20Administrators'%20Legitim.md) · tier 2 · article · 2025
- [Algorithmic Risk Scoring and Welfare State Contact Among US Children](../sources/AI%20policy%20and%20governance/2026-10-14/Algorithmic%20Risk%20Scoring%20and%20Welfare%20State%20Contact%20Among%20US%20Children.md) · tier 2 · paper · 2024
- [Artificial intelligence in government: why people feel they lose control](../sources/AI%20policy%20and%20governance/2026-10-14/Artificial%20intelligence%20in%20government%20why%20people%20feel%20they%20lose%20control.md) · tier 2 · paper · 2026
- [Binding the Future: Participatory Algorithmic Configuration and the Narrowing of Discretion](../sources/AI%20policy%20and%20governance/2026-10-14/Binding%20the%20Future%20Participatory%20Algorithmic%20Configuration%20and%20the%20Narrowing%20of.md) · tier 2 · paper · 2026
- [Exploring the Role and Limitations of Generative AI in Policymaking: Initial Findings and Next Steps](../sources/AI%20policy%20and%20governance/2026-10-14/Exploring%20the%20Role%20and%20Limitations%20of%20Generative%20AI%20in%20Policymaking%20Initial%20Findings%20and.md) · tier 2 · report · 2026
- [Generative AI in public administration: evaluating a fine-tuned large language model for policy briefing notes](../sources/AI%20policy%20and%20governance/2026-10-14/Generative%20AI%20in%20public%20administration%20evaluating%20a%20fine-tuned%20large%20language%20model%20for.md) · tier 2 · paper · 2026
- [Government Unstuck](../sources/AI%20policy%20and%20governance/2026-10-14/Government%20Unstuck%20The%20Next%20Frontier%20of%20Government%20Transformation.md) · tier 2 · report · 2026
- [Guidance on the Impact Evaluation of AI Interventions](../sources/AI%20policy%20and%20governance/2026-10-12/Guidance%20on%20the%20Impact%20Evaluation%20of%20AI%20Interventions.md) · tier 2 · standard · 2024
- [Human Decisions and Machine Predictions in Multistage Systems](../sources/AI%20policy%20and%20governance/2026-10-14/Human%20Decisions%20and%20Machine%20Predictions%20in%20Multistage%20Systems.md) · tier 2 · paper · 2026
- [Microsoft 365 Copilot Experiment: Cross-Government Findings Report](../sources/AI%20policy%20and%20governance/2026-10-12/Microsoft%20365%20Copilot%20Experiment%20-%20Cross-Government%20Findings%20Report.md) · tier 2 · report · 2025
- [SBA’s Progress on Implementing Federal Artificial Intelligence Requirements](../sources/AI%20policy%20and%20governance/2026-10-14/SBA%E2%80%99s%20Progress%20on%20Implementing%20Federal%20Artificial%20Intelligence%20Requirements.md) · tier 2 · report · 2026
- [When Do Citizens Resist the Use of AI Algorithms in Public Policy? Theory and Evidence](../sources/AI%20policy%20and%20governance/2026-10-14/When%20Do%20Citizens%20Resist%20the%20Use%20of%20AI%20Algorithms%20in%20Public%20Policy%20Theory%20and%20Evidence.md) · tier 2 · paper · 2026
- [Why and How India Should Accelerate AI Diffusion](../sources/AI%20policy%20and%20governance/2026-10-13/Why%20and%20How%20India%20Should%20Accelerate%20AI%20Diffusion.md) · tier 2 · report · 2026
- [江宁“AI云务员”上线](../sources/AI%20infrastructure%20security/2026-10-17/Jiangning%20government%20-%20DeepSeek-R1%20671B%20local%20deployment%202025.md) · tier 2 · webpage · 2025
- [5 things we learned testing GOV.UK Chat: an AI assistant for government](../sources/AI%20policy%20and%20governance/2026-10-12/5%20things%20we%20learned%20testing%20GOV.UK%20Chat%20-%20an%20AI%20assistant%20for%20government.md) · tier 3 · post · 2026
- [Evaluating the Impact of Microsoft Copilot in HMRC](../sources/AI%20policy%20and%20governance/2026-10-12/Evaluating%20the%20Impact%20of%20Microsoft%20Copilot%20in%20HMRC.md) · tier 3 · report · 2026
- [Generative AI in public administration: A quasi-experimental analysis of bureaucratic productivity](../sources/AI%20policy%20and%20governance/2026-10-14/Generative%20AI%20in%20public%20administration%20A%20quasi-experimental%20analysis%20of%20bureaucratic.md) · tier 3 · paper · 2026
- [Independent Water Commission’s Call for Evidence - Final Summary of Responses](../sources/AI%20policy%20and%20governance/2026-10-12/Independent%20Water%20Commission%20Call%20for%20Evidence%20-%20Final%20Summary%20of%20Responses.md) · tier 3 · report · 2025
