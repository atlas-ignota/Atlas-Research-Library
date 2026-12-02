---
type: "source"
kind: "report"
title: "Follow-Up on Denial of Service Incident"
author: ["Tarduogno, Matthew T."]
publisher: "U.S. Department of Energy, Office of Cybersecurity, Energy Security, and Emergency Response"
link: "https://nsarchive.gwu.edu/document/19697-us-department-energy-email-matthew"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Electric-grid cyber incident reporting and observed impacts"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
issued: "2019-03-08"
status: unreviewed
standing: noncanonical
---

# Follow-Up on Denial of Service Incident

**Provenance.** One-page DOE email released by FOIA in the National Security Archive's sPower bundle. Delegated reader visually inspected the scanned original; text extraction was empty. It bears "OFFICIAL USE ONLY" at top and bottom, so no full text is made. Personal contact fields were not transcribed.

**Who is behind it.** DOE official's near-contemporaneous account of a call with company operations and E-ISAC representatives; vendor conclusions are repeated rather than independently demonstrated by the email.

## Facts
- Email subject/date identify a March 8, 2019 follow-up on sPower's firewall denial of service; it names Cisco as vendor (p.1). It records known-vulnerability diagnosis and corrective firmware testing/deployment. Original DOE record of company/vendor information, not released forensic logs. ^f1
- The email describes intermittent observation "over a 12 hour period" while saying the incident "did not have any impacts on operations" (p.1). That wording coexists with described firewall/communications failure. NERC's separate account says ten hours; the final OE-417 interval is 9h45. Preserve the scope/duration differences rather than turning them into outage time. ^f2

## Views
- The call account says logs showed no evidence beyond denial of service (p.1). This is a bounded company/vendor conclusion as conveyed to DOE, not independent proof that every asset was unaffected. ^v1

## Summary
This email corroborates the company and firewall-vendor identification behind the otherwise anonymized NERC lesson. It also records immediate incident response and the use of vendor log analysis and a firmware update. Its principal value is a near-contemporaneous attribution chain linking the public accounts.

Its phrasing requires caution. The email reports twelve hours of intermittent observation and no impact on operations, while the company form explicitly chooses the cyber-interruption criterion and describes communication outages. The NERC lesson independently describes a ten-hour reboot sequence and no generation impact. Those differences should remain visible. None of the three is evidence of a prolonged customer blackout.

## Key numbers
- Twelve-hour intermittent observation period, p.1; not continuous loss of communications or load.

## Methods and limits
Scanned one-page government email, visually read; no raw logs and no independently verified attacker identity. Public FOIA release retains an OFFICIAL USE ONLY marking, precluding a library full-text copy under the worker instructions.
