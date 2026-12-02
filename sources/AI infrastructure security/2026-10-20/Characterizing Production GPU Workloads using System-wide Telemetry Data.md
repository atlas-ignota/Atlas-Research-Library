---
type: "source"
kind: "paper"
title: "Characterizing Production GPU Workloads using System-wide Telemetry Data"
author: ["Cankur, Onur","Austin, Brian","Kulkarni, Dhruva","Bhatele, Abhinav"]
issued: "2025-02-25"
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.18680"
arxiv: "2502.18680v2"
accessed: "2026-10-20"
tier: 1
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1 (dot escher import)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Characterizing Production GPU Workloads using System-wide Telemetry Data

**Provenance.** Imported from dot escher's Characterizing Production GPU Workloads using System-wide Telemetry Data.md. Parallel readers checked the original; codex-1 reread original quote contexts or official page images and wrote this note. Only checked factual groups are retained. The original, not the draft, supplies quotations.

**Who is behind it.** University of Maryland (Cankur/Bhatele), NERSC/Lawrence Berkeley National Laboratory (Austin/Kulkarni). The authors report their own study or prototype evaluation. Publication and reported reproducibility do not by themselves establish independent replication.

## Facts

- One month Perlmutter production dataset, March 1–April 1, 2025, sampled every 10 seconds; population is filtered jobs, not all executions. Exact excerpt: "75,703 jobs after the cleaning and preprocessing steps" (§II-A Data collection). As reported in the edition dated 2026-02-24; Original experiment/report by these authors, not independent replication. ^f1
- Hardware telemetry is joined to Slurm jobs using node allocation and execution interval, rather than containing independent job identity. Filters remove unmatched data, staff jobs, short jobs and near-idle jobs. Exact excerpt: "node IDs, GPU IDs, and counter values, but lacks job IDs." (§II-B Data association). As reported in the edition dated 2026-02-24; Original experiment/report by these authors, not independent replication. ^f2
- This is the frequency of removed physically invalid counter readings, e.g.GPU_UTIL>100%; it is not an attribution error or inventory coverage estimate. Exact excerpt: "less than 0.0001% of all records" (§II-C Data cleaning). As reported in the edition dated 2026-02-24; Original experiment/report by these authors, not independent replication. ^f3

## Views

- Authors describe performance characterization and submission-time advisory use; they explicitly note 10-second sampling can miss brief spikes and job-level aggregation does not capture function/thread behavior. Source authors/organization: Cankur, Onur; Austin, Brian; Kulkarni, Dhruva; Bhatele, Abhinav. Unattributed scope qualifications above are the library reader's interpretation; no independent replication was performed in this import. ^v1

## Summary

Operator-access study curates DCGM/LDMS and Slurm data into job-level performance summaries. Telemetry lacks jobIDs, so reliable analysis requires association and selection. The design supports performance analytics but does not validate independent identity attribution or comprehensive unauthorized-workload detection. One month, one system, coarse sampling and access constraints limit generalization.

One month Perlmutter production dataset, March 1–April 1, 2025, sampled every 10 seconds; population is filtered jobs, not all executions. Hardware telemetry is joined to Slurm jobs using node allocation and execution interval, rather than containing independent job identity. Filters remove unmatched data, staff jobs, short jobs and near-idle jobs.

## Methods and limits

Read cached original headings, metadata and relevant methods/results/limitations passages in this session. No experiment/artifact replication. Only expressly described table structure/layout checked; no rendered table visual was available. Retaining a full text does not mean every passage was closely read.

## Editions and bibliography

- [Edition read](https://arxiv.org/abs/2502.18680v2)
- [Other linked edition or publication record](https://arxiv.org/html/2502.18680v2)
- [Other linked edition or publication record](http://arxiv.org/abs/2502.18680)

The read edition is dated 2026-02-24; the bibliography helper reports first-publication/submission date 2025-02-25.

## Reproduction

License: arXiv.org perpetual non-exclusive license

Characterizing Production GPU Workloads using System-wide Telemetry Data - Full text
