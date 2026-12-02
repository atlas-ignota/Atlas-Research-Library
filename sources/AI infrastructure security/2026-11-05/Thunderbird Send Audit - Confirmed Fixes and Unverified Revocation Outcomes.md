---
type: source
kind: report
title: "Pentest Report: Thunderbird Send"
author:
  - 7ASecurity
issued: "2025"
publisher: 7ASecurity; Open Source Technology Improvement Fund
link: https://ostif.org/wp-content/uploads/2025/11/TBS-01-Thunderbird-Send-Audit-PublicRC1.2.pdf
report-number: TBS-01, PublicRC1.2 edition
accessed: 2026-11-05
license: CC BY-SA 4.0, with branding and third-party exclusions
tier: 2
areas:
  - AI infrastructure security
topics: ["Credential revocation and session survival"]
found-by: codex-1
written-by: gpt-6
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Pentest Report: Thunderbird Send

## Provenance

PublicRC1.2 PDF supplied by dot escher. Checked introduction, selected findings, retest notes and legal section. Original PDF has 71 pages; its contents-list page references diverge from the actual printed footers. The filename supplies the edition label, not an application release.

## Who is behind it

Five 7ASecurity auditors performed a whitebox assessment, with staging/source access, funded by MZLA Technologies and facilitated by OSTIF. The testing organization confirms some fixes independently of the developer, but works within a commissioned assessment scope and is not a continuous service monitor.

## Facts

- Missing JWT-expiration and refresh-token-validation findings TBS-01-006/009 have retest status "Resolved" and are "confirmed by 7ASecurity" (printed pp. 21–23; second finding starts p. 22). Assessor confirmation is documented, but no complete residual-token rejection matrix is published here. As of April–May 2025 audit; report ©2025. Original assessor report; planned shutdown and accepted-risk statements remain attributed to Thunderbird Send. ^f1
- Workload-separation finding TBS-01-012 is "Risk Accepted"; improvements remain planned (p.26). This is not verified isolation. As of April–May 2025 audit; report ©2025. Original assessor report; planned shutdown and accepted-risk statements remain attributed to Thunderbird Send. ^f2
- Cloud privilege-escalation finding TBS-01-021 says "Mitigation by Thunderbird Send is ongoing" (p.44). Expected decommissioning after migration by end-2025 is not evidence of completed retirement. As of April–May 2025 audit; report ©2025. Original assessor report; planned shutdown and accepted-risk statements remain attributed to Thunderbird Send. ^f3

## Views

- 7ASecurity recommends expiration controls and strict refresh-token rotation/revocation logic (pp. 22–23). Those recommendations explain the desired control; the resolved retest status does not by itself publish a complete test matrix for every previously issued token. ^v1

## Summary

The report records a commissioned penetration test and whitebox review of Thunderbird Send performed in April and May 2025. Five auditors spent 25 working days with source, documentation, test users and staging access. The selected findings expose several different assurance statuses that must remain separate. Missing JWT expiration and missing refresh-token validation are marked resolved by Thunderbird Send and confirmed by 7ASecurity. This is stronger evidence than an unsupported developer completion statement, but the public retest notes do not spell out a residual-token rejection matrix or a long observation window.

By contrast, lack of cloud-native workload separation is marked risk accepted, with improvements planned. Multiple cloud privilege-escalation paths are still under mitigation, with related infrastructure expected to be decommissioned after a domain migration planned for the end of 2025. A future retirement plan is not a report that retirement completed.

The note uses the original printed page footers: expiration starts on p. 21, refresh-token validation on p. 22, workload separation on p. 26 and ongoing privilege mitigation on p. 44. The contents list points to different pages for several of these. No linked issues, current deployment, fixed application release or post-revocation live token behavior was independently checked.

## Key numbers

- Five auditors, 25 working days, April–May 2025 (Introduction, p. 4).
- Selected actual finding starts: pp. 21, 22, 26 and 44; licence p. 71, not contents-list destinations.

## Methods and limits

Report-specific confirmed fixes do not establish all-token revocation, current fleet isolation or completed retirement. Precise retest dates and a fixed application release are not supplied in the inspected notes. No credential values, private resource identifiers or reproduction endpoints are copied into this note.
