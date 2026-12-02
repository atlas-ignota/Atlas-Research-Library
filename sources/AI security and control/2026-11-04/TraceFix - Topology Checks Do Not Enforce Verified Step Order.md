---
type: "source"
kind: "paper"
title: "TraceFix: Repairing Agent Coordination Protocols with TLA+ Counterexamples"
author: ["Xia, Shuren","Li, Qiwei","Ehsan, Taqiya","Ortiz, Jorge"]
issued: "2026-05-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.07935"
doi: "10.48550/arXiv.2605.07935"
arxiv: "2605.07935"
accessed: "2026-11-04"
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Failures at formal verification boundaries"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# TraceFix: Repairing Agent Coordination Protocols with TLA+ Counterexamples

**Provenance.** Imported from dot escher 2026-11-04/TraceFix - Topology Checks Do Not Enforce Verified Step Order.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://arxiv.org/html/2605.07935v1).

**Who is behind it.** The named authors describe their own research; this is not an independent replication. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "not step ordering, lock order, handshake discipline, or receive patterns" (6 limitations). TLC verifies fullstepsequence;runtime onlytopologyconformance/mutualexclusion,so deviationscanreintroduce deadlock. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f1
- The source states "Liveness is not checked" (6 limitations). Nondeterministic legitimate loops excluded from liveness obligation;boundeddeadlockchecks aren't guaranteedtermination. Evidence: Original study; no independent replication. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Reported simulated coordination benefits should not become claims of end-to-end execution assurance, task-semantic correctness or adversarial containment. ^v1

## Summary

TraceFix repairs PlusCal coordination protocols with TLC counterexamples and places verified process bodies into agent prompts. The important implementation boundary is that the runtime does not enforce that full verified sequence: it checks topology conformity and mutual exclusion, while leaving step order, lock order, handshakes and receive patterns to the agents. Deviations can therefore reintroduce deadlock. The model checks bounded coordination safety, but not liveness, because valid workflows can include nondeterministic loops. These distinctions preserve the value of protocol repair while limiting the guarantee attached to deployment. Reported simulated coordination benefits should not become claims of end-to-end execution assurance, task-semantic correctness or adversarial containment.

## Methods and limits

Simulation/verifiedmodel bounds not domainsemantics oradversarialcontainment; noartifactreview.
