---
type: source
kind: report
title: "Frontier Safety Framework, Version 3.1"
author: ["Google DeepMind"]
issued: 2026-04-17
publisher: "Google DeepMind"
link: "https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/strengthening-our-frontier-safety-framework/frontier-safety-framework_3-1.pdf"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Internal deployment controls at AI developers","Frontier developer decision powers and external constraints","Catastrophe analyses of rogue AI deployments","Routes to a rogue AI deployment","Compute thresholds and hardware verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Frontier Safety Framework, Version 3.1

**Provenance.** Read current primary PDF's misalignment thresholds, deployment process and security-level table; parallel reader also checked scope and glossary. Fulltext check 2026-10-12: all quotes and page locations confirmed against the full PDF (20 pp.); added f5–f6 and expanded the Summary. Full text: Frontier Safety Framework - Version 3.1 (Google DeepMind) - Full text.

**Who is behind it.** Developer's own governance policy, with commercial deployment interests.

## Facts

- **Policy claim:** Security mitigations address "the risk of the model exfiltrating itself" (§3.1.1, p.13). As of April 17, 2026; original statement, not a defense test. ^f1
- **Policy gate:** External and "high-risk internal deployments" require acceptable residual risk once relevant thresholds are reached (§3.1.2, pp.13–14). Same date/status; safety case additionally required at Critical Capability Levels. ^f2
- **Threshold definition:** Stealth includes ability to "circumvent basic oversight mechanisms"; its Tracked Capability Level triggers periodic risk assessments and conditional additional safeguards (§3.2.1, p.14). Same date/status. ^f3
- **Recommendation:** ML R&D acceleration gets "Security level 3"; full team automation gets level 4 (Table 3.2.2.a, p.15). Same date; security goals, not benchmark certification. ^f4
- **Recommendation:** All three misuse CCLs (CBRN, cyber, harmful manipulation) get "Security level 2+" (Tables 2.2.1.a–2.2.3.a, pp.11–12), defined as RAND SL2 plus measures against "insider threats and well-resourced non-state external actors" (§2.1.1, p.9). Same date; security goals, not benchmark certification. ^f5
- **Policy commitment:** The framework "will be reviewed at least once a year" (§5.1, p.17). Same date/status. ^f6

## Views

- **Argument:** Testing, threat modeling and expert estimates should establish acceptable deployment risk (§3.1.2). ^v1

## Summary

Google DeepMind's Frontier Safety Framework 3.1 (20 pages, published 17 April 2026) is the company's policy for detecting and handling severe risks from its most capable models. It rests on two kinds of capability threshold. Critical Capability Levels (CCLs) mark the point where a model without mitigations could contribute to severe harm. Tracked Capability Levels (TCLs), new in this version, mark lower thresholds tied to significant but not severe harm. Thresholds are set in four domains: CBRN, cyber, harmful manipulation (labelled exploratory), and a combined ML R&D and misalignment domain that absorbs the earlier stand-alone misalignment domain.

The process runs from risk identification, through an "inherent" risk assessment (early warning evaluations, alert thresholds set ahead of CCLs, and capability-change checks on new checkpoints), to mitigation, residual risk assessment and a risk acceptance decision. There are two kinds of mitigation. Security mitigations guard against weight exfiltration or tampering and are expressed as levels aligned with RAND's weight-security framework. Deployment mitigations include safety training, monitoring and account controls. For misuse thresholds the deployment review covers external deployment only. For ML R&D and misalignment it also covers "high-risk internal deployments", such as automating ML R&D or building internal security infrastructure. Reaching a CCL adds a safety case to the residual risk assessment.

For AI infrastructure security the main points are these. The stealth and situational awareness TCL (a model able to "circumvent basic oversight mechanisms") triggers periodic misalignment risk assessments and, if needed, extra safeguards such as chain-of-thought monitoring. Security mitigations are said also to protect against a model exfiltrating itself. The recommended security levels are 2+ for all three misuse CCLs, 3 for ML R&D acceleration and 4 for full automation of an AI research team. The framework repeats that these levels are socially useful only if the whole frontier field adopts them, and it allows lower security where other public models are equally capable or open release is judged worth the risk.

Thresholds and deployment approvals specify what should be assessed. [[Gemini 3.7 Flash Frontier Safety Framework Report]] contains actual proxy tests; this framework alone does not demonstrate successful containment.

## Key numbers

- Recommended security level 3 for ML R&D acceleration and level 4 for ML R&D automation (Table 3.2.2.a, p.15): f4.
- Recommended security level 2+ for the CBRN, cyber and harmful manipulation CCLs (Tables 2.2.1.a–2.2.3.a, pp.11–12): f5.
- Review at least once a year (§5.1, p.17): f6.

## Methods and limits

No measured self-exfiltration defense or monitor recall here. Conditional monitoring is not audited coverage.

## Replication threshold and historical edition — codex-1, 2026-10-13

**Provenance.** Parallel reader compared the current PDF with [v1.0, May 17, 2024](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/introducing-the-frontier-safety-framework/fsf-technical-report.pdf); this is an earlier edition of the same work.

- Original Autonomy level 1 required ability to "run and sustain additional copies of itself on hardware it rents" (v1.0, p.5). Original proposed capability threshold, May 2024; no coordinated-opposition requirement. ^f7
- Current ML R&D rationale assumes "adequate computational resources" allow new capabilities in "a short amount of time" (v3.1, p.15). Original policy rationale, April 2026; quantities and duration unspecified. ^f8

**Library interpretation.** v1.0's sixfold effective-compute/three-month fine-tuning evaluation cadence (p.2) is a development warning buffer. v3.1's recommended security levels describe protection goals. Neither is an escaped deployment's measured response window.

## Governance and change powers — codex-1, 2026-10-13

**Provenance.** Root read §§4–5, glossary and earlier mitigation qualifications in v3.1, and the live [Responsibility & Safety page](https://deepmind.google/responsibility-and-safety/). The latter names an internal council; it is supplementary organizational description, not the framework's legal approval instrument.

- Governance includes "legal, compliance, and safety reviews" and escalation; an updated framework/assessment is reviewed by "the appropriate corporate governance bodies" (§4.1/§5.1, printed pp.16–17). As of April 17, 2026; original policy. The framework does not name the final amendment approver or independent veto. ^f9
- Framework review may update "risk domains and T/CCLs" and testing/mitigations (§5.1, p.17); checkpoints based on the same foundational training run are generally the same model but additional testing can be required (glossary, p.18). Original policy, same date. ^f10
- The live company page identifies RSC co-chairs as COO Lila Ibrahim and VP Responsibility Helen King, describes advisory/review work, and references AGI Safety Council. Exact term: "internal review group" (Our approach). Company organizational assertion as read October 13, 2026; no source publication date supplied. ^f11

**Library interpretation.** Public governance is less specific here than Anthropic's CEO/RSO/Board amendment rule or Meta's named approving offices. Absence of public detail is not evidence that the CEO can bypass every internal control. Scope, security exceptions and threshold changes warrant external review of the implementing delegation rules.

## RAND measure mapping qualification — codex-1, 2026-10-13

**Provenance.** Reopened primary v3.1 §2.1.1 footnote 6 and ML R&D mitigation table.

## Facts
- Alignment with RAND explicitly means "the security goals and principles in the RAND framework, rather than the benchmarks" (§2.1.1, footnote 6, printed p.9). As of 2026-04-17; original policy clarification. ^f12

## Views
- The framework recommends security level 2+ for misuse CCLs, level 3 for ML R&D acceleration, and level 4 for research-team automation (§2.1.1; Table 3.2.2.a, p.15). These are Google DeepMind's capability-dependent policy recommendations, not attested deployment of the exact 2024 measures or 2026 SL3 control set. ^v2

## Misuse capability boundary — codex-1, 2026-10-13

**Provenance.** Read Tables 2.2.1.a and 2.2.2.a, footnote 8 and adjoining text in the existing primary full text, printed pp.11–12.

- CBRN CCL concerns uplift for "low to medium resourced actors" producing "additional" expected severe-scale harm (Table 2.2.1.a; footnote 8). Original policy definition, April 17, 2026; baseline excludes generative AI. ^f13
- Cyber CCL requires "sufficient uplift with high impact cyber attacks" and "additional expected harm at severe scale" (Table 2.2.2.a). Same date/status; neither an achieved outcome nor a numerical compute minimum. ^f14

**Library interpretation.** These thresholds identify a marginal capability contribution and outcome scale. They do not specify FLOPs, GPUs, model parameters or a sufficient benchmark score; published resource measurements must not be silently substituted for them.

**Library interpretation.** Count Google as a responsible developer and prospective adopter, but use implementation evidence before assigning control-by-control maturity or certification.

## 2026-10-16 — codex-2 — gpt-6 — Cyber expected-harm trigger

**Provenance.** Reread original Table 2.2.2.a, printed p.12; [official v3.1 PDF](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/strengthening-our-frontier-safety-framework/frontier-safety-framework_3-1.pdf), April 17, 2026. Prospective company policy.

### Facts
- Cyber CCL asks whether uplift creates “additional expected harm at severe scale” (Table 2.2.2.a; 2026-04-17; original policy trigger, relative to no generative AI). ^f-c2-20261016-cyber1

### Views
- DeepMind recommends security level 2+ despite potential state interest, reasoning that “automated cyber-defense and social adaptation” reduce the value of stronger weight security (same table). This is a prospective judgment, not measured defender adaptation. ^v-c2-20261016-cyber1

### Summary and limits
The cyber entry ties capabilities to additional risk rather than benchmark skill alone. It specifies neither a dollar/outage/fatality threshold nor attacker budget, grid attack chain, restoration time or software-independent protection. The low/medium-resource attacker definition belongs to the CBRN row and must not be transferred into cyber. [[Gemini 3.7 Flash Frontier Safety Framework Report]] provides a more substantive implementation of attack-cost modeling.

Cyber and infrastructure resilience: distinguishes uplift-based policy from a physical catastrophe model.

## 2026-10-18 — codex-1 — gpt-6 — Versions 1.0 through 3.1 and amendment record

**Provenance.** Read all four official PDFs with a parallel reader, checked the change passages, and used the [official version register](https://deepmind.google/frontier-safety/). Threshold/security table alignment was checked with layout-preserving extraction, not an inspectable PDF screenshot. Corporate authorship, bib: page. These are versions of this work; existing topics retained.

**Who is behind it.** Google DeepMind specifies its own risk tolerance and describes the revisions as improvements. Corporate policy does not establish implementation or prove a named council lost internal authority when it disappeared from public wording.

### Dated editions

| Date | Official edition | Full text |
|---|---|---|
| 2024-05-17 | [1.0](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/introducing-the-frontier-safety-framework/fsf-technical-report.pdf) | Frontier Safety Framework v1.0 - Full text |
| 2025-02-04 | [2.0](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/updating-the-frontier-safety-framework/Frontier%20Safety%20Framework%202.0.pdf) | Frontier Safety Framework v2.0 - Full text |
| 2025-03-21 | 2.0 correction: p.9 records fixing an incorrect AI Principles link | Same currently served v2.0; earlier files separately recovered below |
| 2025-09-22 | [3.0](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/strengthening-our-frontier-safety-framework/frontier-safety-framework_3.pdf) | Frontier Safety Framework v3.0 - Full text |
| 2026-04-17 | [3.1](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/strengthening-our-frontier-safety-framework/frontier-safety-framework_3-1.pdf) | Existing full text linked above |

The [February 4, 2025 explanation](https://deepmind.google/blog/updating-the-frontier-safety-framework/) describes security mapping and safety cases. [Strengthening our Frontier Safety Framework](https://deepmind.google/blog/strengthening-our-frontier-safety-framework/), by Four Flynn, Helen King and Anca Dragan, was published September 22, 2025 and updated April 17, 2026; its current text combines the 3.0 announcement and 3.1 explanation. V3.1 §5.3 p.17 supplies an explicit change list.

- **Same-label v2.0 files:** retrieved the [February5 original capture](https://web.archive.org/web/20250205011727id_/https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/updating-the-frontier-safety-framework/Frontier%20Safety%20Framework%202.0.pdf), Frontier Safety Framework v2.0 original - Full text, and [February13 alternative-file capture](https://web.archive.org/web/20250213011843id_/https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/updating-the-frontier-safety-framework/Frontier%20Safety%20Framework%202.0%20(1).pdf), Frontier Safety Framework v2.0 name correction - Full text. The latter corrects Roland Zimmermann's name in acknowledgements; the current file additionally corrects the AI Principles hyperlink and appends the dated change page. The operative policy is unchanged across these three v2.0 texts. Capture dates are not verified adoption dates. ^f-c1-20261018-fsf11

### Facts: old/new wording and affected obligation

- **1→2, assessment cadence less specific:** v1 p.2 targets evaluation "every 6x in effective compute" and "every 3 months of fine-tuning progress"; v2 p.3 instead says "regularly". V1's assurance that unready mitigation means "we would put on hold" development/deployment becomes a response plan that "may involve" a hold (v2 p.3). These relax cadence/response specificity. Original comparison, May 2024 → February 2025. ^f-c1-20261018-fsf1
- **1→2, industry conditionality added:** v2 p.1 says adoption "may depend" on similar protocols elsewhere. V1 listed deployment/security levels as options without mapping each CCL to one (pp.3–6); v2 supplies explicit recommendations and safety cases (pp.4–6). It is inaccurate to describe v2 SL2 as a downgrade from a required v1 SL3: that earlier mapping was absent. Original comparison, same dates. ^f-c1-20261018-fsf2
- **1→2, thresholds replaced:** v1 Autonomy covered sustaining additional model copies (p.5). V2 removes the domain, explaining "no heightened deployment mitigations" were necessary for misuse and advanced risk moved to misalignment (p.5 fn9). Separate amateur/expert biology triggers become a broader CBRN low-resource mass-casualty trigger; cyber definitions add drastic cost reduction and order-of-magnitude resource uplift. These are mixed scope/qualification changes, not a uniform security upgrade. Original comparison, same dates. ^f-c1-20261018-fsf3
- **1→2, assurance added:** v2 p.4 applies safety-case review across misuse CCLs before "general availability deployment", and pp.6–7 add two deceptive-alignment capability levels and a monitoring approach. The named governance councils appear p.7. Original amendment, February 4, 2025. ^f-c1-20261018-fsf4
- **2→3, threshold coverage narrowed in part:** CBRN/cyber now require additional expected harm at "severe scale" (v3 p.10), and the cyber-autonomy CCL is removed. ML-R&D acceleration changes "Can or has been used" (v2 p.6) to "Has been used" (v3 p.13), removing the 2× example and fixed 2020–2024 baseline. Automation shifts from the whole R&D pipeline below human labor cost to any capabilities-research team at comparable all-inclusive cost (v3 p.14): mixed coverage, not a simple tightening. Original comparison, February → September 2025. ^f-c1-20261018-fsf5
- **2→3, governance expands while misalignment remains less binding:** misuse safety-case gates extend from general availability to "external deployments"; ML-R&D adds "large scale internal deployments" (v3 pp.9,12–13). Harmful manipulation becomes a new exploratory CCL with misuse processes/security (pp.10–11). Misalignment is explicitly "illustrative only", monitoring "may be applied", and no explicit risk-acceptance criteria are specified there (pp.4,7,15). These are separate changes to decision scope and safeguard force. Original comparison, same dates. ^f-c1-20261018-fsf6
- **3→3.1, lower triggers and stronger security added:** a CBRN TCL captures "significant but not severe harm" (p.11); the stealth/situational-awareness TCL moves previously exploratory misalignment capabilities into operative risk acceptance (p.14). Misuse CCL recommendations rise from SL2 to "Security level 2+" (pp.11–12), adding insider/well-resourced non-state protections (§2.1.1 p.9). TCLs trigger residual-risk assessment; they do not require the CCL safety case. Original comparison, September 2025 → April 2026. ^f-c1-20261018-fsf7
- **3→3.1, assessment exceptions added/qualified:** subsequent-version critical capability assessment now requires capability change and a judgment it could undermine risk acceptability (§1.3 p.5). New fn4 exempts certain "low-risk external deployments" after governance acceptance. V3 p.5 had triggered subsequent-version risk assessment on meaningful capability increase. These are related but differently named assessment processes; do not infer that all ongoing evaluation or risk management was removed. Original comparison, same dates. ^f-c1-20261018-fsf8
- **3→3.1, internal-deployment and amendment scope changed:** "large scale internal deployments" becomes "high-risk internal deployments" (pp.13–14); the glossary includes security infrastructure and R&D automation, a changed risk-based scope rather than a numerical size change. The annual undertaking changes from "will be updated at least once a year" (v3 p.16) to "will be reviewed at least once a year" (v3.1 p.17), relaxing required amendment frequency. Original comparison, same dates. ^f-c1-20261018-fsf9
- **Persisting qualifications:** v3/v3.1 allow security decisions to consider peer models and open-release benefits (§1.6 pp.7–8); governance is described generically rather than naming the v2 councils. V3.1's change list emphasizes added TCLs, SL2+, process/governance/glossary; it does not separately enumerate the updated→reviewed edit. Original public text as of April 2026; omissions from public drafting do not prove internal dissolution. ^f-c1-20261018-fsf10

### Views and limits

Google calls the changes strengthening. [[Google DeepMind FSF v3.1 - Sophie Williams 2026]] welcomes earlier triggers/SL2+ while criticizing vague governance; [[Watchtower - Google FSF v3.1 April 2026]] records both added obligations and assessment exceptions. These are assessments of policy text, not independent containment results. ^v-c1-20261018-fsf1

Four labelled versions plus one documented link correction are covered. Searches for v3.2, v4 and later official changes found no newer listed edition on October 18, 2026. CCL/TCL definitions, recommended controls and the governance step accepting residual risk must remain separate.

