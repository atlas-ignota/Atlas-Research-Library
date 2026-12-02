---
type: "source"
kind: "report"
title: "HeartFocus (V.1.1.1): K242807 clearance letter and 510(k) summary"
author: ["Food and Drug Administration","DESKi"]
issued: "2025-04-04"
publisher: "Food and Drug Administration"
link: "https://www.accessdata.fda.gov/cdrh_docs/pdf24/K242807.pdf"
report-number: "K242807"
accessed: "2026-10-16"
tier: 2
areas: ["AI security and control"]
topics: ["Regulatory change control for safety-critical systems"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# HeartFocus (V.1.1.1): K242807 clearance letter and 510(k) summary

**Provenance.** FDA clearance package dated 4 April 2025; read FDA letter and manufacturer's device description/PCCP, summary pp.17–20. Found by searching FDA's public clearance files for authorized PCCPs.

**Who is behind it.** FDA's signed clearance establishes authorization; DESKi's attached summary describes its own product and plan. The manufacturer's evidence is not an independent audit of later implementation. FDA signatory is Yanna Kang, PhD.

## Facts

- FDA explicitly cleared the plan: “the review and clearance of your Predetermined Change Control Plan (PCCP)” (letter, p.1). As of 4 April 2025; original FDA decision. Consistent changes need no new 510(k); significant deviations are separately assessed. ^f1
- Retraining is bounded by “without changing the models’ architecture or training procedure” (summary, p.17, M1). The plan couples retraining with validation on another ultrasound system and also covers additional operating-system compatibility. As authorized 2025; original manufacturer description in the cleared package. ^f2
- Each paired M1+M2 modification adds “at least 20 new patients” to training and tests 40 US plus 40 non-US patients, with at least 25% BMI≥30 kg/m² (summary, p.19, prose above Table 8). As authorized 2025; original submission's prospective requirements, not completed-update results. ^f3
- One failed paired update permits a single second iteration with fresh test cohorts; a second failure prevents extension through this PCCP. “Each iteration of M1+M2 will be documented” (summary, p.20). As authorized 2025; original prospective protocol. ^f4

## Views

The manufacturer presents this limited plan as a way to extend compatibility while maintaining validated performance. No independent judgment about the clinical success of subsequent modifications was identified.

## Summary

This package demonstrates an actually authorized plan rather than a hypothetical guidance example. FDA's clearance letter expressly includes PCCP review. The attached summary specifies what may change and what must be retested. Retraining can add data for another ultrasound manufacturer without changing architecture or training procedure. The protocol evaluates performance on new data and revisits original and previously cleared ultrasound-system datasets. A first failure can be followed by one additional iteration, but that iteration requires fresh testing data; a second failure ends this route for the proposed extension.

The plan thus gives a concrete public view of prospective scope, validation cohorts, retained comparisons and a stopping condition. It does not show whether any later update was carried out, whether FDA inspected its records, or whether field outcomes met the intended performance. The public summary is manufacturer-authored even though the package contains FDA's separate authorization. Only unambiguous prose cohort counts are used here; flattened table thresholds were not treated as verified cell values.

## Key numbers

At least 20 new training patients; 40 US and 40 non-US new test patients; at least 25% BMI≥30; maximum two paired iterations (pp.19–20).

## Methods and limits

Clearance and prospective protocol, not implementation evidence. Table 8 performance thresholds were not visually aligned and are omitted. No public postimplementation audit found.
