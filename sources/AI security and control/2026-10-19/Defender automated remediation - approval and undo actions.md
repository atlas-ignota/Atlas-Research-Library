---
type: source
kind: webpage
title: "Review remediation actions following an automated investigation"
author: ["Microsoft"]
issued: 2026-07-02
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/defender-endpoint/manage-auto-investigation"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Automated security actions authority and recovery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Review remediation actions following an automated investigation

**Provenance.** Original action-review guide, including its supported-undo list, read from helper text; displayed update July 2, 2026.

**Who is behind it.** Microsoft specifies its own automated investigation/remediation interface. Examples are illustrative, not incident evidence.

## Facts

- Automatic or approved remediation can "Kill a process", "Stop a service", disable drivers, quarantine files and remove registry keys/tasks (Remediation actions). Original documented action surface as read October 19, 2026. ^f1
- The history screen can "undo any of the following actions", listing isolation, quarantine, driver disabling, registry/task removal, code restriction and stopped services (Undo completed actions). Process killing is not listed; this omission does not prove every killed process is unrecoverable. Original specification as read October 19, 2026. ^f2
- Bulk undo requires items with the "same Action type"; quarantine restoration can be applied to additional instances across devices (To undo multiple actions; To remove a file...). Current documented recovery scope. Original specification as read October 19, 2026. ^f3

## Views

- Microsoft recommends full automation in its settings table, without a false-action estimate on this page. ^v1

## Summary

The guide distinguishes reviewing proposed changes from reversing certain completed operations. Undo is enumerated by action type, not a guarantee of arbitrary application-state restoration. Historical AIR descriptions require care: the separate automation-level page announces a September 2026 change to its investigation experience.

## Methods and limits

Specification only; no measured undo latency or completeness. See [[Defender AIR automation levels - defaults expiry and 2026 transition]].
