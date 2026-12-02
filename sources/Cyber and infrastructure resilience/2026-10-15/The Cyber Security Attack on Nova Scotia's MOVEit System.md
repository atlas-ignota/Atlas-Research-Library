---
type: source
kind: report
title: "The Cyber Security Attack on Nova Scotia’s MOVEit System: Public Report"
author: ["Nova Scotia Department of Cyber Security and Digital Solutions"]
issued: 2024-05-29
publisher: "Government of Nova Scotia"
link: "https://novascotia.ca/privacy-breach/docs/cyber-security-attack-moveit-public-report.pdf"
accessed: 2026-10-15
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Cyber Security Attack on Nova Scotia’s MOVEit System: Public Report

**Provenance.** Original provincial after-action report, found via searches for MOVEit government reviews; read the full report. Full text: The Cyber Security Attack on Nova Scotia's MOVEit System - Full text. Companion independent review: [[MOVEit File Transfer System Privacy Breach - Nova Scotia IR25-01]].

**Who is behind it.** The department operating the compromised system reports on its own response. IBM Security Services, already on retainer, performed the forensic analysis; IBM's underlying report is not supplied. The province has an interest in reassuring citizens.

## Facts
- A staff member recognized the vulnerability June 1; patching and service restoration occurred that day. CCCS requested further investigation June 2 and the province took the system offline again: "a new major incident was declared" (p. 2). As of May 2024; original operator chronology, not a claim that the June 1 containment assessment was complete. ^f1
- IBM confirmed theft on May 30–31 and confinement to MOVEit; the report says "no data had been taken since the original patching activities" (p. 2). As of May 2024; operator repeats retained forensic responder's finding, underlying analysis unavailable. ^f2
- Detailed file analysis began June 4. "By June 14, 2023, the initial file review was completed" (pp. 3–4), with first letters June 16. As of May 2024; original record. Derived intervals: 10 days from detailed-review start, 13 days from first response, 14 days from May 31 disclosure. ^f3
- "5,860 files were compromised", including compressed files; "Notification was completed by the end of September 2023" (p. 4). As of May 2024; original record. About four months to finish notification, a different endpoint from the initial file review. ^f4

## Views
- The department proposes improved data management, incident-response capacity and mandatory awareness training (p. 5). No quantified confidence or estimated time saving; it does not credit SBOMs. ^v1

## Summary
This unusually explicit government chronology separates the software response, forensic scope and affected-person workflow. Identifying a known deployed product and applying a patch took roughly a day after vendor publication. The response nevertheless reopened the next day after external advice to investigate suspicious addresses. Initial review of stolen files took until June 14, and individualized notifications continued through September. Some records concerned the same person in multiple roles, so the report estimates rather than counts unique people.

The case is evidence against treating a successful patch or a restored service as proof that impact scoping is finished. It does not measure time to inventory all MOVEit installations: the affected provincial service was already known. The bottleneck subsequently involved classifying data and mapping it to people across departments. No test compares SBOM users, asset inventories or alternative discovery processes.

## Key numbers
- June 1 initial response; June 2 investigation reopened; June 4–14 initial detailed review; June 16 first letters; end-September notification completion (pp. 2–4; f1–f4).
- 5,860 stolen files; estimated 100,000 unique affected people (p. 4). The 2025 commissioner cautions that the exact unique count remains unclear.

## Methods and limits
Retrospective operator report without an independently reproduced file ledger. Initial review is not a certified final completeness timestamp. Province-wide data review is not a multi-enterprise software-inventory experiment. Later vulnerabilities on June 15–16 required additional blocking and patches; the report says those episodes caused no additional theft (p. 2).
