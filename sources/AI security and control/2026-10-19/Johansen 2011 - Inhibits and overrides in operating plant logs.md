---
type: "source"
kind: "report"
title: "Inhibits and Overrides: Applications Seen in a Safety Perspective"
author: ["Johansen, Anders Freddy"]
issued: "2011"
publisher: "Norwegian University of Science and Technology, Department of Engineering Cybernetics"
link: "https://hdl.handle.net/11250/260331"
accessed: "2026-10-19"
tier: 2
areas: ["AI security and control"]
topics: ["Industrial safety-system compromise, bypasses and independence"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Inhibits and Overrides: Applications Seen in a Safety Perspective

**Provenance.** June 2011 master's thesis; author/title/year verified against NVA's NTNU deposit. Discovered via a text mirror, then read the original repository PDF, especially pp.31–35, 43–54, 60–71. Tables4.1,4.3,4.5,4.6 were rendered and checked visually. Public NVA publication ID: 0198ec50e326-b3c6d198-5ce3-4989-a089-0da848aff6bc.

**Who is behind it.** NTNU engineering-cybernetics student supervised by Tor Engebret Onshus, with Statoil personnel supplying anonymized logs. Six installations of one operator; not independent regulatory auditing or a representative industry survey.

## Facts

- Table 4.3's "weekly override usage" is 4,025 interventions at D and 237 at E over 163 weeks; means 24.7 and 1.5 per week (p.52; §4.1 dates November 13, 2007–December 28, 2010, p.43). Original log analysis; rows/columns visually verified. ^f1
- Interventions include "both activations and deactivations" (p.48); repeated commands and repeated signal broadcasts were not deduplicated there. Original measurement definition, 2011 analysis of historical logs. ^f2
- Long-term cases last "more than one month" (§4.3, p.60). Table 4.5 records one putatively redundant override overlap lasting "1 year +"; Table 4.6 records 25 overlaps for one putative sensor pair with longest "8 days" (pp.65,67). Original log analysis; separate rows visually verified, not combined. ^f3

## Views

- Johansen recommends operator-side investigation using internal records, process diagrams and control-room observation before deciding compliance or adequacy of compensation (pp.70–71). ^v1

## Summary

Logs reveal large differences in override-command activity between installations and identify long-duration impairments. The figures count interventions rather than distinct bypass episodes. They do not estimate the fraction of productive time without protection. The apparent redundant overlaps are candidate findings: tag names alone did not establish actual redundancy. Compensating measures and replacement signals were unavailable, preventing a compliance judgment.

## Key numbers

- D/E: 4,025/237 interventions in 163 weeks; 24.7/1.5 weekly means (Table 4.3).

## Methods and limits

Excel analysis and manual long-event review. A–C common trend window October 21, 2008–November 2, 2010; six-facility log availability differs (Table 3.1). One onshore site lacked electronic override logs. Signal counts, operating-state denominators, compensation and raw replication data were not obtained. Old single-company evidence; retained as tier2.
