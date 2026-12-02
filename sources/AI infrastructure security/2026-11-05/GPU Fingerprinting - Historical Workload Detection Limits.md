---
type: "source"
kind: "paper"
title: "Fingerprinting Anomalous Computation with RNN for GPU-Accelerated HPC Machines"
author:
  - "Pengfei Zou"
  - "Rong Ge"
  - "Ang Li"
  - "Kevin Barker"
issued: "2019-11"
publisher: "SC19 student research poster extended abstract"
link: "https://sc19.supercomputing.org/proceedings/src_poster/poster_files/spostg129s2-file2.pdf"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Fingerprinting Anomalous Computation with RNN for GPU-Accelerated HPC Machines

## Provenance
Imported dot draft dot escher 2026-11-05\GPU Fingerprinting - Historical Workload Detection Limits.md; independently sampled original source as described: Complete two-page poster abstract including Table1, affiliations, Acknowledgement. Table header/row alignment checked in layout. Retrieval: https://sc19.supercomputing.org/proceedings/src_poster/poster_files/spostg129s2-file2.pdf.

## Who is behind it
Pengfei Zou and Rong Ge at Clemson; Ang Li and Kevin Barker at PNNL. Funded in part NSF CCF-1551511/CNS-1551262 and DOE66150 CENATE. Research poster, original method evaluation.

## Facts
- The study covers 83 applications and kernels over K40/P100/V100, uses kernel-level entries and architecture-specific retraining. Exact excerpt: "83 applications and kernels" (§1 Introduction (PDF p.1), §§3/4 (PDF p.2)). As of 2019-11. Original source findings/account. ^f1
- Sample split is 50% training,25% validation and 25% test; fused-trace RNN accuracy is 93%/97%/93% on K40/P100/V100. Exact excerpt: "training (50%), validation (25%) and test (25%)" (§4 Evaluation and Table1 (PDF p.2)). As of 2019-11. Original source findings/account. ^f2
- Evaluation in real GPU-accelerated HPC systems remains future work. Exact excerpt: "real GPU-accelerated HPC systems" (§5 Conclusion (PDF p.2)). As of 2019-11. Original source findings/account. ^f3

## Views
- Zou and colleagues: The authors consider performance profiles and time-series traces feasible workload signatures, while leaving real-system evaluation to future work. (§5 Conclusion). ^v1

## Summary
This two-page SC19 research abstract explores whether GPU profiling can distinguish selected illicit and authorized HPC workloads. It combines hardware performance counters, host-device data movement and resource-use traces, then compares several classifiers. The study covers 83 applications and kernels over K40, P100 and V100 GPUs, treats individual kernels as entries and retrains models for each architecture (§§1,3). Samples are split 50%/25%/25% for training, validation and test. A fused RNN using data-movement and resource-use traces reports 93%,97% and 93% accuracy respectively (Table 1, PDFp.2). These are classifications in the authors experimental collection, not proof that an arbitrary workload is authorized or that every hidden deployment will be found. Kernel counts, operational class prevalence and false-alarm denominators are not disclosed in the short paper. The conclusion explicitly places evaluation in real GPU-accelerated HPC systems in future work.

## Key numbers
- The study covers 83 applications and kernels over K40/P100/V100, uses kernel-level entries and architecture-specific retraining. (§1 Introduction (PDF p.1), §§3/4 (PDF p.2)).
- Sample split is 50% training,25% validation and 25% test; fused-trace RNN accuracy is 93%/97%/93% on K40/P100/V100. (§4 Evaluation and Table 1 (PDF p.2)).

## Methods and limits
- Complete two-page poster abstract including Table1, affiliations, Acknowledgement. Table header/row alignment checked in layout.
- Experiments and implementation were not independently reproduced.
- Selected quotations were checked against the original source in this import. This is source verification, not independent replication or a current deployment audit.

## 2026-11-05 — codex-1 fulltext — gpt-6

**Provenance.** Archived the complete PDF edition described in GPU Fingerprinting - Historical Workload Detection Limits - Full text. SC19 two-page poster extended abstract, November 2019. Table 1 is retained as extracted; its row and column alignment has not been visually rechecked. The extraction places the Ang Li/Kevin Barker affiliation block within section 2. That block is moved to the byline below. Diagram labels from Figures 1–3 are omitted while their captions are retained. No new experimental finding is asserted by this conversion. ^ft-c1-20261105-gpu
