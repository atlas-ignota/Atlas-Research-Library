---
type: "source"
kind: "report"
title: "Staff Report on Equity and Options Market Structure Conditions in Early 2021"
author: ["U.S. Securities and Exchange Commission staff"]
issued: 2021-10-14
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/staff-report-equity-options-market-struction-conditions-early-2021.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI security and control"]
topics: ["Consolidated audit trails and financial incident reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Staff Report on Equity and Options Market Structure Conditions in Early 2021

**Provenance.** Original SEC staff GameStop/meme-stock report. Read the CAT methods and participation/execution/short-position sections; separate [agency release](https://www.sec.gov/newsroom/press-releases/2021-212) publicly announced it October 18. The PDF itself is dated October 14. Found by tracing documented CAT applications.

**Who is behind it.** SEC staff, whose cover says the Commission neither approved nor disapproved its content. The regulator is assessing its own market oversight and is a CAT user; this is original analysis of trading records, not an independent study of CAT's effectiveness.

## Facts
- Account counts drawn from CAT rose "from 9,220 to 60,515" on January 13, 2021 versus the preceding day (p.20 n.60). Original staff analysis; accounts and beneficial-owner categories are defined in n.59 and are not necessarily unique people. ^f1
- Short-position work uses CAT alongside other datasets (p.24 n.73). Its CAT sample "only begins on December 24, 2020", preventing inclusion of FDID inventory accumulated before then (p.28 n.78). Original stated historical-coverage limitation. ^f2
- The staff reconstructed January 2021 off-exchange GME executions: "approximately 80%" internalized, with "88% of internalized dollar volume" executed by three wholesalers (p.37 text, nn.99–100). Original CAT analysis; n.99 assigns volume to the reporting firm and therefore only one side of each trade. Numbers checked in narrative, not inferred from a graph. ^f3
- The PDF bears "October 14, 2021" on its cover; the SEC press release is dated "Oct. 18, 2021" (cover; release 2021-212). Original publication milestones for an analysis principally of January events, not dates investigators first understood them. ^f4

## Views
- Staff sees the episode as an opportunity to examine trading restrictions, market structure and resilience (conclusion). No retained claim measures how much CAT accelerated this reconstruction. ^v1

## Summary
The report is a concrete post-implementation reconstruction using CAT rather than a hypothetical application. Staff tracked participation, short-position-related buying, off-exchange internalization and options activity across trading venues and firms. It demonstrates that a common trail was supporting substantive market analysis before the final 2024 customer/account milestone.

It also records what those records could not supply. Short-position inference began with a late-December sample and could not recover inventories accumulated earlier. Off-exchange execution attribution identified the reporting firm on one side, not both economic counterparties. Counts of accounts do not automatically count unique people. CAT thus improved observability without eliminating every historical or interpretive limitation.

The October report/release dates should not be turned into a reconstruction stopwatch or compared mechanically with the 2010 report lag. No source here says when staff finished the underlying analysis, what other work occupied the interval, or how long the same task would have taken without CAT.

## Key numbers
- 9,220→60,515 accounts on January 13 versus January 12; December 24, 2020 short-position sample boundary (f1–f2).
- Approximately 80% internalization among off-exchange GME trades; three wholesalers' 88% share of internalized dollar volume in January (f3).

## Methods and limits
Original CAT analysis supplemented by market/commercial datasets. Retained numerical values come from prose and footnotes. Actual CAT use, publication lag and causal time savings remain distinct.
