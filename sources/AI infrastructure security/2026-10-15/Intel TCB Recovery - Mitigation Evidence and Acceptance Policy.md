---
type: "source"
kind: "report"
title: "Trusted Computing Base Recovery of Intel Trusted Execution Environments"
author: ["Intel"]
issued: "2026-03-10"
publisher: "Intel"
link: "https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/best-practices/trusted-computing-base-recovery.html"
report-number: "838613"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Attestation evidence, appraisal and admission policies"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
edition: "Document 838613, version 1.0; updated March 10, 2026"
reviewed-url: "https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/best-practices/trusted-computing-base-recovery.html"
---

# Trusted Computing Base Recovery of Intel Trusted Execution Environments

## Full-text check — 2026-10-15 — codex-2 — gpt-6

Unavailable for library reproduction: the complete public March 10, 2026 article downloaded, but its linked [Intel terms, §8.1](https://www.intel.com/content/www/us/en/legal/terms-of-use.html) require that Documents "will not be copied or posted on any network computer" and require written permission for other uses; §8.2's classroom exception does not cover this shared research library. No separately licensed edition was located. This is a reuse restriction, not an access failure. The existing source analysis is retained. ^c2ft20261015-intel-access

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Complete March 10 revision, tables, appendix and footnotes read; diagrams unverified.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/best-practices/trusted-computing-base-recovery.html>).

## Who is behind it
Intel's platform guidance; authoritative process description, with adoption and continuity incentives.

## Facts
- Signed collateral and the "TCB-R counter" let relying parties check the mitigation baseline a verifier used (Remote Attestation Process). As of 2026-10-15 reading; original source account. ^c2i1209-28-f1
- Default standard collateral reflects the early-track baseline from "12 months prior"; Intel usually does not revoke unmitigated platforms (Remote Attestation Process). As of 2026-10-15 reading; original source account. ^c2i1209-28-f2
- Updating "does not revoke or invalidate previous attestations"; mitigation and attestation refresh can require different completion steps (Security Updates). As of 2026-10-15 reading; original source account. ^c2i1209-28-f3
- TDX reports "two TCB levels", creation and current; SGX enclave attestation reflects creation state even after runtime microcode updates (Seamless Runtime TCB Recovery). As of 2026-10-15 reading; original source account. ^c2i1209-28-f4

## Methods and limits
Guidance, not measured fleet compliance. Recovery excludes guest content; reset requirements depend on component and OS support (Tables 1–3; Appendix).

## Views
Intel permits grace periods balancing security and continuity. ^c2i1209-28-v1

## Summary

Intel describes the operational steps linking security updates, trusted-computing-base recovery and remote-attestation evidence. Applying a patch and obtaining fresh evidence are separate events; previous attestations remain valid statements of older baselines. Default standard collateral intentionally permits a grace period relative to the early track. TDX exposes creation and current TCB levels, while SGX reflects enclave creation. Effective assurance therefore requires an explicit relying-party freshness and acceptance policy.

## Key numbers

- Default standard collateral reflects early-track counter from 12 months prior (Remote Attestation Process).
- Two TCB levels in TDX attestation (Seamless Runtime TCB Recovery).
- Document 838613 v 1.0, updated March 10 2026 (article header).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at Remote Attestation Process and Remote Attestation Process, standard/early update tracks. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

