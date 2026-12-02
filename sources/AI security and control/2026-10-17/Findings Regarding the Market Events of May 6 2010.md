---
type: "source"
kind: "report"
title: "Findings Regarding the Market Events of May 6, 2010: Report of the Staffs of the CFTC and SEC to the Joint Advisory Committee on Emerging Regulatory Issues"
author: ["U.S. Commodity Futures Trading Commission staff","U.S. Securities and Exchange Commission staff"]
issued: 2010-09-30
publisher: "CFTC and SEC"
link: "https://www.sec.gov/news/studies/2010/marketevents-report.pdf"
accessed: 2026-10-17
tier: 1
areas: ["AI security and control"]
topics: ["Consolidated audit trails and financial incident reconstruction"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
report-number: "Joint staff report, September 30, 2010"
status: "unreviewed"
standing: "noncanonical"
---

# Findings Regarding the Market Events of May 6, 2010: Report of the Staffs of the CFTC and SEC to the Joint Advisory Committee on Emerging Regulatory Issues

**Provenance.** Original 104-page joint staff report, downloaded with fetch-source and checked against the SEC PDF. Read the executive summary, reconstruction/data discussions and selected participant analyses; the full text is preserved below. Found through the SEC's CAT rulemaking and direct report search.

**Who is behind it.** SEC and CFTC investigative/economic staff with access to exchange records and participant interviews. The cover states that the Commissions expressed no view on its conclusions. This is the agencies' staff reconstruction, not an independent replication or a finding against a named wrongdoer.

## Facts
- **Publication clock:** the cover dates the report "SEPTEMBER 30, 2010" and the introduction identifies the earlier "May 18, 2010, public report" (cover; unnumbered introduction). Original publication record, as of September 30, 2010. May 6→May 18 is 12 calendar days; May 6→September 30 is 147 calendar days, calculated here from these dates. Neither interval is measured investigator labour. ^f1
- **Automated execution reconstructed:** "a total of 75,000" E-mini contracts, valued at approximately $4.1 billion, and execution "without regard to price or time" (printed p.2). The staff says the May 6 sell algorithm targeted 9% of the preceding minute's volume and executed over about 20 minutes. Original staff reconstruction of the May 6 event. ^f2
- **Large collected record:** "In total, this data contained 5.3 billion records" (p.80, §IV). This describes order audit files obtained from NYSE, NYSE Amex, NYSE Arca, Nasdaq and BATS, alongside separate order-book snapshots; it is not a count of CAT records. Original investigation, September 2010. ^f3
- **Coverage limit:** "These exchanges, combined, reflect approximately 90% of the executions on exchanges on May 6" and "BATS data is limited to five price points on either side of the mid-quote" (p.80 n.71). Original description of the snapshot dataset; its liquidity estimates can understate available depth. The denominator is on-exchange executions, not all U.S. trading or all orders. ^f4
- **A precise recorded pause:** "trading on the E-Mini was paused for five seconds" at 2:45:28 p.m.; "trading resumed at 2:45:33 p.m." (p.4). Original staff account of CME's Stop Logic intervention on May 6; distinguish intervention and resumption. ^f5

## Views
- The joint staff attributes the episode to a large automated sell program interacting with other traders, shrinking risk absorption and feedback between futures and equities (§Executive Summary; §§I–II). This is a causal assessment from records and interviews, not a randomized test; the account explicitly uses qualifications such as likely buyers and possible symptoms. ^v1
- The staff judges that automated execution without price sensitivity can cause extreme moves under stress, and that trading volume is an unreliable proxy for available liquidity (pp.6–8). It says consolidated-feed delays were not the primary cause, while describing their influence on some firms' decisions (§III.3). ^v2

## Summary
The staff reconstructs a sequence in which stressed markets and thinning E-mini depth preceded a large automated futures sale. Intermediaries initially absorbed sales but subsequently reduced inventories; rapid intermediation generated volume without equivalent durable buying interest. Arbitrage linked futures declines to equities. Equity liquidity providers then curtailed or stopped trading, and some customer orders met extremely sparse books. This explains why broad indices could begin recovering while individual securities still traded at extraordinary prices.

The investigation combined exchange/order files, snapshots, transaction data and interviews. Its 5.3 billion order records and approximately 90% coverage of on-exchange executions show substantial evidence collection, while the five-price-point BATS limitation and reliance on minute snapshots constrain completeness. It should not be characterized as an inability to produce any reconstruction: it produced a detailed one, slowly and without a comprehensive linked order history. For a participant account of the missing fields and three-month collection effort, see [[Market Participants and the May 6 Flash Crash]]. For the later rule's description of irreconstructible audit trails, see [[Consolidated Audit Trail - SEC Rule 613 adoption 2012]].

## Key numbers
- 12 days to preliminary publication and 147 days to this report, calculated from publication dates (f1).
- 75,000 contracts, approximately $4.1 billion; volume-sensitive execution over about 20 minutes (f2).
- 5.3 billion audit records; snapshot sources represented approximately 90% of on-exchange executions, with limited BATS depth (f3–f4).

## Methods and limits
Read the text's distinction between snapshots, full event files, transactions and interviews. These are different evidence objects. No figures/table cells are used for numerical claims here. The report is one evidentiary lineage with Kirilenko and colleagues' early analysis (see that paper's note), not two independent confirmations.
