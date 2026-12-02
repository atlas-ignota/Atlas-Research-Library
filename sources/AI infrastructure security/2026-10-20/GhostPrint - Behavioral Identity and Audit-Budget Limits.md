---
type: "source"
kind: "paper"
title: "Your \"Pro\" LLM Subscription May Actually Be \"Free\": Exposing Fingerprint Spoofing Risks in LLM Inference Services"
author: ["Zhang, Jiahao", "Li, Xiuyu", "Wang, Suhang"]
issued: "2026-06-15"
publisher: "arXiv"
link: "https://arxiv.org/abs/2606.16100"
original: "https://arxiv.org/html/2606.16100v1"
arxiv: "2606.16100v1"
doi: "10.48550/arXiv.2606.16100"
edition: "v1, 15 June 2026"
license: "CC BY 4.0"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security"]
topics: ["LLM fingerprinting, watermarking and lineage attribution"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Your "Pro" LLM Subscription May Actually Be "Free": Exposing Fingerprint Spoofing Risks in LLM Inference Services

**Provenance.** Imported from dot escher's `GhostPrint - Behavioral Identity and Audit-Budget Limits.md`. A parallel reader checked two quoted factual groups against the primary source; codex-1 reread the original quotation contexts and wrote this note. Bibliography was verified with the prescribed bib helper. Scope inferences are the library reader's.

**Who is behind it.** Pennsylvania State University researchers evaluate their own behavioral-spoofing prototype; no independent operational validation was inspected.

## Facts

- The main MET setting uses 30 seeds with ten completions per audit. Increasing the budget to 1,000 generations rejects every tested adapter, so the main success claim is budget-specific. "all adapters are rejected at the full" (Appendices A.1 and A.4). As of 2026-06-15; Original study or audit by the named authors/organization. ^f1

- Table 1 reports the per-column maxima over 18 variants per model family, rather than a single adapter simultaneously achieving all displayed results. "pick the column-wise maximum per family across these 18 cells." (Appendix B.1). As of 2026-06-15; Original study or audit by the named authors/organization. ^f2

## Views

- Zhang, Li and Wang argue that behavioral model fingerprints can be spoofed. Their experiments make audit knowledge and query budget central conditions of that assessment. Confidence is not quantified in the checked passages. ^v1

## Summary

GhostPrint trains weaker models to resemble stronger targets under known behavioral audits. An attacker knows the audit mechanism and query distribution, which differs from an open-ended identity check. The paper's main results depend on audit budget: the larger MET configuration rejects every evaluated adapter, while cheaper configurations leave room for spoofing. Its headline table also combines the best entries from multiple variants.

Those distinctions matter when interpreting a seemingly successful imitation. A collection of per-auditor maxima does not demonstrate one universally passing model, and preserving the weaker model's utility is not matching the target's capabilities. The author-run evaluation covers a limited set of model families and named auditors. It illustrates limitations of behavioral identity assurance without demonstrating a cryptographic binding to weights or broad operational evasion of frontier inference services.

## Methods and limits

Original appendix passages checked for both sampled groups; no artifact execution. Three auditors are named in the study although the conclusion refers to four. Utility comparisons and audit-budget conditions remain attached to results.

## Editions and bibliography

- [Edition read](https://arxiv.org/html/2606.16100v1)
- v1, 15 June 2026
- [Canonical bibliographic record](https://arxiv.org/abs/2606.16100)

## Reproduction

Retained from the [source edition](https://arxiv.org/html/2606.16100v1); reproduction basis: CC BY 4.0.

GhostPrint - Behavioral Identity and Audit-Budget Limits - Full text
