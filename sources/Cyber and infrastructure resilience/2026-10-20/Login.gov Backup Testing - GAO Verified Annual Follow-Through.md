---
type: source
kind: report
title: "Identity Verification: GSA Should Demonstrate Its Implementation of Policies for Testing Data Backups on Login.gov"
author: ["U.S. Government Accountability Office"]
issued: 2025-06-03
publisher: "U.S. Government Accountability Office"
link: "https://www.gao.gov/products/gao-25-107000"
report-number: "GAO-25-107000"
accessed: 2026-10-20
license: "U.S. government work; GAO authorizes reproduction and distribution of the entire product"
tier: 1
areas: ["Cyber and infrastructure resilience", "AI security and control"]
topics: ["Application recovery, backup access and failure recurrence", "Application recovery testing and backup integrity"]
found-by: "codex-1; dot escher draft"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Identity Verification: GSA Should Demonstrate Its Implementation of Policies for Testing Data Backups on Login.gov

**Provenance.** Imported a dot draft after checking the June 2025 report's backup findings, methods, GSA comments and current recommendation tracker. Read the official [HTML edition](https://files.gao.gov/reports/GAO-25-107000/index.html) and relevant pages of the [accessible PDF](https://www.gao.gov/assets/880/879509.pdf). The PDF's printed pages are cited below. The 2026 tracker update is a later record, not text from the original report.

**Who is behind it.** GAO provides congressional oversight separate from operator GSA. Its audit reviewed policies, procedures and third-party assessments against NIST practices; its performance-audit period was July 2023–June 2025 (Letter, pp. 2–3; Appendix I). GSA's comments defend its broader data-protection posture and seek a narrowly scoped report title (accessible text of Appendix II, pp. 35–36). The staffing explanation below is GSA's account, not a demonstrated causal estimate.

## Facts

- The original report says Login.gov "regularly backed up its data" but had not fully established and implemented backup-testing policies and procedures (p. 24; HTML data-protection findings following Table 8). Issued June 3, 2025; original GAO audit finding. ^f1
- GSA supplied an updated testing policy, but GAO found "it is not yet evident" that it was fully implemented or achieving intended results (p. 25). GSA attributed the gap to its security-engineering team not being fully staffed until January 2024. As of the 2025 report; original GAO assessment of implementation, repeating GSA's staffing explanation. ^f2
- The [recommendation tracker](https://www.gao.gov/products/gao-25-107000) now says "Closed – Implemented". GAO dates its check as "In 2026, we verified" and identifies test output from "June 2025" and "June 2026" demonstrating annual backup testing (Recommendations for Executive Action). Accessed October 20, 2026; original GAO follow-through record. The page supplies no exact closure date and does not describe GAO witnessing restoration. ^f3

## Views

- GAO recommends demonstrating implementation of the backup-testing policy to improve assurance of data integrity and availability (p. 25). Its later tracker regards the documentary evidence as sufficient to implement that recommendation. Neither passage quantifies recovery-time or recovery-point performance. ^v1
- GSA argues that the finding should be scoped to demonstrating backup testing, because a broader title could imply inadequate protection of personal information; it accepts the recommendation (May 6, 2025 comments, accessible PDF pp. 35–36). This is the audited operator's interpretation. ^v2

## Summary

The report compares Login.gov with commercial identity-verification services, but the finding relevant here concerns a specific backup-testing control. GAO distinguished regular creation of backups from evidence that testing policy had been implemented and was producing its intended results. GSA had an updated policy by the review's conclusion, which did not by itself satisfy that evidential requirement.

The live recommendation record changes the account of follow-through. In 2026 GAO reports checking procedures and test output for two annual cycles, June 2025 and June 2026, and closes the recommendation as implemented. That is evidence of independently reviewed implementation documentation. The record does not state that GAO observed an end-to-end restoration exercise, measured service recovery, or validated behavior under an adversarial outage.

These stages belong in one work's source note while retaining separate dates: the original finding, operator response, and later oversight disposition. The current closure status should not be projected back into June 2025, and the original implementation gap should not be described as still open in October 2026.

## Key numbers

- Audit period: July 2023–June 2025 (Letter, p. 3).
- Annual test-output dates reviewed later: June 2025 and June 2026 (current tracker; accessed October 20, 2026).

## Methods and limits

Read the scoped findings and follow-through, not every commercial-comparison result. GAO's underlying procedures and test outputs are not provided on the tracker and were not inspected here. There is no reported recovery-time objective, recovery-point result or witnessed operational restoration in the passages reviewed. Documentary verification supports closure of this recommendation without certifying broader recovery readiness.

## Editions and full text

- [Original report HTML](https://files.gao.gov/reports/GAO-25-107000/index.html), [46-page standard PDF](https://www.gao.gov/assets/gao-25-107000.pdf), and [47-page accessible PDF](https://www.gao.gov/assets/880/879509.pdf) are editions of one report; only the HTML and accessible PDF were read.
- Login.gov Backup Testing - GAO Verified Annual Follow-Through - Full text retains all 47 physical positions of the accessible PDF, including its official text transcription of GSA's image-only comments. The 2026 tracker entry is preserved separately in that file and labelled as a dated supplement.
