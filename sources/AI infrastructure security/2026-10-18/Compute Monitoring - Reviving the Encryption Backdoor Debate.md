---
type: "source"
kind: "article"
title: "Compute Monitoring: Reviving the Encryption Backdoor Debate"
author: ["Lu, Lisa"]
issued: 2025
publisher: "Harvard Journal of Law & Technology"
link: "https://jolt.law.harvard.edu/assets/articlePDFs/v39.1/Compute-Monitoring.pdf"
accessed: 2026-10-18
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Compute Monitoring: Reviving the Encryption Backdoor Debate

**Provenance.** Read the original Fall 2025 law-review Note's abstract, proposed monitoring pathways, constitutional analysis and recommendations (printed pp.383–413). No DOI shown in the document. This records the author's analysis, not legal advice or a holding about compute governance.

**Who is behind it.** Lisa Lu, Stanford Law School class of 2025, thanks Daniel Ho for research guidance. Student legal scholarship drawing on US constitutional doctrine and provider documentation; no detector implementation or operator study.

## Facts

- The Note distinguishes available usage/transaction metrics from inspection of encrypted workloads, emphasizing "technical safeguards" (PartII; PartIV, pp 411–413). It cites private-computing safeguards and provider commitments as relevant to privacy expectations. Fall 2025; an account of the legal argument, not a judicial finding. ^f1
- Its recommended disclosure boundary includes "objectively defined compute usage metrics" (PartIV, p 411). It proposes PETs/on-chip collection to narrow disclosures (pp 412–413), without implementing or benchmarking them. Same date; original recommendation's scope. ^f2

## Views

- Lu argues government-directed content inspection may trigger Fourth Amendment protection, and compelled decryption-code creation may implicate the First Amendment (PartsIII.B–C). The conclusions are conditional on implementation and doctrine; they are not categorical adjudicated bans. ^v1
- Lu favours narrowly bounded reporting and privacy-preserving compliance signals, while acknowledging that easily measured metadata may correlate poorly with substantive danger (PartIV, p 412). ^v2

## Summary

This source connects compute oversight to the encryption-access debate. Lu argues that content, usage metrics and forced changes to encrypted services create different constitutional problems. Routine factual reporting is more defensible in her analysis than requiring providers to assess model danger or build decryption mechanisms. Her preferred technical direction is selective compliance disclosure rather than raw workload inspection, but she recognises that narrowing access can weaken the regulator's ability to identify risky activities.

## Key numbers

- No monitoring accuracy, cost, false-match rate or case count.

## Methods and limits

US doctrinal analysis and policy argument. It establishes neither current universally applicable legal requirements nor the engineering feasibility of PET monitoring. Authority and implementation would require separate evaluation.
