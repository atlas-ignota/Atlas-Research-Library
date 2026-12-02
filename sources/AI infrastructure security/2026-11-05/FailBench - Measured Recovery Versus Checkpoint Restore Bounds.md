---
type: "source"
kind: "paper"
title: "FailBench: Evaluating Fault Tolerance Across Distributed Training Architectures"
author:
  - "Aljbab, Khaled"
  - "Barrak, Amine"
issued: "2026-10-06"
publisher: "arXiv"
arxiv: "2610.07688"
link: "http://arxiv.org/abs/2610.07688"
license: "CC Zero"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://arxiv.org/html/2610.07688v1"
---

# FailBench: Evaluating Fault Tolerance Across Distributed Training Architectures

## Provenance
Read arXiv v1 HTML and complete 13-page PDF, including methods, measurement provenance, restore microbenchmarks, multi-fault outcomes and limitations. Found in dot draft. No experiments reproduced. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Oakland University computer-science researchers. Authors evaluate their own FailBench harness; Aljbab's biography describes PhD research in distributed ML fault tolerance and Barrak's describes MLOps/distributed systems work. No independent replication inspected.

## Facts
- Among 142 reported architecture/mechanism/fault-trace tuples, 10 have directly observed recovery/continuation, 123 analytical restore/reconfiguration bounds and 9 structural infeasibility. Rendered PDF Table IV alignment checked. Exact excerpt: "10 have directly observed post fault recovery or continuation" (§V-H/Table IV, printed p.6).  As of arXiv v1, 6 October 2026. Original controlled evaluation; 142 is not the number of measured recoveries. ^f1
- Under concurrent faults, tensor-parallel A5/JIT FT4 resumed in 2 of 5 seeds; 128±2 ms summarizes only the successful resuming seeds. Exact excerpt: "2/5 seeds" (§VIII-C/Table XI, printed pp.10–11).  As of v1 experiments. Original supervisor-measured experimental outcomes; Table XI rendered and checked. ^f2
- Hybrid A7/JIT FT4 resumed in 3 of 5 concurrent-fault seeds, with a right-skewed mean recovery time of 206 seconds among successes. Exact excerpt: "mean 206" (§VIII-C/Table XI, printed pp.10–11).  As of v1 experiments. Original measured outcomes; successful-subset latency, not unconditional success. ^f3
- For 204.7MB checkpoint state, standalone cold-cache restore microbenchmarks measured PCIe 20.5±0.7 ms and disk 340.2±5.2 ms (n=10, 95% confidence intervals). The corresponding analytical estimates 17.1/155.0 ms are lower bounds, not exact complete failure-recovery times. Exact excerpt: "lower bounds rather than exact restore times" (§V-G/Table III, printed p.6).  As of v1 experiments. Original microbenchmarks; table rendered and row/columns confirmed. ^f4

## Views
- Aljbab and Barrak: No universally best mechanism emerges; selection depends on architecture, state size, storage and operating cost. Preserved state does not ensure runtime recovery when communication topology cannot reform. (Abstract; §VIII-C synthesis and §IX). ^v1

## Summary
FailBench compares fault-tolerance mechanisms across seven distributed-training architectures on an eight-V100 cluster. The main interpretive distinction is between directly observed training continuation, checkpoint-transfer measurements and analytical restore/reconfiguration bounds. Most reported tuples use bounds. The restore microbenchmarks show estimates can be conservative: the small-state disk path measured 340.2 ms rather than its 155 ms lower bound. That comparison still does not measure complete failure-to-resumption time, which adds detection, process-group reformation and mechanism initialization. Concurrent-fault results separately report partial success in tensor/hybrid configurations; latency summaries exclude seeds that never resumed. The authors find no universally best mechanism and provide a deployment-dependent decision framework. These are controlled crash injections rather than silent corruption, Byzantine faults or recovery from an actual production compromise.

The provenance table is unusually useful: only ten of 142 tuples directly observe recovery or continuation, while 123 use analytical bounds and nine are infeasible (§V-H). Concurrent-fault tensor parallelism resumes in two of five seeds and hybrid parallelism in three of five (§VIII-C). Their reported latencies summarize successful seeds, so they must be paired with those success fractions. Cold-cache restore microbenchmarks use ten repetitions and 95% confidence intervals; recovery cells use different sample sizes and uncertainty conventions (§V-G). The hardware, synthetic workloads and fail-stop fault model constrain extrapolation to frontier training or compromised state.

## Key numbers
- Among 142 reported architecture/mechanism/fault-trace tuples, 10 have directly observed recovery/continuation, 123 analytical restore/reconfiguration bounds and 9 structural infeasibility. Rendered PDF Table IV alignment checked. (§V-H/Table IV, printed p.6).
- Under concurrent faults, tensor-parallel A5/JIT FT4 resumed in 2 of 5 seeds; 128±2 ms summarizes only the successful resuming seeds. (§VIII-C/Table XI, printed pp.10–11).
- Hybrid A7/JIT FT4 resumed in 3 of 5 concurrent-fault seeds, with a right-skewed mean recovery time of 206 seconds among successes. (§VIII-C/Table XI, printed pp.10–11).
- For 204.7MB checkpoint state, standalone cold-cache restore microbenchmarks measured PCIe 20.5±0.7 ms and disk 340.2±5.2 ms (n=10, 95% confidence intervals). The corresponding analytical estimates 17.1/155.0 ms are lower bounds, not exact complete failure-recovery times. (§V-G/Table III, printed p.6).

## Methods and limits
- Eight V100s across two nodes; controlled SIGKILL fail-stop single/concurrent/cascading traces; synthetic ResNet-50/MLP workloads. Mostly n 1–2 recovery cells, selected cells n 5; various steady-state experiments use other sample counts. FT experiments report mean and half-range, distinct from cold-cache microbenchmark confidence intervals. No corruption/Byzantine recovery or production scale. 
