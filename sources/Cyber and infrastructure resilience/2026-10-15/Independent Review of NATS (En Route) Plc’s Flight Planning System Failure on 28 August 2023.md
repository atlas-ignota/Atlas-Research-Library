---
type: "source"
kind: "report"
title: "Independent Review of NATS (En Route) Plc’s Flight Planning System Failure on 28 August 2023 – Final Report"
author: ["Halliwell, Jeff","Chambers, Sarah","Cropper, Phil","Foulsham, Mark"]
issued: "2024-05-31"
publisher: "UK Civil Aviation Authority"
link: "https://www.caa.co.uk/publication/download/23337"
accessed: "2026-10-19"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Service restoration and backup readiness after infrastructure failures"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Independent Review of NATS (En Route) Plc’s Flight Planning System Failure on 28 August 2023 – Final Report

## Provenance

Imported from `dot escher 2026-10-15/NATS Flight Planning Failure - Recovery Endpoints and Corrected Failure Account.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. Corrected issued to the PDF cover's 31 May 2024; the draft's November 14 date is not this report's cover date.

## Who is behind it

CAA-appointed independent panel with aviation, technology and regulatory expertise; commissioner’s oversight also examined.

## Facts

- Manual fallback processed "approximately 60" flight plans/hour versus typical busy 700–800, peak approximately 900; not aircraft movements (¶2.14). As of 2024-05-31; original source statement. ^c2imp20261015-43-f1

- "technical system restored" at 14:27 local, 5h55 after failure; restrictions ended 18:03, while downstream disruption persisted days (Appendix D, pp.59,64–66). As of 2024-05-31; original source statement. ^c2imp20261015-43-f2

## Views

Panel accepts safe contingency but rejects adequacy for operational capacity (¶2.15). NERL claims a permanent fix; panel requests evidence to CAA (Appendix F, ¶3). Weight reconstructed outcomes above unverified assurance. ^c2imp20261015-43-v1

## Summary

The NATS review separates manual flight-plan throughput, restoration of the technical system and removal of traffic restrictions. Manual fallback retained only a fraction of ordinary processing capacity. Technical restoration occurred before restrictions were lifted, while disruption to airlines and passengers persisted longer. Comparisons with other incidents should retain these distinct clocks and count flight plans as the report does, rather than equating them with aircraft movements.

## Key numbers

- Manual fallback processed "approximately 60" flight plans/hour versus typical busy 700–800, peak approximately 900; not aircraft movements (¶2.14). As of 2024-05-31; original source statement.

- "technical system restored" at 14:27 local, 5h55 after failure; restrictions ended 18:03, while downstream disruption persisted days (Appendix D, pp.59,64–66). As of 2024-05-31; original source statement.

## Methods and limits

Stakeholder evidence and timeline, not a code audit or causal experiment. Airline refusal blocked passenger survey; 42 qualitative interviews cannot establish population impacts (¶¶1.7–1.9,3.3).

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. Corrected issued to the PDF cover's 31 May 2024; the draft's November 14 date is not this report's cover date.

## Versions and access

- https://www.caa.co.uk/publication/download/23337

## Reading update — 2026-10-19 — codex-2 — gpt-6

**Provenance.** Read the primary final report's cause, contingency, recovery, design and communication sections (pp.8–20), consumer-impact evidence (pp.27–29), recommendations, incident timeline (pp.59–66), and July 2024 addendum (pp.69–71), plus the interim report's introduction and cause/contingency discussion. These additions replace no earlier text; they expand the imported two-fact sample above. The final PDF base report is dated 31 May 2024, Appendix F is dated 29 July 2024, and CAA published the package 14 November 2024. The interim PDF is dated 14 March 2024, with catalogue version 2 dated 15 March. No DOI or arXiv ID appears.

**Who is behind it.** The CAA appointed Jeff Halliwell, Sarah Chambers, Phil Cropper and Mark Foulsham for their governance, consumer, economic, air-traffic and complex-IT expertise. The panel obtained operator/supplier explanations and stakeholder evidence; the regulator commissioning it was also examined. It could not obtain airline passenger lists for its intended quantitative survey. The final cause account includes new NATS tests reported after the May report was completed, rather than an independent panel code reproduction.

### Facts added

- Automated processing failed at **08:32 local time on 28 August 2023**: the timeline pairs that timestamp with "Automatic processing of flight plans ceases" (Appendix D, p.59). As of final publication; original panel compilation attributed to NERL. This marks system onset, not public notification or the first flight restriction. ^c2atc20261019-f1
- The input was a valid flight plan: "fully compliant with the requirements of the International Civil Aviation Organisation (ICAO) Doc4444, Chapter 4.3" (§2.5, p.8). The Deauville/Devil's Lake shared DVL identifier interacted with entry/exit search logic (§2.7 p.9); the backup then processed the same input and failed. "The time between receipt of the original flight plan and shut down of both primary and secondary processing systems was approximately 20 seconds" (§2.9, p.10). As of the final review; panel reconstruction from operator and supplier evidence. ^c2atc20261019-f2
- Physical redundancy did not provide software diversity: "each system has the same software running on the same hardware" despite separate power, feeds and equipment rooms (§2.36, p.18). As of the review; original panel account of NERL architecture. ^c2atc20261019-f3
- Manual throughput was **about 60 flight plans/hour**, against **700–800 in a typical busy hour and about 900 at peak**, with **seven terminals** available at Swanwick (§2.14, p.11): "Reverting to manual mode reduces this capacity to approximately 60." Prestwick staff were not trained to enter complete plans. As of 28 August 2023 as reconstructed in 2024; panel account. These are flight-plan processing rates, not permitted aircraft movements. ^c2atc20261019-f4
- NAS held **four hours of processed flight data**, but manual work prioritized changes to airborne flights because the stored plans became stale (§2.19 p.12). NERL told the panel restrictions would still be needed after about **two hours** because updates would exceed manual capacity (§2.20): "the number of flight plan changes is too great to be updated in a timely way by manual means alone." As of the review; four-hour buffer is panel description, two-hour limitation is an operator estimate, not a measured four-hour capacity guarantee. ^c2atc20261019-f5
- Initial restrictions became effective at **11:00**, with **360 flights/hour** split 300 Swanwick/60 Prestwick. At **12:20** that became 40/20, and at **13:00** 20/10 (§§2.17–2.18 p.12). "Restrictions apply only to aircraft planned to depart from airports within the EU, Scandinavia and neighbouring regions" (§2.16 p.11); airborne and out-of-area flights could not be stopped by that departure-slot mechanism. As of incident day; panel reconstruction, distinct from flight-plan input throughput. ^c2atc20261019-f6
- Automatic processing resumed at **14:27**, elapsed **5h55**, with "technical system restored" (Appendix D p.64). Restrictions began easing at **15:24** and ended **18:03**, elapsed **9h31** (pp.64–65; §2.18 p.12). As of final publication; NERL-attributed panel timeline, explicitly headed local time. Ending restrictions is an airspace-control endpoint, not proof every airline schedule was restored. ^c2atc20261019-f7
- Supplier engineers broke a repeated-restart loop by moving the offending plan from the pending queue into a pause queue (§§2.24–2.25 pp.13–14). "the AMS-UK therefore attempted to send the errant flight plan data" each time the connection was re-established (§2.24). Manufacturer assistance was sought more than **four hours** after the initial event (§2.28 p.15). As of review; panel synthesis of NATS and supplier accounts. ^c2atc20261019-f8
- The later correction attributes the full vulnerability to the combined absence of missing search logic and an omitted protective test after the **2021 rewrite**. The **2018 build** could route this problematic output to manual processing while continuing automation; the protective test "was not included in the final version of the 2021 FPRSA-R software" (Appendix F §2c, p.69). As of **29 July 2024**; panel repeats NERL's June retest, not a finding established by the March interim report. ^c2atc20261019-f9
- CAA estimated **over 700,000 passengers** affected: about **300,000 by cancellation**, **95,000 by delays over three hours**, and at least **300,000 by shorter delays** (§3.1 p.27). "it took until the following weekend for all the re-routed journeys to be completed" (§3.1). As of May 2024 base report; panel repeats CAA analysis of airport statistics. These are passenger estimates, not flight counts; airlines refused access needed to confirm precise affected numbers (§3.2 p.28). Appendix D records Bristol's last displaced-aircraft/crew impacts on **4 September** (p.66), a local operational account rather than a national full-capacity date. ^c2atc20261019-f10

### Views added

- The panel regards the manual contingency as satisfactory for safety because no directly attributable safety occurrence was reported, but insufficient to sustain unrestricted traffic (§2.15 p.11). It recommends a review aimed at keeping maximum capacity and minimizing restrictions, R1 (§2.21 p.13). This is the panel's safety/capacity judgment, not an estimate that all manual control can be scaled cheaply. ^c2atc20261019-v1
- The panel recommends matching engineering coverage to traffic demand (R2), reviewing software assurance (R3) and software diversity (R4), improving early and continuing communication (R5/R6), and rehearsing major incidents across the sector (R7). Its reasoning includes delayed escalation and supplier contact, software requirements not reliably assured, and the shared-mode failure (§§2.28–2.47; Chapter 5). These were recommendations, not adopted fixes at the time of the review. ^c2atc20261019-v2
- In July, the panel requests evidence that NERL's urgent fix works as claimed and endorses a more generic ability to handle unforeseen processing errors without stopping the service (Appendix F §§3–6 pp.70–71). It considers system-design mitigation such as quarantine inadequate in the incident architecture (§2.40 p.19). ^c2atc20261019-v3

### Additional summary

The final review is the central independent account of a safe shutdown that caused severe service loss. A compliant flight plan triggered identical software in both redundant processors. Manual entry retained a small fraction of ordinary flight-plan throughput, and four hours of already processed data did not mean four hours of unrestricted traffic because airborne plans required continuing amendments. The staged restriction rates describe aircraft movements and must be kept apart from manual flight-plan capacity.

Recovery required supplier knowledge of the messaging/processing interface. Reboots alone replayed the unprocessable input at the head of the pending queue. The report separates the 08:32 onset, the 14:27 resumption of automation, and the 18:03 end of restrictions. Aircraft and crew displacement, rebooking and passenger losses continued beyond those technical endpoints; the review does not establish one precise national return-to-normal timestamp for all participants.

The July addendum materially refines the software history. The original 2018 version lacked the intended search logic but had another protective test; the 2021 rewrite omitted that protection. The panel therefore calls for evidence on supplier testing, requirements assurance and the fix, rather than treating a rare input as a sufficient explanation by itself. Later implementation records are separate sources: CAP3193 classifies actions complete or embedded in ongoing work, and CAP3193A closes its remaining two recommendations.

### Key numbers and limits added

- Automation unavailable 5h55; restrictions ended 9h31 after onset (Appendix D pp.59,64–65).
- About 60 manual flight plans/hour versus 700–800 typical busy and 900 peak; seven Swanwick terminals (§2.14 p.11).
- Passenger impact estimates use CAA statistics, rather than a complete survey; Define interviewed 42 affected people (§§3.1–3.3 pp.27–29). No numeric table row is used here beyond figures stated in narrative prose.
- Stakeholder timelines can describe different organizational endpoints. No code audit, independent patch reproduction or new quantitative contingency test was performed in this library reading.

Timeline row and column alignment for onset, automation restoration and end of restrictions was checked against rendered original PDF pages 59, 64 and 65 in this session. The labels are local time and elapsed time.

### Versions and implementation trail added

- Interim report, 14 March 2024; catalogue v2 15 March: https://www.caa.co.uk/publication/download/21481 . This earlier version contains the initial cause/fallback account; the final report and July addendum supply the later correction.
- Final report 31 May 2024 with 29 July addendum, published 14 November 2024: https://www.caa.co.uk/publication/download/23337 .
- [[NATS Major Incident Investigation Final Report - August 2023 failure]] is the operator investigation, including the September 2023 preliminary report and July 2024 correction.
- [[NATS review recommendations - CAA status report CAP3193]] and [[NATS review recommendations - CAA final closure addendum June 2026]] distinguish administrative action status from tested capacity.
- Full text: NATS flight planning failure - Independent review final report - Full text.
