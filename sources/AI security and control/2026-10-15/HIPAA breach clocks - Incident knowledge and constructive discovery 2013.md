---
type: source
kind: legislation
title: "Modifications to the HIPAA Privacy, Security, Enforcement, and Breach Notification Rules Under the Health Information Technology for Economic and Clinical Health Act and the Genetic Information Nondiscrimination Act; Other Modifications to the HIPAA Rules"
author: ["U.S. Department of Health and Human Services, Office for Civil Rights"]
issued: 2013-01-25
publisher: "Federal Register"
link: "https://www.govinfo.gov/content/pkg/FR-2013-01-25/html/2013-01073.htm"
report-number: "78 FR 5566–5702; 2013-01073; RIN 0945-AA03"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Cyber incident notification clocks and enforcement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# HIPAA breach clocks: incident knowledge and constructive discovery

**Provenance.** Parent and delegated reader read the official 2013 final-rule discussion at Federal Register pp.5647–5648 and 5656, through helper-fetched government text with page markers. This is a targeted reading of notification timing and agency relationships, not the entire 137-page omnibus rule.

**Who is behind it.** HHS regulator explaining the final HIPAA amendments and rejecting proposed changes to the discovery trigger. Original legal interpretation; no empirical delay rate.

## Facts

- HHS explicitly starts the notification period when the incident becomes known, "not when the investigation of the incident is complete" and not when a formal breach determination is made (p.5648, Timeliness). Original 2013 rule discussion; read 2026-10-15. **HIPAA is not a pure postclassification clock.** ^f1
- Management notification is not the necessary start. Knowledge or reasonable-diligence knowledge of an employee/officer/agent other than the perpetrator counts; HHS rejects waiting for management (pp.5647–5648: "only when management is notified"). Original 2013 explanation of constructive discovery. ^f2
- Individual notifications must occur without unreasonable delay and no later than 60 calendar days after discovery, subject to law-enforcement delay; waiting until day 60 may itself be unreasonable (p.5648: "The 60 days is an outer limit"). Original 2013 rule, not a universal 60-day safe harbour. ^f3
- Agent business-associate knowledge may be imputed to the covered entity; a nonagent business associate's knowledge is not automatically imputed, leaving notification to the covered entity as a separate link (p.5656: "depends on notification from the business associate"). Actual control determines agency; contractual labels alone do not. Original 2013 explanation. ^f4

## Views

- HHS reasons that the existing deadline permits a prompt investigation and notice, while longer investigation-dependent waits could impair individuals' mitigation (p.5648). It encourages clear business-associate agreement terms governing who reports to whom and when (p.5656). ^v1

## Summary

The important comparator is constructive knowledge of the underlying incident. A covered entity cannot reset the reporting start by completing a later investigation or briefing management late. Legal reportability still matters, but the timing rule is designed to prevent the classification process from consuming an uncounted period.

Agency structure remains important. An independent vendor may learn first and notify the covered entity later, so a healthcare public-notification lag measured from the vendor's discovery need not match the covered entity's legal interval. Contractual reporting terms can shorten that information chain. The analogous decision is whether an evaluator, downstream operator or hosting provider's receipt is imputed to the developer, and whether each has its own rapid alert duty.

## Key numbers

- 60-calendar-day maximum for individual notice, with an independent no-unreasonable-delay duty (p.5648; ^f3).

## Methods and limits

Describes the 2013 original interpretive instrument; it does not verify every subsequent amendment or decide an individual case. Individual, media, regulator and vendor-to-entity notifications are different routes. In particular, small-breach annual regulator reporting must not be treated as having the same deadline as individual notice. No empirical performance comparison in this source.
