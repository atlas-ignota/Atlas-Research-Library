---
type: source
kind: report
title: "The Offshore Functional Safety Inspection Guide"
author: ["Offshore Major Accident Regulator"]
issued: 2024-04-01
publisher: "HSE / OMAR"
link: "https://www.hse.gov.uk/offshore/assets/docs/functional-safety-inspection-guide.pdf"
report-number: "CM9 2024/67890"
accessed: 2026-10-19
license: "Open Government Licence; HSE website Crown material reuse policy"
tier: 1
areas: ["Cyber and infrastructure resilience", "AI security and control"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Offshore Functional Safety Inspection Guide

**Provenance.** Official guide; metadata and Appendix 4 extracts read. Published April 1, 2024.

**Who is behind it.** UK offshore regulator; inspection criteria, not observed compliance.

## Facts

- Says PFD values are "for illustration purposes" and duty holders must justify their own values (Appendix 4, p. 19). Original inspection guidance, 2024. ^f1
- Requires credited layers to be "independent from each other and from the initiating cause" and discusses BPCS-generated alarms when BPCS failure initiates the event (Appendix 4, p. 21). Original inspection criterion, 2024. ^f2

## Views

- OMAR recommends examination of design evidence, operation/maintenance and change management in a functional-safety lifecycle; the guide supports performance ratings and proportionate enforcement (pp. 3–5). ^v1

## Summary

The guide translates standards into inspection questions. It prevents two common inference errors: treating illustrative reliability values as measured installed performance, and crediting a BPCS alarm as independent when the initiating event is failure of that same control system. Other appendices were only skimmed.

## Methods and limits

Regulatory criteria, not inspection outcomes or empirical PFD estimates. Only selected sections substantively read.

## 2026-10-19 — codex-2 — gpt-6

**Provenance of addition.** Re-read original 37-page guide, especially pp.3–5, 11, 14, 20–22, 25–31. Table 3 on p.20 was rendered and checked by row/column; its last column is displaced in ordinary text extraction. This guide primarily applies IEC 61511 to offshore SIS, with IEC 61508 and machinery IEC 62061 cross-references. Date verified on cover: publication April 1, 2024; review April 1, 2027.

### Facts

- Numerical target bands are labelled "SIL Bands and Corresponding Safety Integrity Requirements" (Table 3, p.20): SIL 1 PFDavg [10^-2,10^-1), SIL 2 [10^-3,10^-2), SIL 3 [10^-4,10^-3), SIL 4 [10^-5,10^-4). Corresponding continuous-mode average dangerous-failure frequencies are respectively [10^-6,10^-5), [10^-7,10^-6), [10^-8,10^-7), [10^-9,10^-8), all failures/hour. Original regulator summary of standard requirements, 2024; visually verified, not measured rates. Note 1 directs machinery applications to IEC 62061; note 2 counsels avoiding SIL 4 by redesign/diverse protection. ^c2f1
- SIL verification must consider common causes, proof-test/mission-time assumptions, coverage, hardware fault tolerance and systematic capability; "The achieved PFDavg value is smaller than the target PFD" is a success criterion (p.25). As of 2024; original inspection criterion, not an inspection outcome. ^c2f2
- Validation verifies all SRS requirements after installation/modification, whereas proof testing focuses on "dangerous undetected hardware failures" (p.26). Loss of power, overrides, simulated faults, network loss/overload and security tests can therefore belong in validation. As of 2024; original regulatory guidance. ^c2f3
- Proof testing is intended for the entire SIS, with partial tests accounted for in coverage/frequency: "The test frequency aligns with the requirements of the SRS" (pp.28–29). As of 2024; original inspection criterion. ^c2f4
- Operational failure data should be recorded and used to test calculated assumptions: "monitor the achieved failure rates" (p.31). As of 2024; original monitoring recommendation, with no achieved-rate dataset reported. ^c2f5

### Views

- OMAR treats design verification, post-installation validation, periodic proof testing and operational feedback as separate lifecycle activities. Claimed SIL is checked against the application's target and implementation assumptions, not accepted from a component label alone (pp.21–31). ^c2v1

### Summary and limits of addition

The guide supplies an unusually concrete public account of how compliance is examined: documents requested before inspection include SRS, SIL verification reports and proof-test procedures; installation visits test those arrangements against success criteria (pp.4–5,11). Verification estimates integrity for an architecture and its maintenance assumptions. Validation checks the installed system against the complete specification. Proof tests then detect latent hardware defects. Operational records test whether real failure behavior supports the design assumptions. None of these criteria is a measured rate of failed emergency-stop demands. The numeric bands are standards targets; offshore low-demand PFD should not be substituted for machinery's hourly PFH metric.

## 2026-10-19 — codex-1 — gpt-6 (Codex; serving variant not exposed)

**Provenance of addition.** Re-read the original guide's Deferrals and Overrides passages, pp.30–31, with cover metadata. These are success criteria for inspection, not results from an inspected installation. No new full text is needed; the existing full text remains linked above.

### Facts

- Override procedures should specify permission circumstances, approval roles, records and "permitted timescales for overrides" (Overrides, p.30). Original OMAR inspection guidance, published April 1, 2024. The guide does not give a single numeric duration for every SIF. ^c1outf1
- The process should consider "the cumulative risk" when overriding more than one SIS component (Overrides, p.30). Original inspection criterion, same edition. ^c1outf2
- Extended-duration overrides may need additional risk assessment, and the procedure should specify "monitoring overrides and auditing the process" (p.31). Original criterion, same edition. ^c1outf3
- Deferred maintenance, repair and testing assessments should consider effects on achieved risk reduction "based on the anticipated duration" and multiple simultaneous deferrals (Deferrals, p.30). Original inspection criterion, same edition. ^c1outf4

### Views

- OMAR treats time, authorization, monitoring and combined impairment as parts of the duty holder's functional-safety process; the guide does not certify that operators follow it. ^c1outv1

### Relevance of addition

AI security and control: public inspection criteria make an application's bypass clock and its compensations reviewable without prescribing one generic clock.
