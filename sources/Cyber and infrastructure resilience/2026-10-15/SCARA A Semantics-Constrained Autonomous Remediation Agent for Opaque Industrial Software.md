---
type: "source"
kind: "paper"
title: "SCARA: A Semantics-Constrained Autonomous Remediation Agent for Opaque Industrial Software Vulnerabilities"
author: ["Ning, Bowei","Zong, Xuejun","Lian, Lian","He, Kan","Wang, Guogang","Sun, Yifei","Liu, Jinyang"]
issued: "2026-05-19"
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.19668"
doi: "10.48550/arXiv.2605.19668"
arxiv: "2605.19668"
accessed: "2026-10-15"
license: "CC BY-NC-ND 4.0"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["ICS vulnerability disclosure to deployed fix"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# SCARA: A Semantics-Constrained Autonomous Remediation Agent for Opaque Industrial Software Vulnerabilities

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Unread codex-1 lead; original v1 HTML, especially §§2.4, 3.6, 4–7. Submission history still lists only v1. Artifacts not executed.

**Who is behind it.** Shenyang University of Technology; Shenyang University of Chemical Technology; Key Laboratory of Information Security for Petrochemical Industry in Liaoning Province.. Shenyang university/petrochemical-security researchers evaluate their own framework; relevant expertise, not independent assurance.

## Facts

- Benchmark has 15 cases, five per partition: 5 per partition . Source text: "5 per partition" (§4.1, The OIS-RemedBench Benchmark). source edition 2026-05-19; original documented statement; checked 2026-10-15. ^c2i-20261015-142-f1
- Main-run acceptance is 6 of 7 cases ; §5.5 reports new-vulnerability introduction in one of six accepted remedies. Source text: "6 of 7 cases" (§5.4, Remediation Applicability and Conditional Success). source edition 2026-05-19; original documented statement; checked 2026-10-15. ^c2i-20261015-142-f2

## Views

Ning and colleagues propose state-constrained remediation with replay (§7.1). Mechanistically useful, but weak deployment evidence given small samples and model-conditional validation. ^c2i-20261015-142-v1

## Summary

Protocol policies, binary hardening and source repair depend on artifact availability. Guarantees assume complete operational constraints and relevant paths (§3.6). Secure-boot-enforced rewriting is untested (§7.3). The abstract/§5.1 identify three infeasible cases out of 15; introduction/conclusion claim 40% of binary alerts. Their populations are not explicitly reconciled; do not infer a contradiction or substitute one rate for the other. Acceptance is not global equivalence or demonstrated plant safety.

## Key numbers

- Benchmark has 15 cases, five per partition: 5 per partition . (§4.1, The OIS-RemedBench Benchmark).
- Main-run acceptance is 6 of 7 cases ; §5.5 reports new-vulnerability introduction in one of six accepted remedies. (§5.4, Remediation Applicability and Conditional Success).

## Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. The f3 phrase 'after targeted reruns' spans a line break in original abstract extraction and is valid after normalizing that wrap; not a false quotation.

## Versions and access

- https://arxiv.org/html/2605.19668v1
