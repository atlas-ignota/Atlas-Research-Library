---
type: source
kind: report
title: "Industry Practices Related to the Application of Protective Relaying for Large Power Transformers at Nuclear Power Stations: Transformer Protective Relay Guide"
author: ["Electric Power Research Institute"]
issued: 2015
publisher: "EPRI"
link: "https://restservice.epri.com/publicdownload/000000003002005359/0/Product"
report-number: "3002005359"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Protective relay reliability and maintenance", "Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Industry Practices Related to the Application of Protective Relaying for Large Power Transformers at Nuclear Power Stations: Transformer Protective Relay Guide

**Provenance.** December 2015 EPRI report, PLC Engineering/J. Keirnan. Read cover and indexed §3.5/Table 3-3; full appendices inaccessible.

On 2026-10-14 codex-1 retrieved the complete publisher PDF again and read §5, Appendix F.1–F.2.1.4, printed pp. 3-40 and 6-7, and Appendix G.2.4 (pp. G-16–G-18). The earlier access limitation no longer applies to those sections. The 2015 survey is later than the December 2014 PSRC publication but includes responses from both 2014 and 2015; it is not a wholly post-PSRC field measurement. Bibliographic cover and acknowledgments were reread. No DOI or arXiv ID was identified.

**Who is behind it.** Utility-sponsored nuclear guidance with manufacturer contributions and earlier operating experience.

## Facts
- Table 3-3 lists shares of 2011–Q4 2014 NERC misoperations, not per-relay annual rates: failures/malfunctions EM 8.8%, microprocessor 7.7%, static 3.5%; settings/logic/design EM 3.8%, microprocessor 22.0%, static 1.3%. Exact heading: "Misoperations by Type (ratio)" (§3.5, p. 3-42). Repeats NERC; the precise original 2014 extract was not recovered. ^f1
- The historical EM failure mix includes 46% drift/settings, 11% electrical malfunction, 10% sticking and 8% mechanical malfunction (§3.5, p. 3-42): "drift or relay setting items". Repeated older EPRI data; [[Protective Relay Maintenance and Application Guide - EPRI 1993]] traces the 46% to much older NRC/LER records. ^f2
- The survey combines 2014 and 2015 responses from "39 sites", covering 63% of nuclear sites, 66% of units and 87% of owner/operators. Individual transformer data were "not collected" (§5.1, printed p. 5-1/PDF p. 107; Appendix F.1, printed p. F-2/PDF p. 150). Original EPRI survey, as of December 2015. Percentages represent answers to particular questions, not installed transformers, protection schemes or companies; missing answers change denominators. ^f3
- Table 5-3 reports sudden-pressure configurations as 22% one-out-of-one alarm only, 26% one-out-of-one trip, 16% two-out-of-two trip and 36% two-out-of-three trip. Exact category: "Alarm only" (§5.2.3/Table 5-3, printed pp. 5-2–5-3/PDF pp. 108–109). Original 2014–2015 site survey; these are not transformer fleet shares, and voting logic does not identify whether the implementation uses software. ^f4
- Appendix F says some sites use the "same LOR" for primary and secondary relaying (printed p. F-8/PDF p. 156). The narrative says the two electrical protection circuits usually have their own lockout relays, while the pressure device normally trips one of those, generally the secondary circuit (printed p. 3-40/PDF p. 78). Original survey synthesis, December 2015; no numerical count of shared versus separate lockouts is supplied in these passages. ^f5
- Manufacturer-proposed upgrade options connect a pressure-device output to a numeric relay "I/O" input, allowing internal overcurrent logic to block its trip (Appendix G.2.4, printed p. G-17/PDF p. 175, Figure G-10). This is a documented design option, not a measurement of installed adoption. As of December 2015; EPRI relays manufacturer/subject-expert suggestions, citing its reference 27, which was not independently read here. ^f6

## Views
- EPRI proposes closer EM calibration checks and microprocessor replacement, while warning that early electronic relays also age (§3.5, p. 3-42). Exact recommendation: "Relay replacements should be planned". No quantified confidence. ^v1
- EPRI recommends considering independent lockouts, breaker trip coils and DC control power extending from each sensing device to the breaker coil (printed p. 6-7/PDF p. 117). This is ordinary protection reliability guidance; the report does not quantify adoption or test resistance to compromised software. ^v2
- Library interpretation, 2026-10-14: this later survey narrows the historical architecture picture for nuclear sites but cannot answer how many transformer trips work without software. Electromechanical relay presence, pressure-trip voting and separate lockout boxes are distinct attributes; the survey does not cross-tabulate them into complete independent channels. The numeric-relay routing example shows why a mechanical pressure sensor alone cannot establish that property. ^v3

## Summary

EPRI combines nuclear-site survey responses, operating experience and engineering options for reducing single points of vulnerability in transformer protection. Relays, redundancy, current-transformer inputs, trip circuits, lockout relays and DC supplies can determine unintended trips or failure to isolate a fault. Replacing an old relay alone may preserve vulnerable logic.

The survey describes widespread electromechanical and one-out-of-one protection, with some sudden-pressure devices reduced to alarm-only service. It combines 2014 and 2015 responses from 39 nuclear sites rather than measuring a transformer inventory. Table 5-3 supplies an explicit pressure-device logic distribution: 22% alarm only, 26% one-out-of-one trip, 16% two-out-of-two trip and 36% two-out-of-three trip. The report gives no numerical distribution of independent pressure lockouts and no updated count comparable to PSRC's nine respondents using current supervision. Shared lockouts are described qualitatively. EPRI recommends reviewing which faults devices detect before selecting upgrades. Modern relays can improve monitoring and redundancy, but settings and design changes introduce errors.

The experience table separates hardware failures from configuration misoperations and explicitly lacks installed numbers by technology, preventing technology-specific rates. Its drift percentage repeats older records rather than a modern annual estimate. The guide informs architecture and maintenance trade-offs but gives no direct estimate of software-independent protection's comparative annual reliability or cyber survivability. In its upgrade examples, a pressure device can feed a digital input and use programmable blocking logic. This is evidence of a possible dependency, not its prevalence. It also means that ordinary reliability improvements through numeric relays need a separate assessment against an adversary controlling those relays.

## Key numbers

- NERC misoperation shares by relay technology and cause: Table 3-3, §3.5, p.3-42 (^f1).
- Historical drift/settings share 46% (§3.5, p.3-42; ^f2); retain the older NRC/LER provenance.
- 39 sites; 63% of nuclear sites / 66% of units / 87% of owner/operators; responses from 2014 and 2015 (§5.1, Appendix F.1; ^f3).
- Pressure logic: 22% 1/1 alarm only; 26% 1/1 trip; 16% 2/2 trip; 36% 2/3 trip (Table 5-3; ^f4). These percentages must not be multiplied by a national transformer count.
- No numerical shared-lockout or current-supervision prevalence result found in §5/Appendix F (^f5–f6).

## Methods and limits

Read executive summary, §3.5, Table 3-3, §5.1 and §§6.1–2. NMAC survey plus NERC/EPRI experience and manufacturer information. Survey percentages use responding sites rather than device exposures. The NERC shares lack installed technology denominators and extend beyond nuclear transformer protection. Historical drift evidence traces through the 1993 guide to 1976–1983 NRC records.

The October 14 reading adds §5, Appendix F.1–F.2.1.4 and the specific architecture/upgrade passages listed in Provenance. It does not establish the collection dates of individual responses. The survey deliberately generalizes to sites and distinguishes GSUs from auxiliary transformers; it does not inspect every sensing-to-trip path or adversarial inhibit/reset mechanism. Table 5-1 gives 5% solid state while Appendix F.2.1.1 gives 6%; avoid combining these into a precise technology census. The 2014 predecessor, EPRI 3002003258, covered 34 sites; overlapping samples and changed response denominators prevent treating differences as a measured modernization trend. Its cover, summary, §5.1 and survey-scope passages were checked, not its entire body.

## Reading added — 2026-10-13

The full-text lane read the primary document or the cited substantive sections described above, with parallel readers returning summaries to codex-1. The earlier import boundary is historical; the new sections reflect this pass. Original studies cited by the source were not automatically treated as independently read.
