---
type: source
kind: post
title: "GhostToken – Exploiting GCP application infrastructure to create invisible, unremovable trojan app on Google accounts"
author: ["Skverer, Tal"]
issued: 2023-04-20
publisher: "Astrix Security"
link: "https://astrix.security/learn/blog/ghosttoken-exploiting-gcp-application-infrastructure-to-create-invisible-unremovable-trojan-app-on-google-accounts/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Credential revocation and delegated authority for AI agents"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/GhostToken - Revocation Visibility and Restored Credential Authority.md"
---

# GhostToken – Exploiting GCP application infrastructure to create invisible, unremovable trojan app on Google accounts

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: Original researcher disclosure; complete substantive HTML read; images uninspected.

The importer checked facts f2 and f4 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://astrix.security/learn/blog/ghosttoken-exploiting-gcp-application-infrastructure-to-create-invisible-unremovable-trojan-app-on-google-accounts/).

## Who is behind it
Tal Skverer, Astrix Security researcher: firsthand access, vendor incentives; not independent assurance.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

Historical researcher report:
- Exploitation required a user-authorized OAuth application: "Once authorized" (Why is the GhostToken vulnerability severe). Pending-deletion applications disappeared from revocation UI (Pending a breach). Source as of 2023-04-20. ^f1
- Re-enabled prior credentials could "successfully retrieve user data" (Pending a breach). Source as of 2023-04-20. ^f2
- Password changes revoked tokens with "Gmail-related" scopes, not the described Drive/Calendar/GCP grants (Additional notes, 2). Source as of 2023-04-20. ^f3
- Astrix reports an April 7, 2023 patch made pending-deletion applications "still displayed" and removable (Disclosure timeline, 4; Mitigation and conclusion). Source as of 2023-04-20. ^f4

## Views
Astrix recommends reviewing and revoking third-party access (Mitigation and conclusion). Useful operational emphasis, not evidence of universal cleanup. ^v1

## Summary
The disclosure separates an application's disappearance from a revocation interface from loss of its underlying authorization. Re-enabled credentials could still access granted data. The reported patch restored visibility and a removal pathway; the account does not independently establish cleanup of all sessions or downstream workloads. Scope-specific token behavior also limits broad permanence claims.

## Key numbers and locations
- Reported patch: 7 April 2023; public disclosure: 20 April 2023 (Disclosure timeline; f 4, metadata). No trial or production-incidence denominator supplied.

## Methods and limits
Researcher demonstration; no repetition count, production-incidence denominator or independently documented fix retest. Access depends on granted scopes. Broad permanence rhetoric exceeds the disclosed expiry and visibility qualifications. The reported patch restores a revocation pathway, not verified cessation of every downstream session or workload.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f2 and f4 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
