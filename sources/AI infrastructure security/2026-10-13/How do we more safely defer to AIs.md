---
type: source
kind: post
title: "How do we (more) safely defer to AIs?"
author: ["Greenblatt, Ryan", "Stastny, Julian"]
issued: 2026-02-12
publisher: "AI Alignment Forum"
link: "https://www.alignmentforum.org/posts/vjAM7F8vMZS7oRrrh/how-do-we-more-safely-defer-to-ais"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI control protocols and their limits"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# How do we (more) safely defer to AIs?

**Provenance.** Followed a lead left by the earlier R&D-automation run. Read the introduction, high-level objectives/strategy, capability-profile discussion and behavioral-testing section. Later training-method proposals were not read comprehensively. This note concerns the end state and its assumptions.

**Who is behind it.** Named authors Greenblatt and Stastny; Greenblatt also coauthors the Redwood control programme's foundational work. The post marks itself as an imperfect, long-delayed draft. Its central expectations are strategic judgments rather than empirical assurance.

## Facts

- The target is a "Basin of Good Deference" (high-level objectives): successor systems preserve and improve alignment, competence and wisdom. Original proposed stability condition, February 2026. ^f1
- The analysis mostly assumes that "initial AIs we defer to aren't schemers" (introduction). Original scope assumption, February 2026; it also brackets poisoning, hijacking and misleading test-awareness effects. ^f2
- The authors say behavioral testing will not provide "high levels of assurance" (Behavioral testing). Original qualification, February 2026. ^f3
- The required safety-effort tax can be "much greater than 100%" (Handling exogenous risk), illustratively ten times capabilities effort. Original conceptual possibility, February 2026, not a measurement. ^f4

## Views

- Greenblatt and Stastny favor initial deference near the minimum capability needed for safety research and strategy, followed by improving successors. They are fairly confident some stable basin exists, but unsure how it works or how hard entry is (High-level objectives). ^v1
- Failure can arise from scheming, weak initial alignment/wisdom, misleading small-scale tests, persistent difficulty improving safety relative to capability, or external rivals forcing unsafe speed (Handling exogenous risk; Behavioral testing). A multi-decade pause or a different reasoning process is an alternative end state, not demonstrated fallback capacity. ^v2

## Summary

This proposal describes what could follow the expiration of ordinary control. The intended endpoint is a stable succession of AIs that remain corrigible to a human institution, preserve human choices about long-run values and improve the qualities needed to make later delegation safe. It therefore relies on sufficiently trustworthy motivations and judgment in the initial systems. It is not a protocol that remains safe under unrestricted worst-case scheming.

The authors prefer starting with AI only somewhat above the minimum qualitative capability needed for the work. Greater speed and replication can already make approximately expert-level AI powerful enough to improve safety. Increasing general capability further can raise misalignment and oversight risks without solving the relevant bottlenecks in judgment, epistemics or conceptual research.

The process must improve safety fast enough to handle external risks, not just its own successors. Rival development can constrain the available time, potentially forcing capability increases beyond the level at which alignment remains well supported. The authors introduce a safety-related effort tax to represent this burden; it is not estimated from deployment data.

Testing creates another limit. The intended work includes long, integrated, costly projects that cannot safely be reproduced at full scale just to evaluate them. Smaller analogies can help iteration but require generalization assumptions. The authors expect rushed testing to be substantially harder, and prefer years of additional preparation where possible.

## Key numbers

- Illustrative safety-effort tax can exceed 100%, for example ten times capabilities effort (Handling exogenous risk; ^f4). This is a conceptual possibility, not a measured tax.

## Methods and limits

Draft strategic analysis. No validated basin-entry test, probability of stable successor alignment or trustworthy continuation guarantee. The assumption excluding scheming is load-bearing.
