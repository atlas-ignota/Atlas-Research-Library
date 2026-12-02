---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation","Forensic preservation of GPU clusters and agent runtimes"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Singularity: Planet-Scale, Preemptive and Elastic Scheduling of AI Workloads"
author: ["Shukla, Dharma","Sivathanu, Muthian","Viswanatha, Srinidhi","Gulavani, Bhargav","Nehme, Rimma","Agrawal, Amey","Chen, Chen","Kwatra, Nipun","Ramjee, Ramachandran","Sharma, Pankaj","Katiyar, Atul","Modi, Vipul","Sharma, Vaibhav","Singh, Abhishek","Singhal, Shreshth","Welankar, Kaustubh","Xun, Lu","Anupindi, Ravi","Elangovan, Karthik","Rahman, Hasibur","Lin, Zhou","Seetharaman, Rahul","Xu, Cheng","Ailijiang, Eddie","Krishnappa, Suresh","Russinovich, Mark"]
issued: "2022-02-16"
publisher: "arXiv"
link: "https://arxiv.org/abs/2202.07848"
arxiv: "2202.07848"
tier: 2
---

# Singularity: Planet-Scale, Preemptive and Elastic Scheduling of AI Workloads

**Provenance.** Read v2 PDF §§3–4 and 6–7, especially barriers and Table5, following Microsoft Research's page. bib verified initial date/authors; v2 revised2022-02-21. Microsoft Research page and arXiv v1/v2 are versions of this work.

**Who is behind it.** Microsoft researchers describe their own service. Proprietary infrastructure and unnamed internal models constrain replication. Product efficiency motivates the system; no hostile-tenant benchmark.

## Facts

- Data-parallel barrier completion takes "at most two mini-batches" under the protocol (§4.3.1, pp.6–7). Model/pipeline-parallel paths wait for a minibatch boundary without in-flight communication. As of February 2022; original algorithm description, conditional on progressing ranks. ^f1
- Table5 gives "end-to-end latency": barrier, checkpoint, upload, download and restore (§7.4, pp.12–13): 28–64 s for listed16-GPU jobs;72 s for GPT2 and 141 s for InternalT at 32 GPUs. Same date; original measurements. ^f2
- Capture saves "GPU state dumps of active tensors" and CRIU images, then reestablishes communications through fresh rendezvous (§4.6, p.8). Same date; original design. ^f3

## Views

- Shukla and colleagues argue transparently preemptible jobs enable high utilization with little steady-state overhead. Correctness depends on mediated GPU/communication APIs and safe collective boundaries. ^v1

## Summary

Singularity is a multi-node precedent for preserving distributed execution. A device proxy intercepts accelerator operations; a distributed barrier prevents workers from freezing at incompatible collective positions. The system captures CPU processes with CRIU, saves live GPU buffers and reconstructs contexts and communications at the destination. Deduplication and replica splicing reduce replicated-worker transfer costs.

The barrier is essential. Independently stopping ranks can strand another rank inside its next allreduce. For tensor/pipeline parallelism, the implementation chooses minibatch ends to simplify synchronization and reduce checkpoint size. The stated bound counts progressing minibatches, not fixed wall time against a stuck or malicious rank.

Experiments involve jobs spread across InfiniBand-connected machines. The paper describes eight V100s per server;16/32-GPU configurations span multiple hosts. Most migration time is transfer through Azure blob storage. Prepared distributed execution can therefore be preserved within minutes in these tests. They do not isolate request-to-last-GPU-stop, freeze hundreds of hosts, or test compromised proxies/hosts. Migration resumes work; containment would additionally need to hold the stop and prevent independent descendants or scheduler recovery.

## Key numbers

| Model | GPUs before/after | Migration total | Transfer component |
|---|---:|---:|---:|
| BERT |16→16|36 s|17 s|
| DenseNet169 |16→16|64 s|40 s|
| PyramidNet |16→16|28 s|7 s|
| ResNet50 |16→16|58 s|37 s|
| InternalQ |16→16|46 s|24 s|
| GPT2 |32→32|72 s|44 s|
| InternalT |32→32|141 s|98 s|

Table5, p.12. InternalT scale-down228 s and scale-up181 s are separate resizing endpoints.

## Methods and limits

Benign PyTorch/V100 workloads with proxy installed before execution. No adversarial refusal/detection test, fleet percentile freeze time or immutable export assessment. Reconstructed tensors and CPU images are recovery state, not raw GPU register/queue acquisition.

## Dot Escher import — 2026-10-15 — codex-1 — gpt-6 — Singularity - Coordinated GPU Migration Is Not Emergency Freezing

### Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Version 2: §§2–4 and 6–8 read fully; §5 selectively. No code or tests.

### Who is behind it

Microsoft authors evaluate their own scheduling system; not independent assurance.

### Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Checkpointing requires "no collective calls in flight"; independently freezing ranks can deadlock peers. The barrier completes "within at most two mini-batches", not a fixed wall-clock deadline (§4.3). ^c1-imp-64-f1

- CPU program state and GPU tensors are captured; device handles are reconstructed and network rings re-established. Restoration resumes from the "exact state" captured after the barrier, not necessarily the request-time state (§§4.1–4.5). ^c1-imp-64-f2

- V100/InfiniBand experiments report BERT 16→16-GPU migration at 36 seconds; GPT-2 and InternalT 32→32 migrations at 72 and 141 seconds. These measure "end-to-end latency", including capture, transfer and restore, not isolated stopping latency (§7; Table 5; §7.4). ^c1-imp-64-f3

### Views and limits

Analyst assessment: working host/proxy interception and progressing collectives underpin consistency (§§3–4). Script transparency is not hostile-host enforcement. Evaluation does not establish forensic completeness or emergency-stop guarantees. ^c1-imp-64-v1

### Summary

Checkpointing requires no collective calls in flight; independently freezing ranks can deadlock peers. The barrier completes within at most two mini-batches, not a fixed wall-clock deadline (§4.3). CPU program state and GPU tensors are captured; device handles are reconstructed and network rings re-established. Restoration resumes from the exact state captured after the barrier, not necessarily the request-time state (§§4.1–4.5). Analyst assessment: working host/proxy interception and progressing collectives underpin consistency (§§3–4). Script transparency is not hostile-host enforcement. Evaluation does not establish forensic completeness or emergency-stop guarantees.

### Methods and limits

Analyst assessment: working host/proxy interception and progressing collectives underpin consistency (§§3–4). Script transparency is not hostile-host enforcement. Evaluation does not establish forensic completeness or emergency-stop guarantees.

### Bibliography verification

Matching 2202.07848v2 resolved with bib: verified; title and work identity checked. Read edition: https://arxiv.org/html/2202.07848v2.
