---
type: source
kind: legislation
title: "21 CFR Part 312 — Investigational New Drug Application"
author: ["Food and Drug Administration"]
issued: 2025-04-01
publisher: "Code of Federal Regulations, Government Publishing Office"
link: "https://www.govinfo.gov/content/pkg/CFR-2025-title21-vol5/xml/CFR-2025-title21-vol5-part312.xml"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Testing-stage safety reporting and incident classification"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# FDA 21 CFR Part 312 — Investigational drug safety reporting

**Provenance.** Official 2025 annual CFR edition, read particularly §§312.1–2, 312.32, 312.56, 312.64 and 312.66 for testing-stage incident duties. eCFR returned a bot check; this is explicitly the April 1, 2025 edition, corroborated on the reporting architecture by FDA's December 2025 investigator guidance, rather than a claim to have audited every later amendment. Full text: FDA 21 CFR Part 312 - Investigational drug safety reporting - Full text.

**Who is behind it.** FDA's binding regulations, officially published by GPO. They prescribe duties; they do not measure compliance. The IND is an exemption from normal premarketing approval conditional on investigational safeguards, not a general exemption from safety oversight.

## Facts

- Investigational status is directly regulated: an effective IND is "exempt from the premarketing approval requirements" (§312.1(a)). Section 312.2(a) generally covers clinical investigations of relevant drugs; §312.2(b) lists specific exemptions, including qualifying studies of already marketed drugs and nonhuman/in-vitro research. As of the April 2025 edition; original legal text. ^f1
- The investigator must "immediately report to the sponsor any serious adverse event, whether or not considered drug related" (§312.64(b)), with a causality assessment. Nonserious events follow the protocol timetable; serious study endpoints normally follow the protocol unless there is evidence of a drug relationship. As of April 2025; original rule. ^f2
- The sponsor must notify FDA and all participating investigators "no case later than 15 calendar days after the sponsor determines that the information qualifies for reporting" (§312.32(c)(1)). The trigger covers serious unexpected suspected reactions, significant-risk findings from other studies and animal/in-vitro testing, and clinically important increases in serious suspected reactions. As of April 2025; original rule; the determination clock is distinct from first receipt. ^f3
- Unexpected fatal or life-threatening suspected reactions require FDA notice "no case later than 7 calendar days after the sponsor's initial receipt of the information" (§312.32(c)(2)). This seven-day clause names FDA; do not automatically give the investigator-distribution requirement the same clock. As of April 2025; original rule. ^f4
- The sponsor must "promptly investigate all safety information it receives" and submit relevant follow-up "as soon as the information is available" (§312.32(d)(1)–(2)). Newly recognized reportability has its own maximum of 15 calendar days after determination (§312.32(d)(3)). As of April 2025; original rule. ^f5
- An investigator must "promptly report to the IRB all changes in the research activity and all unanticipated problems involving risk to human subjects or others" (§312.66). This risk-based IRB channel is broader than confirmed drug-caused injury. As of April 2025; original rule. ^f6
- A sponsor determining an unreasonable and significant risk must discontinue affected investigations "in no event later than 5 working days after making the determination" (§312.56(d)); notify FDA, IRBs and all ever-participating investigators, and furnish FDA a full action report. As of April 2025; original rule. ^f7
- Filing is not automatically an admission: a report "does not necessarily reflect a conclusion" that the drug caused or contributed (§312.32(e)). As of April 2025; original rule. ^f8

## Views

- No separate policy opinion extracted. The AI-design inferences below are this reader's, not FDA recommendations for AI. ^v1

## Summary

Part 312 separates permission to test from permission to market. Safety learning is part of the permission to expose participants to an investigational drug. Investigators provide rapid, relatively broad local notifications to the sponsor; sponsors combine information across sites and studies, assess causality and unexpectedness, and distribute actionable serious-risk information to FDA and investigators. An IRB receives unanticipated risks to subjects or others through a parallel channel.

This is neither a mandate to expedite every unfavorable observation to FDA nor a requirement to wait for conclusive attribution. A suspected reaction requires evidence suggesting a reasonable possibility of drug causation. Significant findings from animal, in-vitro and outside studies can be reportable before a human injury occurs. Even an ordinary study endpoint becomes expedited-reportable when it meets the specified causal and unexpected-serious criteria. Sponsor review and investigation duties constrain the use of the determination-based fifteen-day clock.

For AI evaluations, the useful analogue is an explicit testing authorization with named evaluator and developer duties, a broad first-alert channel, a narrower external escalation threshold, and required follow-up. An escape or failure of containment may justify reporting as a risk event before damage is established. The regulation does not supply an AI threshold or an automatically appropriate deadline. It also illustrates how narrow exemptions must be specified, rather than inferred from the word research.

## Key numbers

- Immediately: investigator to sponsor for serious adverse events (§312.64(b)); statute does not convert that word into a fixed one-day limit.
- 15 calendar days maximum after sponsor reportability determination: standard IND safety report (§312.32(c)(1)); 7 calendar days after initial receipt: fatal/life-threatening unexpected suspected reaction to FDA (§312.32(c)(2)).
- 5 working days maximum after risk determination: discontinue affected trials (§312.56(d)).

## Methods and limits

- Close reading of an official annual legal edition, not a compliance study. Later FDA guidance is separately noted in [[FDA - Investigator safety reporting responsibilities December 2025]].
- Neither all medical research nor all IND-exempt studies are covered by these exact duties. Part 320 creates separate reporting for some IND-exempt bioavailability/bioequivalence studies.
- Reportability, urgent mitigation, IRB notification and annual reporting are separate duties; their clocks must not be substituted for one another.
