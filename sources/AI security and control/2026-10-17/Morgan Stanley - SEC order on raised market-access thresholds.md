---
type: "source"
kind: "report"
title: "In the Matter of Morgan Stanley & Co. LLC — Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order"
author: ["U.S. Securities and Exchange Commission"]
issued: "2014-12-10"
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/litigation/admin/2014/34-73801.pdf"
report-number: "34-73801; 3-16310"
accessed: "2026-10-17"
tier: 2
areas: ["AI security and control"]
topics: ["Financial trading controls, override and independent verification"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# In the Matter of Morgan Stanley & Co. LLC — Order Instituting Administrative and Cease-and-Desist Proceedings, Pursuant to Sections 15(b) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order

**Provenance.** Primary SEC order found via release 2014-274. Read the control design, threshold-change process, Rochdale incident and findings. Press release and order concern one action.

**Who is behind it.** SEC investigated the access broker and settled without admission or denial, apart from jurisdiction. Original enforcement account; the underlying customer trader’s criminal case is separate.

## Facts

- Aggregate thresholds were "always configured as hard" (§8, p.4), so orders above them required a threshold modification. Original control finding for the period through 25 October 2012. ^f1
- To accommodate Rochdale flow the firm raised a $200m limit to $500m at about 12:39 and $750m at about 15:23 (§14, p.5), without appropriate due diligence; the routine documented reason was "trading style" (§16, p.6). Original findings, 25 October 2012. ^f2
- All 20 soft-limit order alerts were released "within seconds" (§15, p.5); its example is 11:22:53 alert to 11:23:02 release, a calculated nine seconds. This measures authorization to continue, not stopping latency. Original event reconstruction, 25 October 2012. ^f3
- About $525m of Apple purchases executed through MSET (§13, p.5); Rochdale’s overall episode led to "approximately $5.3 million" loss (§18, p.6). Original SEC findings; this is not a finding that all purchases used MSET. ^f4

## Views

- SEC attributes the breach to procedures that failed to guide credit-limit modifications and appropriate customer due diligence (§20, pp.6–7). A two-supervisor approval workflow existed, but lacked substantive decision criteria (§§9–10, p.4). ^v1

## Summary

Morgan Stanley’s access system distinguished hard rejection from soft alerts. It required supervisory approval and documentation for hard-limit changes, including entry and confirmation by separate supervisors. Yet written procedures did not identify factors to weigh before increasing thresholds. Customer order flow prompted two increases, rather than investigation of whether the customer could support the exposure. Earlier soft alerts and the first increase did not inform the second decision.

The customer trader was fraudulently inflating the client’s intended Apple purchase. This case illustrates functioning technical blocks whose protective effect depended on modification governance. It gives unusually concrete timestamps for quick release of soft alerts and same-day increases of hard limits. It supplies no kill-switch activation or cancellation time. The SEC imposed censure, cease-and-desist relief and $4m penalty (pp.7–8).

## Key numbers

20 soft alerts; example nine-second release (§15); $200m→$500m→$750m credit limits (§14); $4m penalty (p.7).

## Methods and limits

One selected settled action; no denominator for similar overrides. Scope includes automated market-access controls rather than only autonomous trading strategies.
