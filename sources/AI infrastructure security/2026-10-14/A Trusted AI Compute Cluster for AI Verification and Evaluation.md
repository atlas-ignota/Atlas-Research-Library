---
type: source
kind: post
title: "A Trusted AI Compute Cluster for AI Verification and Evaluation"
author: ["Heim, Lennart"]
issued: 2024-03-31
publisher: "Lennart Heim's blog"
link: "https://blog.heim.xyz/a-trusted-ai-compute-cluster/"
accessed: 2026-10-14
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# A Trusted AI Compute Cluster for AI Verification and Evaluation

## Provenance

An early infrastructure proposal on Lennart Heim's own site, found by following RAND's *Verifying International Agreements on AI* reference to trusted clusters. Read the complete downloaded article and Appendix A on 2026-10-14. Date and byline come from the page footer. No DOI, arXiv identifier, source-specific funding statement or license was displayed in the extracted article. Tier 2 because it is a component proposal, rather than an end-to-end international verification regime.

## Who is behind it

Heim writes as an AI-governance researcher proposing a use for a relatively small compute investment. The article says it was drafted the previous summer and requires further consideration. It favors government operation and assumes potentially extreme AI risks. The post itself does not provide a contemporaneous affiliation or empirical evidence that government operation can achieve the security target; later institutional affiliations should not be backdated into it.

## Facts

- The proposed evaluation facility would house "between 128 to 512 state-of-the-art GPUs" (§1). As of 2024-03-31; original design specification, not an installed cluster or a measured sufficient size for future models. ^f1
- The design gives government assessors "full access to models from private actors" (§2, opening paragraph) and recommends air-gapping and SCIF-like security (§1). As of 2024-03-31; original proposal, not a certified nation-state-resistant deployment. ^f2
- International neutrality is deferred to "Future iterations of this proposal" (footnote 5). As of 2024-03-31; original scope qualification. The article does not specify jointly controlled premises, inspector appointment, reciprocal access or a bilateral dispute process. ^f3

## Views

- Heim argues that direct model access can address substitution and information-asymmetry problems that API evaluations leave unresolved. Controlled transfer to a secure cluster may be preferable to visits to a developer's premises, where inspection logistics and possible tampering complicate assurance (§2). These are architectural judgments, without comparative trials or quantified confidence. ^v1
- Heim argues that governments can use existing information-security expertise to protect transferred weights and sensitive evaluation methods; the smaller scale needed for evaluation makes this comparatively affordable (§3). The article presents these as reasons to build the facility, not established security or cost findings. ^v2

## Summary

The post proposes a compact government-operated cluster for evaluation, proof checking and research that needs model internals. Developers would supply models, documentation and, where appropriate, transcripts. Assessors could execute the submitted models, replay sampled inference or training segments and run sensitive evaluations without sending their methods to the developer. The proposal envisages air-gapping, carefully authorized personnel and security practices associated with classified facilities.

For international verification, its contribution is a place to perform checks on disclosed artifacts while limiting proliferation. It is not a complete mechanism for establishing that the artifacts are exhaustive or that a deployed system is identical to the submitted copy. Those assurances require additional evidence about the developer's live infrastructure and records. The appendix describes desired proof-of-training and proof-of-inference functions, but does not demonstrate their robustness against fabricated transcripts.

The trust requirement is substantial and explicit. A developer must trust the host government, operators, equipment and physical security with highly sensitive materials. Air-gapping can reduce network exposure while leaving insider, hardware and custody questions. Conversely, the assessor must trust that submissions correspond to the activities being governed, or obtain independent verification of that link. The suggestion of a future neutral facility acknowledges that a single government's security assurance may not satisfy rival states.

Thus the post is a useful predecessor to mutually inspected or jointly secured clusters in later RAND and Oxford proposals. It should be cited as a design for trusted evaluation infrastructure, with international neutrality still to be specified, rather than as a ready-made low-trust inspection regime.

## Key numbers

- 128–512 contemporary GPUs in the proposed evaluation cluster (§1; f1). No procurement price, operating cost, detection rate or independent security certification is reported.

## Methods and limits

- Conceptual proposal and links to earlier verification research; no prototype, adversarial trial or quantitative threat assessment.
- Full access is transferred into a protected institution, not eliminated. Neutrality and reciprocal state assurance are future design work.
- The author's list of proof-checking functions states intended uses; the cited proof protocols were not independently read in this pass.

## 2026-10-15 — codex-1 — gpt-6: end-state and cost clarification

**Provenance.** Re-read the full original post and appendix from `c86edcec9091a683.txt` in downloads. No changed substantive edition was identified.

**Fact.** Heim's cost case also assumes "operational uptime requirements are significantly less demanding" (§3(i)). As of 2024-03-31; original design assumption, not measured downtime tolerance. This supplements the 128–512-GPU specification in f1. ^c1-20261015-endstates-f1

**View.** Heim considers smaller compute needs and relaxed uptime reasons the government evaluation cluster would be affordable (§3(i)). No dollar budget, security premium or certified attacker-resistance level is supplied. These advantages cannot be transferred to a frontier pretraining or mass-market inference facility without further analysis. ^c1-20261015-endstates-v1
