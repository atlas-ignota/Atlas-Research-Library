---
type: "source"
kind: "report"
title: "Reliability Study: General Electric Reactor Protection System, 1984–1995"
author: ["Eide, S. A.", "Beck, S. T.", "Calley, M. B.", "Galyean, W. J.", "Gentillon, C. D.", "Khericha, S. T.", "Wierman, T. E."]
issued: "1999"
publisher: "U.S. Nuclear Regulatory Commission / Idaho National Engineering and Environmental Laboratory"
link: "https://nrcoe.inl.gov/publicdocs/SystemStudies/nureg-cr-5500-vol-3.pdf"
report-number: "NUREG/CR-5500, Vol. 3; INEL/EXT-97-00740"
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

# Reliability Study: General Electric Reactor Protection System, 1984–1995

**Provenance.** Original INEEL/NRC study from the official operating-experience index. Read executive summary, boundary, methods, system and component-model results, and sensitivities. PDF cover/manuscript February 1999; NRC's [quarterly report](https://www.nrc.gov/reading-rm/doc-collections/commission/secys/1999/secy1999-211/1999-211scy.pdf) identifies issuance May 1999. No DOI found.

**Who is behind it.** INEEL/Lockheed Martin Idaho Technologies Company for NRC. Uses LERs and NPRDS component records; the published model represents relay-based BWR/4 protection, based on Peach Bottom 2, not every BWR configuration.

## Facts

- Observed record: "no total system failures in 1277 demands (unplanned reactor trips)" during 1984–1995 (§3.1, p.17). Original system-data analysis. The denominator is unplanned trips, not all tests or explicitly automatic-only trips; partial/component failures remain possible. ^f1
- A Jeffreys Bayesian update gives mean 3.9×10^-4/demand, 5th–95th percentiles 1.5×10^-6–1.5×10^-3 (§3.1, p.17). The report calls uncertainty broad "Because no failures occurred" This is sparse-data inference, separate from the main component model. ^f2
- The component fault tree gives mean 5.8×10^-6/demand, 5th–95th percentiles 1.8×10^-6–1.4×10^-5, and "does not include any credit for operator action" (Executive Summary, p.ix). Essentially all modeled unavailability comes from CCF events. Original 1984–1995 model estimate, not an observed whole-system failure frequency. ^f3
- The boundary excludes "ARI, SLCS, and ATWS-RPT" (§2.1.3, p.12). Rod-system failure is defined as one-third or more rods failing to insert (§2.2, p.12). Original definitions; this is not combined primary-plus-ATWS-backup reliability. ^f4
- For backup scram solenoid valves outside NPRDS reportable scope, "no failure data were collected for these valves" (p.x). The model assumes 18-month testing and failure behavior like scram pilot valves: "These assumptions should be verified." Original explicit data limitation. ^f5
- With assumed operator failure 0.01, manual-credit unavailability is 2.6×10^-6: "The resulting RPS unavailability is 2.6E-6" (p.x). The manual signal still uses shared relays, and cannot overcome hydraulic/SOV common-cause failures. Original sensitivity result, not measured human failure probability. ^f6

## Views

- The authors attribute lower estimates than earlier work mainly to lower estimated CCF probabilities and interpret flat trends as evidence maintenance/surveillance prevent deterioration (pp.x–xi). This is an engineering assessment, not a causal estimate for a specific remedy. ^v1

## Summary

The study separates an observed absence of total RPS failures from a model-based estimate of very low unreliability. No total failure occurred over 1,277 unplanned reactor trips during 1984–1995, leaving broad posterior uncertainty. The component model draws additional information from failures, testing and common-cause records to estimate 5.8×10^-6/demand for a representative BWR/4.

Common-cause events dominate despite component redundancy. Manual action gives only partial improvement: it cannot bypass failed hydraulic actuators and traverses shared channel/trip relays. The quantitative credit therefore depends on how the backup signal actually reaches the stopping machinery.

The model has important data and scope limits. Backup scram solenoid failures and test schedules were unavailable, requiring assumptions the authors explicitly ask to verify. ARI, SLCS and ATWS recirculation trip are excluded. The modeled failure threshold also allows some incomplete rod insertion without constituting RPS failure. Thus it is a comparator for a defined stop architecture and data period, not a universal measured probability that every way of shutting down fails.

## Key numbers

|Measure|1984–1995 result|Source|
|---|---|---|
|Observed total failures/demands|0/1,277|p.17|
|Whole-system Bayesian mean|3.9×10^-4/demand|p.17|
|Component model, no manual credit|5.8×10^-6/demand|p.ix|
|Model 5th–95th interval|1.8×10^-6–1.4×10^-5|p.ix|
|Manual-credit sensitivity|2.6×10^-6; assumed human failure 0.01|p.x|

## Methods and limits

- Approximately 7,000 screened event records are not 7,000 whole-system demands.
- Principal numbers appear in prose; no unverified table-cell alignment used.
- Browns Ferry 1980 is outside 1984–1995; ARI/SLCS/ATWS-RPT excluded; backup-SOV assumptions remain uncertain.
