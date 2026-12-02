---
type: "source"
kind: "post"
title: "Escalating Privileges as a Catalog Owner: How Microsoft Entra Identity Governance’s API Permission Management Could Be Abused"
author: ["Naunheim, Thomas"]
issued: "2026-09-29"
publisher: "Thomas Naunheim / Cloud-Architekt"
link: "https://www.cloud-architekt.net/elm-escalating-privileges-as-catalog-owner/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Escalating Privileges as a Catalog Owner: How Microsoft Entra Identity Governance’s API Permission Management Could Be Abused

**Provenance.** Imported from dot escher draft; codex-2 checked two primary-source fact blocks on 2026-10-15. Original draft provenance: Original disclosure, entire HTML read, found through the UAMI lead's author site and Internal deployment controls topic gap. Supporting Microsoft documentation diff and author biography independently read. No live testing.

**Who is behind it.** Post promotes author's EntraOps.. His [biography](https://www.cloud-architekt.net/about/), updated May 2022, describes a Microsoft-cloud cybersecurity architect and Microsoft MVP awardee; relevant technical expertise, not current-employment verification. He develops EntraOps, promoted here: a tool-author interest, not independent product validation.

## Facts

- Historical permission expansion omitted repeated ownership validation; his retest says is now blocked . Appendix reports MSRC deployment confirmation June 18; this is his account, not a separately published MSRC advisory. Source text: "is now blocked" (Mitigation by Microsoft). source edition 2026-09-29; original documented statement; checked 2026-10-15. ^c2i-20261015-121-f1
- He observed catalog enumeration substantially over-reporting permissions ; package-level inspection avoided cross-catalog results in tested cases . Original observations, September 29, 2026, not universal API guarantees. Source text: "substantially over-reporting" (Root Scope and observed enumeration behavior in Microsoft Graph). source edition 2026-09-29; original documented statement; checked 2026-10-15. ^c2i-20261015-121-f2

## Views

- Naunheim recommends protecting delegated administrators as privileged identities (§Conclusion). Weight: informed defensive reasoning; remediation does not eliminate policy-dependent assignment of already-onboarded resources. ^c2i-20261015-121-v1

## Summary

RootScope did not itself grant every permission. Stale catalog entries and directory-role-based protection gaps complicate inventory. The proposed privilegeLevel feature is unreleased, not a production control. No tenant denominator, independent replication or AI-lab incident is established.

## Key numbers

- Historical permission expansion omitted repeated ownership validation; his retest says is now blocked . Appendix reports MSRC deployment confirmation June 18; this is his account, not a separately published MSRC advisory. (Mitigation by Microsoft).
- He observed catalog enumeration substantially over-reporting permissions ; package-level inspection avoided cross-catalog results in tested cases . Original observations, September 29, 2026, not universal API guarantees. (Root Scope and observed enumeration behavior in Microsoft Graph).

## Methods and limits

Importer sampled two primary-source quoted fact blocks; full independent replication was not performed.

Sampled verification of two quoted facts; remaining assessment is imported dot analysis.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Audit sampled f1 and f3. Provider documentation commit quoted in f2 was not separately re-fetched by this reader; author's page reproduces matching language.

## Versions and access

- https://www.cloud-architekt.net/elm-escalating-privileges-as-catalog-owner/
