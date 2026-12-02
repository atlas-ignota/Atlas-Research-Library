---
type: "source"
kind: "paper"
title: "On the Accurate Identification of Network Service Dependencies in Distributed Systems"
author: ["Peddycord III, Barry", "Ning, Peng", "Jajodia, Sushil"]
issued: "2012-12"
publisher: "USENIX Association"
link: "https://www.usenix.org/conference/lisa12/technical-sessions/presentation/peddycord"
license: "USENIX LISA 2012 proceedings: complete noncommercial educational/research reproduction"
accessed: "2026-10-16"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# On the Accurate Identification of Network Service Dependencies in Distributed Systems

**Provenance.** Original LISA 2012 paper, followed forward from [[NSDMiner - Automated discovery of network service dependencies]]. Read the [14-page paper](https://www.usenix.org/system/files/conference/lisa12/lisa12-final-41.pdf), especially §§2–4 and the operator appendix. Table 2 on printed p.189 visually checked. Bibliography from official paper and USENIX page; no DOI displayed. On the Accurate Identification of Network Service Dependencies - Full text preserves the complete paper.

**Who is behind it.** NC State and George Mason security researchers extending NSDMiner, supported by US Army Research Office MURI W911NF-09-1-0525. Same research group and May–June 2011 departmental dataset as the INFOCOM paper; this is a methodological extension, not an independent replication.

## Facts

- The test uses 46 days of traffic, approximately 378 million flows, 26 servers, 43 services and 108 reference dependencies (§4.1, p.188). Reference labels involve IT staff, with possible "rare non-obvious ones" missed. Original dataset reused from NSDMiner, not a new capture. ^f1
- Table 2 (p.189) compares ranking schemes at thresholds chosen to preserve similar true-positive counts. Counts below were visually checked; precision and recall are reader calculations, TP/(TP+FP) and TP/(TP+FN). The source table explicitly compares "Ratio-based" and "Log-based" schemes. As of the 2011 dataset, published December 2012; original extension experiment. ^f2

| Mode/ranking | Threshold | TP | FP | FN | Derived precision | Derived recall |
|---|---:|---:|---:|---:|---:|---:|
| Shared, ratio | 0.5% | 96 | 133 | 12 | 41.9% | 88.9% |
| Shared, logarithm | 45% | 96 | 78 | 12 | 55.2% | 88.9% |
| Exclusive, ratio | 0.5% | 91 | 64 | 17 | 58.7% | 84.3% |
| Exclusive, logarithm | 44% | 90 | 46 | 18 | 66.2% | 83.3% |

- The operator appendix says "it took 2-3 weeks of data" to reach diminishing returns in the single-building network (A.1, p.194). Graph generation over hundreds of millions of flows can separately take a few days (A.3). These are observation and computation times; no rapid-completeness bound is established. Original experience. ^f3
- Ten real service clusters supply the cluster reference (§4.4, pp.191–192). When ten clusters are reported at support 2 or 4, eight are correct: derived cluster precision/recall 80%/80% under the paper's scoring. But a correct cluster can contain "at least two services" and omit other members, so these are not complete-member recall scores. Original experiment. ^f4

## Views

- Peddycord and coauthors propose inferring rare-service dependencies from similarly configured services' common dependencies (§3.2). Reasoning: an infrequently visited web server may share infrastructure with a busy one. They warn that thresholds depend on the service mix and that more diverse networks need testing (§4.3); confidence is not quantified beyond this dataset. ^v1

## Summary

The paper adds logarithmic ranking, similarity-based inference for low-activity services, and automatic redundant-service clustering to nested-flow discovery. The ranking comparison directly reduces false candidates at similar recall, rather than demonstrating complete recovery. Shared logarithmic ranking retains 96 of 108 known edges while reducing false candidates from 133 to 78.

Rare-service inference is particularly relevant but has a different evidence basis from direct observation: it transfers expectations from other services. Its evaluation varies similarity/agreement thresholds and includes recovery after artificially withholding dependencies (§4.3). Lower thresholds can infer additional true and false links. It does not validate a prospectively hidden, never-exercised backup or arbitrary dormant job.

Clustering searches for services that appear together across depending services. Its stated cluster-correctness criterion permits missing members. Consequently, the reported cluster counts do not demonstrate that every failover endpoint has been found. The operator appendix also exposes practical costs obscured by graph screenshots: substantial traffic collection, potentially days of graph generation, and environment-specific tuning.

## Key numbers

- Shared logarithmic ranking: 55.2% precision, 88.9% recall; exclusive logarithmic ranking: 66.2%/83.3% (^f2).
- Two to three weeks to diminishing returns, with separate computation potentially taking days (^f3).
- Eight correct of ten reported clusters against ten real clusters, allowing incomplete membership (^f4).

## Methods and limits

Ground truth can omit rare unknown dependencies and is not independent of tool-generated candidates. Same-host/loopback dependencies are excluded because the network monitor cannot see them (§2.1, p.183). Neither similarity inference nor correlated use proves a never-activated alternative path. The [2012 proceedings copyright page](https://www.usenix.org/sites/default/files/lisa12-full_proceedings.pdf), physical p.2, permits complete noncommercial educational/research reproduction; the grant is included in Converter notes.

Table 2 has an apparent row-level inconsistency: exclusive-log webservice prints TP=8/FN=0, while its baseline row and shared-log row imply nine reference edges; the exclusive-log FN cells sum to 17 but the published total is 18. The metrics above use the published total and the stated 108-edge reference universe, without silently correcting cells.
