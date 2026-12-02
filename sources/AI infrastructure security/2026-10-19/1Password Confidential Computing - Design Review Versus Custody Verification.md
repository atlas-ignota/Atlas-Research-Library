---
type: "source"
kind: "report"
title: "1Password’s Confidential Computing System Design Review – Report"
author: ["Menghrajani, Alok","Quaxio/Zxs"]
issued: "2024-09-05"
publisher: "Quaxio/Zxs"
link: "https://bucket.agilebits.com/security/Zxs_Confidential-Computing-Platform-Review-Report.pdf"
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

# 1Password’s Confidential Computing System Design Review – Report

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/1Password Confidential Computing - Design Review Versus Custody Verification.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Version 1.0.0; cover date September 5, 2024.

**Who is behind it.** External consultant authored review from 1Password-provided design/developer documentation, supported by engineers. Client feedback remains operator assertions.

## Facts

- Review excludes hands-on tests and implementation validation. Exact excerpt: "any hands-on testing or technical validation" (Methodology, printed p2). As of Review report cover 2024-09-05. Original source's own reported result or documented design; not independently replicated here. ^f1
- Customer accepts finding #1 as informational with no planned design change. Exact excerpt: "not currently plans to change this design" (Attestations and enclave measurements, finding #1 / AgileBits Feedback, printed p9). As of Report containing client feedback. Original source's own reported result or documented design; not independently replicated here. ^f2
- Client asserts dependency-pinning fix released October 2024; no independent retest described. Exact excerpt: "released a fix in October 2024" (Other, finding #7 / AgileBits Feedback, printed p13). As of 2024-10. Client response reproduced by assessor; not independently verified closure. ^f3

## Views

- Menghrajani recommends later intrusion testing and design scrutiny. The report explicitly excludes implementation assurance and hands-on testing; client responses are separately attributed. ^v1

## Summary

The external review assesses supplied documentation for 1Password’s confidential-computing design. Its usefulness lies in the specific trust and visibility boundaries it identifies, including the difference between attesting a gateway and establishing which downstream code handles a request. This is a design assessment rather than an implementation penetration test. The client’s acceptance of an informational issue and later assertion of a dependency fix do not establish independent retesting. The cover date also precedes some reproduced client feedback, so it should not be mistaken for the final revision date. The import checked methodological exclusions, selected findings and the conclusion without reviewing code, reproducing builds or verifying deployments. It is a custody analogue with concrete external criticism and bounded client follow-through.

## Key numbers

- Customer accepts finding #1 as informational with no planned design change. (see [[#^f2]]).
- Client asserts dependency-pinning fix released October 2024; no independent retest described. (see [[#^f3]]).

## Methods and limits

Read header, methodology/limits, findings #1/#7, KMS boundary observation and conclusion. Not full code or deployment; no replication.

## Source and versions

- https://bucket.agilebits.com/security/Zxs_Confidential-Computing-Platform-Review-Report.pdf
