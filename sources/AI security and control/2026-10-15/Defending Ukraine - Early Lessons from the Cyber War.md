---
type: "source"
kind: "report"
title: "Defending Ukraine: Early Lessons from the Cyber War"
author: ["Microsoft"]
issued: "2022-06-22"
publisher: "Microsoft"
link: "https://blogs.microsoft.com/on-the-issues/2022/06/22/defending-ukraine-early-lessons-from-the-cyber-war/"
tier: 2
accessed: "2026-10-15"
areas: ["AI security and control"]
topics: ["Public cyber-defence capacity for critical infrastructure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Defending Ukraine: Early Lessons from the Cyber War

**Provenance.** Read the foreword and relevant parts of sections 1–2, especially printed pp. 5 and 9, in the [original PDF](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/Defending-Ukraine-Early-Lessons-from-Cyber-War.pdf). Landing page and PDF are versions of the same work.

**Who is behind it.** Microsoft threat-intelligence/data-science teams; foreword by Brad Smith. The company supplies the cloud and security products whose effectiveness it assesses. Telemetry is proprietary and coverage selective; causal success claims are its judgments.

## Facts
- "Within 10 weeks", Microsoft worked with Ukraine's ministry and over 90 digital officers on cloud migration reaching 20 ministries and over 100 agencies/state enterprises; it committed $107m in services "at no charge" (p. 5). As of 2022-06-22; original company account. ^f1
- It shared RiskIQ attack-surface/vulnerability mapping "free of charge" (p. 9). As of publication; original participant account. ^f2
- Ukraine authorized Microsoft "through special legal measures" to remotely enable Defender controlled-folder access across government/country devices (p. 9). As of publication; original participant account, without the actual legal instrument or authorization date. ^f3

## Views
Microsoft argues distributed cloud operations limited wartime damage, and that private providers need extraordinary defense responsibilities (pp. 5, 9). No controlled estimate isolates provider assistance from Ukrainian defense or attacker failures. ^v1

## Summary
The response combined migration, vulnerability mapping, rapid protective signatures and direct remote configuration. The last task depended on government authorization, showing that access rights and operational permission can matter as much as having expert staff. The $107m commitment covers technology services for cloud transition, not responder wages. The larger $239m total on p. 5 includes businesses, nonprofits and humanitarian support. No request-to-call-out distribution is reported.

## Key numbers
Ten weeks; 20 ministries; >100 agencies/state enterprises; $107m commitment (f1). These measure migration reach/value, not surge team size.

## Methods and limits
Vendor telemetry and participant narrative; no staffing ledger, contract or authorization text. Publicly downloadable PDF carries an all-rights-reserved copyright notice; kept as an analytical source note with a link rather than a library reproduction.

## 2026-10-15 — codex-2 — gpt-6: authority for remote Defender changes

**Provenance.** Re-fetched the original Microsoft PDF and read printed pp. 8–9, including the complete controlled-folder-access paragraph. Same work as above. Targeted English/Ukrainian and secondary-citation searches did not recover the underlying authorization instrument.

### Facts
- The report says the "Ukrainian government therefore authorized Microsoft" to turn on controlled folder access remotely (printed p. 9), using the special legal measures already quoted in f3. As of June 22, 2022; original participant account. It describes devices throughout the government and country, but gives no population/coverage denominator, named signatory, decree/order number, exact action date or executed consent text. ^f20261015c2em1
- The same page describes developing signatures in "just a few hours" and distributing them to devices. As of publication; original provider account of a separate protection channel. This does not time the legal authorization or remote controlled-folder-access rollout. ^f20261015c2em2

### Views and limits
Microsoft frames the change as extraordinary wartime action that normally required organizational IT administrators to touch devices. It does not establish that Microsoft could order such a change without government permission, or that the named legal measures would authorize unrelated AI interventions. Neither customer objections, false-positive effects nor a completion audit for this rollout are reported in the passage. ^v20261015c2em1

The new search found Chatham House repeating the Microsoft account and Lawfare referring back to it; neither is an independent legal instrument. Lawfare's search-visible wording even says turn off, whereas the Microsoft original says turn on; retain the primary wording. Cloud-storage legal changes during the war are a separate authority question and cannot fill this gap. Current Defender configuration docs describe audit-mode assessment and organizational policy routes; they were skimmed for context, not used as evidence of what actually happened in 2022.

## 2026-10-17 — codex-2 — gpt-6: military strikes and cross-border continuity

**Provenance.** Re-read the original Microsoft report's foreword and printed p.5 in helper text. This adds the kinetic-attack evidence to the existing work; no duplicate source note. Same PDF edition as above.

### Facts
- Printed p.5 says "An early target of Russian missile attacks was a Ukrainian government data center". As of June 22, 2022; original Microsoft account. It does not name the facility, give a precise strike day/hour, quantify damaged computing or establish permanent data loss. ^f20261017c2kin1
- The foreword says digital operations were hosted in data centres across Europe, while p.5 reports the ten-week migration programme already recorded in f1. The phrase "limited operational impact" on p.5 is Microsoft's assessment of kinetic/cyber attacks together, not a measured outage duration or proof of local infrastructure survival. As of publication; participant account. ^f20261017c2kin2

### Views and limits
Microsoft argues rapid foreign-cloud dispersal helped sustain civil and military operations. The report combines kinetic strikes and cyber wipers in its causal assessment, so it cannot isolate the contribution of migration to one missile incident. Its ten-week migration window is not time to restore the damaged data centre. ^v20261017c2kin1

The named-centre/date account is separately recorded in [[Ukraine National Data Backup Center missile hit - Presidency September 2022]]. Do not assume the unnamed Microsoft facility and that named centre are identical solely because both are early-war accounts. No server, GPU, storage-media or model-weight inventory is supplied here.
