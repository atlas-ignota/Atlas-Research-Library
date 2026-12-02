---
type: "source"
kind: "webpage"
title: "Frequently Asked Questions: All you need to know about the CRA Single Reporting Platform"
author: ["European Union Agency for Cybersecurity (ENISA)"]
issued: "2026-10-15"
publisher: "European Union Agency for Cybersecurity (ENISA)"
link: "https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions"
accessed: "2026-10-18"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Cyber Resilience Act reporting implementation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
license: "ENISA website reproduction authorization with source acknowledgement; legal notice section 1.2"
status: "unreviewed"
standing: "noncanonical"
---

# CRA Single Reporting Platform: Frequently Asked Questions

## Provenance
ENISA's operational FAQ, explicitly updated 15 October 2026, linked from the SRP hub. Read the full 35-question text in the source's own helper conversion; the current snapshot supersedes earlier dated operational descriptions where they differ.

## Who is behind it
ENISA, operator of the system and author of its workflow guidance. Strong evidence of documented current behavior and limitations; statements about successful security/testing remain self-report. Legal interpretation is referred to the Commission.

## Facts
- Access requires a personal EU Login with MFA. One Primary AR and up to 20 Secondary ARs may be associated with a manufacturer (Q9): "up to 20 Secondary ARs". As of 15 October 2026; original operator specification, not a user test. ^f1
- CSIRT verification runs in parallel with reporting; an unverified association may submit up to 20 notifications before verification becomes mandatory (Q9): "does not prevent an AR from submitting notifications". As of 15 October; original specification. ^f2
- Drafts are local to the individual representative, while other associated representatives can continue submitted cases (Q9): "not visible to other ARs". As of 15 October; original specification, relevant to shift handoffs. ^f3
- There is no initial-release API; notifications use the platform interface. Voluntary Article 15 reports are not yet supported, and nonmanufacturers should contact their national CSIRT directly (Q15, Q27, Q30): "no Application Programming Interface (API)". As of 15 October; feature status, not a legal removal of voluntary reporting. ^f4
- If unavailable, users should submit after restoration; direct CSIRT contact may be used for urgent communication but must be followed by SRP submission (Q25): "must still be submitted through the SRP". As of 15 October; original outage guidance, not an observed outage. ^f5
- The current 72-hour reminder counter uses 48 hours after early-warning submission, rather than the awareness timestamp; the FAQ says this may flag a case early. No vulnerability-final-report counter exists, while severe-incident final reminders use one month after the 72-hour notification (Q26): "48hrs after submission". As of 15 October; documented implementation limit. Legal deadlines still govern. ^f6
- Public EUVD addition is conditional on manufacturer agreement and statutory conditions (Q35): "verify if and when". As of 15 October; ENISA's explanation of possible contact after a report, not a named actual notification or an EUVD-to-SRP count. ^f7

## Views
- ENISA advises registering and initiating verification when a notification is needed, to reduce CSIRT workload, while creating EU Login in advance (Q9). It says platform counters provide visibility but do not replace the manufacturer's statutory responsibility (Q26). ^v1

## Summary
This is the most useful operating snapshot found. It separates account access, authority to act for a manufacturer, case submission, CSIRT validation and onward dissemination. A pending verification need not stop an urgent filing, and multiple representatives can continue a submitted case. Drafts remain private to their creator, a constraint for backup coverage.

Several legal and technical capabilities differ. Voluntary reports are contemplated in the law but absent from the current SRP release. API submission is also absent. Manufacturers can automate their internal workflow, but the external filing step uses the interface. During an outage, urgent contact with the national CSIRT supplements rather than permanently replaces the subsequent SRP filing.

The reminder-counter caveat is concrete: the 72-hour alert currently derives from the early-warning submission, not directly from awareness, so an early warning sent early can produce a premature overdue label. The FAQ acknowledges this and describes a future change. No vulnerability final-report counter is implemented because the legal trigger is availability of mitigation.

The FAQ supplies no aggregate notification count or named manufacturer filing. Its new EUVD question describes post-submission contact without identifying any actual case. Public vulnerability-database entries cannot therefore be counted as CRA reports on this evidence.

## Key numbers
- Updated 15 October 2026; 1 Primary AR, up to 20 Secondary ARs, up to 20 submissions with an unverified association (Q9).
- Current reminder logic: 48 hours after early-warning submission, versus statutory 72 hours from awareness (Q26).
- No current AEV final-report counter; SI counter: one month after 72-hour notification (Q26).

## Methods and limits
Documentation review, not a logged-in workflow test. Q21 summarizes dissemination exceptions broadly; use Article 16(2) and the separate PEC guidance for the exact vulnerability-specific ENISA-access conditions. Q27 contains a malformed article reference in the extracted source; the note relies on its feature statement, not that typo.
