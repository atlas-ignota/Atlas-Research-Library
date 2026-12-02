---
type: source
kind: legislation
title: "Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure"
author: ["U.S. Securities and Exchange Commission"]
issued: 2023-07-26
publisher: "U.S. Securities and Exchange Commission"
link: "https://www.sec.gov/files/rules/final/2023/33-11216.pdf"
report-number: "33-11216; 34-97989; S7-09-22"
accessed: 2026-10-15
tier: 1
areas: ["AI security and control"]
topics: ["Cyber incident notification clocks and enforcement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# SEC cybersecurity disclosure rule: materiality clocks and anti-delay duties

**Provenance.** Official final rule, conformed to the Federal Register version; fetched with the library helper. Read the incident-disclosure discussion, especially printed pp.31–39 and Item 1.05/instructions in Appendix C. Found through searches for measured SEC reporting delays. [Federal Register edition](https://www.federalregister.gov/documents/2023/08/04/2023-16194/cybersecurity-risk-management-strategy-governance-and-incident-disclosure) is the same work. SEC cybersecurity disclosure rule - Materiality clocks and anti-delay duties - Full text preserves the official PDF conversion.

**Who is behind it.** Federal securities regulator setting investor-disclosure duties. Its prediction that this improves timeliness is a policy judgment, not a measured postimplementation effect. Public securities disclosure has different recipients and costs from confidential reporting to an incident-response authority.

## Facts

- Item 1.05 reporting is due within four business days after the registrant determines materiality; the determination must occur "without unreasonable delay after discovery of the incident" (Appendix C, Instruction 1; discussion pp.31–38). Original 2023 legal rule; read 2026-10-15. Discovery and determination are distinct timestamps. ^f1
- SEC says an ongoing investigation or incomplete knowledge of the full extent should not defer a decision when enough is already known; deliberately postponing a board-committee meeting or extending internal severity-assessment deadlines to delay disclosure "would constitute unreasonable delay" (p.38). Original 2023 interpretation, not an enforcement frequency. ^f2
- Unknown required information must be identified as unavailable in the initial filing and supplied in an amendment within "four business days" after determination without unreasonable delay or availability (Appendix C, Instruction 2; p.31 n.125). Original 2023 rule; not a fixed weekly update schedule. ^f3
- Attorney-General determinations can authorize national-security/public-safety disclosure delays: "up to 30 days", another 30, and in extraordinary national-security circumstances another 60 (Item 1.05 (c)). Original rule; a long discovery-to-filing interval therefore does not establish a breach. ^f4

## Views

- SEC expects firms usually to need time between discovery and a supported materiality decision and believes four business days after that decision balances investor information against premature conclusions (pp.31–38). It offers no numerical upper limit for discovery-to-determination and no evidence here of later compliance. ^v1

## Summary

The regime has two timing obligations: a qualitative duty to decide without unreasonable delay and a numerical filing deadline after the decision. The qualitative duty has substantive examples: missing details are not automatically a reason to wait, and ordinary governance procedures cannot deliberately be slowed to postpone the clock. It does not require an independent classifier or an automatic external alert on receipt of every plausible incident.

Initial disclosure can be incomplete, and later information creates amendment obligations. This avoids making a finished investigation a prerequisite for reporting. It still leaves the investigator's information-development and materiality decisions central to when the initial obligation arises. An analyst cannot classify a filing as late by comparing discovery with four business days alone.

A useful audit would reconstruct when enough information existed, who received it, which decision maker was responsible, and whether contemporaneous procedures changed. A stamped final materiality decision by itself cannot test delay before that stamp. These are research implications, not extra requirements quoted from this rule.

## Key numbers

- Four business days after materiality determination: Item 1.05 and Appendix C instructions (^f1).
- Four business days for newly available required information: Instruction 2 (^f3).
- Authorized delay increments: 30/30/60 calendar days, subject to separate conditions (^f4).

## Methods and limits

Legal design and regulator reasoning, not an evaluation. No late-filing share, causal comparison, mandatory numerical classification deadline, or measured discovery-to-decision distribution. Applies to material public-company cybersecurity incidents, not all AI safety incidents. This note describes the adopted 2023 instrument; it does not independently certify every later amendment or an individual issuer's liability.
