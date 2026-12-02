---
type: "source"
kind: "paper"
title: "Let Me Out! Evaluating the Effectiveness of Quarantining Compromised Users in Walled Gardens"
author: ["Çetin, Orçun","Altena, Lisette","Gañán, Carlos","van Eeten, Michel"]
issued: 2018-08
publisher: "USENIX Association"
link: "https://www.usenix.org/system/files/conference/soups2018/soups2018-cetin.pdf"
accessed: 2026-10-16
license: "Author-held copyright; personal/classroom copying permitted"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Malware cleanup tests and recurrence evidence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Let Me Out! Evaluating the Effectiveness of Quarantining Compromised Users in Walled Gardens

## Provenance
Original paper imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://www.usenix.org/system/files/conference/soups2018/soups2018-cetin.pdf.

## Who is behind it
Delft researchers; NWO-funded, ISP-partnered observational study.

## Facts

- 1, 736 events associated with 1, 208 unique subscribers; Abstract/Introduction specify April–October2017. Exact wording: "quarantine events" (§ 4 Data Collection, printed p. 254). As of April–October 2017 events; Original source’s study, design or operational account; not independently replicated. ^f1
- Authors choose30 days unseen before considering clean and explicitly say persistence-versus-clean/reinfected boundary has no clear basis. Exact wording: "no clear basis" (§ 5 Walled Garden Effectiveness, printed p. 255). As of April–October 2017 events; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Authors recommend broader quarantine adoption (§ 9); observational evidence cannot establish its causal effect. No numerical confidence in these recommendations was established by this import. ^v1

## Summary
The study examines an ISP's walled-garden quarantine events and subsequent infection-feed observations. It provides a concrete event and customer denominator, then defines cleanup and later infection episodes using an interval without sightings. The authors explicitly acknowledge that separating persistence from cleanup followed by reinfection has no clear natural boundary. This makes the chosen observation rule central to interpreting outcomes. The same feed family both triggers intervention and helps classify what follows, with no independent on-device closure audit. The observational design and absence of a control group prevent a clean causal effect estimate. This is evidence about an operational remediation process and its measurement limits, rather than a verified whole-device eradication rate.

## Key numbers

- 1,736 quarantine events involving1,208 customers, April–October2017 (§ 4, p.254). A30-day no-sighting rule defines cleanup (§ 5, p.255); it is not an independently validated eradication threshold.

## Methods and limits
Same Shadowserver feeds trigger interventions and classify outcomes. No control group, per-customer follow-up distribution, comprehensive closure audit, or attacker attribution. Dormancy/offline devices can mimic cleanup (§ 8). Import limitation: unverified table/figure-derived adjuncts from the draft are omitted; the two retained Facts are supported by original prose.
