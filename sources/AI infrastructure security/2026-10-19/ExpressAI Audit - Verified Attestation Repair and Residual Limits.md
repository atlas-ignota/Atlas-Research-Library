---
type: "source"
kind: "report"
title: "Pentest-Report ExpressVPN ExpressAI Client, Crypto & Infrastructure 03.2026"
author: ["Cure53","Heiderich, M.","Bleichenbacher, D.","Piechota, M.","Elrod, M.","Hippert, N."]
issued: "2026-03-20"
publisher: "Cure53"
link: "https://cure53.de/pentest-report_expressvpn-ai_2026.pdf"
accessed: "2026-10-19"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Pentest-Report ExpressVPN ExpressAI Client, Crypto & Infrastructure 03.2026

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/ExpressAI Audit - Verified Attestation Repair and Residual Limits.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: 39-page auditor-hosted report, footer Mar20,26.

**Who is behind it.** ExpressVPN commissioned Cure53 in February2026. External assessor received sources, documentation and staging access under white-box approach; customer-commissioned evaluation.

## Facts

- Five senior testers; 22 working days allocated, not 22 elapsed days. Exact excerpt: "twenty-two working days were allocated" (Conclusions, printed p37; introduction p3 lists five testers). As of March2026 audit. Original source's own reported result or documented design; not independently replicated here. ^f1
- Attestation verification finding EXP-23-007 has auditor-verified closure. Exact excerpt: "Cure53 verified the fix" (EXP-23-007 Fix Note, printed p15). As of March2026 audit. Original source's own reported result or documented design; not independently replicated here. ^f2
- Forward secrecy remains outside stated design goal; informational issue not repaired vulnerability. Exact excerpt: "Forward Secrecy is not currently a design goal" (EXP-23-019 Note from ExpressVPN, printed pp35–36). As of March2026 audit. Client design statement reproduced in audit; auditor conclusion also treats lack of PFS as informational. ^f3

## Views

- Cure53 expressly verifies a fix for missing client attestation checks, providing stronger dated closure evidence than client assertion alone. The report also retains design limitations and an unresolved status inconsistency. ^v1

## Summary

The white-box ExpressAI review covers supplied client, backend, cryptographic and infrastructure material. Its assigned working days are an effort allocation, rather than elapsed test duration. A selected attestation finding includes a direct assessor verification of its fix. This supports a narrow repair claim, while another issue has inconsistent false-positive and fix-note labels, and forward secrecy remains outside the stated design goal. These qualifications prevent a list of fixes from becoming a claim of complete or continuous production confidentiality. The import checked scope, status entries, selected fix notes and conclusions without reviewing source archives or live deployments. The retained text omits a credential-containing line and adjacent wrapping, with the omission marked. Counts are audit findings and status observations, not frequencies of real-world compromise.

## Key numbers

- Five senior testers; 22 working days allocated, not 22 elapsed days. (see [[#^f1]]).
- Attestation verification finding EXP-23-007 has auditor-verified closure. (see [[#^f2]]).

## Methods and limits

Read header, introduction, scope, methodology, complete fix-status table, selected fix notes and conclusions; no exploit steps copied. No source archives, production deployment or replication inspected.

## Source and versions

- https://cure53.de/pentest-report_expressvpn-ai_2026.pdf
