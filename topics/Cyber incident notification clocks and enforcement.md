---
type: topic
title: "Cyber incident notification clocks and enforcement"
areas: ["AI security and control"]
updated: 2026-10-19
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Cyber incident notification clocks and enforcement

**Scope.** Cross-sector cyber-notification triggers, classification discretion, report timing, recipient-useful content and enforcement. DORA, proposed CIRCIA, GDPR and SEC cases are dated institutional precedents for AI reporting design. Neighbours: [[AI incident reporting regimes and precedents]], [[Corporate AI risk disclosure]], [[Incident-reporting completeness and surveillance denominators]] and [[Protected incident reporting and verified corrective action]].

**Read this first.** This topic organizes existing library source-note readings. Source notes retain their original reading scope, edition and verification limits; no experiments, legal outcomes or primary documents were independently rechecked in this organizer pass. Provider statements, proposed duties, measured tests and completed actions retain their stated status.

## Overview

- **CISA's October 19, 2026 status page still describes a final rule in development and says mandatory reporting waits for effectiveness.** May/September agenda targets and the statutory deadline are distinct [CISA status f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CISA%20CIRCIA%20status%20page%20-%20Final%20rule%20still%20in%20development%20October%202026.md) [agenda f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CIRCIA%20final-rule%20timetable%20-%20May%20and%20September%202026%20agenda%20targets.md). The earlier proposed trigger remains a proposal. [Cybersecurity and Infrastructure Security Agency f1, f2](../sources/AI%20security%20and%20control/2026-10-15/CIRCIA%20proposed%20reporting%20rule%20-%20Reasonable%20belief%20and%20prompt%20assessment.md)
- **DORA’s four-hour classification clock includes an express exception for incidents classified major after twenty-four hours of awareness. The awareness limit is not unconditional.** [European Commission f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DORA%20major%20incident%20reporting%20-%20Classification%20exception%20and%20staged%20clocks.md)
- **The ESAs’ 2025 incident corpus excludes cases without final reports at its cutoff; that exclusion and basic submission acceptance do not measure initial-notice lateness.** [European Banking Authority f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DORA%202025%20major%20ICT%20incident%20report%20-%20ESAs%202026.md)
- **CNIL’s Free explainer requires useful consequence and protective-action information, while combined penalties do not isolate the cost of notification failure.** [Commission Nationale de l’Informatique et des Libertés f1, f2](../sources/AI%20security%20and%20control/2026-10-15/Free%20and%20Free%20Mobile%20-%20CNIL%20inadequate%20breach%20notices%202026.md)

## Facts

### Measured reporting practice and denominator limits

- The 2025 Breach Barometer gives 2024 discovery-to-notification mean 127.7 days and median 87, without the timing-subset sample size; its separate breach-to-notification table uses a different clock. [Bluesight 2025 f1](../sources/AI%20security%20and%20control/2026-10-15/2025%20Breach%20Barometer%20-%20Healthcare%20discovery%20and%20notification%20gaps.md)

### Enforcement, supervision and protected records

- The Dutch privacy regulator reports closing Booking.com’s enhanced breach-reporting supervision in early 2024 after continuous reporting obligations during 2023. Its confidence statement provides neither a reporting-delay series nor a counterfactual estimate that the earlier sanction improved candor. [Autoriteit Persoonsgegevens f1](../sources/AI%20security%20and%20control/2026-10-15/Dutch%20AP%20annual%20report%202024%20-%20Booking.com%20supervision%20follow-up.md)
- The Irish DPC held that Twitter should have been aware of the breach by January 3, 2019, despite actual controller escalation on January 7 and notification January 8. Its case-specific constructive-awareness finding prevents next-day filing after delayed escalation from establishing compliance with the original reporting clock. [Twitter DPC decision f2](../sources/AI%20security%20and%20control/2026-10-15/Twitter%20GDPR%20notification%20decision%20-%20Constructive%20awareness%20and%20delay%20records.md)
- The FTC’s 2018 Uber order requires covered-incident reports within a reasonable time after discovery and no later than ten days after first notifying a US government entity. Coverage depends on an existing legal government-notification duty, so the order does not impose ten days from discovery for every incident. [Uber FTC order f2](../sources/AI%20security%20and%20control/2026-10-15/Uber%20FTC%20revised%20order%20-%20Incident%20reporting%20and%20contradictory%20records%202018.md)
- The California Uber judgment required reporting government-reportable data-security incidents to California at least quarterly for two years after its October 25, 2018 effective date. This is a defined, temporary settlement obligation; its existence does not demonstrate complete reporting, improved candor or a permanent quarterly regime. [Uber multistate judgment f2](../sources/AI%20security%20and%20control/2026-10-15/Uber%20multistate%20judgment%20-%20Disclosure%20ownership%20and%20148%20million%20payment%202018.md)
- The SEC’s 2024 Unisys order found that personnel failed to inform disclosure decision-makers of 2020 and 2021 activity until a year after discovery. Policies lacked effective escalation criteria; this enforcement finding identifies an internal process failure rather than measuring how much fines improve future incident reporting. [Unisys SEC order f2](../sources/AI%20security%20and%20control/2026-10-15/Unisys%20SEC%20order%20-%20Hypothetical%20risks%20and%20failed%20incident%20escalation%202024.md)

- OCIE reported that certain firms failed to notify system disruptions or outages in time. Its December 2018 SCI examination account establishes that late reporting was found, without disclosing the numbers of affected firms, late events, unreported events or total outages. [OCIE 2018 f3](../sources/AI%20security%20and%20control/2026-10-17/Regulation%20SCI%20staff%20findings%20-%202019%20Examination%20Priorities.md).

### Triggers, classification and legal clocks

- Ireland's Data Protection Commission reports that 13% of 5,818 notifications in the GDPR's first year failed the requirement for notification without undue delay, normally within 72 hours. Its analysis establishes observed lateness, without identifying how much arose from delayed significance judgments. [DPC first-year breaches f1](../sources/AI%20security%20and%20control/2026-10-15/GDPR%20first-year%20breach%20notification%20lateness%20-%20Irish%20DPC%202019.md)
- A reproducible lane calculation from ICO's workbook places 38.53% of 77,222 reference/year/quarter observations in reporting categories beyond 72 hours. These are recorded intervals rather than confirmed violations: ICO warns that imputed midnight discovery times, omitted transferred cases and initial-report records limit interpretation, while workbook coverage labels remain inconsistent. [ICO reporting-time analysis f1](../sources/AI%20security%20and%20control/2026-10-15/ICO%20data%20security%20incident%20trends%20-%20Reporting-time%20categories%202019-2025.md)
- The SEC’s 2023 final rule requires Item 1.05 filing within four business days after materiality determination, while requiring that determination without unreasonable delay after discovery. This creates distinct timestamps and an anti-delay duty, without specifying a numerical discovery-to-determination limit or proving later compliance. [SEC cybersecurity rule f1](../sources/AI%20security%20and%20control/2026-10-15/SEC%20cybersecurity%20disclosure%20rule%20-%20Materiality%20clocks%20and%20anti-delay%20duties.md)

- The 2014 SCI rule triggers immediate notice when responsible personnel have reasonable grounds to conclude an event occurred, followed by a separate written notice within 24 hours on a good-faith best-efforts basis. Its clock is a legal duty, rather than observed reporting performance. [SEC 2014 f6](../sources/AI%20security%20and%20control/2026-10-17/Regulation%20Systems%20Compliance%20and%20Integrity%20-%202014%20final%20rule.md).

- DSIT's November 2025 final-stage bill assessment estimates £12 million annual additional direct cost to already regulated businesses, mainly for reporting timelines, within a 2026–2035 appraisal. It excludes existing NIS costs and says avoided attacks cannot be estimated, so this is an ex ante estimate rather than measured sector spending or a positive net-benefit result. [DSIT 2025 f1–f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/UK%20Cyber%20Security%20and%20Resilience%20Bill%20impact%20assessment%20-%202025.md)

### CIRCIA rulemaking status and commencement

- CISA's agenda records retain the October 4, 2025 statutory deadline while moving the planned final-rule month from May to September 2026. Month-only targets are not actual publication, an effective date or reporting commencement [regulatory agenda f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CIRCIA%20final-rule%20timetable%20-%20May%20and%20September%202026%20agenda%20targets.md).
- CISA's FAQ says mandatory requirements await the final rule's effective date and the rule will expressly identify that date; the FAQ establishes no actual commencement date [CIRCIA FAQ f1–f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CISA%20CIRCIA%20FAQs%20-%20Effective%20date%20controls%20mandatory%20reporting.md).
- CISA's page checked October 19, 2026 says final-rule work continues and reporting is not yet required under CIRCIA. Its 72-hour reasonable-belief incident description and separate 24-hour ransom-payment trigger summarize statutory design rather than an operative final rule [CISA status f1–f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CISA%20CIRCIA%20status%20page%20-%20Final%20rule%20still%20in%20development%20October%202026.md).
- GAO's July 2026 account records CISA's February May-target forecast, appropriations-related town-hall cancellation/rescheduling and a later September target. These are agency plans relayed by GAO, not evidence of issuance or a report-receipt census [GAO f1–f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/GAO%20CIRCIA%20final-rule%20delays%20-%20July%202026%20harmonization%20review.md).

### Observed submissions and timeliness denominators

- HHS OCR's 2016–2017 audit report says 71% met the notification timeframe in its entity-level timing assessment, which requested occurrence, discovery and notice records for selected small breaches. The figure concerns audited entities, rather than 71% of all breach reports, and does not estimate audit-caused improvement. [HIPAA audit timing f2](../sources/AI%20security%20and%20control/2026-10-15/HIPAA%202016-2017%20audits%20-%20Breach%20notification%20timeliness%20and%20documentation.md)
- HHS's 2013 HIPAA rule discussion explicitly starts the notification period when an incident becomes known, rather than after investigation or formal breach determination. Knowledge or reasonable-diligence knowledge of relevant employees and agents can count, so the precedent should not be described as a pure postclassification reporting clock. [HIPAA discovery timing f1](../sources/AI%20security%20and%20control/2026-10-15/HIPAA%20breach%20clocks%20-%20Incident%20knowledge%20and%20constructive%20discovery%202013.md)
- ENISA’s first NIS2 overview counted 1,954 reported events in 2025, including 857 significant incidents, combining mandatory Article 23 and voluntary Article 30 reporting. The total measures aggregate reporting activity rather than 1,954 mandatory early warnings or evidence that staged reporting deadlines improved response. [NIS2 annual overview f1](../sources/AI%20security%20and%20control/2026-10-15/NIS2%20cybersecurity%20incident%20reporting%20-%202025%20annual%20overview.md)
- Debevoise’s first-year review of 26 Item 1.05 reporting companies reports mean detection-to-filing of 7.88 business days and median 4.5 days. Those observations start at detection, while the legal four-day clock starts at materiality determination; amendments also do not automatically establish late initial reporting. [SEC first-year filing review f1](../sources/AI%20security%20and%20control/2026-10-15/SEC%20cyber%20filings%20-%20Debevoise%20first-year%20review%202025.md)
- Debevoise’s two-year tracker counts 29 issuers using Item 1.05 and fifty using Item 8.01 after the SEC’s May 2024 clarification, with five using both sequentially. These are issuer counts rather than unique incidents or filing totals, so route differences alone do not establish unlawful withholding or reporting delay. [SEC two-year tracker f1](../sources/AI%20security%20and%20control/2026-10-15/SEC%20cyber%20filings%20-%20Debevoise%20two-year%20tracker%202026.md)
- Nieuwesteeg’s abstract reports 50% more observed notifications after US breach-notification laws were adopted and no detected effect from higher statutory sanctions during 2005–2012. Only the abstract was available; statutory penalty differences do not identify actual enforcement exposure, and observed notifications lack a total breach denominator. [Notification-law study f1](../sources/AI%20security%20and%20control/2026-10-15/To%20Notify%20or%20Not%20to%20Notify%20-%20Statutory%20sanctions%20and%20breach%20reports%202014.md)

### Mandatory reporting populations and submission lateness

- **Ali et al.** The paper reports "30 of 103" 2024 NIS reports concerned cybersecurity (§V). Ofcom’s total includes one mandatory and three voluntary digital-infrastructure reports; mandatory/cyber overlap is unspecified (§III-B). Original authors’ 2026 FOI synthesis, not unique attacks. [On The Effectiveness of the UK NIS Regulations as a Mandatory Cybersecurity Reporting Regime f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/On%20The%20Effectiveness%20of%20the%20UK%20NIS%20Regulations.md)

- **Scottish Government.** The 2024 health-only table records 20 notifications and "Yes=9 No=11" submitted within 72 hours (Response table). Original February 2025 response. [Network and information systems incidents: FOI release f1](../sources/AI%20infrastructure%20security/2026-10-16/Network%20and%20information%20systems%20incidents%20-%20FOI%20release.md)

### Escalation, classification and notice

- The SEC found ICE subsidiaries’ legal/compliance staff were informed four days after malicious code was confirmed; their de minimis classification and quarterly logging differ from technical discovery and containment. [In the Matter of Intercontinental Exchange Inc., Archipelago Trading Services, Inc., New York Stock Exchange LLC, NYSE American LLC, NYSE Arca, Inc., ICE Clear Credit LLC, ICE Clear Europe Ltd., NYSE Chicago, Inc., NYSE National, Inc., and Securities Industry Automation Corporation: Order Instituting Cease-and-Desist Proceedings Pursuant to Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order f2](../sources/AI%20security%20and%20control/2026-10-17/Intercontinental%20Exchange%20-%202024%20SEC%20intrusion%20notification%20settlement.md)

- The SEC's OCC order separates May 17, 2021 correction from a July 30 SCI filing through the quarterly de minimis channel, while finding the issue was not de minimis. This is reporting enforcement over a compliance failure rather than an outage-loss record. [SEC 2023 f4](../sources/AI%20security%20and%20control/2026-10-17/Options%20Clearing%20Corporation%20-%202023%20SEC%20reporting%20settlement.md).

## Views

### Penalty proportionality and collaboration incentives

- SEC commissioners Peirce and Uyeda considered the $10 million ICE penalty disproportionate for an ultimately de minimis incident and warned that large penalties for minor violations could harm collaboration. They accepted that reporting duties were violated; their dissent supplies no measured behavioral effect. [Peirce and Uyeda 2024 v1](../sources/AI%20security%20and%20control/2026-10-17/Peirce%20and%20Uyeda%20-%202024%20ICE%20penalty%20dissent.md).

## Contradictions

Different clocks, populations and assurance endpoints remain identified in the source-specific bullets. No pooled failure or effectiveness rate is inferred from them.

## Key numbers

- DORA: four hours after major classification; the ordinary twenty-four-hour awareness bound has a later-classification exception. [European Commission f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DORA%20major%20incident%20reporting%20-%20Classification%20exception%20and%20staged%20clocks.md)
- 3,383 major 2025 ICT incidents with final reports at the cutoff; roughly 15% of notified incidents lacked final reports and were excluded. [European Banking Authority f1, f2](../sources/AI%20security%20and%20control/2026-10-15/DORA%202025%20major%20ICT%20incident%20report%20-%20ESAs%202026.md)

## Open questions

No directly matching Q-note was found among the existing question notes in 20 knowledge/. The evidence gaps below remain leads for the agenda roles.

## Gaps

- Incident-level awareness, major-classification, materiality and notification timestamps with reasons for delay and an independently defined eligible population.
- Full identification methods for abstract-only timeliness estimates and comparisons separating legal deadlines from detection, severity and selection changes.
- Measured effects on corrective action, recurrence and harm; disclosure detail and imposed sanctions alone do not establish candor or effective defense.

## Sources

- [2016–2017 HIPAA Audits Industry Report](../sources/AI%20security%20and%20control/2026-10-15/HIPAA%202016-2017%20audits%20-%20Breach%20notification%20timeliness%20and%20documentation.md) · tier 1 · report · 2020
- [2025 Annual overview: NIS2 Cybersecurity Incident Reporting](../sources/AI%20security%20and%20control/2026-10-15/NIS2%20cybersecurity%20incident%20reporting%20-%202025%20annual%20overview.md) · tier 1 · report · 2026
- [2025 Report on major ICT-related incidents: Joint-ESA report under Article 22 of DORA](../sources/AI%20security%20and%20control/2026-10-15/DORA%202025%20major%20ICT%20incident%20report%20-%20ESAs%202026.md) · tier 1 · report · 2026
- [Commission Delegated Regulation (EU) 2025/301 of 23 October 2024 supplementing Regulation (EU) 2022/2554 with regard to regulatory technical standards specifying the content and time limits for the initial notification of, and intermediate and final report on, major ICT-related incidents, and the content of the voluntary notification for significant cyber threats](../sources/AI%20security%20and%20control/2026-10-15/DORA%20major%20incident%20reporting%20-%20Classification%20exception%20and%20staged%20clocks.md) · tier 1 · legislation · 2024
- [Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure](../sources/AI%20security%20and%20control/2026-10-15/SEC%20cybersecurity%20disclosure%20rule%20-%20Materiality%20clocks%20and%20anti-delay%20duties.md) · tier 1 · legislation · 2023
- [Data security incident trends — Data Security Incidents Trends Q1 2019 To Q4 2025](../sources/AI%20security%20and%20control/2026-10-15/ICO%20data%20security%20incident%20trends%20-%20Reporting-time%20categories%202019-2025.md) · tier 1 · dataset · undated
- [In the matter of Twitter International Company — Decision](../sources/AI%20security%20and%20control/2026-10-15/Twitter%20GDPR%20notification%20decision%20-%20Constructive%20awareness%20and%20delay%20records.md) · tier 1 · report · 2020
- [In the Matter of Uber Technologies, Inc. — Decision and Order (revised final order)](../sources/AI%20security%20and%20control/2026-10-15/Uber%20FTC%20revised%20order%20-%20Incident%20reporting%20and%20contradictory%20records%202018.md) · tier 1 · report · 2018
- [In the Matter of Unisys Corporation — Order Instituting Cease-and-Desist Proceedings, Pursuant to Section 8A of the Securities Act of 1933 and Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order](../sources/AI%20security%20and%20control/2026-10-15/Unisys%20SEC%20order%20-%20Hypothetical%20risks%20and%20failed%20incident%20escalation%202024.md) · tier 1 · report · 2024
- [Network and information systems incidents: FOI release](../sources/AI%20infrastructure%20security/2026-10-16/Network%20and%20information%20systems%20incidents%20-%20FOI%20release.md) · tier 1 · report · 2025
- [People v. Uber Technologies, Inc. — Final Judgment and Permanent Injunction](../sources/AI%20security%20and%20control/2026-10-15/Uber%20multistate%20judgment%20-%20Disclosure%20ownership%20and%20148%20million%20payment%202018.md) · tier 1 · report · 2018
- [Regulation Systems Compliance and Integrity](../sources/AI%20security%20and%20control/2026-10-17/Regulation%20Systems%20Compliance%20and%20Integrity%20-%202014%20final%20rule.md) · tier 1 · legislation · 2014
- [Cyber Incident Reporting for Critical Infrastructure Act of 2022 (CIRCIA)](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CISA%20CIRCIA%20status%20page%20-%20Final%20rule%20still%20in%20development%20October%202026.md) · tier 1 · webpage
- [2019 Examination Priorities](../sources/AI%20security%20and%20control/2026-10-17/Regulation%20SCI%20staff%20findings%20-%202019%20Examination%20Priorities.md) · tier 2 · report · 2018
- [2025 Breach Barometer](../sources/AI%20security%20and%20control/2026-10-15/2025%20Breach%20Barometer%20-%20Healthcare%20discovery%20and%20notification%20gaps.md) · tier 2 · report · 2025
- [Cyber Incident Reporting for Critical Infrastructure Act (CIRCIA) Reporting Requirements](../sources/AI%20security%20and%20control/2026-10-15/CIRCIA%20proposed%20reporting%20rule%20-%20Reasonable%20belief%20and%20prompt%20assessment.md) · tier 2 · legislation · 2024
- [Cybersecurity Incident Disclosure: Form 8-K Tracker (Two-Year Update)](../sources/AI%20security%20and%20control/2026-10-15/SEC%20cyber%20filings%20-%20Debevoise%20two-year%20tracker%202026.md) · tier 2 · post · 2026
- [Data breach: FREE MOBILE and FREE fined €42 million](../sources/AI%20security%20and%20control/2026-10-15/Free%20and%20Free%20Mobile%20-%20CNIL%20inadequate%20breach%20notices%202026.md) · tier 2 · webpage · 2026
- [In the Matter of Intercontinental Exchange Inc., Archipelago Trading Services, Inc., New York Stock Exchange LLC, NYSE American LLC, NYSE Arca, Inc., ICE Clear Credit LLC, ICE Clear Europe Ltd., NYSE Chicago, Inc., NYSE National, Inc., and Securities Industry Automation Corporation: Order Instituting Cease-and-Desist Proceedings Pursuant to Section 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing a Cease-and-Desist Order](../sources/AI%20security%20and%20control/2026-10-17/Intercontinental%20Exchange%20-%202024%20SEC%20intrusion%20notification%20settlement.md) · tier 2 · report · 2024
- [In the Matter of The Options Clearing Corporation: Order Instituting Administrative and Cease-and-Desist Proceedings Pursuant to Sections 19(h) and 21C of the Securities Exchange Act of 1934, Making Findings, and Imposing Remedial Sanctions and a Cease-and-Desist Order](../sources/AI%20security%20and%20control/2026-10-17/Options%20Clearing%20Corporation%20-%202023%20SEC%20reporting%20settlement.md) · tier 2 · report · 2023
- [Information Note: Data Breach Trends from the First Year of the GDPR](../sources/AI%20security%20and%20control/2026-10-15/GDPR%20first-year%20breach%20notification%20lateness%20-%20Irish%20DPC%202019.md) · tier 2 · report · 2019
- [Lessons Learned: One Year of Form 8-K Material Cybersecurity Incident Reporting](../sources/AI%20security%20and%20control/2026-10-15/SEC%20cyber%20filings%20-%20Debevoise%20first-year%20review%202025.md) · tier 2 · report · 2025
- [Modifications to the HIPAA Privacy, Security, Enforcement, and Breach Notification Rules Under the Health Information Technology for Economic and Clinical Health Act and the Genetic Information Nondiscrimination Act; Other Modifications to the HIPAA Rules](../sources/AI%20security%20and%20control/2026-10-15/HIPAA%20breach%20clocks%20-%20Incident%20knowledge%20and%20constructive%20discovery%202013.md) · tier 2 · legislation · 2013
- [Forget about Collaborating—Stop, Pay-Up, and Listen: Statement on Intercontinental Exchange et al.](../sources/AI%20security%20and%20control/2026-10-17/Peirce%20and%20Uyeda%20-%202024%20ICE%20penalty%20dissent.md) · tier 3 · post · 2024
- [Jaarverslag 2024 — Autoriteit Persoonsgegevens](../sources/AI%20security%20and%20control/2026-10-15/Dutch%20AP%20annual%20report%202024%20-%20Booking.com%20supervision%20follow-up.md) · tier 3 · report · 2025
- [On The Effectiveness of the UK NIS Regulations as a Mandatory Cybersecurity Reporting Regime](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-16/On%20The%20Effectiveness%20of%20the%20UK%20NIS%20Regulations.md) · tier 3 · paper · 2026
- [To Notify or Not to Notify? Do Organizations Comply with U.S. Data Breach Notification Laws? An Empirical Study](../sources/AI%20security%20and%20control/2026-10-15/To%20Notify%20or%20Not%20to%20Notify%20-%20Statutory%20sanctions%20and%20breach%20reports%202014.md) · tier 3 · paper · 2014
- [Cyber Security and Resilience (Network and Information Systems) Bill: Final stage impact assessment](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-18/UK%20Cyber%20Security%20and%20Resilience%20Bill%20impact%20assessment%20-%202025.md) · tier 2 · report · 2025
- [Cyber Incident Reporting for Critical Infrastructure Act (CIRCIA) Reporting Requirements](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CIRCIA%20final-rule%20timetable%20-%20May%20and%20September%202026%20agenda%20targets.md) · tier 3 · webpage
- [CIRCIA FAQs](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/CISA%20CIRCIA%20FAQs%20-%20Effective%20date%20controls%20mandatory%20reporting.md) · tier 3 · webpage
- [Cybersecurity Regulations: Multiple Sectors Are Subject to Potentially Duplicative Reporting Requirements](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-19/GAO%20CIRCIA%20final-rule%20delays%20-%20July%202026%20harmonization%20review.md) · tier 2 · report · 2026
