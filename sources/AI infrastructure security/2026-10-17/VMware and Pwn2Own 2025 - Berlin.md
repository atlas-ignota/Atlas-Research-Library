---
type: "source"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Testing AI-agent sandboxes and host integration boundaries"]
found-by: "codex-1 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "article"
title: "VMware and Pwn2Own 2025 – Berlin"
author: ["Singh, Praveen","Ijzerman, Monty"]
publisher: "VMware Security Blog"
issued: "2025-05-20"
updated: "2025-07-15"
link: "https://blogs.vmware.com/security/2025/05/vmware-and-pwn2own-2025-berlin.html"
imported-from: "dot escher 2026-10-17/VMware and Pwn2Own 2025 - Berlin.md"
---

# VMware and Pwn2Own 2025 – Berlin

## Provenance
Escher draft checked against the original vendor post and its July 15, 2025 update. Header/structured metadata distinguish initial publication and update. No exploit executed.

## Who is behind it
Praveen Singh and Monty Ijzerman work in Product Security & Incident Response in Broadcom's VMware Cloud Foundation division. This is the responding vendor's account, with no independent closure test.

## Facts
- The Original Post dates Nguyen Hoang Thach's successful ESXi contest attempt "May 16, 2025". Original vendor report, published May 20, 2025; event success is not a production exploitation claim. ^f1
- Reverse Tactics' ESXi chain is dated "May 17, 2025"; one component was already known, a contest collision (Original Post). Original vendor report, May 2025. ^f2
- The May 20 post says "We are actively working on the remediation" (Original Post). Original contemporaneous progress statement. ^f3
- The "Update July 15, 2025" announces released advisory VMSA-2025-0013 and links it to the contest-demonstrated vulnerabilities (Update). Original vendor release statement. ^f4

## Views
- Singh and Ijzerman direct customers to review the advisory and contact support for questions (Update). No deployment coverage or independent testing is reported. ^v1

## Summary
The original post preserves a period when remediation was still underway. Its update later connects the contest findings to a published advisory. The elapsed May 16–July 15 interval is 60 days, calculated by the importer; it is a demonstration-to-advisory interval, not discovery-to-fix time or customer deployment time. The account also distinguishes an already-known contest component from newly handled findings.

## Key numbers
May 16/17 contest events; May 20 initial post; July 15 advisory update; calculated 60 days from first listed demonstration to advisory.

## Methods and limits
Vendor chronology; no customer installation counts, exposure denominator, real-world detection rate or eradication test. Advisory details are a distinct work: [[VMSA-2025-0013 - VMware ESXi Workstation Fusion and Tools updates]].
