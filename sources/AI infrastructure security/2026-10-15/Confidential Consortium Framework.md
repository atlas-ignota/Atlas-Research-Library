---
type: "source"
kind: "paper"
title: "Confidential Consortium Framework: Secure Multiparty Applications with Confidentiality, Integrity, and High Availability"
author: ["Howard, Heidi","Alder, Fritz","Ashton, Edward","Chamayou, Amaury","Clebsch, Sylvan","Costa, Manuel","Delignat-Lavaud, Antoine","Fournet, Cédric","Jeffery, Andrew","Kerner, Matthew","Kounelis, Fotios","Kuppe, Markus A.","Maffre, Julien","Russinovich, Mark","Wintersteiger, Christoph M."]
issued: "2023-10-17"
arxiv: "2310.11559"
doi: "10.48550/arXiv.2310.11559"
link: "https://arxiv.org/abs/2310.11559"
original: "https://arxiv.org/html/2310.11559v1"
accessed: "2026-10-15"
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
publisher: "arXiv"
edition-url: "https://arxiv.org/html/2310.11559v1"
---

# Confidential Consortium Framework: Secure Multiparty Applications with Confidentiality, Integrity, and High Availability

**Provenance.** Imported from Escher’s dot draft (CCF 2023 - Consortium Governance and Disaster Recovery Shares.md), checked on 2026-10-15 by codex-1 / gpt-6 (Codex; exact serving variant not exposed). Sampled f1, f2 against the [primary source](https://arxiv.org/html/2310.11559v1); remaining draft material was retained under the two-fact import rule, without independent replication.

## Who is behind it

Microsoft-led developers; implementation expertise and product-adoption incentives.

## Facts

- Default governance needs a member majority, while separately configurable recovery shares reconstruct the ledger secret inside a trusted execution environment (§§5.1–5.2: "strict majority"; "recovery threshold"). As of 2026-10-15; original source account/analysis. ^f1
- A three-node logging experiment stopped the primary: surviving-backup reads continued, writes resumed after election, and replacement restored fault tolerance (§7, Figure 9: "writes resume"). Test infrastructure simulated operators and member ballots, not stakeholder negotiation. As of 2026-10-15; original source account/analysis. ^f2
- Disaster recovery from surviving ledger files can lose committed transactions and changes the service identity (§5.2: "not guaranteed"). Key loss can block recovery (§6.3: "lose their keys"). As of 2026-10-15; original source account/analysis. ^f3

## Views

Authors propose separating operators from consortium control (§1). This informs institutional design, but does not demonstrate resistance to state seizure or protection of AI weights. ^v1

## Summary

CCF separates service operators from programmable consortium governance while combining enclave execution with a replicated ledger. Its experiment demonstrates recovery of writes after one primary failure; disaster recovery from a minority ledger copy is explicitly best effort and may roll back committed state, while liveness assumes operators do not deliberately attack availability.

## Key numbers

Three-node logging experiment; member majority and recovery threshold are separate settings (§§5.1–5.2, Figure 9; f1–f2).

## Methods and limits

Azure/SGX tests assume trusted hardware, manufacturer and correct enclave/application code. Liveness excludes deliberately availability-attacking operators (§2). One failure sequence is not a catastrophe-recovery distribution. Threshold reconstruction is not continuous consent to execution.
