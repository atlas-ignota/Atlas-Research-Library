---
type: source
kind: post
title: "In response to critiques of Guaranteed Safe AI"
author: ["Ammann, Nora"]
issued: 2025-01-31
publisher: "LessWrong"
link: "https://www.lesswrong.com/posts/DZuBHHKao6jsDDreH/in-response-to-critiques-of-guaranteed-safe-ai"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Guaranteed-safe AI proposals","Formal verification effort and specification intent"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# In response to critiques of Guaranteed Safe AI

**Provenance.** Found through searches for the framework's failure conditions; read the post body, §§I–III and explanatory footnotes, excluding comments. Links and summarizes [[Limitations on Formal Verification for AI Safety]], also read directly.

**Who is behind it.** Ammann coauthored [[Towards Guaranteed Safe AI]] and defends the agenda. Her acknowledgement names discussions with Dalrymple and comments from other proponents. She explicitly speaks for this response, not all framework coauthors. This is a conceptual reply, not an independent validation.

## Facts

- The stated target excludes AI able to "discover and exploit new physical principles in silico" (§2.1). Original scope qualification, January 2025; its ASL labels are explicitly not identical to Anthropic's. ^f1
- The post calls world models "a sound overapproximation" (§1.1) and keeps them human-auditable rather than fully automating their construction (§2.2). Original design conditions, January 2025. ^f2

## Views

- Ammann argues that uncertain but conservative models, finite horizons and recoverable states can yield useful guarantees without perfect physical simulation (§§1.1–1.3). She expects substantial AI-assisted modelling improvements, but recognizes uncertainty about their timing. ^v1
- Cryptographic binding of proof to system helps only alongside trusted hardware (§2.3). The intended endpoint contains untrusted transformative AI, improves resilience and supports coordination; it does not solve ambitious alignment or all AI risk (§§2.1,3). ^v2

## Summary

Ammann narrows and clarifies what formal safety advocates claim. Their goal is useful, quantified assurance about a scoped deployment, including uncertainty. They need sound coverage of relevant dynamics rather than an exact prediction of every microscopic state. Human behavior can be treated nondeterministically, and uncertainty can be conservative rather than collapsed into one forecast.

She distinguishes boolean proofs, sound probability bounds and asymptotic convergence results. These provide different kinds of evidence. Short authorization horizons can be useful if a controller remains within a state from which a trusted baseline can recover. Runtime monitoring can detect discrepancies and trigger fallback, but the model and fallback still need to support the safety argument.

The response also distinguishes this agenda from aligning an unrestricted superintelligence. Its target is powerful systems below the ability to discover and exploit novel physics outside the assumed model. Modelling assistance should come from narrow AI working with human experts; fully delegating that process risks importing errors or scheming into the guarantee's premises.

The principal disagreements with critics concern feasibility and timing: how conservative a model can be while allowing useful work, whether AI can make specification and modelling substantially easier before the dangerous transition, and whether the deployed hardware can be authenticated. These are unresolved empirical and engineering questions. The author argues for serious portfolio investment, rather than claiming that the approach is certain to succeed.

## Key numbers

- Three assurance types (§1.2). No measured failure rate, rollout cost or verified scale is reported.

## Methods and limits

An advocate's response to published critiques, informal conversations and talks. The conservative-default, timely-monitoring and trustworthy-hardware premises require evidence in each deployment; explaining them does not discharge them.
