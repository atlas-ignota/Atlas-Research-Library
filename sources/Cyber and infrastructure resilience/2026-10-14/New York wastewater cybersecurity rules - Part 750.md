---
type: source
kind: legislation
title: "Revised 6 NYCRR Part 750 Express Terms — Wastewater Cybersecurity Rules"
author: ["New York State Department of Environmental Conservation"]
issued: 2026-03-11
publisher: "New York State Department of Environmental Conservation"
link: "https://dec.ny.gov/sites/default/files/2026-03/6nycrr_part750_et_rev.pdf"
accessed: 2026-10-14
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Water utility cyber assistance and remediation outcomes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Revised 6 NYCRR Part 750 Express Terms — Wastewater Cybersecurity Rules

**Provenance.** Read the adopted-rule package's 29-page Part 750 redline, particularly definitions and §§750-2.7(h), 750-2.9(d)–(f); followed Cook's October testimony to the [DEC adoption page](https://dec.ny.gov/regulatory/regulations/proposed-emergency-recently-adopted-regulations/water-revisions/adopted-amendments-to-6-nycrr-parts-616-650-750). Checked implementation dates against DEC's [current FAQ](https://dec.ny.gov/environmental-protection/water/water-quality/wastewater-treatment-resources/wastewater-cybersecurity-resources). Full text reproduces Part 750, not the separate Part 616/650 amendments: New York wastewater cybersecurity rules - Part 750 - Full text.

**Who is behind it.** The state environmental regulator and SPDES permit authority. Primary adopted legal design; the FAQ is the implementing agency's interpretation, not independent assurance of deployment. No costs or compliance outcomes are measured in this text.

## Facts

- The adoption page dates the original proposal to June 2025 and the notice of adoption to March 11, 2026: "The Notice of Adoption was published" that date (adoption page, Rule Making Documents introduction). This predates the July attacks. As of 2026-10-14; original agency rulemaking record. ^f1
- A reportable incident is broader than a completed outage: one trigger is a "reasonable likelihood of harming" normal operations; others include actual adverse effects, compromised SPDES data, loss/damage, or delayed/prevented permit compliance (§750-1.2(a)(27), PDF pp. 1–2). As of 2026-10-14; original text. ^f2
- All SPDES permittees must orally notify the regional water engineer as soon as possible, "no later than 24 hours" after awareness, and provide a written report within 30 days (§750-2.7(h), PDF pp. 19–20). Reports cover IT/OT involvement, operational disruption, data/asset damage and mitigation. DEC's FAQ dates this duty to March 26, 2026. As of 2026-10-14; original legal text and agency implementation date. ^f3
- POTWs must keep written access/authentication procedures, least privilege, password management, remote-OT MFA, no preset/default credentials, and a risk-prioritized vulnerability-management process with inventory (§750-2.9(e)(1), PDF pp. 23–24). Exact phrase: "require multi-factor authentication for remote access" (p. 23). Procedures must be reviewed annually and updated within 90 days after an incident or assessment/audit. As of 2026-10-14; original text. ^f4
- OT must be physically/logically separated from IT and external networks or its necessary connections secured by appropriate referenced controls (§750-2.9(e)(1)(iii), PDF pp. 24–25). At design flow ≥10 MGD, monitoring/logging is required; disconnected OT or outward-only unidirectional devices qualify for exceptions (§750-2.9(e)(2), p. 25): "data to travel unidirectionally". As of 2026-10-14; original text. ^f5
- POTWs need emergency and cyber-incident response plans, annual compliance certifications signed at municipal executive level, and secure printed ERP copies on and off premises (§750-2.9(d)–(f), PDF pp. 21–28): "both on and off the POTW premises" (p. 21). DEC's FAQ sets March 11, 2027 for ERP/control compliance and March 28, 2027 for first certification. As of 2026-10-14; original text plus agency implementation dates. ^f6

## Views

- DEC's adopted approach permits different secure network architectures while requiring written operating processes, prioritization and accountable certification. That regulatory choice is distinct from a claim that every facility must purchase the same monitoring product. No quantified efficacy forecast is given. ^v1

## Summary

New York's wastewater rules were already adopted when the July 2026 campaign began. Reporting came first, in March 2026; the main control and response-plan compliance date is March 2027. The law therefore supplies a policy model and a future implementation test, rather than measured evidence that statewide protection was in place by October 2026.

Coverage differs materially across duties. The incident-reporting obligation reaches all SPDES permittees, including private and small permittees. The ERP and cybersecurity-control duties apply to publicly owned treatment works. Only the monitoring/logging provision adds the ≥10-million-gallon-per-day design-flow threshold. It would be wrong to describe that threshold as exempting small POTWs from the basic controls or all small permittees from reporting.

The controls address credentials, remote access, asset inventory and known vulnerabilities. A written network description must explain isolation or protection of necessary connections. Secure physical copies of response plans address loss of normal digital access during an incident. The larger-system logging exception recognizes genuinely disconnected or outward-only OT communications.

The reporting trigger includes threatened operational harm and permit-data compromise, not merely loss of drinking-water service. The 24-hour oral and 30-day written duties coexist with other discharge-reporting obligations. DEC's reporting page allows a shared form for DEC, DOH and DHSES, but that convenience does not merge the legal triggers or deadlines.

## Key numbers

- March 11, 2026 adoption; March 26, 2026 incident-reporting start (adoption page and FAQ; f1, f3).
- 24 hours after awareness for oral report; 30 days for written report (§750-2.7(h), PDF pp. 19–20; f3).
- ≥10 MGD design flow for monitoring/logging; exceptions apply (§750-2.9(e)(2), PDF p. 25; f5).
- 90 days for access-procedure updates after incident or assessment/audit (§750-2.9(e)(1)(i)(f), PDF p. 23; f4).
- March 11, 2027 controls/ERP deadline; March 28, 2027 first annual certification (DEC FAQ, General question 2; f6).

## Methods and limits

Read primary redline and current DEC implementation FAQ. PDF page numbers are physical indices because this redline has no useful continuous printed pagination. This full text covers only Part 750. The related Part 650 operator-training amendment and Part 616 confidentiality amendment are linked from the adoption page but not independently analyzed here. Adoption does not establish compliance, adequate remediation or successful independent fallback testing.
