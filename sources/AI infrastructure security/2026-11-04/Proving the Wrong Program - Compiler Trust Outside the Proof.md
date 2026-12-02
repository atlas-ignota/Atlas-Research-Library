---
type: "source"
kind: "paper"
title: "Proving the Wrong Program: Miscompilations as a Threat to zkVM Guarantees"
author: ["Tan, Hui Xuan","Chaliasos, Stefanos","Donaldson, Alastair F."]
issued: "2026-11-03"
publisher: "arXiv"
link: "http://arxiv.org/abs/2611.04701"
doi: "10.48550/arXiv.2611.04701"
arxiv: "2611.04701"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Proving the Wrong Program: Miscompilations as a Threat to zkVM Guarantees

**Provenance.** Imported from dot escher 2026-11-04/Proving the Wrong Program - Compiler Trust Outside the Proof.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2611.04701v1).

**Who is behind it.** Imperial College London, University of Athens and ZKSecurity researchers.

## Facts

- The source states "bound to the binary and not to the source" (§2.1–2.3 zkVM execution description). Correct proof can certify miscompiled binary while computation differs from intended source. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "We do not generate any proofs" (§3.3). Scaled study uses executor behavior; earlier reported executor/prover agreement does not mean every scaled result got a proof. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Reintroducing compiler bugs tests reachability under experimental conditions; it does not identify which bugs a current release contains, and source equivalence itself remains a separate assurance task. ^v1

## Summary

The study examines compiler correctness as a prerequisite outside a zkVM’s execution proof. A verifier is bound to the guest binary, so a valid proof does not by itself establish equivalence between that binary and its high-level source. The authors study the effects of miscompilations on production zkVM projects, using executor outputs in their scaled experiments rather than generating proofs for those cases. This distinction prevents interpreting every measured divergence as an independently proved deployed exploit. Reintroducing compiler bugs tests reachability under experimental conditions; it does not identify which bugs a current release contains, and source equivalence itself remains a separate assurance task.

## Methods and limits

Read execution-boundary description, scaled-study method and targeted limits; no artifacts, proofs or result-table visual check. Preserve opportunistic selection limits for draft success counts.
