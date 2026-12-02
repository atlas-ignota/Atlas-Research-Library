---
type: "source"
kind: "report"
title: "Safe before sale: Learnings from the FDA’s model of life sciences oversight for foundation models"
author: ["Stein, Merlin","Dunlop, Connor"]
issued: "2023-12-14"
publisher: "Ada Lovelace Institute"
link: "https://www.adalovelaceinstitute.org/report/safe-before-sale/"
license: "CC-BY-4.0"
accessed: "2026-10-16"
tier: 1
areas: ["AI security and control"]
topics: ["Regulatory change control for safety-critical systems"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Safe before sale: Learnings from the FDA’s model of life sciences oversight for foundation models

**Provenance.** Ada Lovelace Institute report 14 December 2023; introduction/methods, planned-modification discussionp.77 andRecommendation 6, p.84 read in original PDF and publication page. Found by tracing proposals for FDA-style model-update screens. Safe before sale - FDA-inspired change control for foundation models - Full text

**Who is behind it.** Public-interest research institute funded by theNuffield Foundation; authors Merlin Stein and Connor Dunlop. The report advocates stronger foundation-model oversight. Its 20 expert interviews include anonymous participants; interview assessments are not measured causal effects. It is an institutional proposal, not a regulator's decision.

## Facts

- The study combines interviews with “20 experts and a literature review” (executive summary, p.4; methodology). As published December 2023; original report of its methods, not 20 independent validation experiments. ^f1
- The publication permits reuse:“CC-BY-4.0”(last-pagePermission to Share). As ofPDF read; original license notice. ^f2

## Views

- Authors recommend that developers/deployers document and share planned/foreseeable modifications in the initial assessment. “A substantial modification that falls outside this scope should trigger additional safety checks”, including third-party concern-based audits or red teaming(Recommendation 6, p.84). Explicit inspiration:“pre-specified change control plans”. Proposal, with no measured confidence interval or implemented threshold. ^v1
- They reason that downstream changes can invalidate earlier oversight and that documentation needs clear, proportionate and standardized scope(p.77). They flagIP/trade-secret concerns and gaming of the regime; Boeing underreporting is a cited analogy, not a new accident investigation. ^v2

## Summary

The report mapsFDA-style oversight onto foundation-model development and deployment, using a literature review and expert interviews. Its change-control recommendation is unusually specific: planned and foreseeable modifications should be disclosed during initial risk assessment, while substantial changes outside that scope should trigger additional safety checks. Examples include independent audits and red teaming rather than automatically requiring an identical full approval procedure after every update. The recommendation spans developers and downstream deployers, reflecting the distributed model supply chain.

The authors also identify limits of the analogy. Foundation models have broader uses and less predictable capabilities than a narrowly defined medical device, which complicates defining an approved envelope. Regulators would need to standardize the scope while considering trade secrets and opportunities to game disclosure. The report's aviation example concerns underreported changes and incentives to avoid retraining; it is secondary historical material, so the original MAX reports are preferable for incident facts. This work establishes that aFDA-inspired update screen has been proposed for foundation models. It does not establish that such a screen has been adopted or that its chosen boundary would preserve safety in practice.

## Key numbers

20 expert interviews(methods, p.4); no empirical rescreening threshold or demonstrated safety-effect estimate.

## Methods and limits

Qualitative interviews/literature review and policy design. Anonymous interview evidence limits independent assessment. Historical 2023 FDAclaims should not replace current 2025 guidance/2026 inspection instructions. License explicitly allows reproduction with attribution.
