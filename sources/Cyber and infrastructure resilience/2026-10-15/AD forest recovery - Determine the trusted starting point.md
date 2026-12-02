---
type: source
kind: webpage
title: "Active Directory Forest Recovery - Determine how to recover the forest"
author: ["Microsoft"]
issued: 2023-07-10
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/forest-recovery-guide/ad-forest-recovery-determine-how-to-recover"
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

# Active Directory Forest Recovery - Determine how to recover the forest

**Provenance.** Separate chapter of Microsoft's forest recovery guide. Read the complete chapter and publisher source Markdown. Displayed revision date 2023-07-10; HTML updated_at 2025-09-11. Found through official forest-recovery search.

**Who is behind it.** Microsoft documents supported Windows Server recovery; institutional expertise and product interest. Source Markdown credits robinharwood; organizational author retained.

## Facts

- Recovery starts with "at least one" backed-up DC per domain and returns directory state to the "last trusted backup" (opening). As of 2026-10-15 accessed edition; original vendor procedure. ^f1
- Domain Administrator and DSRM passwords are prerequisites (Password knowledge). Exact term: "DSRM password". Same edition; original procedure. ^f2
- A read-only DC backup cannot restore a writable one; different-hardware recovery needs a full server backup (Determine which backups to use). Exact phrase: "full server backups". Same edition; original support constraints. ^f3
- Before restored production DCs return, writable DCs should be offline to avoid dangerous replication (Recover the forest in isolation). Exact phrase: "shut down all writeable DCs". Same edition; original procedure. ^f4

## Views

- Microsoft recommends balancing freshness against safety, investigating the last safe state when compromise timing is uncertain, and retaining multiple tested backups (Determine which backups to use). No quantified confidence or recovery-time guarantee. ^v1

## Summary

A surviving backup is useful only if its state, credentials and restoration format fit the recovery. Recovery must also exclude dangerous peers. The chapter explicitly warns about circular dependencies such as network unlocking that requires the unavailable directory itself.

## Key numbers

- At least one restored writable DC per domain; recommend backing up at least two (opening; Determine which backups to use; f1).

## Methods and limits

Procedure, not performance evidence. A backup from before detonation may still postdate attacker entry. No trusted backup means this restoration recipe lacks its essential input.
