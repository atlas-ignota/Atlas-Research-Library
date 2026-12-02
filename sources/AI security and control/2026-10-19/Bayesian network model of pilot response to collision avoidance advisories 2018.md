---
type: source
kind: paper
title: "Bayesian Network Model of Pilot Response to Collision Avoidance System Resolution Advisories"
author: ["Londner, Edward H.", "Moss, Robert J."]
issued: 2018-10
publisher: "Journal of Air Transportation"
link: "http://dx.doi.org/10.2514/1.D0100"
doi: "10.2514/1.d0100"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["TCAS resolution-advisory authority and compliance"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Bayesian network model of pilot response to collision avoidance advisories 2018

**Provenance.** Read the author's [journal PDF](https://robert-moss.com/pdf/bayes_net_pilot_response.pdf), after the old Stanford URL failed; DOI bibliography verified. Also inspected the [2017 conference version](https://robert-moss.com/pdf/12th_ATM_RD_Seminar_paper_46.pdf), titled *A Bayesian Network Model of Pilot Response to TCAS Resolution Advisories*: same work, not a second note. Journal is Vol. 26(4), pp. 171–182, published online 28 September 2018. **No library full text:** p. 171 states, "All other rights are reserved by the copyright owner." It also directs copying/reprint requests to a permissions service; public availability is not a reuse licence.

**Who is behind it.** MIT Lincoln Laboratory surveillance researchers, FAA-sponsored under Air Force contract FA8721-05-C-0002. The authors disclaim U.S. government endorsement (p. 181). Primary analysis of FAA monitoring data, rather than the FAA's own normative position.

## Facts

- The TRAMS dataset was recorded between "2008 and 2016"; filtering left "80,955 encounters" (§III.C, p. 174). First RA had to be climb/descend, encounter duration exceeded two downlinks (about ten seconds), formation/military flights and RA-reversal encounters were excluded, and duplicates removed. Original U.S. terminal-radar analysis. ^f1
- Response means reaching "at least 400 fpm" in the advised direction within "15 s" (§III.A, p. 173). Initial climb/descend RAs command 1,500 ft/min. Delay and acceleration are not separately assessed. As of the 2008–2016 dataset; original classification, not full design-specification compliance. ^f2
- Table 7 reports overall response probability **0.56** and **0.62** excluding parallel approaches: "0.56", "0.62" (p. 176, Parts A/C). The nonparallel subset is 68.0% of the filtered set. Row/column alignment visually checked. Original empirical probabilities, not collision-avoidance success rates. ^f3
- For nonparallel encounters, response is **0.58** to climb and **0.69** to descend: "0.58", "0.69" (Table 7 Part D, p. 176). The respective subsets are 46.2% and 21.8% of the complete filtered set. Original 2008–2016 analysis; not denominators of all U.S. RAs. ^f4

## Views

- The authors argue response should vary with encounter characteristics in safety models. Their simulations show that replacing such variation with an average can underestimate collision risk; this is a modeled result, not an observed crash-rate estimate (§§V–VI). ^v1
- They suggest lower response under parallel approaches may reflect visual separation, nuisance alerts and the operational disruption of a climb/go-around (p. 176). These explanations are interpretations, not measured pilot motives. ^v2

## Summary

The paper supplies a larger and later FAA-sponsored empirical cohort than the frequently repeated 41% climb/59% descend figures from early TOPA monitoring. It uses filtered TRAMS recordings from 2008–2016 and a deliberately coarse definition: achieve at least 400 ft/min in the advised direction within fifteen seconds. That is substantially less demanding than promptly reaching the RA's commanded 1,500 ft/min and acceleration profile.

Under that definition, 56% responded overall; among nonparallel approaches the figure is 62%, comprising 58% for climb and 69% for descend (Table 7, p. 176). These rates cannot be directly compared with EUROCONTROL's fixed-time vertical-rate classifications. The American sample also excludes RA reversals, so it does not measure how often pilots obey those modified advisories or deliberately reverse an instruction.

The authors build a Bayesian response model using encounter characteristics, then test its effect on simulated collision risk. The purpose is to improve safety evaluation by representing conditional behavior rather than assuming all encounters share the same response probability. Whether that statistical model reflects pilots' actual reasons remains a separate question.

## Key numbers

- 80,955 filtered encounters, 2008–2016 (p. 174).
- Response threshold: ≥400 ft/min in the advised direction within 15 s (p. 173).
- Table 7: 56% overall; nonparallel 62%, climb 58%, descend 69% (p. 176).

## Methods and limits

- Radar sampling approximately 4.6 seconds; altitude quantized to 25/100 ft. These constraints motivate a coarse binary response definition (pp. 172–173).
- No separate weak/opposite/deliberate-ignore categories; the complement of response is not necessarily deliberate refusal. RA reversals excluded.
- The network is observational. Its safety-benefit comparison is simulation, with acknowledged mismatch between operational and simulated encounter populations (pp. 180–181).
