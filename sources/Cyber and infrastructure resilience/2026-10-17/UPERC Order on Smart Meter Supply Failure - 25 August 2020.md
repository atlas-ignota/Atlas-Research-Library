---
type: "source"
kind: "report"
title: "Failure of electricity supply to consumers having smart meters installed in the premises in violation of the UPERC Electricity Supply Code, 2005, Standards of Performance Regulations and non-compliance of the Conditions of the Distribution License"
author: ["Uttar Pradesh Electricity Regulatory Commission"]
issued: "2020-08-25"
publisher: "Uttar Pradesh Electricity Regulatory Commission"
link: "https://www.uperc.org/App_File/OrderSmartMeter-pdf825202053545PM.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Smart-meter remote switching, attack exposure and recovery"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Failure of electricity supply to consumers having smart meters installed in the premises in violation of the UPERC Electricity Supply Code, 2005, Standards of Performance Regulations and non-compliance of the Conditions of the Distribution License

**Provenance.** Read all nine substantive pages of the regulator's scanned order, including its visually checked restoration table; page 10 is blank. Helper download succeeded but extracted no text. OCR plus visual proofreading produced the linked transcription. Found by tracing CEEW's incident box to the regulator, then reading the later detailed order. UPERC Order on Smart Meter Supply Failure - 25 August 2020 - Full text

**Who is behind it.** Uttar Pradesh's electricity regulator records UPPCL/distribution-licensee submissions and criticizes their conduct. Panel: chairman Raj Pratap Singh, members Kaushal Kishore Sharma and Vinod Kumar Srivastava. Restoration data is utility-submitted, rather than independently instrumented; the forensic inquiry was still outstanding.

## Facts

- The event occurred on “12th August, 2020” (p.2 ¶1), with total affected meter connections “158703” (p.3, GRAND TOTAL row). As of the 25 August 2020 order; primary regulatory record reproducing utility data. The total and all restoration columns were checked against the scan. ^f1
- The same table records **99,606 restored in 0–4 hours; 52,145 in 4–6; 3,773 in 7–12; 2,443 in 12–24; 735 after 24 hours; and one unresolved** (the >24 Hrs total cell reads “735”) (p.3). As of the submitted restoration account; original utility data in the primary record. The unresolved case is labelled door locked. These are the table's own category labels, including 7–12, not reconstructed continuous bins. ^f2
- The regulator says “only consumers got disconnected” while distribution-system supply remained (p.5 ¶6). It also notes customers' “payment status being healthy” (p.6 ¶7). As of the order; primary regulatory account of unintended customer-supply interruption through meters/related infrastructure, **not** a transmission outage or measured grid collapse. ^f3
- The table contradicts the preceding utility narrative that all connections were restored within six hours (pp.2–3); the next enforcement step was to follow “after submission of the enquiry report” (p.9 ¶11). As of 25 August 2020; original documentary inconsistency and investigation status. This order does not establish cyberattack attribution, final cause or physical meter bricking. ^f4

## Views

- UPERC expresses concern about a “sudden throw-off of huge demand” affecting grid security (p.5 ¶6). This is a regulator's risk assessment; the order supplies no measured MW, frequency excursion or observed cascading instability. ^v1
- UPERC holds the distribution licensees accountable rather than shifting responsibility to contractors (pp.4–5), and proposes compensation pending a further hearing (pp.8–9). The proposal must not be described as a final payment or completed enforcement result. ^v2

## Summary

This is a documented mass customer-meter disconnection with a restoration distribution. It is stronger event evidence than scenarios that assume millions of switches can be commanded together. The reported 158,703 connections span four distribution companies. Most were restored within six hours, but the regulator's own reproduced table shows thousands in later bins and 735 beyond a day. The source therefore does not support the utility's blanket six-hour restoration statement.

The order makes a crucial distinction: electrical supply remained in the distribution network while affected customers lost it through smart meters or related systems. That supports an outage pathway at the customer boundary, without demonstrating a wider grid-frequency failure. It does not establish that hardware was permanently disabled or needed fleet replacement. A later parliamentary report attributes the command scope to all groups through the HES, but still reports an unfinished security audit: [[India Energy Committee - Uttar Pradesh Smart Meter Disconnection Follow-up]].

## Key numbers

- 158,703 affected meter connections (p.3 total row).
- 151,751 reported restored within the first two time bins (our sum of 99,606 and 52,145); **735 >24h and one unresolved** remain separate endpoints. Do not turn the table into an exact last-restoration timestamp.

## Methods and limits

- Regulatory case record with utility restoration submissions. Time-zero basis for each meter is not fully specified. No independent telemetry, confirmed switch-level command log, common-head-end reachable count, physical damage or final cyber attribution.
- All numerical table pairs were visually verified; the full text preserves the conflicting narrative with a converter warning.
