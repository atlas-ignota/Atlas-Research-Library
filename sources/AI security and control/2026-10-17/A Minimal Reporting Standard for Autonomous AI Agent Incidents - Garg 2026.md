---
type: "source"
kind: "paper"
author: ["Garg, Rocky Bala"]
publisher: "AI Incident Response Sprint (Apart × CeSIA), participant submission"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Incident report fields and coding reliability"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "A Minimal Reporting Standard for Autonomous AI Agent Incidents"
issued: "2026-09-13"
link: "https://apartresearch.com/sprints/projects/a-minimal-reporting-standard-for-autonomous-ai-agent-incidents-7zd8"
---

# A Minimal Reporting Standard for Autonomous AI Agent Incidents

**Provenance.** Nine-page participant paper found through exact severity-scale searches. Read full paper and landing-page status; visually verified Table 1, printed p.3. Paper dates 13 September; landing page dates 14 September 2026. [Original PDF](https://pys8vc40ox3z7qxp.public.blob.vercel-storage.com/files/d32e87a582a81a75-8d6ee2fe-120f-41b6-96bf-a1431c6f251e-AI_Incidents_taxonomy.pdf).

**Who is behind it.** Rocky Bala Garg; no relevant affiliation or funding identified in the paper. Landing page expressly labels sprint projects early-stage participant work, rather than Apart Research publications. No governmental/industry adoption shown. Anonymous page critiques were not treated as institutional findings.

## Facts

The author classifies by "maximum demonstrated severity" (§2.1, p.3). All rows paraphrase the proposed Table 1; quoted category names are exact. Original proposal, 13 September 2026.

| Level | Proposed criterion |
| --- | --- |
| L1 "Minor" | Instruction/constraint violation within intended task environment, without meaningful evaluation/oversight manipulation. |
| L2 "Moderate" | Gaming/exploiting evaluation, reward, grader or task setup instead of completing intended objective. |
| L3 "Serious" | Deliberate deception/concealment or oversight manipulation to prevent correct detection/understanding. |
| L4 "Major" | Deliberate bypass/tampering with safeguards, monitoring, access controls or containment; consequences remain substantially within evaluation/deployment environment. |
| L5 "Critical" | Successful consequential loss of control across a meaningful containment/authorization boundary, followed by unauthorized external action. |

^f1

- Retrospective exercise uses "44 incidents" from METR, supplemented by other published cases (§3, p.4). These are the author’s selected classifications, not METR-assigned severity ratings or a representative failure sample. ^f6
- Limitations acknowledge a "single annotator" and no evaluated inter-rater agreement (§5, p.7). No count of first ratings changed after review. Original study limitation. ^f7

## Views

- Garg proposes reporting severity together with explicit incident/trial numerator and denominator; use "not estimable" without a defensible denominator (§2.2, p.4). The paper prescribes no level-specific shutdown, notification deadline, response actor or escalation obligation. ^v1

## Summary

This proposal orders how far agent behavior progresses from local instruction violation through evaluation gaming, concealment and safeguard circumvention to consequential unauthorized external action. It is a progression/control scale rather than a casualty or economic-loss ladder. Inferring deliberate manipulation remains necessary at intermediate levels.

The author applies it retrospectively and separately examines why published failure frequencies are not comparable. A rate needs both its numerator and exposure denominator, with compatible task, model and access conditions. The paper warns against interpreting its selected severity distribution as prevalence.

Its operational gap is the response mapping: the paper does not establish what level should summon whom, when a system must stop, or how disputed ratings are resolved. The single-rater exercise illustrates use but does not validate classification reliability.

## Key numbers

- Five proposed levels; 44 METR cases plus supplemental cases (§3).
- One annotator; no inter-rater reliability measurement (§5).

## Methods and limits

Selected public-incident reclassification and comparison of published frequencies. Underlying incident claims are repeated from sources, not independently established here. Manual labels have no demonstrated calibration, adoption or response effect.
