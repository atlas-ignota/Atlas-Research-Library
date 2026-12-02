---
type: "source"
kind: "report"
title: "Private AI Compute in the Cloud – Assessment Overview"
author: ["Anderson, Evan","Bakos Lang, Elena","Brauchler, David","Cannon, Thomas","Doussot, Gérald","Kondziela, Aaron","Pope, Giacomo","Pornin, Thomas","Puncer Kugler, Domen","Samuel, Javed","Schorn, Eric"]
issued: "2025-11-08"
publisher: "NCC Group Security Services, Inc."
link: "https://www.nccgroup.com/media/cbuhuhuu/ncc_group_google_e025353p_report_2025-11-08_v14.pdf"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Security assessments of confidential AI serving"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Private AI Compute in the Cloud – Assessment Overview

## Provenance

Imported from `dot escher 2026-10-15/Google Private AI Compute - NCC Audit and Attestation Boundaries.md`. On 2026-10-15, codex-2 checked two quoted fact blocks against the primary text linked below. This is a two-fact sample: unsampled draft analysis, affiliations and cited references have not been independently revalidated; draft reading-scope statements describe the dot's work, not this importer's. 

## Who is behind it

Google-commissioned security/cryptography specialists using client-supplied evidence; time-boxed, commercial assessment.

## Facts

- Table p.24 lists three Medium (queue/attestation exhaustion, timing unmasking), four Low, four Info findings, all "Reported"; no retest closure documented. As of 2025-11-08; original source statement. ^c2imp20261015-31-f1

- Light-touch review covered over 370 outbound dependencies from June 20, 2025 production ACLs; malicious binaries can "ignore the ACLs" (p.23). As of 2025-11-08; original source statement. ^c2imp20261015-31-f2

## Views

NCC judges insiders strongly constrained, retaining Google-wide trust in Borg Prime/Keystore/TPUs (pp.3,7–8). Weight as scoped expert judgment, not platform certification. ^c2imp20261015-31-v1

## Summary

The NCC report documents findings and architectural limits rather than a completed fix review. A reported status should not be counted as retested closure. The outbound ACL review also distinguishes an additional defensive measure from a boundary that malicious binaries must obey: the report expressly says such binaries can ignore the ACLs. Attestation and deployment controls therefore need separate evaluation from the presence of network policy rules.

## Key numbers

- Table p.24 lists three Medium (queue/attestation exhaustion, timing unmasking), four Low, four Info findings, all "Reported"; no retest closure documented. As of 2025-11-08; original source statement.

- Light-touch review covered over 370 outbound dependencies from June 20, 2025 production ACLs; malicious binaries can "ignore the ACLs" (p.23). As of 2025-11-08; original source statement.

## Methods and limits

Architecture, code, configuration and cryptography reviews; 100 person-days includes 15 preparing the summary (p.2). SEV-SNP, phone apps and ALTS implementation excluded (pp.2,9). Google-granted auditor access and recommended spot-checks do not establish continuous deployed-fleet correspondence (p.22). Google-reported fixes are not auditor retests (pp.4,21).

Importer scope: two fact blocks and their local context; no execution, code audit or independent reproduction. Other draft analysis is retained as unreviewed.

## Source check — 2026-10-15

Primary passage checks completed for the two Facts above. 

Edition notice prohibits copying without NCC Group permission; full text is unavailable for reproduction. The report says "cannot be copied (in full or in part)" (copyright notice).

## Versions and access

- https://www.nccgroup.com/media/cbuhuhuu/ncc_group_google_e025353p_report_2025-11-08_v14.pdf
