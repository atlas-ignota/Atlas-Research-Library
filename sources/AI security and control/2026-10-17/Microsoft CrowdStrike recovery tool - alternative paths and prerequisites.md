---
type: source
kind: post
title: "New Recovery Tool to help with CrowdStrike issue impacting Windows endpoints"
author: ["Intune Support Team"]
issued: 2024-07-20
publisher: "Microsoft Tech Community"
link: "https://techcommunity.microsoft.com/blog/intunecustomersuccess/new-recovery-tool-to-help-with-crowdstrike-issue-impacting-windows-endpoints/4196959"
accessed: 2026-10-17
tier: 3
areas: ["AI security and control"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# New Recovery Tool to help with CrowdStrike issue impacting Windows endpoints

**Provenance.** Official article first published July 20, 2024; read updated body and update history from the downloaded page's embedded article data. Helper's text file contained only the title, so the reading used verified body text extracted from the original HTML. Updated edition through July 31; safe-mode/PXE additions explicitly dated July 21. Found while checking recovery prerequisites.

**Who is behind it.** Microsoft's Intune support team supplied an operational recovery method for affected Windows systems. Vendor documentation, without independent customer outcome measurement.

## Facts

- WinPE recovery "does not require local admin privileges" but may need a device recovery key (Determining which option to use). July 2024 updated guidance; original vendor procedure, not a customer outcome. ^f1
- Safe-mode recovery can avoid key entry for TPM-only configurations but needs "local administrator rights"; TPM+PIN still needs a PIN or recovery key (same section). Same edition; original procedure and stated limitations. ^f2
- Media creation needs a working Windows client, administration rights and USB media (Prerequisites to create the boot media). It specifies "at least 8GB of free space". Same edition; original prerequisite. PXE is an alternative with network/server dependencies. ^f3

## Views

- Microsoft recommends WinPE and testing on multiple devices before broad deployment (Determining which option to use). It offers alternative access paths with different prerequisites; no quantified confidence or time saving. ^v1
