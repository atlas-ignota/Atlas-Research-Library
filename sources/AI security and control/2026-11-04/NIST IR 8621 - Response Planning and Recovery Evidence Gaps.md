---
type: "source"
kind: "report"
title: "NIST Workshop on SI Incident Management"
author: ["Raunak, M S","Rekhi, Sanjay (Jay)","Nelson, Alexander","Rao, Anita","Cihon, Peter"]
issued: 2026
publisher: "National Institute of Standards and Technology"
link: "http://dx.doi.org/10.6028/NIST.IR.8621"
doi: "10.6028/nist.ir.8621"
report-number: "NIST IR 8621"
accessed: "2026-11-04"
license: "Not subject to copyright in the United States"
tier: 1
areas: ["AI security and control","AI infrastructure security"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NIST Workshop on SI Incident Management

**Provenance.** Imported from dot escher 2026-11-04/NIST IR 8621 - Response Planning and Recovery Evidence Gaps.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8621.pdf). The DOI lookup matches the title but drops four authors. The five-name PDF byline and citation instruction supply the complete author list. The PDF is dated November 2026; editorial approval is October 21. The May workshop is the observation period.

**Who is behind it.** NIST staff synthesize a workshop involving government, academia, industry and civil society. Several speakers are security vendors; their recommendations are not independent control-effectiveness tests.

## Facts

- The source states "more than 400 in-person and online attendees" (§2.3, printed p.2). Opening-remarks participation count, not survey denominator. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "not a verbatim transcript" (§8, printed p.25). Consolidated synthesis from chair reports/facilitator readouts. §8.3 participants raise how to prove AI corrected; opinions not implementation results. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

- Zenity’s Kyriakos (Rock) Lambros recommends reasoning-layer telemetry, per-action authorization binding, capability scoping, tested kill-switch APIs, measurable revocation delays and a pinned model/tool/environment record (§4.1, pp.7–8). NIST reports his recommendations; it does not supply measured results for them. ^v1
- NIST’s breakout synthesis records uncertainty about proving an AI system corrected when failures may span data, weights, prompts, retrieval and workflows (§8.3, p.27). This is an operational evidence gap raised by participants, not a survey estimate. ^v2

## Summary

NIST synthesizes a May 2026 workshop on AI/SI incident management. Opening remarks report more than 400 participants, but breakout findings are chair and facilitator summaries rather than a survey with that denominator or a verbatim transcript. The report separates attacks on AI systems from incidents involving misuse or malfunction and records perspectives from government, researchers, frontier-model developers and security vendors.

The containment and recovery discussions focus on authority and evidence. Zenity’s Kyriakos Lambros recommends tracking agent permissions and downstream tools, testing revocation and kill-switch interfaces, measuring time to revoke, and collecting enough model, prompt, tool and environment state to reproduce an incident. Breakout participants also ask what technical evidence would show that an affected AI system has actually been corrected when the defect can reside across several layers. These recommendations are attributed workshop views, not demonstrated control performance.

The publication’s roadmap uses prospective language about a task group and practices. This import does not verify the separate October announcement mentioned in the draft, so no conclusion is drawn about which roadmap activities remained unstarted at publication. The report supports research on incident coordination and recovery evidence while leaving prevalence, consensus rates, implementation and successful retesting unmeasured.

## Methods and limits

Cover/byline, participation, synthesis method, §4.1 and selected breakout/roadmap passages checked. The draft’s comparison with an October 16 announcement was not independently verified and is omitted.
