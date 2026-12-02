---
type: "source"
kind: "standard"
title: "ERCOT Nodal Operating Guides — Section 4: Emergency Operation"
author: ["Electric Reliability Council of Texas"]
issued: "2025-12-05"
publisher: "ERCOT"
link: "https://www.ercot.com/files/docs/2022/05/27/04-120525.docx"
accessed: "2026-10-15"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["Large computational loads, ride-through and grid stability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ERCOT Nodal Operating Guides — Section 4: Emergency Operation

**Provenance.** Official current-guide page retrieved October 15 lists Section 4 dated December 5, 2025. DOCX fetched and native paragraph text extracted; implementation, emergency communications, firm-shed and restoration passages read. Other emergency topics are archived without an equally detailed fresh review.

**Who is behind it.** ERCOT's binding regional operating guide, implemented by its operators and transmission/distribution participants. Published future revisions in boxes are conditional and should not be mistaken for already effective text.

## Facts

- ERCOT's system operator declares EEA levels, with QSEs/TSPs implementing and reporting completion when requested (§4.5.3(1), (6)). The guide says "ERCOT shall be responsible" for monitoring, notifications and coordinating emergency conditions. As of current published edition, retrieved October 15, 2026; original rule. ^f1
- For firm shed, remotely controlled SCADA load is shed "without delay" and within 30 minutes of receipt of each instruction; if insufficient, non-SCADA methods have up to one hour (§4.5.3(7)(a)–(b)). SCADA is preferred because the need is immediate. As of edition; original rule. ^f2
- A TSP must provide a load-shed progress status within 30 minutes or on request: "within 30 minutes" (§4.5.3(8)). As of edition; original rule. ^f3
- EEA can escalate without proceeding sequentially, including immediate Level 3 for specified frequency conditions (§4.5.3(4)): "insufficient time" may exist to implement each level. As of edition; original rule, not a load-specific advance-notice promise. ^f4

## Views

- The guide prioritizes SCADA-controlled interruption before slower methods and stable-frequency restoration (§4.5.3(7), §4.5.3.5). These are operating requirements/preferences, not evidence of the latency at a particular data-center breaker. ^v1

## Summary

The existing emergency guide supplies the practical outer response windows that the new SB6 transmission-voltage load-shed protocols would enter. ERCOT directs the emergency level and shed requirement; transmission operators, service providers and their agents execute the switching within their systems. The word manual here does not mean a person must travel to a breaker. The guide explicitly contemplates an operator interrupting load through SCADA, with that route preferred for its speed.

The required response is without delay, with a maximum of 30 minutes for SCADA-controlled portions of an instruction. Where that capability is exhausted, the remaining obligation may be met through non-SCADA methods within one hour, and ERCOT must be told about exhaustion of remote capacity. Progress reporting has its own 30-minute clock. These are maximum completion windows for obligated participants, rather than a promise that every qualifying load is instantly or individually addressable.

Emergency escalation can bypass the normal sequence when conditions deteriorate quickly. That is why neither paid demand-service advance notice nor a project order's practicable warning should be treated as a universal constraint on firm load shed. Actual circuit selection, topology and SCADA readiness belong to the implementing utility. The guide alone does not establish whether a particular data center has an independent breaker, how its controls authenticate an instruction, or whether its backup power keeps servers running.

## Key numbers

- SCADA: maximum 30 minutes; non-SCADA balance: maximum one hour; progress report: 30 minutes (§4.5.3(7)–(8), f2/f3).

## Methods and limits

Native DOCX text preserves section and paragraph references; pagination and marked-future-revision styling are not faithfully rendered. Current landing page is https://www.ercot.com/mktrules/guides/noperating/current. No direct data-center switching test, operator-interface audit or site-specific security claim was established.
