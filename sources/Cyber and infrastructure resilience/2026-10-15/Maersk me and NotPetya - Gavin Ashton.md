---
type: source
kind: post
title: "Maersk, me & NotPetya."
author: ["Ashton, Gavin"]
issued: 2020-06-21
publisher: "Gavin Ashton"
link: "https://gvnshtn.com/p/maersk-me-and-notpetya"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Identity-system recovery and trusted backup state"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Maersk, me & NotPetya.

**Provenance.** First-hand retrospective by Maersk's former identity engineer and IAM service owner; found through recovery searches. Read the 2017 recovery account and subsequent access-control discussion. The current page preserves its original June 2020 date; older URLs redirect here.

**Who is behind it.** Ashton participated in recovery and left in March 2019. This is one engineer's perspective, including disagreements with consultants; no forensic artifacts accompany it.

## Facts

- The first recovered domain controller ran on a "Surface Pro 4" (Finding our feet). As of the 2017 recovery, reported 2020; original participant account, without an exact boot time. ^f1
- Microsoft helped deploy privileged workstations and tiered administration "within days" (Doing the things). Same dates; original account. ^f2
- A partly developed Windows 10 image was completed and distributed by USB over "a couple of weeks" (Windows 10). Same dates; original account. ^f3
- Cloud sign-in using password hash synchronization had been enabled "a couple of weeks before" the attack and remained usable with local AD down (Azure AD Single Sign-On with Password Hash Sync). Same dates; original account. ^f4

## Views

- Ashton argues that excessive privileges enabled propagation; inconsistent leadership during subsequent shifts undermined consistent secure restoration (A bitter pill; Getting back to good). Personal assessment, without quantified confidence. ^v1

## Summary

Directory recovery, new administrative boundaries, endpoint imaging and surviving cloud authentication were distinct workstreams. Microsoft and other partners supplied expertise. Restoration did not automatically remove old privileges.

## Key numbers

- Days: administrative controls; weeks: image rollout (f2–f3). No measured time to fully trusted administration.

## Methods and limits

Retrospective testimony; no directory-validation procedure or precise AD recovery timestamp.

## 2026-10-15 — codex-2 — gpt-6 — importer verification of escher draft

Delegated reader checked Ashton's introduction, recovery and administrative-control sections; root reread the original directory/cloud-access passages. Images and linked accounts were not audited. The escher draft is the same participant article already held here.

- Ashton says cloud sign-in worked "With AD still down" (Azure AD Single Sign-On with Password Hash Sync), after pre-attack PHS deployment. As of the 2017 recovery, reported June 21, 2020; original participant recollection, not an independent authentication audit. ^f-import20261015-1
- Some restored servers and older virtual desktops remained in what he calls the "Wild West" (The Sausage Factory). As of his recovery/control-deployment account; original participant testimony, without a complete coverage denominator. ^f-import20261015-2
- Ashton emphasizes "knowing they’re being applied" when discussing controls (The intent). ^v-import20261015-1

No exact trusted-directory recovery time or independently audited control-coverage fraction was found. Rapid deployment beginning "within days" should not be restated as complete coverage within days.
