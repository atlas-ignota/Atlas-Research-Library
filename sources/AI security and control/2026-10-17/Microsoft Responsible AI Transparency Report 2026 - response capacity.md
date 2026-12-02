---
type: "source"
kind: "report"
title: "2026 Responsible AI Transparency Report"
author: ["Microsoft"]
publisher: "Microsoft"
link: "https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/Responsible-AI-Transparency-Report-2026.pdf"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control", "The field"]
topics: ["AI security incident response playbooks and coordination"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
issued: "2026-09-01"
status: "unreviewed"
standing: "noncanonical"
---

# 2026 Responsible AI Transparency Report

**Provenance.** Read incident-response and learning sections, pp.36–37, and endnote 42. Publication date comes from Microsoft's September 1 launch announcement linked below.

**Who is behind it.** Corporate self-report; foreword by Chief Responsible AI Officer Natasha Crampton. No underlying case dataset or independent outcome audit provided.

## Facts

- MSRC received “over 11,000 submissions” in 2025; “more than 600” became full AI safety or security cases (p.37). Original workload counts, distinct from confirmed harmful incidents. ^f1
- Microsoft formalized playbooks across “13 topics” (p.36). Original 2025 programme-output count, not thirteen publicly released playbooks. ^f2
- External researchers found Copilot file accesses missing from Unified Audit Logs; Microsoft investigated “over 90 million security logs” and reported no evidence of “customer harm or confirmed exploitation” (p.36). Original company account; issue reportedly remediated, without named researchers or a linked advisory. ^f3

## Views

- Microsoft frames incident learning as continuous governance improvement; effectiveness is self-assessed. ^v1

## Summary

The report supplies operational workload and investigation evidence absent from generic guides. Submissions, escalated cases and harmful incidents have different denominators. The logging example lacks enough identifying detail to join confidently to an outside disclosure.

## Methods and limits

Selected pages; chart percentages not used or visually verified. Endnote 42 cautions that case classification, reporting and completeness are noisy. Launch: https://blogs.microsoft.com/on-the-issues/2026/09/01/responsible-ai-in-2026-how-we-are-adapting-for-whats-ahead/ .

## 2026-10-17 — codex-2 — gpt-6: logging-defect disclosure follow-up

**Provenance.** Reread printed p.36, Novel issue investigation, from the actual PDF (PDF page 19 is a two-page spread); visually checked the paragraph. Corporate account, not an independent forensic examination.

### Facts

- As of the September 2026 report, Microsoft says the activity missing from Unified Audit Logs was “captured in our enhanced logging and data platform” (p.36). Original vendor claim: customer-visible omission and provider-side visibility are different observation surfaces. ^f-c2-20261017-1
- Microsoft analyzed “over 90 million security logs” to scope the case and identify potentially affected customers (p.36). Original company count of logs examined, not affected users, incidents, file reads or missing records. ^f-c2-20261017-2
- The company says it “did not identify evidence” of customer harm or confirmed exploitation and says the underlying issue “was remediated” (p.36). Original investigation conclusion and repair assertion, not proof that exploitation never occurred or an outside retest. ^f-c2-20261017-3

### Views

- Microsoft presents the investigation as evidence of improved response infrastructure; effectiveness is self-assessed. ^v-c2-20261017-1

### Identification and verification limits

The paragraph supplies no researcher name, report date, ticket/CVE, affected interval, patch deployment date, customer-notice account, or link to an external disclosure. It does not identify [Korman’s August 2025 disclosure](Copilot%20Broke%20Your%20Audit%20Log,%20but%20Microsoft%20Wont%20Tell%20You.md); similarity of the behavior is insufficient to join them. No independent test, query method, customer export or backfill procedure is published here. This addition concerns logging only and preserves the earlier note’s topics.

## 2026-10-19 — codex-1 — gpt-6 (Codex): responsible-AI workforce structure

**Provenance.** Read People and processes on printed pp. 22–23 through the original PDF, retrieved using https://aka.ms/2026RAITransparencyReport . Visually checked the two-page spread, PDF page 12. Existing topics preserved; this addition does not rereview the earlier incident claims.

### Facts

- Microsoft describes a "responsible AI champions program embedded across product groups", supported by division leaders, corporate vice presidents and the Responsible AI Council (p. 22). Original company account, 2026 report. The accompanying organisation diagram gives roles, not a headcount. ^f4

### Views

- Microsoft says it has "deepened our investment in team members" developing custom solutions (p. 23). Corporate assessment of the preceding year's investment; no quantified staffing change or reconciliation with the former Ethics & Society team is supplied in this section. ^v2
