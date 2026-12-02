---
type: "source"
kind: "report"
title: "In the Matter of Virtu Americas LLC (f/k/a KCG Americas LLC): Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2019-09-30"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2019/34-87155.pdf"
report-number: "34-87155; File 3-19563"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Regulation SCI systems oversight and enforcement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of Virtu Americas LLC (f/k/a KCG Americas LLC): Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order

**Provenance.** Original SEC consent order, found through SCI enforcement searches. Read its summary, threshold-monitoring findings, violation list and sanctions. The order's File No. is 3-19563; the SEC case-summary webpage gives a conflicting number, so this note follows the PDF header.

**Who is behind it.** The SEC issued settled findings; Virtu consented without admitting or denying them apart from jurisdiction (p. 1). Virtu operated the former KCG MatchIt dark pool. A settled enforcement case is selected evidence of noncompliance, not a representative outage sample.

## Facts
- KCG tried to keep its ATS below SCI thresholds, but “the Volume Monitoring System did not function as intended” because its execution-volume calculation omitted trades (p. 2, ¶1; p. 4, ¶11). As found September 2019 concerning 2015 onward; original settlement findings. ^f1
- SEC examiners “identified this issue during a routine exam” in October 2016 (p. 4, ¶12); the first logic error was fixed that month (p. 5, ¶16). A second batching problem led to additional threshold exceedances through April 2017 and was identified in August 2017 (¶17). As found 2019; original findings, not counts of unreported outages. ^f2
- Despite qualifying, KCG did not “file any quarterly or annual reports” required by SCI, nor establish required policies, perform an annual review, meet specified continuity requirements or retain required records (pp. 4–5, ¶13). As found 2019 concerning compliance beginning November 3, 2015; original findings. ^f3
- The sanction was “$1,500,000.00”, censure and cease-and-desist relief for SCI Rules 1001, 1003, 1004 and 1005 (p. 7, IV). As ordered September 30, 2019; original penalty and scope. ^f4

## Views
- The SEC's order reasons that a firm choosing automated volume limits still has an obligation to monitor whether it actually qualifies for SCI (p. 5, ¶14). It supplies no comparative effectiveness estimate. ^v1

## Summary
The case illustrates the challenge of threshold-based scope. KCG chose automation to keep its ATS outside SCI, but the automation itself had a reporting-logic error. The ATS crossed the volume thresholds and qualified, while its operator failed to implement recurring reports, annual review, continuity controls and records.

A routine SEC examination found the first error in October 2016; a later self-identified batching problem caused additional exceedances. The order treats the duty to determine coverage as remaining with the operator, regardless of its automated limits. It does not establish an outage or systems intrusion and should not be added to an event tally merely because an SCI enforcement action occurred.

## Key numbers
- $1.5 million SCI penalty (IV.C).
- First error identified/fixed October 2016; second issue identified August 2017 (¶¶12, 16–17).

## Methods and limits
Read the primary order, eight PDF pages. Consent findings, no admissions apart from jurisdiction. There is no outage-frequency analysis and no numerical count of missing incident reports.
