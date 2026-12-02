---
type: source
kind: paper
title: "Vigilante"
author: ["Costa, Manuel", "Crowcroft, Jon", "Castro, Miguel", "Rowstron, Antony", "Zhou, Lidong", "Zhang, Lintao", "Barham, Paul"]
issued: 2008-12
publisher: "ACM Transactions on Computer Systems"
link: "http://dx.doi.org/10.1145/1455258.1455259"
doi: "10.1145/1455258.1455259"
accessed: 2026-10-13
license: "https://www.acm.org/publications/policies/copyright_policy#Background"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Autonomous replication and persistence of AI agents", "Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
csl-type: journal-article
bib-checked: 2026-10-13
---

# Vigilante: End-to-End Containment of Internet Worm Epidemics

**Provenance.** Primary journal edition, [Microsoft Research author copy](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/a9-costa-TOCS.pdf), read §§1,5.3–5.5. Its 2005 SOSP predecessor is [Vigilante: End-to-End Containment of Internet Worms](https://www.microsoft.com/en-us/research/wp-content/uploads/2005/10/vigilantesosp.pdf), not separately noted. Full text unavailable: the p.9:1 notice includes “to post on servers” among uses requiring permission.

**Who is behind it.** Cambridge and Microsoft Research; authors evaluate their own prototype.

## Facts

- With detector fraction “p = 0.001”, simulations limit infection to “less than 5%” even under modeled DoS (§5.5.2, p.9:42). As of 2008; original simulations. ^f1
- After a detector is probed, dissemination takes “approximately 2.5 seconds” to almost all vulnerable hosts (same section). As of 2008; simulation, not Internet deployment timing. ^f2

## Views

- Costa and colleagues favor verifiable vulnerability alerts so defenders need not trust the alert sender (§1); design argument. ^v1

## Summary

Sparse detection feeds a broad protective overlay. It does not mean sparse enforcement suffices.

**Library interpretation.** The distinction is directly useful for a rogue-AI response design. A small number of instrumented traps or monitors might discover one dangerous mechanism, but the resulting action must reach every environment that the mechanism could exploit.

The verifiable-alert concept is also a useful design question: what evidence would let another provider rapidly accept an isolation request while resisting forged requests that shut down legitimate workloads? An AI-related behavioral suspicion may be harder to verify than a concrete software vulnerability. This paper cannot establish that such a proof exists. Likewise, protecting against one execution path does not settle whether a planning adversary can switch to another exploit, credential route, or cooperating human. Finally, the reported endpoint is infection prevention. Existing infected instances require an additional termination and cleanup process, whose effectiveness is absent from the result.

## Key numbers

- §5.5.2: 0.1% detectors; <5% infected; ≈2.5-second dissemination.

## Methods and limits

Prototype timings parameterize simulations; all 500,000 modeled hosts join the overlay (§5.5.1). No global cleanup trial.
