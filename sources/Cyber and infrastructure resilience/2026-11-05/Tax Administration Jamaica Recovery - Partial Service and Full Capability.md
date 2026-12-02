---
type: source
kind: report
title: Information Systems Review Report of the Tax Administration Jamaica (TAJ) on its IT Governance and Business Continuity Management
author:
  - Auditor General’s Department of Jamaica
issued: 2017-12
publisher: Auditor General’s Department of Jamaica
link: https://auditorgeneral.gov.jm/wp-content/uploads/2018/01/IT-Audit-Report-of-TAJ-IT-Governance-and-Business-Continuity-Planning.pdf
accessed: 2026-11-05
tier: 2
areas:
  - Cyber and infrastructure resilience
topics: ["Application recovery, backup access and failure recurrence"]
found-by: codex-1
written-by: gpt-6
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Information Systems Review Report of the Tax Administration Jamaica (TAJ) on its IT Governance and Business Continuity Management

## Provenance

Official December 2017 audit supplied by dot escher. Read overview/scope and continuity/backup sections, especially printed pp. 23–24; the incident timeline image was not independently transcribed.

## Who is behind it

Jamaica's Auditor General reports to Parliament. The audit combines documents, observation and interviews; the February incident factors are attributed to TAJ's own review, rather than independently isolated by an auditor-run recovery experiment.

## Facts

- February 2017 RAiS disruption required developer/partner assistance. Some services returned within 24 hours, but approximately 114 hours elapsed before production reached "full capability" (§3.5, p.23). Partial availability is not complete recovery. As of February 2017 incident; December 2017 audit. Original public audit; incident factors and Figure 6 are attributed to TAJ. ^f1
- Contributing factors came from "TAJ’s review of the incident": poor setup documentation, absent escalation thresholds, automatic notifications and disaster-recovery switching checklist (§3.5, p.23). Operator-attributed factors, not isolated causes. As of February 2017 incident; December 2017 audit. Original public audit; incident factors and Figure 6 are attributed to TAJ. ^f2
- Auditors found no approved continuity plan; a draft had no finalization deadline (§3.4, p.23). Quote: "no deadline has been established". As of February 2017 incident; December 2017 audit. Original public audit; incident factors and Figure 6 are attributed to TAJ. ^f3
- A backup schedule existed, but no mechanism ensured periodic testing for "integrity and completeness" (§3.7, p.24). This does not establish corrupted backups, actual irrecoverable loss, or which backup restored service. As of February 2017 incident; December 2017 audit. Original public audit; incident factors and Figure 6 are attributed to TAJ. ^f4

## Views

- The Auditor General warns that failing to test backup systems can cause complications, delays or irrecoverable loss during disruption (§3.7, p. 24). This is a risk assessment, not a finding that these particular backup files were corrupt. ^v1

## Summary

The audit examines IT governance and continuity at Tax Administration Jamaica and documents a February 2017 failure of the Revenue Administration information System. TAJ required help from the developer and other partners. Some services returned in 24 hours, but restoring the production environment to full capability took approximately 114 hours. The record therefore contains distinct partial-service and fuller-capability endpoints, without establishing a present recovery-time objective or a continuing loss of every service for all 114 hours.

The listed contributing factors come from TAJ's review: poor setup documentation, no thresholds for involving third-party expertise, missing automatic notifications and no disaster-recovery switching checklist. The auditors also found an unapproved draft continuity plan with no finalization deadline. Their backup finding concerns missing comprehensive policy and periodic integrity/completeness testing, despite an existing RAiS backup schedule.

These observations connect process readiness to an actual delayed restoration, but they do not show that a particular untested backup was corrupt or identify which backup restored the system. Nor do the inspected passages demonstrate a completed corrective retest or sustained post-restoration performance. The source is strongest as an official record distinguishing scheduled preparations, partial service return and fuller operational capability.

## Key numbers

- Some services restored in 24 h; full production capability at approximately 114 h (§3.5, p. 23).
- Audit period: April 2013–March 2017 (scope, pp. 14–15).

## Methods and limits

One documented incident is not an outage-frequency estimate. Incident factors are operator-attributed; audit methods do not establish isolated causal effects. No completed corrective test, backup-corruption measurement or post-recovery observation window was found in the inspected sections.
