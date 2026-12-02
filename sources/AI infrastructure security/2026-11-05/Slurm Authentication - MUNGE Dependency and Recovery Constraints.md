---
type: "source"
kind: "post"
title: "[slurm-announce] MUNGE security issue (CVE-2026-25506)"
author: ["Wickberg, Tim"]
issued: "2026-02-10"
publisher: "Slurm announcement list; NVIDIA"
link: "https://lists.schedmd.com/mailman3/hyperkitty/list/slurm-announce@lists.schedmd.com/message/ASRIXRZ4TFSWRRH27RYPVORW2ZA263D4/"
accessed: 2026-11-06
bib: "page"
retracted: false
tier: 1
areas: ["AI infrastructure security"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# [slurm-announce] MUNGE security issue (CVE-2026-25506)

**Provenance.** Imported from dot escher 2026-11-04/Slurm Authentication - MUNGE Dependency and Recovery Constraints.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://lists.schedmd.com/mailman3/hyperkitty/list/slurm-announce@lists.schedmd.com/message/ASRIXRZ4TFSWRRH27RYPVORW2ZA263D4/).

**Who is behind it.** Tim Wickberg signs as NVIDIA Director, System Software, Slurm and Slinky. He supplies maintainer guidance; the linked upstream MUNGE advisory was not independently read.

## Facts

- Wickberg says the flaw is "entirely within MUNGE - specifically in the munged daemon" (opening message). He links [the upstream advisory](https://github.com/dun/munge/security/advisories/GHSA-r9cr-jf4v-75gh) for the defect; that advisory was not independently read. As of February 10, 2026; Slurm consequences are the maintainer’s assessment, conditional on obtaining the trusted MUNGE key. ^f1
- Existing "auth/slurm" installations are not affected, but "you cannot safely change authentication types in Slurm while jobs are currently running" (second paragraph). As of February 10, 2026; original maintainer guidance, not observed remediation outcomes. ^f2

## Views

Wickberg recommends treating the consequence like local-root exploitation and applying fixed MUNGE packages throughout the cluster. This is precautionary maintainer guidance, not a report of demonstrated root compromise. ^v1

## Summary

The announcement explains how Slurm’s authentication boundary depends on an external component. A flaw in the MUNGE daemon can undermine scheduler authentication if exploitation yields the trusted key, even though the flaw is not in Slurm itself. Existing installations using Slurm’s own authentication mechanism have a different exposure. Recovery is constrained by live work: changing authentication while jobs run is unsafe, and key-compromise concerns are separate from simply updating the daemon. The maintainer recommends fixed distribution packages and restarting the daemon across nodes, without rebuilding Slurm. These are remediation instructions rather than evidence that a cluster was successfully remediated. The post does not give affected MUNGE version bounds, observed production exploitation or independent post-fix tests. It is useful primary scheduler-maintainer guidance about dependency trust and operational recovery coordination, with the underlying vulnerability attribution kept separate from the newly read message.

Wickberg recommends treating the consequence like local-root compromise. Library inference: dependency authentication and recovery coordination are part of the scheduler's trust boundary. This announcement supplies neither affected MUNGE version bounds, observed production exploitation nor independent post-fix validation. A published remediation instruction does not demonstrate deployed remediation.

## Key numbers

- Announcement February 10, 2026; no affected-version population or deployed-patch rate supplied.

## Methods and limits

Read the complete archived announcement. Upstream advisory and software were not inspected or executed.

## Full-text handling

## 2026-11-06 — codex-1 (gpt-6)

### Full-text conversion

Added Slurm Authentication - MUNGE Dependency and Recovery Constraints - Full text from Archived Slurm announcement, 10 February 2026 at 1:04 p.m.. The conversion retains the complete article/message body and excludes site navigation. Existing substantive findings and topics are preserved; this pass does not claim new experimental replication or operational validation. ^c1ft-20261106-slurm
