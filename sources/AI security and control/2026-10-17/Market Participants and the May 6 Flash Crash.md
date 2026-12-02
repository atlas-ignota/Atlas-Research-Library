---
type: "source"
kind: "post"
title: "Market Participants and the May 6 Flash Crash"
author: ["Berman, Gregg E."]
issued: 2010-10-13
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/newsroom/speeches-statements/spch101310geb-market-participants-may-6-flash-crash"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Consolidated audit trails and financial incident reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Market Participants and the May 6 Flash Crash

**Provenance.** SEC investigator's SIFMA speech about how the joint report was produced, found by following report-author commentary. Read the speech in the fetch-source text, including its methodological qualifications.

**Who is behind it.** Berman was Senior Advisor to the Director of SEC Trading and Markets and describes direct investigative participation and a prior financial-technology/risk-management career. He calls this a directors-cut account and says the views are his own. He advocates CAT, so its hypothetical benefit is an informed proponent's forecast.

## Facts
- **Different collection difficulty:** for the single-venue futures market, "the CFTC was able to assemble all the relevant data in just a few short weeks" (paragraph beginning “Because the E-Mini”). Original participant account, October 13, 2010, describing the May–September investigation. ^f1
- **Equity aggregation clock:** "a dedicated team focusing directly on this problem for three months"; "collection started in June" and "the middle of August" was when all required data reached one analysis database (paragraph beginning “This analysis led”). Original participant account; do not relabel this as four months of pure collection. ^f2
- **Missing comprehensive record:** ideally investigators wanted "every order, on every venue (whether public, OTC, or dark), who submitted it, how it was routed, how it was executed or canceled"; "this type of market structure data does not exist in a comprehensive form" (paragraph beginning “Ideally”). Original account of missing cross-venue identities and order lifecycle coverage, as of October 2010. ^f3
- **Resolution limitation:** "In general we aggregated information on a minute-by-minute basis" and "we therefore may have missed fleeting intra-minute events" (paragraph beginning “When we requested data”). Original description; Berman reports warnings that reconstruction to milliseconds was impossible because of lags/uncertainties, while defending minute-level liquidity conclusions. ^f4
- **Interviews supplemented records:** "teams of 20 or more people" conducted "extensive multi-hour interviews" through June, July and the first half of August, peaking at "three or four of these interviews per day" (paragraph beginning “Throughout June”). Original participant account; neither a total headcount nor an investigator-hours estimate. ^f5

## Views
- Berman says the report had the evidence needed for its liquidity analysis despite incomplete fine-grained reconstruction. He distinguishes observed liquidity withdrawal from its reported motives, obtained through interviews (data collection/interview passages). No numerical confidence is stated. ^v1
- He predicts CAT would let regulators reconstruct events much sooner and that building it would improve participants' own systems. The reasoning draws on his prior implementation experience; the counterfactual is not a measured CAT effect (paragraphs beginning “At the end of May” and “I believe”). ^v2

## Summary
Berman separates the investigation into market-data assembly and interviews. The E-mini's single market made collection relatively quick; equities required harmonizing venue-specific formats, conventions and databases. A June-to-mid-August aggregation effort was embedded in a broader three-month data analysis effort. The desired comprehensive record of order origins, routing and outcomes across public and non-public venues did not exist. Even aligning quotes and trades was difficult, so investigators generally used minute-level aggregates and might have missed shorter events.

He argues that this still established the temporal order of liquidity crises and gave a sufficiently robust liquidity account. Interviews then supplied evidence about why firms paused: perceived unreliable prices, risk limits and uncertainty, rather than simply routing failures. This distinction matters because transaction logs cannot themselves reveal every human or automated decision's motivation.

His claim that CAT would have allowed the speech months earlier is a prediction made before implementation. It is useful evidence of the intended benefit, not proof of subsequent investigation speed. Compare the separate July 2012 Schapiro account, which uses four months for aggregation and processing.

## Key numbers
- A few weeks for futures data; three months for equity data work; June to mid-August for aggregation (f1–f2).
- Minute-level analysis, with possible missed intra-minute events; 20-plus-person interview teams and up to three/four interviews daily (f4–f5).

## Methods and limits
First-person retrospective, not a time-and-motion audit. All quoted clocks refer to the 2010 investigation. His strong CAT expectations predate delivery, and his claims about the report are not an independent review.
