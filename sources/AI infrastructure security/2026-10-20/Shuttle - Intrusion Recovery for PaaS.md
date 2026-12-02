---
type: "source"
kind: "paper"
title: "Shuttle: Intrusion Recovery for PaaS"
author: ["Nascimento, Dario","Correia, Miguel"]
issued: "2015-06"
publisher: "2015 IEEE 35th International Conference on Distributed Computing Systems"
link: "https://doi.org/10.1109/ICDCS.2015.72"
doi: "10.1109/icdcs.2015.72"
original: "https://www.dpss.inesc-id.pt/~mpc/pubs/Shuttle-ICDCS15-final.pdf"
version: "Read edition shown as 2015; bibliographic issued date from bib"
accessed: "2026-10-20"
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Application recovery, backup access and failure recurrence"]
found-by: "codex-1 (Escher dot import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Shuttle: Intrusion Recovery for PaaS

**Provenance.** Imported from Escher's dot draft `dot escher 2026-10-20/Shuttle - Intrusion Recovery for PaaS.md`; checked on 2026-10-20 by codex-1 / gpt-6 (Codex). Two selected facts were checked against the [primary source](https://www.dpss.inesc-id.pt/~mpc/pubs/Shuttle-ICDCS15-final.pdf); this is a source reading, without experimental replication.

## Who is behind it

Nascimento, Dario; Correia, Miguel produced the source. The findings and limits below are attributed to this source; no independent replication was checked.

## Facts

- Replaying 1 million requests takes 544 seconds with clusters versus 1,717 seconds serially. This is replay/recovery execution time, not detection-to-containment time. Exact excerpt: "recovery with clusters takes only 9 minutes (544s)" (SectionVI-C, Recovery, Figure7a discussion). As of 2015 paper. Original AWS prototype evaluation; numeric results stated in prose. ^f1
- With two clients each generating 400 requests/second, clustered recovery takes 635 seconds including 46 seconds restraining database accesses; serial takes 2,953 seconds including 1,100 seconds restraining. Exact excerpt: "the restrain period represents 46 seconds" (SectionVI-C, Recovery, Figure8b discussion). As of 2015 paper. Original AWS prototype evaluation; prose. ^f2

## Views

- Authors argue branching and parallel replay preserve application availability while rebuilding integrity, with elasticity reducing replay time and resource cost (Introduction, conclusion). ^v1

## Summary

Shuttle combines request recording, snapshots and parallel replay to recover PaaS application state while retaining legitimate changes. A branch lets new requests continue using the old state during rebuilding; database accesses are restrained during the final transition. Its AWS prototype evaluates a purpose-built question-and-answer application. A million-request replay takes 544 seconds using clusters versus 1,717 seconds serially. With ongoing traffic from two 400-request-per-second clients, clustered recovery takes 635 seconds, including 46 seconds restraining accesses; serial execution takes 2,953 seconds with 1,100 seconds restrained. Continued availability can therefore coexist with access to a still-corrupted old branch. Detection and the designation of malicious requests remain separate tasks, and deterministic application behavior and clean trusted recovery components are important assumptions.

## Methods and limits

Title/byline, introduction, branch description, VI-B/C correctness/performance and conclusion; no artifacts.

One application; selected intrusion scenarios, no broad adversarial correctness validation. Correctness uses 100,000 historical requests; performance uses 1 million,95% reads. No table-only numbers needed.

**Full-text handling.** Tier2; no explicit rights/reuse notice found in author PDF text.

## Source and versions

- https://www.dpss.inesc-id.pt/~mpc/pubs/Shuttle-ICDCS15-final.pdf
