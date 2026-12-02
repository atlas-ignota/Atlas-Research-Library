---
type: source
kind: report
title: "Line 50100 Outage Event, April 16, 2025, Root Cause Evaluation"
author: ["Exponent Inc."]
issued: 2025-06-16
publisher: "Exponent Inc.; public redacted copy filed with Puerto Rico Energy Bureau"
link: "https://energia.pr.gov/wp-content/uploads/sites/7/2026/10/20260918-IN20250003-Motion-Submitting-Corrected-Redacted-Versions-of-the-June-16th-Exhibits-1-and-2-in-Compliance-with-September-8-2026-Resolution-and-Order.pdf"
report-number: "2203892.000 - 2041; NEPR-IN-2025-0003"
accessed: 2026-10-17
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity outage duration and restoration measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Line 50100 Outage Event, April 16, 2025, Root Cause Evaluation

**Provenance.** Public redacted June 2025 RCA, corrected public version filed 18 September 2026 in PREB docket NEPR-IN-2025-0003. Read restoration §§4.2.3–4.2.4, Figure 8, Appendix A and the original LUMA LEOC reports in [corrected Exhibit 2](https://energia.pr.gov/wp-content/uploads/sites/7/2026/10/20260918-IN20250003-Corrected-Redacted-Exhibit-2-Motion-Submitting-Corrected-Redacted-Versions-of-the-June-16th-Exhibits-1-and-2-in-Compliance-with-September-8-2026-Resolution-and-Order-1.pdf). Visually checked the graph, Appendix A-3 and selected LEOC pages. These are supporting original records, not independent replications. No DOI/arXiv shown. **No full text made: the public redacted RCA retains a "CONFIDENTIAL" cover marking and its appendices include individually confidential material.** Only public unredacted evidence is summarized.

**Who is behind it.** Exponent is an engineering consultancy preparing the report for DLA Piper using LUMA data and public records; it is not independent regulator telemetry. Its favourable restoration assessment cites discussions with LUMA personnel (p. 20 n.16). PREB later adopted the report. Generation and asset identifiers are materially redacted; no attempt was made to recover redacted/private information.

## Facts
- The report uses **12:38 on 16 April 2025** as rounded event start (§4.2.4, p. 19). Appendix A-3 gives **12:39:05.530** for "Total power system collapse" (PDF p. 83). They are distinct reference points; the roughly 19.5-second collapse interval begins at the precise initiating fault, not at rounded 12:38. All clocks below are as printed, local event dates; no explicit timezone statement was found. Original LUMA event records compiled by Exponent, as of June 2025. ^f1
- The original **17:00 LEOC report on 16 April** lists "Palo Seco GT 1-1 Unit with 7MW online" and "Palo Seco GT 1-2 Unit with 3MW online" (Exhibit 2, Bates/PDF p. 0661). Thus black-start generation was operating **by 17:00**, at most **4h22 after rounded 12:38** (about **4h21 after precise collapse**), calculated here. This is an upper bound, **not the first successful synchronization time**. It separately reports **18 MW current load** and **30 MW available capacity** (p. 0662). Original LUMA LEOC/TOC measurement. ^f2
- Appendix A-3 gives **47.0% customers at 17 April 08:00**, **58.6% at 17:00**, **98.8% at 18 April 02:15**, and **99.8% at 13:00** (rows 21–24, visually checked). These are **19h22, 28h22, 37h37 and 48h22** from rounded 16 April 12:38, calculated here; subtract about one minute if starting at precise collapse. Exact short source labels include "47.0% customers restored" and "99.8% customers restored". Original measures are LUMA LEOC/TOC and its preliminary report, not Exponent's independent counting. ^f3
- Figure 8's blue **customer** curve crosses 50% between **17 April 08:00–09:00**, approximately **19h22–20h22** from rounded event start (p. 20, graph visually checked). Its orange axis is **generation MW**, not served load. **No national half-MW-load timestamp is established by this graph.** Caption: "Restoration History." Original LUMA workbook plotted by Exponent; threshold bounds interpreted here. ^f4
- At **17 April 08:00**, the LEOC reported "Current Load: 1,000 MW", **1,120 MW capacity**, 87% of 115-kV lines in service and all 230-kV lines except one redacted line in service (Exhibit 2 p. 0669, visually checked). Only 47% of customers were reconnected then (p. 0668; Appendix A-3). Transmission-line availability, served MW, capacity and customers are different denominators. As of the stated update; original LUMA records. ^f5
- Exponent says "all customers being restored by 1400 hours on April 18, 2025" (p. 20), an operational-completion claim approximately **49h22** after rounded start. Yet the 13:00 LEOC report still has **2,591 customers / 0.2%** without power (p. 0684), and [[Puerto Rico blackout - LUMA April 18 restoration announcement]] acknowledges about 2,404 event-related local outages. **A literal last-customer or full-demand endpoint remains unverified.** LEOC also records an AES unit unavailable for approximately a week owing to boiler issues (p. 0685), not a week of whole-island outage. ^f6
- Recovery used Palo Seco/San Juan black start and progressed north to south (§4.2.4, p. 19). It included "three underfrequency load sheds" (pp. 19–20). The reviewed records do not establish a fuel shortage, restoration voice-communications outage, or exact first-unit failure delaying this event. A protection communications-channel failure helped cause collapse; that is a different causal stage. As of June 2025; Exponent using LUMA records/personnel. ^f7

## Views
- Exponent assesses return to service as having "no major issues" (p. 20), based on discussions with LUMA personnel. This broad assessment coexists with load shedding and residual local outages; it is not evidence that every unit started on its first attempt or every customer had power. ^v1

## Summary
The corrected public RCA and its LEOC appendices provide a detailed customer-restoration trajectory, with several served-load snapshots. They do not provide the requested exact half-load or first-black-start time. By 17:00 on the event day, two Palo Seco black-start units were online; their first synchronization times are not stated in the update. The next morning the network had substantial transmission availability and 1,000 MW current load, but only 47% of customers were restored.

The customer curve crosses half between 08:00 and 09:00 on 17 April. Restoration reached 98.8% at 02:15 on 18 April, which supports the operator's less-than-38-hours headline for that threshold. The report's subsequent all-customers wording should remain qualified: near-complete customer counts and the operator's own release leave local outages, with no verified timestamp of the final reconnection.

The source's detailed restoration workbook is referenced but absent from the public appendix. It is the most promising missing record for reconciling generation, MW served and customer restoration. Later regulator findings separately document completed protection repairs; they should not be backdated to the restoration period.

## Key numbers
- Black-start generation online by 16 April 17:00, not a measured first-start time.
- 47.0%, 58.6%, 98.8%, 99.8% customer snapshots: 17 April 08:00/17:00 and 18 April 02:15/13:00 (Appendix A-3).
- 1,000 MW current load at 17 April 08:00; 1,340 MW at 17:00; 1,603 MW at 18 April 13:00 (original LEOC pp. 0669, 0677, 0685).

## Methods and limits
- Figure/table values checked against rendered originals; the giant appendix's text extractor reported graphics errors, but selected original pages rendered correctly.
- Ref27 on Exhibit 2 p. 0631 says "[Excel file included separately in Sharefile]"; it is not present in the public PDF.
- Underlying data supplied by LUMA; pre-event load denominator and some plant details redacted. Do not relabel generation or customer percentage as restored load.
