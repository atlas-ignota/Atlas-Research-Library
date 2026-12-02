---
type: source
kind: dataset
title: "Recommendations data as of the September 16, 2026, Board Vote"
author: ["U.S. Chemical Safety and Hazard Investigation Board"]
issued: 2026-09-16
publisher: "U.S. Chemical Safety and Hazard Investigation Board"
link: "https://www.csb.gov/assets/1/6/All_rec_status_update_9-16-2026.xlsx"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Safety investigation recommendations and verified follow-through"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Recommendations data as of the September 16, 2026, Board Vote

**Provenance.** Downloaded the original XLSX linked from the CSB [Recommendations Statistics](https://www.csb.gov/recommendations/statistics/) page, which identifies the September 16, 2026 Board vote. Read its headers and computed status and timing statistics from every populated record. The normalized reproduction is CSB recommendation status dataset - September 2026 - Full text.

**Who is behind it.** CSB maintains and votes on its own recommendation classifications. It is an independent, nonregulatory chemical-incident investigator. Status data records the Board's assessment of recipient evidence, not an independent audit of accident prevention. No inference about recipients' private actions follows from an open status.

## Facts
- The workbook separates "Recommendation Status", "Recommendation Date Issued", and "Date Closed" (sheet1, row 1). As of September 16, 2026; original agency dataset. There are 1,061 populated records and 1,061 unique Record Numbers, matching the statistics page's total. ^f1
- Library calculation: 680 records have "Closed - Acceptable Action", 74 "Closed - Acceptable Alternative Action", and 27 "Closed - Exceeds Recommended Action" (column C). Together these are 781/1,061 = **73.61%** of all issued recommendations. These are the three successful-action categories, rather than every closed recommendation. Same snapshot; original classifications, independently calculated totals. ^f2
- Library calculation: the other closed categories are 68 "Closed - No Longer Applicable", 46 "Closed - Unacceptable Action/No Response Received", and 37 "Closed - Reconsidered / Superseded" (column C). Thus 932/1,061 = 87.84% are closed overall, but 151 closures do not establish acceptable completed action. Same snapshot; original classifications, calculated totals. ^f3
- Library calculation from "Recommendation Date Issued" to "Date Closed" (columns E and M): all 781 successful-action records have both dates; median **1,031 days**, mean **1,365.32 days**, range **66–7,895 days**. None has a negative interval. These are approximately 2.82 median and 3.74 mean years, using 365.25 days/year. Same snapshot; calculated administrative closure intervals, not observed commissioning dates. ^f4
- Library calculation: 129 remain open: 74 awaiting response/evaluation/approval, 44 "Open - Acceptable Response or Alternate Response", and 11 unacceptable/no response (column C). Federal-government recipients have 63 acceptable completed-action records out of 126 recommendations (50%); corporate recipients 194/248 (78.23%); facility recipients 171/237 (72.15%). Same snapshot; descriptive differences, without adjustment for age or recommendation difficulty. ^f5

## Views
- Library inference: an incident-learning compact should separately count all issued recommendations, acceptable completed actions, other closures, and outstanding actions. Counting every closed record as an implemented fix would inflate this snapshot by 151 records, or 14.23 percentage points. This follows directly from the status categories, not from an effectiveness experiment. ^v1

## Summary
The latest downloadable CSB snapshot provides a reproducible answer to the uptake question. About three quarters of recommendations had successful-action classifications by the snapshot date. The agency website's rounded 88% closure headline includes unsuccessful, superseded and inapplicable recommendations, so it is an unsuitable standalone implementation estimate.

Among successfully closed recommendations, the typical issue-to-closure interval was almost three years, with a long tail extending beyond twenty years. Of these completed cases, 98 closed within 365 days, 417 within 1,096 days and 566 within 1,826 days. These are conditional proportions among completed cases: they do not estimate the probability that a newly issued recommendation will be implemented within one, three or five years. Open cases are excluded from the timing calculation.

The workbook is useful for identifying specific recipients and delayed recommendations for correspondence review. It does not contain repeat-accident outcomes, counterfactuals, operational implementation dates, or systematic independent field verification.

## Key numbers
- 781/1,061 successful-action classifications, 73.61%; 932/1,061 all closures, 87.84% (column C; ^f2–^f3).
- Median 1,031; mean 1,365.32 days, n=781 (columns E/M; ^f4).
- Longest acceptable closure: 2001-5-I-DE-R10, issued 2002-08-28, closed 2024-04-09, 7,895 days (row identified by Record Number; columns B/E/M).

## Methods and limits
Parsed the XLSX OpenXML shared strings and sheet1 cells with PowerShell/.NET; excluded only the header and rows lacking a Record Number. Counted exact status strings. Converted numeric Excel serial dates using DateTime.FromOADate; subtracted issuance from closure; calculated the median of the sorted 781 intervals. Status sums reconcile to 1,061 and all closed categories to 932. Full reproduction retains all thirteen fields, with dates normalized to ISO and original status strings. Raw workbook and derived JSON remain in downloads; the full text provides a portable complete table.

This is a stock of recommendations of differing ages, with right censoring of open cases and no adjustment for recipient or intervention mix. Closure may lag the operational fix. Supersession or inapplicability can be appropriate without constituting implementation. The [CSB FAQ](https://www.csb.gov/recommendations/faq/) defines acceptable planned responses separately from completed action.
