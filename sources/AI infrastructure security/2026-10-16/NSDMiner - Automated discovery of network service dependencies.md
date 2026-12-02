---
type: "source"
kind: "paper"
title: "NSDMiner: Automated discovery of Network Service Dependencies"
author: ["Natarajan, Arun", "Ning, Peng", "Liu, Yao", "Jajodia, Sushil", "Hutchinson, Steve E."]
issued: "2012-03"
publisher: "2012 Proceedings IEEE INFOCOM"
link: "https://doi.org/10.1109/INFCOM.2012.6195642"
doi: "10.1109/infcom.2012.6195642"
bib: "verified"
archived: "https://web.archive.org/web/20180721120807/http://discovery.csc.ncsu.edu/pubs/infocom12-NSDMiner.pdf"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# NSDMiner: Automated discovery of Network Service Dependencies

**Provenance.** Original INFOCOM 2012 paper; the assigned 2011 date refers to earlier thesis/data work. Read the nine-page author paper from an [existing 2018 archive of NC State's publication URL](https://web.archive.org/web/20180721120807id_/http://discovery.csc.ncsu.edu/pubs/infocom12-NSDMiner.pdf), after the live NC State host timed out and USF/NC State repository routes failed or returned bot challenges. Checked Table III on physical PDF p.7 by rendering. Bibliography verified; byline restores family/given order for Ning and Liu where helper fields were unsplit.

**Other versions.** [2011 NC State thesis record with the same title](https://repository.lib.ncsu.edu/items/0d87faa8-33ad-46f9-936a-fb50539d87c8) is a related expanded version, not read beyond its record. [[On the Accurate Identification of Network Service Dependencies in Distributed Systems]] is a distinct 2012 follow-on, using the same dataset, not an independent replication.

**Who is behind it.** NC State security researchers, George Mason's Center for Secure Information Systems and ICF Jacob and Sundstrom. The acknowledgments state US Army Research Office MURI support. Authors evaluate their own method and reimplement Sherlock/Orion; administrators assist ground-truth construction.

## Facts

- The study collected "46 days" of flows, May 10–June 25, 2011: approximately 378 million records from a departmental production network with 26 servers and 40 known service instances (§III-B). Original experiment; the scored true-edge universe is 108 edges (TP+FN in Table III). ^f1
- Table III's "Total" row yields the following results at α=0.5%. Counts are source data; percentages are reader calculations, precision TP/(TP+FP), recall TP/(TP+FN). Original 2011 dataset, published 2012; all columns visually checked against PDF p.7. ^f2

| Method/mode | TP | FP | FN | Derived precision | Derived recall |
|---|---:|---:|---:|---:|---:|
| NSDMiner exclusive | 91 | 64 | 17 | 58.7% | 84.3% |
| NSDMiner shared | 96 | 133 | 12 | 41.9% | 88.9% |
| NSDMiner exclusive, service aggregation | 92 | 61 | 16 | 60.1% | 85.2% |
| NSDMiner shared, service aggregation | 97 | 111 | 11 | 46.6% | 89.8% |
| Orion, aggregated, best TP | 66 | 61 | 42 | 52.0% | 61.1% |
| Sherlock, best TP | 73 | 3501 | 35 | 2.0% | 67.6% |

- Iterative checking with administrators and configuration files produced ground truth, but authors admit they may have "missed some rare non-obvious ones" (§III-C). The same discovery tools contributed candidates, so false-negative estimates can be optimistic. Unverifiable apparent services on user-managed machines were conservatively scored false positive (§III-D1). Original methodological disclosure. ^f3
- Convergence occurred after roughly one-third of processed flows; the authors conclude "2–3 weeks" of packets typically sufficed (§III-D2, Fig.5). This is local diminishing returns, not a completeness guarantee or a measured bound for any network. Original 2011 experiment. ^f4
- Errors include insufficient activity and a "rare dependency" (§III-D1), including SSH's occasional LDAP lookup. The tool considers a service only after at least 50 accesses (§III-B); it targets local-remote inter-host dependencies rather than remote-remote dependencies (§II). Original limitation. ^f5

## Views

- Natarajan and coauthors favor nested-flow analysis over simple timing co-occurrence for server dependencies: an outgoing supporting flow often occurs within the incoming client session. They consider α around 0.5% a useful starting tradeoff but emphasize dataset dependence (§§II, III-D). No cross-enterprise confidence interval is supplied. ^v1

## Summary

NSDMiner infers dependencies by identifying outbound flows nested inside incoming flows at a service. Exclusive mode avoids ambiguous flow assignments; shared mode distributes weight across alternatives. The latter recovers more true edges but produces more false candidates. Aggregating known redundant-service clusters changes the balance again.

The comparison against reimplemented Orion and Sherlock is valuable because all three run on the same production traffic and administrator-checked graph. It is narrow: 26 servers, a limited service mix, and a ground truth built partly by reviewing the algorithms' own outputs. Observers need access to relevant flows; same-host or invisible communications and never-triggered paths are outside what the traffic can establish. The article itself warns that rare missing ground truth would depress measured false negatives.

## Key numbers

- NSDMiner modes: precision 41.9–60.1%, recall 84.3–89.8%; comparator results and threshold qualifications in ^f2.
- 46-day evaluation trace; author-estimated diminishing returns after two to three weeks (^f1, ^f4).

## Methods and limits

These figures concern active observed server flows; they do not measure completeness for dormant backups, alternative recovery paths or scheduled jobs. Required packet visibility, configuration consultation and service-cluster information must be distinguished from independent trusted records. No adversarial-telemetry test or minimum collection time for a specified recall is reported. Full text is wanted pending a suitable reproduction basis; the original PDF and extraction remain in the helper's downloads folder (d39f6c981621095c.pdf/.txt), with retrieval and table checks recorded in this run's log folder.
