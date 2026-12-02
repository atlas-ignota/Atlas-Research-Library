---
type: source
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Tiresias: A GPU Cluster Manager for Distributed Deep Learning"
author: ["Gu, Juncheng","Chowdhury, Mosharaf","Shin, Kang G.","Zhu, Yibo","Jeon, Myeongjae","Qian, Junjie","Liu, Hongqiang","Guo, Chuanxiong"]
issued: "2019-02"
publisher: "USENIX NSDI19"
link: "https://www.usenix.org/conference/nsdi19/presentation/gu"
tier: 2
---

# Tiresias: A GPU Cluster Manager for Distributed Deep Learning

**Provenance.** Read original NSDI 2019 PDF §§2.2,4,5.1 and 5.2.4, including Figs4–5. Publication details from USENIX cover/byline.

**Who is behind it.** Michigan, Microsoft, Bytedance, UNIST and Alibaba researchers. Authors run their scheduler on an academic testbed and use Microsoft's production trace for simulation.

## Facts

- Fig.4's "Checkpoint time (second)" ranges1.3–26.3 s across ten models (§2.2, pp.487–488). As of 2019; original pause/checkpoint measurements. Fig.5 separately evaluates resume with 1/2/8 workers. ^f1
- The master uses framework checkpoints: "we do not need to save all the data in GPU and main memory" (§4, pp.492–493). Same date; original design choice. ^f2
- Experimental hardware is "15 4-GPU" machines: 60 P100s,100 Gb/s InfiniBand, shared GPFS at 1.2 GB/s per machine (§5.1, p.493). Same date; original setup. ^f3
- Tiresias-L spends "13724 seconds" across221 preemptions (§5.2.4). Same date; original aggregate overhead, not a halt-latency distribution. ^f4

## Views

- Gu and colleagues account for costly preemption in their scheduling policy and favor preserving recent training progress rather than complete process state. Their evidence concerns job completion efficiency, not coercive containment. ^v1

## Summary

Tiresias supplies empirical distributed-training preemption evidence, with a larger cluster testbed than many GPU snapshot papers. Its pause mechanism is application-level: the chief worker writes the current model to shared storage, and resumption restarts workers and loads that model. Resume includes graph construction, loading and warm-up costs, with worker count varied in the microbenchmark.

A model checkpoint can preserve valuable training progress while discarding arbitrary CPU memory, runtime bookkeeping, submitted GPU work and other volatile evidence. It should not be described as freezing a running job intact. Framework behavior is trusted to produce a meaningful checkpoint.

The scheduler experiments include jobs up to 32 GPUs, within a60-GPU cluster. The larger fleet is the available testbed, not a reported simultaneous freeze of every GPU. Its13,724-second total over 221 preemptions combines scheduling/recovery costs across events and cannot become a percentile response bound by dividing it indiscriminately.

The study supports seconds-to-tens-of-seconds model-save costs in benign older workloads. It leaves malicious refusal, compromised nodes, inference KV-cache/session preservation and immutable evidence capture untested.

## Key numbers

- Fig.4, p.488: 1.3–26.3 s checkpoint pause, ^f1.
- §5.1: 15 hosts/60 GPUs; experimental jobs1–32 GPUs; ^f3.
- §5.2.4: 221 preemptions/13,724 s total overhead for Tiresias-L; ^f4.

## Methods and limits

TensorFlow 1.3.1 synchronous data parallelism, P100 16 GB GPUs, shared storage. Application checkpoints rather than CPU/GPU execution snapshots. No adversarial or synchronized fleet-stop measurement.
