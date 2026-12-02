---
type: source
kind: webpage
title: "Planning for Compromise"
author: ["Microsoft"]
issued: 2025-05-12
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/planning-for-compromise"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Identity-system recovery and trusted backup state"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Planning for Compromise

**Provenance.** Microsoft platform guidance; read the article, especially Rethinking the Approach and principles for a pristine forest. Page displays 2025-05-12; hidden updated_at metadata is 2025-09-12, not a new incident date. Organizational byline used; source Markdown credits the robinharwood account.

**Who is behind it.** Platform vendor with relevant incident-response experience and incentives to promote Microsoft architecture/cloud services. Prescriptive guidance; no controlled trial or timing dataset.

## Facts

- Microsoft says rebuilding DC operating systems alone does not remove malicious directory changes: they "replicate to freshly installed domain controllers" (Rethinking the Approach). As of the accessed 2026-10-15 edition; original vendor explanation. ^f1
- Its new-forest design requires freshly installed servers and applications, with data and ACLs rebuilt against new identities; "Don't migrate computers" (Identifying Principles). Same edition; original documented design, not an observed deployment. ^f2

## Views

- Microsoft judges a compromised directory cannot become fully trustworthy without a known-good backup or a record of every attacker change (Rethinking the Approach). Conditional vendor judgment, not a probabilistic estimate. ^v1
- It recommends a small new forest, a "life boat", for prioritized critical users/services; the new environment must not trust the legacy forest (Rethinking; Identifying Principles). Scope follows business criticality. No universal recovery duration is promised. ^v2

## Summary

Restoration of old identity state and creation of a new authority are different choices. Where old state cannot be trusted, Microsoft proposes a limited fresh environment rather than importing its privileges, computers and assumptions wholesale. Fresh installation is insufficient if contaminated directory state is copied back.

## Key numbers

- No empirical recovery time, staffing requirement or success rate.

## Methods and limits

General guidance with legacy examples. It assumes access to trusted installation media, hardware/control and human knowledge of critical services; it does not establish how an unprepared facility obtains those under hostile management.
