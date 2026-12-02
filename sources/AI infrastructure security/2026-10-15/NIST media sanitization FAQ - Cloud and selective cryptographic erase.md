---
type: source
kind: webpage
title: "Frequently Asked Questions for NIST SP 800-88r2, Guidelines for Media Sanitization"
author: ["National Institute of Standards and Technology"]
issued: 2026-07-16
publisher: "National Institute of Standards and Technology"
link: "https://csrc.nist.gov/files/pubs/sp/800/88/r2/final/docs/sp800-88r2-faq.pdf"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Auditing model-weight custody and retirement","Model-weight copies, hosting custody and inventory completeness"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NIST media sanitization FAQ: cloud and selective cryptographic erase

**Provenance.** Official supplemental PDF to [[NIST SP 800-88 Rev 2 - Guidelines for media sanitization]], found by a delegated reader and fetched with the prescribed helper. Parent read cover and Q1–9/Q13, particularly Q5 and Q13. Published date is explicit; the named contact is not treated as the document's individual author.

**Who is behind it.** NIST clarification of its own guidance, rather than an audit or a cloud vendor's claim. No vendor-specific validation results are supplied.

## Facts

- Selective file/partition CE is permitted when needed, but only with "absolute confidence that target data never escaped that encrypted boundary" (Q5, p.2). As of July 16, 2026; original NIST clarification, with the confidence requirement qualitative rather than an empirical acceptance test. ^f1
- Cloud owners cannot execute physical destruction or overwrite of abstracted media; NIST requires review of service agreements so key management is secure and "zeroization can be traceably validated" (Q13, p.7). As of July 16, 2026; original clarification. ^f2

## Views

- NIST prefers whole-media sanitization because of spilling, overprovisioning and remapping. Library inference: per-model key erasure must establish that weights and working copies stayed inside the relevant encryption boundary; possession of a model-specific key ID alone does not demonstrate this. ^v1
