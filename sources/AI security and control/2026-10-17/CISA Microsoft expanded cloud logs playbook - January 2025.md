---
type: source
kind: report
title: "Microsoft Expanded Cloud Logs Implementation Playbook"
author: ["Cybersecurity and Infrastructure Security Agency"]
issued: 2025
publisher: "CISA Cybersecurity Division"
link: "https://www.cisa.gov/sites/default/files/2025-01/microsoft-expanded-cloud-logs-implementation-playbook-508c.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Retention and access to AI agent incident evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Microsoft Expanded Cloud Logs Implementation Playbook

**Provenance.** Public government playbook found while seeking evidence for the logging recommendation. Read cover, acknowledgements and pp.6–8; later technical sections were not fully read. CISA Microsoft expanded cloud logs playbook - January 2025 - Full text.

**Who is behind it.** CISA with substantial Microsoft and federal-customer contributions. An outside government operational document, but not a vendor-independent audit; some deployment statements explicitly repeat Microsoft.

## Facts
- "The rollout was completed in June 2024." (p.8), following a September 2023 start. As of January 2025; CISA's published rollout account, not a tenant sample independently audited here. ^f1
- Audit Standard retention increased "from 90 days to 180 days" (p.8). Same edition; published product-behavior account supporting a concrete logging improvement. ^f2
- CISA says Microsoft reports automatic enabling "except for two" logs needing user activation (p.7, referring to §2.1.2). Same edition; explicitly repeated vendor claim. ^f3

## Views
- CISA provides techniques for operationalizing expanded logs, while saying example scenarios are informational and alert thresholds depend on each enterprise (p.8). No causal incident-reduction estimate is offered. ^v1

## Summary
The playbook documents expanded access and retention plus practical setup limits. It supports a narrower implementation claim than certification that all Board logging recommendations were satisfied. The rollout began before the Board report, so its existence cannot alone establish that the report caused it.

## Key numbers
- Ninety to 180 days default retention; June 2024 reported rollout completion (f1–f2).

## Methods and limits
Licensing remains E3/G3 and above in the stated audience (p.8); availability is not universal collection or detection effectiveness. Its historical introduction asserts a late-2021 signing-key acquisition (p.6), while the Board report says acquisition time/method were unresolved; this note does not adopt that historical claim. The conflict is a reason to verify source lineage even for official implementation guidance.
