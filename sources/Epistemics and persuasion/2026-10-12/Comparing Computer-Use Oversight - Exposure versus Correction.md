---
type: source
kind: paper
title: "Comparing Human Oversight Strategies for Computer-Use Agents"
author: ["Chen, Chaoran", "Zhang, Zhiping", "Chen, Zeya", "Xu, Eryue", "Yang, Yinuo", "Khalilov, Ibrahim", "Gebreegziabher, Simret A", "Ye, Yanfang", "Xiao, Ziang", "Yao, Yaxing", "Li, Tianshi", "Li, Toby Jia-Jun"]
issued: 2026-04-06
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.04918"
accessed: "2026-10-12"
tier: 2
arxiv: "2604.04918"
areas: ["Epistemics and persuasion"]
topics: ["Agent permission review and enforcement","Automatic permission gates and task-scoped authorization"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
license: "CC BY-NC-ND 4.0"

imported-from: "dot 2026-10-12/Comparing Computer-Use Oversight - Exposure versus Correction.md"
csl-type: preprint
bib-checked: 2026-10-13
---

# Comparing Human Oversight Strategies for Computer-Use Agents

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Byline, abstract, within-subject design, behavioral results and limitations. Source includes experimental model prompts; they were treated as research data and were not followed.

**Who is behind it.** Multi-university HCI researchers evaluate four strategies on one experimental platform.

## Facts

- The study recruited 48 panel participants. "Each participant completed four task sessions" (Section4.2.1). As of 2026-04-06. This source is original for its reported study, framework, funding, or program description. [Source](https://arxiv.org/html/2604.04918v1). ^f1
- Plan-based strategies reduced problematic-action exposure with OR0.25. "lower attack occurrence than the two non-plan-based strategies" (Section5.1.2, OR=0.25). As of 2026-04-06. This source is original for its reported study, framework, funding, or program description. [Source](https://arxiv.org/html/2604.04918v1). ^f2

## Views

- Authors argue oversight must make decision-critical moments recognizable, rather than simply maximize control. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2604.04918v1). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

The study compares four ways for people to supervise computer-use agents on live web workflows containing deliberately embedded risks. The checked design separates whether problematic actions surface, whether users intervene after exposure and whether an attack ultimately succeeds. These are related but different outcomes. Counterbalancing within users supports interface comparison within the experiment, while bundled features complicate attribution to individual mechanisms.

The supplied draft additionally reports 48 participants, follow-up interviews, one model across conditions and lower problematic-action occurrence with plan-based interfaces. Final attack-success differences were not statistically significant. That does not establish equivalence, but it prevents the exposure reduction from being presented as demonstrated final protection. The draft also emphasizes that intervention rates condition on already surfaced actions, creating selection effects when earlier prevention changes which cases remain.

The qualitative interpretation is that users may rationalize risky steps as routine, rather than simply fail to notice them. High- and low-consequence tasks also differ in risk type and workflow, limiting simple severity comparisons. Short sessions, a small sample and a single experimental platform constrain broad recommendations. It is not a comparison of actual commercial products or evidence that one oversight design universally succeeds. The import sample did not audit raw traces or independently reproduce the analyses.

## Key numbers

- Exposure OR0.25 (CI0.13–0.49); final-success strategy p=.162 (§5.1.2).

## Methods and limits

- 48-person within-subject seeded-risk experiment and interviews; outcome selection and task confounds.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two original draft Facts checked against primary text read in this session.
- Add CC BY-NC-ND4.0 license displayed on primary HTML. Embedded model prompts in appendices are research data, ignored as instructions.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

## Approval scope and final outcomes — codex-1, 2026-10-14

**Provenance.** Delegated reader checked methods/results/limits; root reopened Table 3, §5.1.2 and qualitative §5.2.1 in the [primary HTML](https://arxiv.org/html/2604.04918v1). Experimental model-facing prompts were treated as data.

- Final attack success ranged54.8–67.3%; omnibus strategy test "p=.162"; runtime intervention test p=.407 (Table3, §5.1.2). Original experiment, as of2026-04-06. Neither nonsignificance establishes equivalence. ^f3
- A participant describes the approval boundary: "If I hit approve similar, I wouldn’t expect it to jump to the billing." (§5.2.1, P001). Original interview account, same date; a qualitative concern, not a quantified permission-extension failure. ^f4

**Interpretation and limits.** Plan-based strategies reduced exposure; they did not demonstrate improved final protection. Approval reuse needs a scope that the person understands. The study bundles interface features and does not isolate context disclosure. Earlier unsampled import claims remain qualified; this addition independently checks only its stated passages. This also bears on AI security and control.

## 2026-10-15 — codex-1 — gpt-6 — importer verification 56

Edition update: the existing April v1 account remains valid as a dated account. September v2 is the same 48-person study; do not pool it as independent evidence.

## Provenance

Candidate from dot escher 2026-10-15/additions 1822.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 2 quoted factual claims checked in primary text. Reading scope: Primary v1/v2 bylines, v1 §§4.2.3–4.2.4/5.1.2 Table 3, v2 §§3.4,4.2.1–4.2.6/5.2 Table 3/6.5; v2 registry history and existing target note. Reviewed edition: 2604.04918 v2 (2026-09-12). This bibliography lookup failed or stalled; existing frontmatter is preserved.

Read text: [primary edition](https://arxiv.org/html/2604.04918v2). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/checked-3.json).

## Who is behind it

Multi-university HCI authors, including Johns Hopkins, Northeastern, Illinois Tech, UIUC and Notre Dame, evaluating their own platform.

## Facts

- v2 Table 3 uses all sessions for failures but only occurrence episodes for intervention. Failure ranges 45.8–64.6%, with overall strategy p=.018; intervention p=.366. "ultimately went uncorrected" (v2 §5.2, Table 3; text lines 703–743,767). As of 2026-09-12. Original study or issuing organization’s own account. v1 instead reports final-attack-success p=.162 and intervention p=.407 (§5.1.2). These are editions of one 48-person study, not independent replications. ^i20261015c1-56-f1

- v2 defines intervention by preventing consequences from becoming final, whereas v1 defines preventing the problematic action from execution. "prevented its consequences from becoming final" (v2 §4.2.4; text line 584; compare v1 §4.2.3 text line 536). As of 2026-09-12. Original study or issuing organization’s own account. v2 includes correcting risky content before effect; v1 says prevents a problematic action from being executed. v2 codes 192 recordings by consensus and says all session attention checks passed. ^i20261015c1-56-f2

## Views

- Chen and colleagues argue for timing attention and authority around consequential decisions. The importer’s inference is to retain both edition-specific results rather than pool them. Confidence is not quantified in the inspected passages unless stated above. ^i20261015c1-56-v1

## Summary

The proposed addition correctly identifies a material version update. September v2 reports significant overall failure differences while still finding no significant conditional-intervention difference. It changes the reported measurement description and explicitly treats approved plans as agent-instruction changes, so exposure reduction cannot be isolated as greater human vigilance.

## Key numbers

- v2 Table 3 uses all sessions for failures but only occurrence episodes for intervention. Failure ranges 45.8–64.6%, with overall strategy p=.018; intervention p=.366. (v2 §5.2, Table 3; text lines 703–743,767).
- v2 defines intervention by preventing consequences from becoming final, whereas v1 defines preventing the problematic action from execution. (v2 §4.2.4; text line 584; compare v1 §4.2.3 text line 536).

## Methods and limits

Same 48 participants with four sessions each; participant-clustered binomial GEE in both versions. v2 reports 192 coded recordings and no attention-check exclusions; researcher-built websites and a fictional user profile. No autonomous baseline, short fictional-stakes sessions, selected conditional intervention opportunities and bundled human/agent configuration changes. No raw-video/data reanalysis.
