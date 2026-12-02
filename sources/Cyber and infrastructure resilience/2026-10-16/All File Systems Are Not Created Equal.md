---
type: "source"
kind: "paper"
title: "All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications"
author: ["Pillai, Thanumalayan Sankaranarayana","Chidambaram, Vijay","Alagappan, Ramnatthan","Al-Kiswany, Samer","Arpaci-Dusseau, Andrea C.","Arpaci-Dusseau, Remzi H."]
issued: "2014"
publisher: "USENIX Association, OSDI 14, pp. 433–448"
link: "https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai"
accessed: "2026-10-16"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "dot escher; codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
original: "https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-pillai.pdf"
---

# All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-pillai.pdf). Scope: Byline, §§2.2, 3.4–3.6, 4.1 and 4.3; selected passages, not full paper.

## Who is behind it

Wisconsin–Madison systems researchers evaluating their own analysis framework (byline).

## Facts

- The authors report 60 static application crash vulnerabilities; ALICE contains around "4000" Python lines (§§3.4–3.5, 4.3). The count deduplicates source lines, rather than counting confirmed filesystem bugs. Original evaluation, 2014. ^f1
- Where explicit documented invariants are absent, checkers use "lay user’s expectations" (§4.1, p. 440). Some judged failures therefore exceed documented promises. Original evaluation method, 2014. ^f2

## Views

- The authors describe ALICE as incomplete (§3.6): workload and persistence-model coverage constrain the findings. No quantified confidence supplied. ^v1

## Reading limits

Selected passages; no independent replication.
