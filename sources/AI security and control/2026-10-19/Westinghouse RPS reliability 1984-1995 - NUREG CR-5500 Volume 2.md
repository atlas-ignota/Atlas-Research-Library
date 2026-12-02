---
type: "source"
kind: "report"
title: "Reliability Study: Westinghouse Reactor Protection System, 1984–1995"
author: ["Eide, S. A.", "Beck, S. T.", "Calley, M. B.", "Galyean, W. J.", "Gentillon, C. D.", "Khericha, S. T.", "Novack, S. D.", "Wierman, T. E."]
issued: "1999"
publisher: "U.S. Nuclear Regulatory Commission / Idaho National Engineering and Environmental Laboratory"
link: "https://nrcoe.inl.gov/publicdocs/SystemStudies/nureg-cr-5500-vol-2.pdf"
report-number: "NUREG/CR-5500, Vol. 2; INEEL/EXT-97-00740"
accessed: "2026-10-19"
tier: 1
areas: ["AI security and control"]
topics: ["Nuclear reactor shutdown reliability and common-cause failure"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Reliability Study: Westinghouse Reactor Protection System, 1984–1995

**Provenance.** Original INEEL/NRC study from the official operating-experience index. Read executive summary, boundary, methods, system and component-model results, and breaker engineering analysis. PDF cover/manuscript December 1998; NRC's [1999 quarterly report](https://www.nrc.gov/reading-rm/doc-collections/commission/secys/1999/secy1999-211/1999-211scy.pdf) says issued April 1999. No DOI found.

**Who is behind it.** INEEL/Lockheed Martin Idaho Technologies Company reliability team for NRC's Office for Analysis and Evaluation of Operational Data. Combines mandatory LERs and industry NPRDS component records. NPRDS reporting was voluntary; protected plant identifiers are omitted in this public analysis.

## Facts

- Observed system record: "no total system failures in 1845 demands (unplanned reactor trips)" during 1984–1995 (§3.1, p.16). Original operating-data analysis. This is not zero component failures; the denominator is not described as automatic-only trips. ^f1
- A Jeffreys-prior Bayesian update gives mean 2.7×10^-4 per demand, 5th–95th percentiles 1.1×10^-6–1.0×10^-3. The report calls the system-level estimates "believed to be conservatively high" (§3.1, p.16). Adding 3,262 reconstructed tests to 1,845 trips gives 5,107 demands and mean 9.8×10^-5. Original inference for 1984–1995; test demands are reconstructed, not enumerated identical transients. ^f2
- A separate component-data fault tree gives mean 2.2×10^-5/demand for Analog Series 7300, 5th–95th percentiles 5.8×10^-6–5.7×10^-5, with "no credit for manual scram by the operator" (Executive Summary, p.ix). Eagle-21 mean is 2.0×10^-5. Original model using 1984–1995 component/test data and CCF assumptions, not observed total failures divided by trips. ^f3
- Approximately 95% of Analog modeled unavailability contains common-cause events; "CCF of the two undervoltage driver cards" contributes 46.1% (p.ix). Original model decomposition; 95% is not the share of actual demands that failed. ^f4
- Boundary: "The ATWS mitigation system AMSAC is not included" (§2.1.4, p.10). The model chooses 10 or more RCCAs failing to fully insert as its rod-failure criterion (§2.2, p.10), rather than any single stuck rod. Original definitions. ^f5
- Crediting manual action gives means 5.5×10^-6 Analog and 4.5×10^-6 Eagle-21 (p.x), because manual scram "bypasses the dominant undervoltage driver card failures." These are sensitivity estimates with assumed human performance, not measured backup-success rates. Table 4, p.23 uses 0.01 operator failure with signals present and 0.5 when most signals do not annunciate. ^f6

## Views

- The authors judge automatic shunt actuation and improved maintenance improved breaker performance, while other shared failures now dominate (p.x). This is engineering interpretation, not an isolated causal estimate for one regulation. ^v1

## Summary

The study supplies an observed record and two different inferences. No total system failure occurred in 1,845 unplanned trips, but that zero-failure record cannot establish a tiny probability precisely. The authors give a nonzero Bayesian estimate with a wide uncertainty interval. Counting reconstructed routine tests increases evidence but changes the demand population.

The principal estimate instead models a representative four-loop Westinghouse RPS using component failures, tests, maintenance and common-cause events. It covers SSPS trains with Analog Series 7300 or Eagle-21 channels. The resulting no-manual-credit probability is about 2×10^-5 per demand. Common-cause events, particularly UV driver cards, dominate. Manual action can bypass those cards, producing a lower sensitivity result under explicit operator assumptions.

Neither result describes all shutdown and ATWS mitigation systems together. AMSAC is excluded, and a threshold of multiple incomplete rod insertions defines RPS failure. Component demands are reconstructed from populations and test schedules; reporting completeness remains a limitation. The period, modeled architecture and human assumptions must accompany any quoted probability.

## Key numbers

|Measure|1984–1995 result|Source|
|---|---|---|
|Observed failures/unplanned demands|0/1,845|p.16|
|System-level Bayesian mean|2.7×10^-4/demand|p.16|
|Component model, no manual credit|2.2×10^-5 Analog; 2.0×10^-5 Eagle-21|p.ix|
|Manual-credit sensitivity|5.5×10^-6; 4.5×10^-6|p.x|

## Methods and limits

- Component fault tree with Bayesian/CCF estimates; circa 15,000 screened event records are not 15,000 whole-system demands.
- Principal reliability numbers are independently stated in prose. Operator assumptions in Table 4, p.23 were visually checked against the rows and footnote.
- AMSAC excluded; representative four-loop architecture; 1983 Salem events are outside this denominator.
