---
type: "source"
kind: "legislation"
title: "Commission Delegated Regulation (EU) 2025/1190 of 13 February 2025 supplementing Regulation (EU) 2022/2554 of the European Parliament and of the Council with regard to regulatory technical standards specifying the criteria used for identifying financial entities required to perform threat-led penetration testing, the requirements and standards governing the use of internal testers, the requirements in relation to the scope, testing methodology and approach for each phase of the testing, results, closure and remediation stages and the type of supervisory and other relevant cooperation needed for the implementation of TLPT and for the facilitation of mutual recognition"
author: ["European Commission"]
issued: "2025-02-13"
publisher: "Official Journal of the European Union"
link: "https://eur-lex.europa.eu/eli/reg_del/2025/1190/oj/eng"
report-number: "Commission Delegated Regulation (EU) 2025/1190"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Mandatory adversary testing in financial supervision"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Commission Delegated Regulation (EU) 2025/1190 of 13 February 2025 supplementing Regulation (EU) 2022/2554 of the European Parliament and of the Council with regard to regulatory technical standards specifying the criteria used for identifying financial entities required to perform threat-led penetration testing, the requirements and standards governing the use of internal testers, the requirements in relation to the scope, testing methodology and approach for each phase of the testing, results, closure and remediation stages and the type of supervisory and other relevant cooperation needed for the implementation of TLPT and for the facilitation of mutual recognition

**Provenance.** Final 29-page OJ English text; read Articles 2, 7, 10–17 and Annexes III–VIII. Canonical HTML and bare PDF routes returned empty files; the official PDF URL with its search query ID succeeded. This is the final regulation, not the 2024 draft RTS.

**Who is behind it.** Binding European Commission rules developed from ESA/ECB work. Authoritative for legal requirements; not an implementation or efficacy study.

## Facts

- Publication is dated "18.6.2025" (OJ heading); entry is the "twentieth day" thereafter (Art.17), hence 8 July 2025 by calendar calculation. Distinct from DORA’s 17 January 2025 application. Original legal text. ^f1
- Art.2 requires the listed systemic banks/groups, CSDs, CCPs and qualifying payments, e-money, trading and insurance firms, subject to a risk-based exclusion; other entities are assessed qualitatively. As of final regulation; "does not justify" qualifies the default selection (Art.2(2)). ^f2
- Active red teaming lasts "at least 12 weeks" (Art.11(5)); at least three scenarios are selected (Art.10(3)), with no more than one forward-looking non-threat-led scenario (Art.10(4)). Same date; original requirements. ^f3
- Required reports distinguish "flags reached and not reached", assistance, attack paths and blue-team detections/logs (Annexes V–VII). Same date; reporting requirements, not published outcomes. ^f4
- Remediation plans require "root cause analysis", owners, priority, expected completion and nonimplementation risk (Art.13). Same date; prescribed accountability, not proof of fixes. ^f5

## Views

- The Commission treats TIBER-EU as supporting guidance insofar as consistent with law (recital 1). The legal requirements govern recognition. ^v1

## Summary

The RTS connects regulator selection and scope approval to threat intelligence, testing, red/blue reports, replay, purple teaming and remediation. Authorities also check providers. Assistance and exceptional continuation after detection mean raw target counts need their execution conditions.

## Key numbers

- Art.2(2)(b–c): payment/e-money transaction threshold exceeds €150 billion in each preceding two calendar years; e-money alternative exceeds €40 billion outstanding. Trading criteria include national leadership or >5% EU turnover in defined instrument classes.
- Insurance selection has a two-stage filter: all initial criteria (>€1.5bn GWP, >€10bn provisions and specified life/mixed-insurer asset condition), then an additional >€3bn GWP, >€30bn provisions or >10% national-asset threshold (Art.2(2)(g)). Read the complete provision before applying it; this is not three independent initial alternatives.
- Art.7: external red team includes a manager with five years’ experience plus two testers with two years each; threat-intelligence team has a five-year manager plus a two-year member. References: five red-team, three intelligence assignments.
- Art.12: red report within four weeks of active-test end; blue report and replay within ten weeks. Summary and remediation plans are due eight weeks after the authority’s report-completeness notification, not eight weeks after the attack ends.

## Methods and limits

- Thresholds are prose provisions, not inferred from a flattened table. Legal exemptions, group treatment and Article 26 exclusions matter. No EU-wide success, detection or completed-remediation count is contained here.
- See [[DORA - Provider exit substitutability and supervisory withdrawal]] for the parent law’s new TLPT reading.
