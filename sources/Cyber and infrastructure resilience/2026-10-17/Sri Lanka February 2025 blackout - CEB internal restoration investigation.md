---
type: source
kind: report
title: "Report of the Committee to Investigate the Total Power System Failure Occurred on 09-02-2025 at 11:14 Hrs"
author: ["Ceylon Electricity Board"]
issued: 2025
publisher: "Ceylon Electricity Board"
link: "https://www.pucsl.gov.lk/wp-content/uploads/2025/04/Report-of-CEB-Internal-Committee-to-Investigate-Tot-Failure-on-09.02.2025-sub-for-PUCSL-with-annexes.pdf"
accessed: 2026-10-17
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Electricity outage duration and restoration measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Report of the Committee to Investigate the Total Power System Failure Occurred on 09-02-2025 at 11:14 Hrs

**Provenance.** April 2025 CEB internal committee report with annexes, found through PUCSL's official February-blackout communications page. Committee appointed 13 February. Read the event summary, restoration chapter and recommendations, and compared the embedded NSCC table with rendered pages. No DOI/arXiv shown.

**Who is behind it.** Utility self-investigation with restoration measurements supplied by its National System Control Centre (NSCC). This is direct operational evidence, but internal causal attribution and later regulator findings need separate treatment; the document's own narrative and annexes disagree on several clocks.

## Facts
- Total system failure occurred **9 February 2025, 11:14:01.826**, quoted "11:14:01.826" (executive summary p. IX / PDF p. 9). This is later than the initiating Panadura fault around **11:13:39.512**. Use collapse, not the earlier fault, when calculating collapse-to-restoration intervals. As of April 2025; CEB/NSCC records. ^f1
- NSCC's main restoration account records Upper Kotmale Unit 2's first restoration attempt at **12:01**, failed **12:40**, and successful second attempt at **13:00**: "First attempt of restoration started at 12.01hrs." and "Second attempt started at 13.00hrs. and was successful" (§7.1, p. 41 / PDF p. 53). These are about **46m58s** and **1h45m58s** after precise collapse, calculated here. **12:01 is a restoration/auxiliary-supply start, not an independently verified first successful national synchronization.** Original NSCC account. ^f2
- Main text gives first GSS energized **Biyagama 12:52**, last **Mannar/Padukka 15:44**, quoted "Last Energized" and "15.44hrs." (§7.1, p. 41). The latter is about **4h29m58s after collapse**, calculated here. **This is a claimed grid-substation energization endpoint, not full customers or full MW load.** Table 7.1 counts substations/power stations by half-hour bins; it is not a load-restoration curve. ^f3
- **Internal timing conflict:** the embedded NSCC Annex 03 table instead lists Biyagama **12:22** (PDF p. 75); it also lists **Nadukuda 15:50** and **Oruwala 16:00** after the main narrative's supposedly last 15:44 (PDF p. 76, row/column alignment visually checked). Exact row labels: "Nadukuda GSS" and "Oruwala GSS". Do not silently harmonize these into a precise national completion time. As of April 2025; conflicting original operator records in the same PDF. ^f4
- NSCC identifies Kelanitissa GT02's "failure of the synchronizing breaker" (Table 7.2, p. 42), New Laxapana auxiliary trouble/repeated trips, incorrect breaker-position indication on its Balangoda circuit, Kukule and Kotugoda auxiliary failures, and repeated Kotmale diesel failures (pp. 42–43). Both Samanalawewa units were already released for maintenance (p. 41). These are distinct obstacles to the planned parallel restoration paths. As of April 2025; original operator/committee account. ^f5
- Operators lacked clear standing-instruction awareness and some UFLS remained enabled: "had not been disabled in some GSSs" (p. 43). The report also says all three Lakvijaya diaphragms had failed, leaving its units unavailable even after grid re-energization (pp. 41–42). The later hearing explains the prolonged rolling cuts. ^f6

## Views
- CEB recommends annual restoration-manual review with simulation, greater priority for Colombo, retesting initial charging capabilities, corrected SCADA time tags, a backup control centre and removal of the obsolete LVPS auxiliary-restoration priority (pp. 45–46). These are recommendations; this report does not verify their completion. ^v1

## Summary
The report gives a roughly four-and-a-half-hour system-restoration account with a failed early attempt and several lost parallel restoration paths. Upper Kotmale's initial 12:01 effort failed; the second attempt at 13:00 succeeded with more generating units. Colombo's intended gas-turbine route failed, leaving supply to arrive from Mahaweli. Other paths were constrained by auxiliary failures, maintenance outages, repeated trips and incorrect breaker-state indications.

Its headline last-energized clock requires qualification. The main text says 15:44, but the embedded NSCC table lists two stations later and gives an earlier first Biyagama energization. These are original internal inconsistencies, not uncertainty introduced only by a later secondary report. The half-hour restoration table counts substations and stations rather than MW, so it cannot establish a national half-load threshold.

Grid energization also failed to end the consequences: Lakvijaya's safety diaphragms had ruptured, prolonging generation unavailability. The later regulator hearing distinguishes the short initial restoration from four days of rotational cuts. This source therefore provides restoration-process detail while leaving exact national load and final-customer timing unresolved.

## Key numbers
- Collapse 11:14:01.826; first attempt 12:01, failed 12:40; successful second attempt 13:00.
- Main narrative last GSS 15:44; annex entries continue to 16:00.
- No validated half-MW-load timestamp.

## Methods and limits
- Internal committee using NSCC records; selected table alignments visually verified.
- PDF extraction shifts the annex Load column: 473 belongs to LVPS, not New Polpitiya. The table mixes generation and load entries and is not used to calculate cumulative restored MW.
- Clock discrepancies extend to Colombo: main text 15:30, annex narrative separates energization/loading, later hearing 15:44. Preserve source-specific scope.
