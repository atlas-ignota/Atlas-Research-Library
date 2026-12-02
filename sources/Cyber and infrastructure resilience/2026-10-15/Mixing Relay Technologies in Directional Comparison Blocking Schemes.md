---
type: "source"
accessed: "2026-10-15"
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid protection redundancy and common-cause dependencies","Software-independent grid protection"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Mixing Relay Technologies in Directional Comparison Blocking Schemes"
author: ["North American Electric Reliability Corporation","Midwest Reliability Organization"]
issued: "2020-07-10"
publisher: "North American Electric Reliability Corporation"
link: "https://www.nerc.com/globalassets/programs/event-analysis/lessons-learned/ll20200701_mixing_relay_technologies_in_dcb_schemes.pdf"
report-number: "Lesson Learned 20200701"
tier: 2
---

# Mixing Relay Technologies in Directional Comparison Blocking Schemes

## Provenance
Original seven-page NERC/MRO lesson, found while searching NERC's diversity guidance. Read full extracted text. Source and publication date are on p.7. Its cited 2013 misoperations report already has a separate library note.

## Who is behind it
MRO supplies the lesson; NERC publishes it as technical learning, explicitly without creating new reliability-standard requirements. Events are anonymized and not counted individually.

## Facts
- The opening records "Multiple composite protection system misoperations" from mixed technologies at opposite DCB terminals (p.1). Original anonymized incident synthesis, published 2020-07-10. ^f1
- EM relays can begin blocking within a quarter cycle; many microprocessor relays need roughly a cycle to detect a fault (pp.1–2). Exact qualification: "most (not all)". Original technical explanation, same date. ^f2

## Views
- NERC/MRO prefer matching manufacturer, make and model across terminals within one DCB scheme; otherwise engineer blocking/timing coordination and consider their corrective options (p.6). Qualitative mechanism-based recommendation, no measured risk reduction. ^v1
- Library inference: matching opposite ends of one pilot scheme can coexist with diverse complete A/B schemes. Treating this lesson as an argument against all parallel diversity would confuse those architectures. ^v2

## Summary
A fast trip decision can precede a slower remote block, causing an incorrect trip for an external fault. Hardware diversity therefore needs coordinated application, not merely mixed devices.

## Key numbers
- Quarter-cycle versus approximately one-cycle detection/blocking examples (f2); not universal model specifications.

## Methods and limits
Engineering lesson backed by reported misoperations, not a controlled experiment or cyber event. It does not quantify frequency or identify installed fleet shares. Its 2013 quotations repeat another report rather than provide additional independent incidents.
