---
type: source
kind: report
title: "Countering Chinese State-Sponsored Actors Compromise of Networks Worldwide to Feed Global Espionage System"
author: ["National Security Agency","Cybersecurity and Infrastructure Security Agency","Federal Bureau of Investigation","Department of Defense Cyber Crime Center","International partner agencies"]
issued: 2025-08-27
publisher: "NSA, CISA, FBI, DC3 and international partners"
link: "https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-239a"
report-number: "AA25-239A; U/OO/198904-25; PP-25-3703"
accessed: 2026-10-14
license: "TLP:CLEAR; subject to standard copyright rules"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Verifying a threat is gone after eviction or eradication"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Countering Chinese State-Sponsored Actors Compromise of Networks Worldwide to Feed Global Espionage System

**Provenance.** Joint international advisory; read the executive summary, background/naming, initial access and eviction/hunting guidance in both CISA HTML and [official IC3 PDF](https://www.ic3.gov/CSA/2025/250827.pdf). The retrieved 38-page PDF is September 2025 v1.1: initial publication August 27; revisions September 3 (p. 30). These are versions of one work.

**Who is behind it.** Investigating/security agencies from the United States and numerous partner states. They synthesize government and industry investigations and identify PRC contractors linked to intelligence customers. Strong access to cases, but anonymized victims and withheld underlying evidence prevent independent reproduction of scope or attribution.

## Facts

- The activity "partially overlaps" commercial Salt Typhoon, OPERATOR PANDA, RedMike, UNC5807 and GhostEmperor reporting (pp. 1–2). As of September 3, 2025; original agency clustering. These are not asserted to be exact aliases of one identical victim population. ^f1
- Agencies describe global targeting of "telecommunications, government, transportation, lodging, and military infrastructure networks" (p. 1). Original synthesis; **global target categories**, not five confirmed U.S. sectors with published operator counts. ^f2
- The cluster has performed malicious operations "since at least 2021" (p. 5). Same publication date; original agency chronology. The advisory supplies no total U.S. operator census. ^f3
- Known-vulnerability exploitation is documented: "Exploitation of zero-day vulnerabilities has not been observed to date" (p. 6). Same date; original negative observation, not proof that none occurred outside investigators' visibility. ^f4
- Attackers protect access by monitoring defenders: "compromising mail servers or administrator devices/accounts" (p. 16). Original agency observations as of September 2025; describes monitoring for detection and mitigation. ^f5
- Long-term access includes several methods of entry; "Partial response actions may alert the actors" (p. 15). Original multi-investigation synthesis, not a measured recurrence rate or named post-eviction return case. ^f6

## Views

- Agencies recommend understanding the full scope followed by simultaneous removal where possible, because partial action can jeopardize eviction and responses on one network can cause concealment on another (pp. 15–16). Confidence not quantified; mechanism-based incident-response advice, not evidence all victims remain compromised. ^v1
- Defenders should scope compromise before mitigation, balancing damage minimization and full eviction (pp. 23–24). The authors explicitly frame this as a difficult operational tradeoff rather than certify any national completion endpoint. ^v2

## Summary

This later advisory widens the documented infrastructure scope and gives unusually clear reasons why eviction can fail. Its government-defined cluster overlaps several commercial names without adopting one of them. Therefore neither all global activity nor all victims described here should automatically be counted as Salt Typhoon in precisely the same sense as the 2024 U.S. telecom investigations.

The agencies describe exploitation of known edge-device vulnerabilities, persistent changes to routers, abuse of trusted provider/customer connections, lateral movement and communications collection. Operations date to at least 2021. The global target categories include telecom, government, transportation, lodging and military infrastructure. This list is not a sector-by-sector census of confirmed U.S. victims.

An intruder may retain several access mechanisms and monitor administrator systems or mail for signs of investigation. Premature partial remediation can alert it, allowing surviving paths to be concealed. Response at one network may affect intruders' behavior elsewhere. The advisory consequently recommends careful scoping, protected response communications and coordinated removal.

The public report establishes mechanisms and a continuing need for hunting as of its publication. It does not enumerate every compromised operator, estimate the fraction cleared, or report a longitudinal recurrence study. Its references to persistence and incomplete eviction should not be converted into proof of successful re-entry after a documented clean state at a particular operator.

## Key numbers

- Activity since at least 2021 (p. 5; f3).
- Five example global target categories (p. 1; f2), not a U.S. victim-sector total.
- v1.0 August 27, 2025; v1.1 September 3 (p. 30).
- No operator denominator, eviction fraction or repeat-compromise rate.

## Methods and limits

Combined government/industry investigations; cases and samples are not enumerated. Publicly known CVEs and observed TTPs are evidence of mechanisms, not a census. Read scope stated above; preservation of technical appendices does not imply their independent validation.
