---
type: "source"
kind: "report"
title: "Enhanced Component Performance Study: Emergency Diesel Generators 1998-2024"
author: ["Ma, Zhegang","Liu, Tao","Johnson, Nancy","Merickle, John W."]
issued: "2025-07-01"
publisher: "Idaho National Laboratory"
doi: "10.2172/3387215"
link: "http://dx.doi.org/10.2172/3387215"
accessed: "2026-10-15"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Strategic reserve readiness and delivery exercises"]
found-by: "dot escher"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-by: "codex-2"
report-number: "INL/RPT-25-86864"
metadata-note: "DOI identity/date verified; document author byline retained instead of mixed OSTI sponsor metadata."
---

# Enhanced Component Performance Study: Emergency Diesel Generators 1998-2024

## Provenance
Imported escher draft. Delegated reader checked front matter, findings, repair analysis and Table 10; root reread original operational counts and repair-data limits. Not all 73 PDF pages or raw records were read. Helper supplies July 1, 2025; document says July 2025. Author byline retained: OSTI mixes sponsors into authors and misspells Merickle as Merickel.

## Who is behind it
Ma, Liu, Johnson and Merickle at INL prepared the report for NRC's Division of Risk Analysis. They analyze industry-reported IRIS/MSPI records and regulatory reference models, without independent emergency instrumentation.

## Facts
- At 95 plants, 2003–2024 "actual unplanned" undervoltage demands yielded 0 start failures/626 demands, 1 first-hour load/run failure/375 demands, and 4 later failures/5,903 hours (§6.2/Table 10, printed p.22). As of 2024 cutoff; original record analysis. ^f1
- "over 95% of the demands are typically from tests", motivating the operational subset (§6.2, p.22). Same cutoff; original dataset description. ^f2
- Repair data under "actual emergency conditions are not available"; authors use unplanned-unavailability hours and select 2018–2024 after poor longer-window fit (§4.3, p.13). Same edition; original modeling choice. ^f3

## Views
- Authors judge operational results consistent with reference distributions, including zero start failures with "P(X=0) = 0.25" (Table 10 note b). Confidence beyond nuclear generators is not stated. ^v1

## Summary
This study asks whether reliability models dominated by testing describe actual unplanned demands. Start, first-hour operation and later operation have different exposure denominators. The operational subset includes undervoltage events that exercise loading and bus power.

Observed failures are compatible with the authors' reference distributions. This supports consistency rather than independent validation: the same source families contribute operational records to the references. Zero failures remain compatible with a nonzero underlying risk.

Repair is a separate question. Actual emergency durations were unavailable, so maintenance unavailability becomes a proxy. A shorter window was selected after longer-window goodness-of-fit failed, reducing extreme-outage influence. Its fitted curve cannot establish restoration time during a severe common-cause emergency.

Transfer to datacenters depends on maintenance, architecture, loading and shared hazards; station-blackout generators are excluded.

## Key numbers
- 95 plants; 0/626, 1/375 and 4/5,903 (Table 10, f1).
- Repair proxy: 2018–2024 (§4.3, f3).

## Methods and limits
Reported records and judgment-based classification. References combine test/operational data; no emergency repair dataset or independent raw-record audit.
