---
type: source
kind: report
title: "The Completeness and Accuracy of Birdstrike Reporting in the UK"
author: ["UK Civil Aviation Authority, Safety Regulation Group"]
issued: 2006-11
publisher: "UK Civil Aviation Authority"
link: "https://www.caa.co.uk/publication/download/13361"
report-number: "CAA Paper 2006/05"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["AI incident reporting regimes and precedents","Incident-reporting completeness and surveillance denominators"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Completeness and Accuracy of Birdstrike Reporting in the UK (CAA Paper 2006/05)

**Provenance.** A UK CAA research paper, November 2006. A delegated reader found it while searching for measured aviation under-reporting. The PDF was retrieved with `fetch-source`, and sections 1–2 (Report Pages 1–4) plus a passage of Appendix A were read in this session. The delegated reader reports the paper was prepared for the CAA by consultants; that attribution was not checked here, so the CAA is given as author.

**Who is behind it.** The regulator's Safety Regulation Group, assessing its own reporting schemes: the Mandatory Occurrence Reporting Scheme (MORS) and the CAA birdstrike database. The method mixes data analysis with structured interviews of operators and aerodromes (Report Page 1).

## Facts
- Scope: the paper "concentrates on the period prior to the mandating of reporting (1990 – 2003) and the two years (2004 – 2005) after reporting was made mandatory" (§1.3, Report Page 1). ^f1
- What the mandate changed: "Prior to January 2004 operators were required to report only those strikes that caused damage ... The mandate, however, required pilots to report all strikes occurring in UK airspace" (§2.1, Report Page 2). ^f2
- No ground truth: "There was no independent benchmark of incident rates against which to judge the completeness of reporting" (Appendix A). ^f3
- Proxy method: "The higher the ratio of non-serious to serious reports, the better the reporting culture is likely to be. Hence this ratio can be an indicator of the completeness of reporting" (§2.4, Report Page 3). ^f4
- Finding: "the reporting culture was worsening in the period prior to the mandate, and that the mandate reversed this trend" (§2.4, Report Page 4). There was also "a marked increase in reports in 2004 and 2005, following the mandate" (§2.3, Report Page 2). ^f5
- Where the loss occurred: operator reporting fell markedly to 2000, and "No credible mechanism could be identified that could have so substantially changed the actual number of birdstrikes ... so the implication is that there have been major changes in the completeness of reporting by aircraft operators" (Report Page 4). The fall "is most likely to reflect problems at the 'secondary' reporting level – i.e. from airlines' internal safety departments to the CAA – rather than in the 'primary' reporting rate from pilots to their safety departments" (Report Page 4). ^f6

## Views
- The CAA authors judge the 2004 mandate effective at reversing a decline in reporting completeness. They describe the evidence as indicative because "It was not possible to discern conclusively how much of this variation could be explained by changes in the completeness of reporting" (§2.4, Report Page 3). ^v1

## Summary
Without an independent count of birdstrikes, the CAA inferred reporting completeness from two indicators. One was reports per air transport movement. The other was the ratio of non-serious to serious reports, on the reasoning that serious events are reliably reported and so act as a benchmark, while minor events are sensitive to reporting culture. Before the 2004 mandate, which extended the duty from damaging strikes to all strikes, the ratio fell markedly. Operator reports declined to 2000 with no plausible change in actual strikes. After the mandate both indicators recovered. Interviews placed most of the loss not with pilots but between airline safety departments and the regulator, partly owing to problems introducing electronic reporting systems.

Two ideas transfer. The minor-to-serious ratio can track completeness when no ground truth exists, and could be applied to AI incident records over time. And loss often happens at the organisational relay to the regulator rather than at the frontline, which is the step a developer-reported AI regime depends on.

## Key numbers
- Pre-mandate period 1990–2003; post-mandate 2004–2005 (§1.3; ^f1).
- Figure 2 shows the minor-to-serious ratio over 1990–2005; exact values were not extracted from the figure text.

## Methods and limits
- A proxy method that gives no absolute reporting rate. The ratio can shift for real reasons, such as aircraft or bird populations, which the paper lists in Appendix A.
- Only two post-mandate years.
- Interview findings are qualitative.
