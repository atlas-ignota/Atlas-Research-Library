---
type: "source"
kind: "post"
title: "Mitigated API authentication bypass for python.org download metadata"
author: ["Larson, Seth"]
issued: "2026-06-23"
publisher: "Python Software Foundation / Python Insider"
link: "https://blog.python.org/2026/06/mitigated-api-bypass-for-download-metadata-python-dot-org/"
accessed: "2026-10-15"
license: "CC BY-NC-SA 3.0"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
edition: "Public incident report dated June 23, 2026"
reviewed-url: "https://blog.python.org/2026/06/mitigated-api-bypass-for-download-metadata-python-dot-org/"
---

# Mitigated API authentication bypass for python.org download metadata

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete report read; underlying patches/logs and reporter's records uninspected.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://blog.python.org/2026/06/mitigated-api-bypass-for-download-metadata-python-dot-org/>).

## Who is behind it
PSF remediation participant; institutional reassurance incentives. External retesting is operator-reported, not independently reproduced here.

## Facts
- The flaw could alter offered download and "verification material URLs", not existing release bytes in-place (Summary). As of 2026-10-15 reading; original source account. ^c2i1209-41-f1
- PSRT reports DEVCORE confirmed the deployed patch February 24, "Less than 48 hours" after the February 23 report (Details; Timeline). As of 2026-10-15 reading; original source account. ^c2i1209-41-f2
- The February 25 audit found no exploitation evidence and checked hosted artifacts using Sigstore/PGP; PGP covered signatures whose keys remained "readily accessible" (Details; Timeline). As of 2026-10-15 reading; original source account. ^c2i1209-41-f3
- Request-log retention increased from "3 days to 30 days" (Remediations). As of 2026-10-15 reading; original source account. ^c2i1209-41-f4

## Methods and limits
Operator examined logs/backups and signatures; no artifact-count denominator. PGP checks covered available keys for Python 2.5–3.13; later releases used Sigstore. June 23 was disclosure, not patch date.

## Views
Larson judges exploitation unlikely. ^c2i1209-41-v1

## Summary

PSF reports an API authorization flaw that could replace Python download and verification-material links while leaving hosted release bytes unchanged. DEVCORE retested the fix within forty-eight hours. PSF checked logs, backups and artifact signatures and found no exploitation, but acknowledges the long-lived flaw exceeds retained evidence. This separates metadata authority, artifact integrity and historical delivery assurance. Longer retention and URL validation improve future investigation and defense.

## Key numbers

- Report Feb 23; patched and reporter-confirmed Feb 24; artifact/log audit Feb 25 2026 (Timeline).
- Request retention 3→30 days (Remediations).
- PGP checks for accessible keys Python 2.5–3.13; 3.14 onward Sigstore (Details).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Summary and Details; Timeline. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

