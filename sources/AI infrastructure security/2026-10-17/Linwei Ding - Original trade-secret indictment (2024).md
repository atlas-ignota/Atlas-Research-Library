---
type: "source"
kind: "report"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Human insider detection and timely containment"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "United States v. Linwei Ding — Indictment"
author: ["United States District Court, Northern District of California, Grand Jury"]
issued: "2024-03-05"
publisher: "United States Department of Justice"
link: "https://www.justice.gov/archives/opa/media/1341356/dl"
report-number: "3:24-cr-00141-VC, original four-count indictment"
---

# United States v. Linwei Ding — Indictment

**Provenance.** Original filed indictment, downloaded through DOJ and read for technical assets, copying and discovery chronology. This is an earlier charging instrument, not the later superseding indictment or trial verdict.

**Who is behind it.** Federal grand jury/prosecutors presenting allegations. Compare the later [[Linwei Ding economic-espionage acquittal order (August 2026)]] and [[Former Google Engineer Found Guilty of Economic Espionage and Theft of Confidential AI Technology]]; later evidence narrows both dates and legal conclusions.

## Facts

- The indictment alleges initial uploads "on May 21, 2022" (¶15, printed p.4), continuing until May 2, 2023 with over 500 unique confidential files (¶15, p.5). These are the original allegation's endpoints, not a substitute for the later court's May 2022–April 2023 trade-secret period. As of March 2024; original allegation. ^f1
- Copying passed through Apple Notes, conversion to PDFs, and personal Google Cloud; "This method helped DING evade immediate detection" (¶15, p.5). As of March 2024; original allegation. ^f2
- A separate upload occurred "On or about December 2, 2023" (¶22, p.6); Google had detected it by a December 8 investigator interview and obtained a self-deletion affidavit. As of March 2024; original allegation. This bounds that later event's detection at no more than six days, not the original campaign's delay. ^f3
- "On or about December 29, 2023, Google learned" of Ding's CEO presentation (¶25, p.6), suspended access, and retrospectively found the earlier uploads. From May 21, 2022 this is about nineteen months (587 days if December 29 is exact); from May 2, 2023 about eight months (241 days). As of March 2024; original allegation plus explicitly approximate calendar calculation. ^f4
- The four original counts concern TPU design/software, GPU hardware and management/performance specifications, and workload-management software (counts table, pp.8–9). This is AI systems engineering information, not alleged model-weight exfiltration. As of March 2024; original charging descriptions. ^f5

## Views

- Prosecutors allege a plan to replicate and improve Google's compute platform through Chinese companies; this document cannot establish either successful implementation or the later-disputed statutory government-benefit intent. ^v1

## Summary

The initial charging document is especially useful for separating two detection episodes. A December 2023 upload led to an interview and deletion assurance. Google later learned of the engineer's outside startup activity and reviewed older network records, uncovering a copying campaign dating to 2022. Collapsing the two episodes produces an incorrectly short detection interval.

The alleged technique used a format-conversion step between internal documents and external cloud upload, frustrating direct-document detection. The stolen material concerned how AI compute infrastructure is designed and operated. Later trial findings support theft, but the economic-espionage convictions were subsequently set aside; the original indictment should be used for its dated allegations and investigation account.

## Key numbers

- Over 500 unique confidential files; not synonymous with the later trial's over 2,000 pages (¶15).
- Approximate nineteen-month first-upload-to-retrospective-discovery interval; a separate later upload was detected within six days (¶¶15,22,25).

## Methods and limits

Charging allegations, partly degraded PDF extraction. Timing calculations use approximate dates and differ from the later order's trial-specific endpoints. The counts table was used only for asset categories, not numeric row comparisons.
