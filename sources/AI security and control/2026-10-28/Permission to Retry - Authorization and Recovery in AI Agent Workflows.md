---
type: source
kind: paper
title: "Permission to Retry: A Study of Authorization and Recovery in AI Agent Workflows"
author: ["Marla, Deekshith", "Bhatnagar, Kushagra"]
issued: 2026-10-22
publisher: "arXiv"
link: "https://arxiv.org/abs/2610.31916"
arxiv: "2610.31916"
original: "https://arxiv.org/html/2610.31916v1"
edition: "v1"
accessed: 2026-10-28
license: "arXiv perpetual non-exclusive license"
tier: 2
areas: ["AI security and control"]
topics: ["Denial persistence and delegation in AI agents"]
found-by: "codex-1; imported from dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Permission to Retry: A Study of Authorization and Recovery in AI Agent Workflows

**Provenance.** Imported from the dot escher 2026-10-28 draft; the importer read the original v1 HTML from abstract through Appendix A and checked its serial `bib` result. Tier 2 reflects a narrow, finite conformance study with substantial reproducibility limits, rather than the draft's proposed tier 1.

**Who is behind it.** The title block affiliates both authors with Arya.ai. They evaluate their own authored controls and a separate component of Arya.ai's InfinityOS. §7 discloses that policies, provider and checker originate in the same project. The component study uses proprietary product source and repository fakes. Funding, independent replication and peer review were not established; results are not a product-readiness assessment.

## Facts

- The prospective native-host campaign covers 336 histories, with "two hosts, 14 schedules, three provider contracts and four policies" (§4.2). Each history concerns one synthetic refund with a one-effect allowance, and proposals/approvals are scripted (§3). As of v1, 2026-10-22; original experiment. The policies are authored ablations, not framework defaults or independent implementations of cited protocols (§1). ^f1
- Ledger reconciliation passes 42 of 42 supplied histories per host, with "21 checked completions, 15 denials and six unknown reservations" (§5.1). As of v1; original finite counts verified in prose. A passing history therefore need not complete its task; §5.1 explicitly includes correct denial and retained uncertainty in passes. ^f2
- Revocation does not instantly cancel an already admitted remote request: "An already admitted first delivery can commit after local revocation" (§3). The same section states, "An empty lookup cannot certify absence if an earlier request may still commit." As of v1; original benchmark contract and modeled provider behavior, not a measured guarantee of an external service. ^f3
- Public reproduction is limited: "this version provides no public execution repository" (§9). Appendix A adds that InfinityOS component reruns "additionally require proprietary source." As of v1; original availability statements. The public package described by the authors contains derived results and timings rather than a complete public execution artifact; it was not independently inspected in this import. ^f4

## Views

- Marla and Bhatnagar recommend separating current permission to dispatch, whether a previous request can still commit, and durable observations that permit settlement (§8). They reason that checkpoint state, a current grant and stable transport identity each fail to answer all three. Their conclusion is explicitly bounded to the declared application/provider contract. ^v1
- The authors warn against interpreting their matched-host result as a framework ranking (§§5.1, 7). Shared application logic makes agreement unsurprising, the corpus is finite and deterministic, and conservative refusal is separated from completion. ^v2

## Summary

The study isolates execution and recovery from language-model behavior. A synthetic refund can be delivered, lose its acknowledgement and later resume after permission changes. The evaluation separates authority for another dispatch from evidence that an earlier effect happened, and from whether an uncertain effect remains possible. Four authored application policies run on native LangGraph and Temporal persistence/retry hosts under three modeled provider contracts.

The prospective corpus has 336 histories: 168 per host and 42 per host-policy combination (§4.2). Ledger reconciliation passes all 42 supplied histories per host, but its outcomes include 21 checked completions, 15 denials and six unresolved reservations (§5.1). The result is safety/conformance for supplied histories, not universal completion or an estimate of production failure frequency. A request admitted before revocation may still commit afterward, and an empty provider query is insufficient evidence of absence when a request remains pending (§3).

The study's main value is a concrete vocabulary and set of boundary cases for testing recovery policies. Its contract requires fresh authority for repeat dispatch and expressly permits historical settlement under a separate read-only capability. Alternative systems must be judged against their own guarantees, rather than marked unsafe for using a different prepared-redelivery rule.

Important unmeasured cases include real IAM contention, concurrent agents, crashes inside active transactions, storage loss/corruption and live-provider ordering (§7). All controls, fixtures and the checker come from the same project. The separate InfinityOS component study uses fakes and proprietary code; the paper supplies no public execution repository (§9; Appendix A). These limitations support treating the source as a bounded conformance case study.

## Key numbers

- 336 histories = two hosts × 14 schedules × three provider contracts × four policies (§4.2; ^f1).
- Ledger reconciliation per host: 42/42 passes, comprising 21 completions, 15 denials and six unresolved reservations (§5.1; ^f2).

## Methods and limits

- Importer checked all four retained draft fact records against original prose; table-only timing comparisons were not imported.
- Deterministic local fixtures and one synthetic action do not measure language-model behavior, rogue-agent containment, deployment incidence or live third-party revocation guarantees.
- No implementation, publication package or experiment was executed. No full text was made for this tier-2 note.
