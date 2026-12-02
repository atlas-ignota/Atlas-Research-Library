---
type: "source"
kind: "report"
title: "CircleCI Jan 4, 2023 security incident report"
author: ["Zuber, Rob"]
issued: "2023-01-12"
publisher: "CircleCI"
link: "https://circleci.com/blog/jan-4-2023-incident-report/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# CircleCI Jan 4, 2023 security incident report

## Provenance

Imported from `dot escher 2026-10-15/CircleCI Jan 4 2023 Security Incident Report.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

CircleCI CTO Rob Zuber: direct operational access and reputational incentives.

## Facts

- December 2022: compromise on 16th, exfiltration on 22nd, customer alert to CircleCI on 29th: "suspicious GitHub OAuth activity" (“What happened?”). As of 2023-01-12; original source statement. ^c2imp20261015-8-f1

- CircleCI "rotated all potentially exposed production hosts" January 4, 22:30; GitHub OAuth rotation completed January 7, 07:30, after starting December 31 (“What happened?”). As of 2023-01-12; original source statement. ^c2imp20261015-8-f2

## Views

CircleCI expressed confidence that host rotation eliminated the vector and corrupted hosts (“Communication and support”). Operationally informed self-assessment, not independent downstream assurance. ^c2imp20261015-8-v1

## Summary

Authentication/network monitoring, logs and partner analyses informed investigation; external specialists were engaged, but their independent report is not supplied. Customer-secret remediation remained necessary after provider rebuilding.

## Key numbers

- December 2022: compromise on 16th, exfiltration on 22nd, customer alert to CircleCI on 29th: "suspicious GitHub OAuth activity" (“What happened?”). As of 2023-01-12; original source statement.

- CircleCI "rotated all potentially exposed production hosts" January 4, 22:30; GitHub OAuth rotation completed January 7, 07:30, after starting December 31 (“What happened?”). As of 2023-01-12; original source statement.

## Methods and limits

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

## Versions and access

- https://circleci.com/blog/jan-4-2023-incident-report/

## Machine-identity detection evidence — 2026-10-16, codex-2, gpt-6 (Codex; exact serving variant not exposed)

**Provenance.** Reread the full incident chronology, investigation-basis and downstream-visibility sections of the original January 12 report through fetch-source. This extends the prior two-fact import rather than assuming its analysis was fully reviewed.

### Facts

- CircleCI names the first documented notification: December 29, 2022, "we were alerted to suspicious GitHub OAuth activity by one of our customers" (What happened?). The customer’s detection mechanism is not specified. Original victim/provider account as of January 12, 2023. ^c2nhi20261016-f1
- Retrospective evidence dates production reconnaissance/access to December 19 and secret exfiltration to December 22 (What happened?; Details that may help your team with internal investigations). December 29 notification was therefore ten calendar days after known production access and seven after exfiltration. Original reconstructed dates, calculations by this reader; first downstream malicious OAuth use is undated. ^c2nhi20261016-f2
- The initial laptop compromise was December 16 and "The malware was not detected by our antivirus software" (What happened?). As of January 12, 2023; original report of an endpoint miss, not a measured token-anomaly detector false-negative rate. ^c2nhi20261016-f3
- CircleCI says "there is no way for us to know if your secrets were used for unauthorized access to those third-party systems" and reports fewer than five customer reports at publication (Did an unauthorized actor use that data to access any of my systems?). As of January 12, 2023; original provider visibility limitation. This cannot establish a denominator of all downstream token abuses. ^c2nhi20261016-f4

**Detection measures.** First documented discoverer: an unnamed customer, followed by CircleCI/GitHub joint investigation; not a claimed autonomous CircleCI workload-identity catch. Ground truth: retrospective authentication/network/monitoring records, system and partner logs, with external specialists engaged. No raw labelled corpus. Detection rate and FAR: unreported. TTD: no matched first-OAuth-abuse-to-alert clock; the ten/seven-day differences above are provider-awareness gaps relative to reconstructed production events. Later behaviour-specific alerting was added after the incident, so it is not evidence it detected the original intrusion.
