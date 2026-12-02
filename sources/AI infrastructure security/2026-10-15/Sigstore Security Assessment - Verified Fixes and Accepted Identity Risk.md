---
type: "source"
kind: "report"
title: "Security Assessment of Sigstore on behalf of Open Source Technology Improvement Fund"
author: ["Include Security"]
publisher: "Include Security"
link: "https://ostif.org/wp-content/uploads/2022/07/OSTIF-2022-Q1-Sigstore-Report-v3.pdf"
accessed: "2026-10-15"
license: "unknown"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
commissioned-by: "Open Source Technology Improvement Fund"
edition: "Public 22-page v3 file, linked in OSTIF's July 18, 2022 announcement; report issuance day not visible"
reviewed-url: "https://ostif.org/wp-content/uploads/2022/07/OSTIF-2022-Q1-Sigstore-Report-v3.pdf"
---

# Security Assessment of Sigstore on behalf of Open Source Technology Improvement Fund

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Full public 22-page v3 report read. July 18, 2022 dates OSTIF's [release announcement](https://ostif.org/our-audit-of-sigstore-is-complete-high-risk-vulnerability-found-and-fixed/), not a visible report date.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://ostif.org/wp-content/uploads/2022/07/OSTIF-2022-Q1-Sigstore-Report-v3.pdf>).

Full-text restriction: The publicly hosted report retains "Privileged and Confidential Report" in its page footers. No full text made.

## Who is behind it
Sigstore funded the OSTIF-coordinated review; Include Security sells assessment services.

## Facts
- March 7–24, 2022 testing used a "dedicated instance"; three findings comprised one high and two low risks (pp.3,5,8). As of 2026-10-15 reading; original source account. ^c2i1209-50-f1
- Cosign rejected a legitimately signed blob after an unexpected transparency-log entry, not accepted unsigned code. This high-risk finding was "retested and found to be remediated" (H1, pp.9–12). As of 2026-10-15 reading; original source account. ^c2i1209-50-f2
- Client-secret exposure was also retested fixed. A shared-machine identity-flow risk was "accepted"; it required co-resident access, an already-authenticated user and user interaction (L1–L2, pp.14–15,22). As of 2026-10-15 reading; original source account. ^c2i1209-50-f3

## Methods and limits
Grey-box source review, cryptographic analysis and dynamic testing in a dedicated GCP environment. Findings and retests are historical, not measurements of current exposure or production exploitation.

## Views
Assessors judged core cryptography appropriately implemented (pp.5–7). That supports implementation quality, not elimination of trust in identity providers or signing hosts. ^c2i1209-50-v1

## Summary

Include Security’s OSTIF-coordinated audit examined Sigstore cryptography and implementation in a dedicated environment. Its high-risk finding was denial of verification for legitimately signed material after a malicious transparency-log entry, rather than acceptance of unsigned code; retesting confirmed the repair. A command-line secret-exposure issue was also fixed. The team accepted a shared-machine identity-flow risk with explicit prerequisites, illustrating how repaired code paths and retained trust assumptions coexist.

## Key numbers

- March 7–24 2022; stated 29-day effort (p 3, likely person-days but source says day effort).
- 3 findings:1 high,2 low (p 3).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Testing Methodology p. 5; Scope p. 3 and H1 pp9–12. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

