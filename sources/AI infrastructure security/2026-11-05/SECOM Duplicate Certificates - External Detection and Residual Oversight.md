---
type: "source"
kind: "report"
title: "SECOM: Multiple Final Certificates with the Same Issuer and Serial Number Issued by Cybertrust Japan"
author:
  - "SECOM Trust Systems"
  - "Ono, Fumiaki"
issued: "2026"
publisher: "Mozilla Bugzilla"
link: "https://bugzilla.mozilla.org/show_bug.cgi?id=2084449"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Certificate transparency, CA failures and trust enforcement"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://bugzilla.mozilla.org/show_bug.cgi?id=2084449"
---

# SECOM: Multiple Final Certificates with the Same Issuer and Serial Number Issued by Cybertrust Japan

## Provenance
Original public CA-owner incident report, bug 2084449, especially comment 4 Full Incident Report and its action-item table. Retrieved through the prescribed helper; exact posting timestamp not exposed in the extracted page. Imported from the dot escher 2026-11-05 draft; primary-source check completed 5 November 2026.

## Who is behind it
Root-CA owner SECOM, through ONO Fumiaki, reports an incident at externally operated subordinate CA Cybertrust Japan. The owner has direct operational knowledge and a compliance interest; reported corpus checks and CRLs were not independently reproduced.

## Facts
- The owner reports 16 affected final certificates (eight pairs): twelve had expired and four remained valid before revocation. Exact excerpt: "16 Certificates, consisting of eight pairs that share the same Issuer and Serial Number." (Full Incident Report / Summary). As of 2026-11-05. Original operator self-report. ^f1
- External detection occurred on 19 October 2026 at 21:19 UTC. Exact excerpt: "2026-10-19T21:19Z — Cybertrust Japan received a Certificate Problem Report from a third party by email" (Full Incident Report / Timeline / CA Owner became aware). As of 2026-10-19. Original operator self-report. ^f2
- Issuance cessation preceded incident disclosure, on 14 September 2026 at 09:31 UTC. Exact excerpt: "2026-09-14T09:31Z — Cybertrust Japan ended Subscriber Certificate issuance" (Timeline / Issuance ended before the incident was reported). As of 2026-09-14. Original operator self-report. ^f3
- The owner reports revocation completed on 23 October 2026 at 09:13:34 UTC. Exact excerpt: "All affected Certificates that were within their Validity Period had then been revoked." (Timeline / Revocation completed, entry 2026-10-23T09:13:34Z). As of 2026-10-23. Original operator self-report. ^f4
- CRL publication occurred later on 23 October 2026 at 14:55:01 UTC. Exact excerpt: "2026-10-23T14:55:01Z — Cybertrust Japan published a CRL containing all four revoked final certificates." (Timeline / Revocation completed). As of 2026-10-23. Original operator self-report. ^f5
- Earlier issue-specific oversight did not detect duplicate issuer/serial pairs. Exact excerpt: "The incident was not detected through existing Linting, CRL and OCSP monitoring, system-change review, or other oversight measures." (Root Cause Analysis / Contributing Factor 4). As of 2026-11-05. Original operator self-report. ^f6
- The residual-risk inventory action remains ongoing with a 6 November 2026 deadline, and the broader outstanding certificate population expires by 31 March 2027. Exact excerpt: "Document the managed population, status, and residual risk through 2027-03-31"; "Ongoing" (Action Items / item 6, target date 2026-11-06). As of 2026-11-05. Original operator self-report. ^f7

## Views
- SECOM says third-party discovery cannot be a dependable future control and recommends enforcing the invariant of one final certificate per serial number rather than fixing only a previously encountered path (Lessons Learned). It ends new Cybertrust Japan-operated subordinate-CA arrangements, while continuing oversight until outstanding certificates expire. ^v1

## Summary
The report traces duplicate issuance to a legacy multistage queue and SCT-processing failure. A work item was not removed after signing, enabling a later batch to sign another final certificate with the same issuer and serial number. Earlier linting, availability monitoring and change review did not compare the final-certificate population for this invariant. External discovery led to scope checks and reported revocation; the separate CRL-publication clock is preserved. Retirement of the issuer and rejection of new externally operated subordinate CAs are structural responses, not evidence of a repaired legacy issuer. The final-expiry date concerns the broader outstanding corpus, rather than only these sixteen certificates.

## Key numbers
- 16 affected certificates, 8 pairs; 12 expired, 4 revoked (Full Incident Report / Summary).
- Revocation 23 October 2026 09:13:34 UTC; CRL publication 14:55:01 UTC (Timeline).
- Residual inventory due 6 November 2026; broader certificate corpus expires by 31 March 2027 (Action Items; Timeline).

## Methods and limits
Operator incident chronology and root-cause analysis; underlying CSV, issued certificates, raw logs and CRLs were not independently inspected. Completed revocation, issuer retirement and ongoing residual oversight are distinct evidence states.
