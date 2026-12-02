---
type: source
kind: webpage
title: "Active Directory Forest Recovery - Perform the initial recovery"
author: ["Microsoft"]
issued: 2023-07-10
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-perform-initial-recovery"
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

# Active Directory Forest Recovery - Perform the initial recovery

**Provenance.** Complete initial-recovery chapter, read alongside its source Markdown and the supplementary [redeployment chapter](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-restore-additional-dcs). Displayed revision 2023-07-10; HTML updated_at 2026-02-16. Source Markdown credits robinharwood.

**Who is behind it.** Microsoft's supported recovery procedure. Expert platform guidance with product interests; no measured incident-recovery benchmark.

## Facts

- Restore a writable DC in the root domain, then others, recovering a "parent domain before" its child (Restore the first writeable domain controller). As of the 2026-10-15 edition; original vendor procedure. ^f1
- Initial recovery uses isolated networking, restored AD DS and authoritative SYSVOL; after suspected intrusion, reset administrative credentials before installing further DCs (same section). Exact phrase: "reset the account passwords". Same edition; original procedure. ^f2
- The restored DC computer account and krbtgt passwords are each reset "twice"; obsolete DC metadata is removed (same section). Same edition; original procedure. ^f3
- After isolated validation, verify replication/DNS, restore a global catalog and back up the recovered DCs before extending capacity (Reconnect; Verify forest replication health; Add the global catalog). Exact phrase: "stable forest". Same edition; original procedure. ^f4

## Views

- Microsoft makes trusted, tested directory data the central prerequisite and flags gMSA key/password replacement when privileged compromise exposes derivation material (Restore the first writeable domain controller). Conditional technical judgment; no elapsed-time estimate. ^v1

## Summary

Recovery changes both state and authority. Merely booting an old DC is insufficient: restored state must be isolated, obsolete peers excluded, exposed secrets replaced, and naming/replication validated before expansion.

## Key numbers

- One initial DC per domain; two resets each for DC computer and krbtgt accounts (f1, f3).

## Methods and limits

This is a guide chapter, not the complete runbook or a proof of adversary eviction. Certificate authorities, applications, endpoints and the external control used for isolation need their own trust assessment.
