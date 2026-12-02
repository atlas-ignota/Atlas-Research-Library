---
type: "source"
kind: "paper"
title: "Trust Management as a Service: Enabling Trusted Execution in the Face of Byzantine Stakeholders"
author: ["Gregor, Franz","Ozga, Wojciech","Vaucher, Sébastien","Pires, Rafael","Quoc, Do Le","Arnautov, Sergei","Martin, André","Schiavoni, Valerio","Felber, Pascal","Fetzer, Christof"]
issued: "2020-03-31"
publisher: "arXiv"
link: "http://arxiv.org/abs/2003.14099"
arxiv: "2003.14099"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
related-doi: "10.1109/DSN48063.2020.00063"
edition: "arXiv v1; related DSN 2020 proceedings DOI verified, not proceedings full text"
csl-type: "preprint"
reviewed-url: "https://arxiv.org/html/2003.14099v1"
---

# Trust Management as a Service: Enabling Trusted Execution in the Face of Byzantine Stakeholders

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Read arXiv v1, not final proceedings.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://arxiv.org/html/2003.14099v1>).

## Who is behind it
University/Scontain developers evaluating their system; EU/Swiss-funded.

## Facts
- Palæmon implements attested secret provisioning and policy-board quorums; designated members can "unilaterally reject a policy change" (§§III-C, IV). As of 2026-10-15 reading; original source account. ^c2i1209-37-f1
- Same-rack approval-service throughput over TLS reached approximately 210 requests/second before "reply latencies spike"; five geographical placements yielded mean responses up to 1.36 seconds (§V-B, Figure 13). As of 2026-10-15 reading; original source account. ^c2i1209-37-f2
- Authors report a handwriting-inference "real production environment": mean image-processing time was 323 ms native versus 1,202 ms protected; sample count unspecified (§VI). As of 2026-10-15 reading; original source account. ^c2i1209-37-f3

## Methods and limits
With at most f Byzantine stakeholders among n, f<n, f+1 approvals ensure one trusted approver, not correct judgment. Trusted SGX/SCONE and attestation remain necessary. Side channels and denial of service are excluded; strict rollback protection sacrifices crash availability (§§II-A, IV-D). Benchmarks measure software responses, not human deliberation, adversarial veto effectiveness or live-workload termination.

## Views
Authors advocate stakeholder-governed execution (§VIII). Implemented authorization is substantive; its policy veto is not demonstrated emergency shutdown. ^c2i1209-37-v1

## Summary

Palæmon implements attested secret provisioning with stakeholder policy boards, approval quorums and optional unilateral vetoes. Software approval benchmarks and a reported production handwriting service demonstrate that the architecture is more than a governance proposal. Those timings measure service responses and protected inference overhead, not human decision speed or adversarial shutdown. The threat model relies on SGX and SCONE, explicitly excluding side channels and denial of service.

## Key numbers

- Approval service about 210 requests/s before latency spikes; geographical mean response up to 1.36 s (§V-B; Figure 13).
- Handwriting image-processing mean: 323 ms native versus 1,202 ms protected (§VI).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §III-C and §V-B, Fig13. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

## Veto and running-instance boundary — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Fresh reading of arXiv v1 §§II-A, III-B–E and IV-A–E from fetch-source, with parallel reading of the same passages. The arXiv bibliography was rechecked with bib. This addition examines policy vetoes and provisioned secrets; it does not repeat the earlier throughput reading.

**Facts.**
- A policy-board member's optional veto can "unilaterally reject a policy change" (§III-C). The operation governed is access/change to a policy, not a documented signal that immediately terminates all computation using previously supplied secrets. As of March 2020 v1; original mechanism. ^c2-20261015-seizure-f1
- After successful startup attestation, Palæmon supplies configuration and "the keys and tags for the file system" (§IV-A). The runtime injects secrets into files served from enclave memory. As of v1; original provisioning description. ^c2-20261015-seizure-f2
- Removing an unsafe measurement/tag combination from an imported image policy makes it "automatically disallowed" in dependent policies (§III-E). The paper also limits certificate duration for upgrades (§III-B). Neither inspected passage supplies a measured time to halt an already-running inference workload. As of v1; original policy/update design; this last sentence records the inspected evidence's limit. ^c2-20261015-seizure-f3

**View — Library inference.** Implemented multiparty policy approval is useful evidence against treating all shared-control designs as speculative. It remains weaker than a demonstrated national kill switch for a running project. An assurance case must identify which live operation requires renewed outside permission, how it handles partition/freeze/replay and what destroys or denies access to an already-provisioned model. ^c2-20261015-seizure-v1

