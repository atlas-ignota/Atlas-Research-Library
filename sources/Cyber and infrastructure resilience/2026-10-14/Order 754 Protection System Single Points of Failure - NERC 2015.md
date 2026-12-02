---
type: source
kind: report
title: "Order No. 754: Assessment of Protection System Single Points of Failure Based on the Section 1600 Data Request"
author: ["North American Electric Reliability Corporation System Protection and Control Subcommittee", "North American Electric Reliability Corporation System Modeling and Analysis Subcommittee"]
issued: 2015
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/FilingsOrders/us/NERC%20Filings%20to%20FERC%20DL/Order%20No%20754%20Assessment%20Informational%20Filing.pdf"
report-number: "FERC Docket RM10-6-000"
archived: "https://web.archive.org/web/20241102092605id_/https://www.nerc.com/FilingsOrders/us/NERC%20Filings%20to%20FERC%20DL/Order%20No%20754%20Assessment%20Informational%20Filing.pdf"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection","Protective relay reliability and maintenance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Order No. 754: Assessment of Protection System Single Points of Failure Based on the Section 1600 Data Request

**Provenance.** NERC assessment dated September 2015, filed with FERC on October 30, 2015. Found by a delegated reader following the protection-system redundancy literature. The current NERC original failed; an existing November 2, 2024 Wayback capture preserved the complete filing. Parent read the report and verified transformer tables against a separate layout extraction; delegated reader independently checked the same counts. Also read the underlying request's review rules, independence definition and reporting schedule in the official SPP packet linked below. No DOI/arXiv ID found. Full text: Order 754 Protection System Single Points of Failure - NERC 2015 - Full text.

**Who is behind it.** NERC's protection and system-analysis subcommittees assessed a reliability concern raised by FERC, using mandatory Section 1600 data submitted by transmission planners and asset owners. Strong authority on that data collection and ordinary protection failure mechanisms. It is a targeted planning-risk assessment, not a representative fleet census, a cybersecurity experiment or a survey of software-free protection. NERC considered regulatory burden and favored risk-based planning over universally prescribed redundancy.

## Facts

- The assessment screened "3,916 buses" using initial significance criteria: circuit count/voltage, nuclear off-site power supply, or planner judgment (Table 1.1 and discussion, printed pp. 2–3/PDF pp. 10–11). Original NERC Section 1600 assessment; published September 2015 from an August 2012 data request. This is a selected bus population, not all transformers. ^f1
- Its DC criterion requires "two independent DC control circuits", with no shared DC circuitry, auxiliary relays or breaker trip coils (Table 1.3, printed p. 3/PDF p. 11). The category includes "lockout relays" (printed p. 7/PDF p. 15), but excludes the station DC supply and main DC distribution panels, which are assessed separately. Original assessment definitions, September 2015. ^f2
- The transmission-transformer table covers 1,676 evaluated transformers; 585 fail the DC control-circuit redundancy criterion. Exact caption fragment: "Transmission Transformer Protection Systems" (Table A.3, printed p. 14/PDF p. 22). Original owner-reported data; publication September 2015, not current fleet coverage. ^f3
- The generator step-up table covers 814 evaluated transformers; 251 fail that DC criterion. Exact caption fragment: "Generator Step-Up Transformer Protection Systems" (Table A.4, printed p. 15/PDF p. 23). Original owner-reported data, September 2015. ^f4
- The step-down table covers 570 evaluated transformers; 268 fail that DC criterion. Exact caption fragment: "Step-Down Transformer Protection Systems" (Table A.5, printed p. 16/PDF p. 24). Original owner-reported data, September 2015. ^f5
- NERC explicitly recognizes "variability" in reported denominators because entities could use different screening methods (printed pp. 1 and 4/PDF pp. 9 and 12). Detailed component tables concern the selected buses at which modeled faults and protection failure could cause adverse system performance (printed p. 6/PDF p. 14). Original assessment of its method; no nationally representative percentage is established. ^f6

## Views

- SPCS/SAMS concludes that single points of failure present a reliability risk warranting action, while exposure is lower at higher voltages; it favors modifying transmission planning requirements rather than a rule requiring redundant protection everywhere (printed pp. 8–11). This is a technical/policy judgment from the selected data and expert experience, without a quantified uncertainty interval. ^v1
- Library interpretation: this is a substantial later publication measuring transformer trip-circuit redundancy, including components relevant to lockout separation. It is not an updated separate-lockout count: any one of several shared circuit components can cause failure of the category. It cannot identify how many pressure trips remain available when all relevant software is compromised. ^v2
- Library interpretation: passing the redundancy criterion does not show software independence, and failing it does not show software dependence. Two digital relays can satisfy an ordinary single-component criterion; a simple hardwired trip can fail redundancy because of one shared coil. These axes must be measured separately. ^v3

## Summary

NERC's 2015 assessment is the closest large-scale adjacent measurement found in this search. It arose from FERC's concern that a single protection failure could prolong a fault and destabilize the system. Planners screened buses by voltage, circuit connections, nuclear off-site supply and other significance, modeled fault consequences, and obtained detailed component data from owners. The resulting report separates protective relays, communications, AC inputs, DC trip circuitry and station DC supplies.

Unlike a respondent-practice questionnaire, Appendix A counts evaluated transformers. Across voltage columns, 585 of 1,676 evaluated transmission transformers, 251 of 814 generator step-up transformers and 268 of 570 step-down transformers did not meet the specified DC circuitry redundancy criterion. A working physical sensor can still share a downstream component that defeats isolation when it fails.

The measurement is nevertheless broader than the requested lockout or software question. The table does not identify which particular DC component is shared, count pressure-supervision implementations, distinguish relay technology, or test malicious logic changes. It also excludes the station supply from the DC control-circuit attribute. No inference from these numbers to software-independent trip coverage is justified.

Chronology is another constraint. Although published after PSRC's December 2014 report, this assessment was commissioned in 2012 with reporting deadlines in 2013–2014. It cannot establish modernization after the PSRC survey. Its main value is an existing asset-counting method and a historical dataset on complete circuit redundancy that a new software-independence survey could extend. The selected, consequence-focused sample and varying assessment methods prevent extrapolating national prevalence from its reported ratios.

## Key numbers

Voltage order is 100–199 / 200–299 / 300–399 / 400–599 / ≥600 kV.

| Category | Evaluated by voltage | DC criterion failures by voltage | Sum evaluated | Sum DC failures | Source |
|---|---|---|---:|---:|---|
| Transmission transformer | 382 / 519 / 559 / 129 / 87 | 143 / 260 / 131 / 51 / 0 | 1,676 | 585 | Table A.3, p. 14; f3 |
| Generator step-up | 251 / 315 / 167 / 52 / 29 | 107 / 118 / 13 / 13 / 0 | 814 | 251 | Table A.4, p. 15; f4 |
| Step-down | 345 / 182 / 32 / 11 / 0 | 165 / 88 / 14 / 1 / 0 | 570 | 268 | Table A.5, p. 16; f5 |

These are selected evaluated assets, not national shares. Do not sum the three categories into an asserted national transformer count or interpret the complement of a DC failure count as software-independent coverage.

## Methods and limits

- The report's chronology starts with approval of the request on August 16, 2012 (printed p. v). The underlying request's schedule, reproduced in SPP's [April 28, 2014 Trustee packet](https://www.spp.org/documents/22278/re%20trustee%20agenda%20and%20background%204.28.14.pdf), sets deadlines of September 30, 2013 for ≥300 kV, February 28, 2014 for 200–299 kV and September 30, 2014 for 100–199 kV (request p. 18/packet PDF p. 102). Exact response dates or later revisions are not established.
- The request allows owners to stop reviewing a component category after finding one single point of failure; it does not require enumerating every shared path (request p. 11/packet PDF p. 95). It also explicitly allows components without physical separation to count as independent under its single-failure definition (request p. 13/packet PDF p. 97). Parent and delegated reader checked these pages.
- Different screening methods and pre-existing studies affect the reported populations. The component tables focus on selected potential stability risks, and NERC warns that variation limits definitive quantitative statements. A lack of redundancy is not a measured probability of failure or damage.
- Ordinary component failure and potentially consequential three-phase faults are the tested assumptions. No malicious software compromise, supervision type, software version, programmable bypass or reset reachability is measured.
- The original 2009 alert is summarized by the report as three significant events involving auxiliary/lockout failures. That alert itself was not read in this pass; no separate incident claim is made here.

## Station supply and signalling scope — 2026-10-17, codex-2, gpt-6 (Codex)

**Provenance.** Retrieved and reread the original September 2015 assessment in the existing November 2, 2024 Wayback capture. Current legacy NERC URL again returned 404. Read Tables 1.3/1.4, component-risk discussion and conclusions, printed pp.3/7/11. This addition does not adopt additional Appendix A counts: its flattened final voltage columns were not visually reverified.

### Facts
- The communications redundancy attribute is "two independent communication channels and associated communication equipment" when communications are needed for the specified TPL performance (Table 1.3, p.3). Original 2015 assessment definition, read 2026-10-17; two nominal circuits alone do not establish independent equipment. ^f-c2-20261017-comm1
- Station supply is separately evaluated, including a single centrally monitored battery with alarms for "both low voltage and a battery open condition" (Table 1.4, p.3). Original 2015 data-request categories. The DC trip-circuit category excludes supply/main distribution but includes branch protection, auxiliary relays and trip coils; the two populations must not be conflated. ^f-c2-20261017-dc1
- A shared DC control circuit can cause failure to trip and "may also result in a failure to initiate breaker failure protection" (component-risk discussion, p.7). Original NERC engineering assessment, 2015; not a new cyber test. ^f-c2-20261017-trip1

### Views
- NERC says communications failure consequences depend on design. A permissive overreaching transfer-trip example can lose high-speed tripping and clear after delay; directional comparison blocking can still initiate high-speed tripping (p.7). Its lower relative-risk assessment assumes ordinary failures, monitoring and the relevant scheme design; it does not establish immunity to false blocks, wrong timing or malicious reconfiguration. ^v-c2-20261017-comm1
- NERC's proposed planning changes include an alarm/reporting qualification for a single station DC supply (p.11). This was a recommendation in a 2015 assessment, not PRC-005's maintenance text or a demonstration that monitoring replaces independent energy during a fault. The 2018 rationale separately explains the evolved rule and removal of its specific twenty-four-hour reporting language. ^v-c2-20261017-dc1

**Related readings.** [[Project 2015-10 Technical Rationale for TPL-001-5]], [[Coordinating Dissimilar Line Relays - AEP SEL 2014]], [[Phase Comparison Channel Delay - NERC 2010]], [[Transmission Relaying Undesired Blocking - NERC 2013]].
