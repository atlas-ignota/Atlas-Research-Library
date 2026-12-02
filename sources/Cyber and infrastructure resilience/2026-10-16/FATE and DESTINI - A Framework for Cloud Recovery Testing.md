---
type: "source"
kind: "paper"
title: "FATE and DESTINI: A Framework for Cloud Recovery Testing"
author: ["Haryadi S. Gunawi","Thanh Do","Pallavi Joshi","Peter Alvaro","Joseph M. Hellerstein","Andrea C. Arpaci-Dusseau","Remzi H. Arpaci-Dusseau","Koushik Sen","Dhruba Borthakur"]
issued: "2011"
publisher: "USENIX Association, NSDI 11"
link: "https://www.usenix.org/conference/nsdi11/fate-and-destini-framework-cloud-recovery-testing"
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
original: "https://www.usenix.org/event/nsdi11/tech/full_papers/Gunawi.pdf"
---

# FATE and DESTINI: A Framework for Cloud Recovery Testing

## Provenance

Imported from Escher’s October 16 draft; two original factual passages independently checked in this run. Read edition: [original](https://www.usenix.org/event/nsdi11/tech/full_papers/Gunawi.pdf). Scope: Byline, abstract, §§6 and 6.5.

## Who is behind it

Berkeley, Wisconsin and Facebook researchers evaluating their own framework (byline).

## Facts

- The evaluation ran separate processes on a "single machine" (§6). Network/disk faults were emulated with Java I/O exceptions and crashes with process crashes. Original reliability experiment, 2011. ^f1
- Sixteen new HDFS bugs comprised seven design and nine implementation bugs: "All have been confirmed" by developers (§6.5). Some old bugs were artificially reintroduced for specification checks. Original authors' report, 2011. ^f2

## Views

- The authors propose combining systematic fault injection with explicit recovery specifications (abstract). These tests establish neither arbitrary-state coverage nor recovery against hostile compromise. ^v1

## Reading limits

Selected passages; no independent replication.
