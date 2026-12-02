---
type: source
kind: paper
title: "Certified in Theory, Broken in Practice: Assumption Gaps in Cryptographic Model Certification"
author: ["Luck, Carter", "Franzese-McLaughlin, Olive", "Masserova, Elisaweta", "Takahashi, Akira", "Polychroniadou, Antigoni", "Papernot, Nicolas"]
issued: 2026-07-23
publisher: "arXiv"
venue: "35th USENIX Security Symposium"
edition: "Final proceedings paper"
pages: "6007–6026"
isbn: "978-1-939133-58-8"
arxiv: "2607.21839"
related-doi: "10.48550/arXiv.2607.21839"
link: "http://arxiv.org/abs/2607.21839"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Failures at formal verification boundaries"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Certified in Theory, Broken in Practice - Cryptographic Model Certification.md"
---

# Certified in Theory, Broken in Practice: Assumption Gaps in Cryptographic Model Certification

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Final proceedings paper and appendices read; July 23 arXiv preprint is a separate edition.

The importer checked facts f1 and f2 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://www.usenix.org/system/files/usenixsecurity26-luck.pdf). Bibliography verified with the library bib helper using `2607.21839`; identifier lookup and retraction flag succeeded.

## Who is behind it
University, Vector Institute and J.P. Morgan researchers analyze cryptographic model certification and propose a replacement framework. Some coauthors contributed to examined constructions; this is expert analysis with design and publication interests.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- Decision-tree evaluations used "six well-known fairness benchmarking datasets": 30% held-out evaluation, 1,000 audit points except 500 for German Credit; plotted means span ten runs (§7, pp. 6018–6019). Source as of 2026-08. ^f1
- The neural-network extension averaged 88.82% audit accuracy versus 69.83% held-out accuracy "over 10 runs" on ACS Employment (Appendix D.2, p. 6026). Source as of 2026-08. ^f2
- Of nine prior auditing works, three lack data-forging resilience and three are "Conditional" on public-dataset use, not nine demonstrated cryptographic failures (Table 1, p. 6008). Source as of 2026-08. ^f3
- Theorem 2 gives commit–sample–prove soundness with audit data "chosen independently", secure cryptographic primitives and bounded predicate error; this is a conditional protocol guarantee, not deployed remediation (§5.2, pp. 6015–6016). Source as of 2026-08. ^f4

## Views
Authors argue prior constructions are not technically incorrect (§8). Their assumption-focused analysis is persuasive; university/Vector/J.P. Morgan researchers also promote a replacement framework, and coauthors contributed to examined schemes. ^v1

## Summary
The paper examines when a valid cryptographic certification corresponds to useful behavior after deployment. Provider-controlled data can make audit results diverge from held-out performance without breaking the underlying proof system. Its replacement framework has conditional security assumptions. The experiments demonstrate assumption gaps; they do not document failures in deployed end-to-end certification services.

## Key numbers and locations
- Six datasets; 30% held-out evaluation; audit samples 1, 000 except German Credit 500. Neural extension averages: 88.82% audit versus 69.83% held-out over ten runs (§7; Appendix D.2; f 1–f 2).

## Methods and limits
Malicious-provider experiments evaluate certification predicates, not demonstrated end-to-end ZK deployments. Full-proof details are deferred; plots were not visually inspected. No independent replication here.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f1 and f2 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
