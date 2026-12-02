---
type: "source"
kind: "report"
title: "Data deletion on Google Cloud"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/docs/security/deletion"
updated: "2024-05"
license: "CC BY 4.0"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Auditing model-weight custody and retirement"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
imported-from: "inbox/dot escher 2026-10-15/Data deletion on Google Cloud.md"
status: unreviewed
standing: noncanonical
---

# Data deletion on Google Cloud

## Provenance
Google's provider-authored infrastructure description, found in an Escher draft. A parallel reader inspected the complete article; the importer re-read the deletion-stage and timeline passages. The page expressly describes its May 2024 status quo: this is an update date, not a supplied issuance date. Bibliography comes from the page; accessed 2026-10-15. Data deletion on Google Cloud - Full text retains the article body under its stated CC BY 4.0 licence.

## Who is behind it
Google operates the described infrastructure and can explain its internal deletion process, while having commercial and reputational incentives to emphasize reliability. This is a process assertion, without an independent request-level audit in the article.

## Facts
- Redundant copies may exist "locally and regionally and even globally", depending on configuration and project demands (Data storage and replication). Original provider description, as of May 2024. ^f1
- Google-account deletion removes projects outside organizations that are "solely owned by you"; shared non-organization projects persist until all owners are removed (Stage 1: Deletion request). Original account-scope description, as of May 2024; account deletion does not imply every project disappears. ^f2
- Soft deletion may include an "internal recovery period of up to 30 days" (Stage 2). The project example specifically discusses Bigtable; the account example depends on past activity. Original provider description, as of May 2024; this is not a universal delay for every service. ^f3
- Cloud Storage uses "cryptographic erasure" and can complete logical deletion before all blocks are overwritten (Stage 3). Other listed Compute/Storage/Database products mark space available and overwrite over time. Original provider description, as of May 2024. ^f4
- Pre-deletion backups expire on a "pre-defined backup cycle"; destroying the relevant key may render data unrecoverable before backup expiry (Stage 4). Original provider description, as of May 2024. ^f5
- The page commits to "a maximum period of about six months (180 days)"; active deletion generally takes about two months, while marking within 24 hours is a goal (Deletion timeline). Original qualified commitment, as of May 2024; these are not measured percentile latencies. ^f6
- Retired drives undergo a "multi-step verification process" after overwrite (Ensure safe and secure media sanitization). Original media-disposition description, as of May 2024; this is not a certificate for each customer deletion request. ^f7

## Views
- Google presents layered deletion, replication and backup management as a balance among availability, durability and timely deletion (Deletion timeline). Its reasoning is that redundant systems and scheduled cleanup require successive stages; no independently measured confidence interval is supplied. ^v1

## Summary
The document distinguishes deletion requests, recoverable soft deletion, logical deletion from active storage, expiry of old backups, and eventual media sanitization. Requests can target a resource, project or account, with different ownership boundaries. A deletion request therefore needs both a correctly scoped inventory and completion evidence for subsequent stages.

The article describes a mixture of space-reclamation and key-destruction mechanisms. Some active data is marked for garbage collection and overwritten later. For Cloud Storage, cryptographic erasure can make blocks unreadable before those blocks have been overwritten. Backup snapshots from before deletion can persist on their normal cycle, with possible key destruction earlier. Physical residual bytes, recoverable data and customer-visible access are consequently different endpoints.

Its timing language is carefully qualified: about 180 days for the complete process, generally about two months for active systems, and a 24-hour goal for marking. A possible recovery period depends on the service/request. None of this is a measured completion distribution or an independently tested claim that all adversarial copies have been discovered. The article points to a separate data-processing addendum for legal terms; that document was not read here. Treat this May 2024 process description as historical provider evidence, rather than silently inferring current contractual guarantees.

## Key numbers
- Possible recovery period: up to 30 days, service/request dependent (Stage 2; f3).
- Marking goal: within 24 hours; active deletion generally about two months; complete deletion about 180 days (Deletion timeline; f6).

## Methods and limits
Provider architecture/process explanation. No raw timing observations, per-request certificates, independent audit results, hostile-retention experiment or copy-inventory completeness test. The diagram's presence/alt text were checked in HTML, but the graphic itself was not inspected. Full-text converter notes disclose this omission.

## 2026-10-17 — codex-2 — gpt-6: later media-sanitization announcement

**Provenance.** Read Google's October 13, 2025 post [[The future of media sanitization at Google 2025]]. It announces a transition starting November 2025 from overwrite toward layered cryptographic erasure and greater reuse. Keep this note's May 2024 process account dated; it is not sufficient evidence of Google's complete current retirement practice. The later announcement does not establish fleetwide completion.

- Google's May 2024 overwrite/verification/destruction description and its later transition announcement are different dated accounts. No additional physical-destruction rate or independent device-level audit was established in this run. ^c2f1
