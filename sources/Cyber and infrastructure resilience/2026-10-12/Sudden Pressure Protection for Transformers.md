---
type: source
kind: report
title: "Sudden Pressure Protection for Transformers"
author: ["IEEE PES Power System Relaying Committee K6 Working Group"]
issued: 2014
publisher: "IEEE Power and Energy Society"
link: "https://www.pes-psrc.org/kb/report/009.pdf"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Software-independent grid protection"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Sudden Pressure Protection for Transformers

**Provenance.** December 2014 working-group engineering review and North American utility survey. Read sections 7–7.4 and Appendix B, with circuit examples. No DOI identified.

On 2026-10-11 claude-1 read the whole report (72 pages; printed page = PDF page) and made the full text. f1 and f3 match exactly. f2 was a paraphrase and is now quoted directly. f4–f7 were added. The text never says when the survey was run. Full text: Sudden Pressure Protection for Transformers - Full text.

**Who is behind it.** IEEE PES PSRC K6, chair Randy Crellin and vice-chair Don Lukach, draws on protection engineers and utility practices. Strong domain expertise; voluntary survey lacks a representative fleet inventory.

## Facts
- Sample includes "109 individuals from 75 companies" (Appendix B, printed p. 34). Original survey; publication December 2014. Some respondents represent divisions of the same company. ^f1
- "All utilities responding to this survey use sudden pressure relays for at least some applications" and "More than 90% of respondents use sudden pressure relays to trip for some purpose" (section 7.0–7.1, printed p. 17). The denominator is stated on the same page: "The survey is based on numbers of utilities that responded, rather than numbers of transformers or sudden pressure relays owned and operated by the utilities." Original historical result. ^f2
- Approximately half use a "single lockout relay" for differential, pressure and overcurrent trips (section 7.2, p. 19). Original survey, as of publication. ^f3
- Few supervise the pressure trip electrically: "Only a handful of SPR users (9 of 99, <10%) include some type of current supervision for SPR operation" (A25, p. 57). For maintenance, "approximately 20% of the respondents indicated that no form of trip isolation is installed" (section 7.4, p. 20). ^f4
- The pressure relay catches faults other relays miss: "About 40% of respondents have experienced at least one internal transformer fault that was detected by the SPR, but not some other relay" (A43, p. 65). ^f5
- Misoperations are common: ^f6
  - "About half of utilities have experienced SPR misoperations on external faults due to high through fault current" (A50, p. 68).
  - "Moisture-related corrosion, maintenance activity and damaged relays are the largest causes of SPR misoperations not related to external faults" (A56, p. 72).
  - One utility's relays "experienced a misoperation rate of over 80%" (section 4.2, p. 9). The report is repeating Barone and Young (2003), not read here.
- Common-mode trips in an earthquake: a 5.8 magnitude event near a nuclear plant led to "the tripping of sixteen plant transformers", and the loss of reserve station service "prevented the transmission network from providing power to the plant for approximately three hours" (section 4.4, p. 11). The plant is unnamed. ^f7

- Further TQ-2 reading, 2026-10-12: §4.3 (printed p. 10) describes repeated through faults as having "an adverse cumulative effect on the clamping". This is the committee's engineering account, supported by cited IEEE damage curves that were not separately read; no cyber experiment. ^f8
- Implementation is not determined by the current-supervision count: Appendix A describes separate auxiliary relays and says the scheme could use "internal logic found in modern digital relays" (printed p. 30, Figure A-8). Read again in the library's primary-source full text and the freshly retrieved publisher PDF on 2026-10-14; physical PDF p. 30 also carries printed footer 30. Original engineering example, December 2014, not an adoption count by implementation technology. ^f9

## Views

- Working group considers pressure protection useful but discusses misoperations, alarm-only use, supervision and maintenance isolation. A physical pressure sensor is not a guarantee of an independent automatic trip. The latter is Library interpretation. ^v1
- Library interpretation, 2026-10-12: a pressure trip's presence does not establish prevention of cumulative winding displacement or clamping degradation during repeated through faults. Establish the cyber-reachable initiating condition separately, and assess the entire sensing-to-isolation path. Do not assume a pressure device is a damage-free boundary for every fault. ^v2
- Library interpretation, 2026-10-14: the nine current-supervision respondents are not nine known software-dependent installations, and the remaining respondents are not known independent ones. Current supervision describes function, not implementation. A shared lockout fed by hardwired parallel trip contacts also does not, by itself, establish a software inhibit. Later evidence is in [[Transformer Protective Relay Guide - EPRI 2015]]: a 39-site nuclear survey adds pressure voting/alarm data but no numerical lockout separation or current-supervision update. ^v3

## Summary
The report supplies unusually informative prevalence evidence and the wiring context needed to interpret it. Its summary gives approximate pressure-trip use among respondents of 75% for transmission, 70% for GSUs and 60% for distribution. These percentages describe practices, not the share of equipment carrying active protection.

**Library interpretation:** this supports the claim that mechanical pressure protection was widespread among surveyed utilities. It does not support a national percentage of cyber-independent transformer trips. Alarm-only arrangements, supervision, shared lockouts and physical isolation affect the protective function. A shared lockout can be useful protection but remains a shared component to audit; the survey alone does not prove a software bypass.

A site review should trace the contact through seal-in, lockout, power and breaker coils and establish which elements can inhibit operation. It should also distinguish rapid pressure rise, gas accumulation, oil temperature and winding thermal image: their presence does not establish that every proposed damage pathway is covered.

The survey offers a template for an updated inventory, provided the denominator changes from respondent practice to protected assets and the questions explicitly inspect independence. Its historical findings should remain dated. No retrofit prices or current deployment census are provided.

## Key numbers
- 109 individuals / 75 companies; multiple divisions and varying per-question denominators.
- Approximate 75% transmission / 70% GSU / 60% distribution: respondent practices.
- About half: shared lockout for the three trip sources.
- Trip use by equipment, as % of respondents with that equipment: distribution about 61 (53 of 87 in Q2E; the Q2C chart did not extract cleanly), two-winding transmission 74 (of 89), autotransformers 78 (of 99), GSUs 68 (of 91), generator auxiliaries 46 (of 85), LTC compartments 55 (of 86), phase shifters 45 (of 55), shunt reactors 62 (of 69). From charts Q3C–Q9C (pp. 44–50).
- 9 of 99 use current supervision; ~20% have no trip isolation; ~40% saw a fault caught only by the SPR; 48% (of 85) had accidental trips during maintenance (Q40, p. 63).

## Methods and limits
Voluntary questionnaire; authors note possible ambiguity in not-applicable responses. No asset weighting, national count or adversarial test. Survey collection date not established beyond 2014 publication. Several Appendix B charts did not extract cleanly (Q3E–Q5E, Q7E, Q2C, Q33–36, Q39, Q43–44, Q51–52, Q56); the full text keeps their labels as extracted, without assigning values.
