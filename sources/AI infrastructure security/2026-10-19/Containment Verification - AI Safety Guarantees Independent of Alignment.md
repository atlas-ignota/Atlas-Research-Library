---
type: "source"
kind: "paper"
title: "Containment Verification: AI Safety Guarantees Independent of Alignment"
author: ["Moon, Royce","Varshney, Lav R."]
issued: "2026-05-09"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.09045"
doi: "10.48550/arXiv.2605.09045"
arxiv: "2605.09045"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Containment Verification: AI Safety Guarantees Independent of Alignment

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Containment Verification - AI Safety Guarantees Independent of Alignment.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 2605.09045v2 [cs.AI]. The initial prescribed bibliography lookup failed with HTTP 429/503; a serial retry later in this run succeeded.

**Who is behind it.** Moon: Enclave Intelligence. Varshney: AI Innovation Institute, Stony Brook University. Proponents evaluate their own formal framework and witnesses.

## Facts

- The authors tested two witness Flows in four pipeline runs; dispatch paths passed three validation gates. Exact excerpt: "two witness Flows for a total of four" (§4.6 Empirical observations). As of 2026-06-29. Original author/operator result; not independently replicated here. ^f1
- Schema mismatch can yield vacuity despite gate passage; gates insufficient. Exact excerpt: "necessary but not sufficient for specification quality" (§4.6 Empirical observations). As of 2026-06-29. Original author/operator result; not independently replicated here. ^f2
- Guarantee does not formally connect operational model to running Python for concurrency, side channels, timing, hardware. Exact excerpt: "not relative to the running Python" (§5.1 Specification fidelity). As of 2026-06-29. Original author/operator result; not independently replicated here. ^f3

## Views

- Moon and Varshney propose containment verification as a complement to alignment. They explicitly limit the guarantee to the modeled operational semantics, with specification fidelity and the runtime boundary remaining trusted (§§3.4,5.1). ^v1

## Summary

The preprint presents a formal refinement approach to constrain an agent’s accessible actions, illustrated with small PocketFlow witnesses. The empirical demonstration consists of a small number of pipeline runs, not broad evaluation of deployed systems. A particularly useful negative result is that the validation gates can all pass while an ill-matched schema leaves a safety predicate vacuous. Gate passage therefore cannot establish that the chosen specification captures the intended policy. The running Python implementation, concurrency, timing, hardware and side channels are not all connected to the formal model. This note records the authors’ bounded proof and witness claims without treating them as general containment certification. Neither the proof artifacts nor the runtime shim were independently audited, and no shutdown latency, escaped-copy termination or operational deployment result was checked.

## Methods and limits

Read header, abstract, §§3.4,4.1,4.6,5.1. Proof/artifact not independently checked; no replication.

## Source and versions

- https://arxiv.org/html/2605.09045v2
