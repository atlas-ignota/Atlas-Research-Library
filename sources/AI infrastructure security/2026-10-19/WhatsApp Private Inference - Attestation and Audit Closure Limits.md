---
type: "source"
kind: "post"
title: "What we learned about TEE security from auditing WhatsApp's Private Inference"
author: ["Trail of Bits"]
issued: "2026-04-07"
publisher: "The Trail of Bits Blog"
link: "https://blog.trailofbits.com/2026/04/07/what-we-learned-about-tee-security-from-auditing-whatsapps-private-inference/"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# What we learned about TEE security from auditing WhatsApp's Private Inference

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/WhatsApp Private Inference - Attestation and Audit Closure Limits.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: HTML assessor article.

**Who is behind it.** Trail of Bits reports its commissioned customer audit and promotes TEE-security services. First-hand assessor account, distinct from NCC Group assessment. No independent verification of this article's rollout claims performed.

## Facts

- Trail of Bits reports 28 findings including eight high-severity findings in prelaunch review. Exact excerpt: "Our review identified 28 issues, including eight high-severity findings" (The challenge of using AI with end-to-end encryption). As of 2026-04-07 retrospective prelaunch-review account. Original engaged assessor statement. ^f1
- Prelaunch remediation comprised 16 complete fixes, four partially addressed issues, and eight low/informational issues deliberately unresolved. Exact excerpt: "Meta resolved 16 issues completely and partially addressed four others" (How Meta fixed the remaining issues; following sentence gives eight unresolved issues). As of 2026-04-07, describing before launch. Original assessor account of remediation; underlying fix-review evidence not examined. ^f2

## Views

- Trail of Bits treats attestation, measured configuration, authenticated platform information and deployment reproducibility as distinct assurance requirements. Its detailed remediation tally qualifies broad opening language about all vulnerabilities being patched. ^v1

## Summary

The assessor article recounts its prelaunch review of WhatsApp Private Inference. Its detailed remediation section distinguishes complete fixes, partial treatment and low/informational findings left unresolved with client justifications. This is more precise than collapsing all findings into a fully closed state. The lessons concern what particular attestation and deployment checks establish, rather than a blanket claim that every TEE design fails. Physical-security assumptions and incomplete image reproducibility remain relevant limitations. The source is the engaged consultancy’s first-hand public account, with service-marketing incentives. The import read the article but not its linked full audit, fix-review appendix, code or production environment. It supplies dated scoped findings and repair claims without establishing ongoing independent fleet assurance or universal model-weight confidentiality.

## Key numbers

- Trail of Bits reports 28 findings including eight high-severity findings in prelaunch review. (see [[#^f1]]).
- Prelaunch remediation comprised 16 complete fixes, four partially addressed issues, and eight low/informational issues deliberately unresolved. (see [[#^f2]]).

## Methods and limits

Complete HTML prose/footer read; operational payload detail excluded from results. Linked audit and appendix F, code, webinar and production environment not inspected or replicated.

## Source and versions

- https://blog.trailofbits.com/2026/04/07/what-we-learned-about-tee-security-from-auditing-whatsapps-private-inference/
