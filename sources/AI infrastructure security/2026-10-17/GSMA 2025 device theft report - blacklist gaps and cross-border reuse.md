---
type: source
kind: report
title: "Mobile Device Theft: State of Affairs Report"
author: ["GSM Association"]
issued: 2025-02
publisher: "GSMA"
link: "https://www.gsma.com/solutions-and-impact/technologies/security/wp-content/uploads/2025/02/Tackling-device-theft-high-res-FINAL-18-feb-25.pdf"
accessed: 2026-10-17
tier: 2
areas: ["AI infrastructure security"]
topics: ["Product recalls and safety-stop implementation"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Mobile Device Theft: State of Affairs Report

**Provenance.** Original GSMA white paper; cover and pp.18–21 read, found through GSMA's policy materials. PDF cover says February 2025; landing page is dated February 19. No full text: p.2 says "This document is confidential to the Association" and restricts onward disclosure without prior written approval, although the page also says “Non-confidential.”

**Who is behind it.** The mobile-industry association runs the registry being assessed and advocates wider adoption by operators, governments and device makers. Valuable system knowledge, but its global participation and circumvention account is not an independently audited field study.

## Facts

- GSMA reports international device swaps where "no reciprocal device blocking takes place" (“Device swaps,” p.18). As of February 2025; original industry synthesis without a case count, tracing dataset or cited primary record for this paragraph. It is geographic nonenforcement, not necessarily changing a chip or IMEI. ^f1
- It reports "130 of the approximate 800 mobile network operators globally participate in the Device Registry" (“Mitigations,” p.20). As of February 2025; GSMA's own count. Operator count is not subscriber/device-weighted coverage; Figure4 is separately dated 2024-12-31. ^f2
- It identifies selective enforcement: "selectively allowing devices stolen from a particular country to be permitted on their networks" (p.20). As of report; industry account with no named operators or rate. ^f3
- Remaining usefulness includes "Wi-Fi usage" that can "circumvent the mobile network-based blocking protections" (p.21). As of report; industry-described technical scope, not a quantified defeat rate. ^f4

## Views

- GSMA recommends manufacturer/OS-level use of blacklist data to reduce dependence on operator participation and also limit Wi-Fi reuse (p.21). Its causal chain is lower resale value leading to lower theft; no quantified independent effect estimate. ^v1

## Summary

This report supplies the coverage and residual-value caveats missing from a purely architectural account of IMEI blacklisting. A shared global list does not itself make every operator enforce every record. GSMA reports 130 participants among approximately 800 operators and says some selectively act on foreign-origin records. These are operator counts and qualitative practices, not a map of the percentage of stolen devices actually denied service.

The paper describes device swapping across jurisdictions without reciprocal blocking. That mechanism can restore cellular usefulness to a phone denied service in its original country without proving any technical defeat of the equipment-identity system. It separately notes that cellular denial leaves Wi-Fi available. These endpoints should remain distinct from activation-lock bypass, IMEI alteration or extraction of spare parts.

GSMA favors device-maker and operating-system enforcement to close these gaps, reflecting the limits of a network-only approach. The recommendations are informed by the association's operation of the registry, but they also promote greater use of its own services. Neither the number of successful cross-border swaps nor a denominator of attempted circumventions appears in the pages read. The record supports a reported circumvention route and incomplete enforcement coverage, while leaving prevalence and causal theft effects unresolved.

## Key numbers

- 130/~800 operators participating (p.20; f2); neither global subscriber coverage nor block success rate.

## Methods and limits

- Read cover and relevant pp.18–21, not a whole-report audit. Industry synthesis with no disclosed systematic sample for cross-border reuse or selective enforcement.
