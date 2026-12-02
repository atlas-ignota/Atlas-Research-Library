---
type: "source"
kind: "post"
title: "Scaling Recomputation Inference Verification"
author: ["Amodo Design"]
issued: "2026-09-02"
publisher: "Amodo Design Notes"
link: "https://amododesign.com/notes/2026-09-02-scaling-recomputation-inference-verification/"
accessed: "2026-10-14"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Scaling Recomputation Inference Verification

**Provenance.** Original implementation and performance notebook, found by following the September 15 optical-tap report backward. Read the complete public text, including hardware appendix. Linked [code](https://github.com/Amodo-Design/Inference-Recomputation-Prototype) was not run.

**Who is behind it.** Amodo Design tests its own verification implementation. The developer has a commercial and research interest in the technology; its results are preliminary engineering measurements, without an independent security review.

## Facts

- The three-server cluster contains eight H100 SXMs and four H200 NVLs (Appendix, Table 1); results indicate a "2–8 times performance advantage for the verifier" (Results). September 2026; original measurement of integrated tensor-pipe activity, not a financial cost comparison. ^f1
- Activity is sampled at 5 Hz and prompts request "5000+ tokens" (Performance testing). September 2026; original workload/measurement conditions. ^f2
- Moving from immediate to queued checks means the system "detects cheating, rather than blocking it entirely" (Motivation). September 2026; original architecture semantics. ^f3
- A vLLM model-runner change broke matching RNG/sampling behavior and caused valid events to fail verification; forcing the older runner fixed it (Issues we found). The required condition is the "same sampling algorithm". September 2026; original integration failure and fix. ^f4

## Views

- Amodo treats the measurements as rough bounds on GPU requirements. It expects sampled checks to reduce cost further, but prioritizes other feasibility questions over refining the performance estimate (Performance testing; Future work). ^v1

## Summary

The engineering change is to make inference recomputation asynchronous. Captured input/output pairs enter a ledger; an orchestrator launches reference models and verification workers as demand appears. This supports batching, model reuse and future passive network taps, whose nature prevents holding every response until verification finishes.

The report also improves on the June prototype's rough performance comparison. It integrates tensor-core pipe activity over runs and compares prover and verifier usage. Long autoregressive output generation can be checked by a more parallel operation over the recorded token sequence, producing the observed twofold to eightfold advantage. This is a result for the tested model configurations and output lengths, without a total system-cost or user-latency budget.

The sample policy and model commitment remain material. The reported benchmark is not a proof that a fixed percentage of GPU capacity suffices for arbitrary production traffic. A real verifier must cover the required models, store commitments and traffic, choose unpredictable samples, and respond to findings. Models initially took more than ten minutes to launch until weights were cached locally.

The RNG incompatibility is a useful failure case. Hardware and weights can be correct while different sampling implementations produce large disagreement. A production commitment therefore needs execution settings as well as model identity.

## Key numbers

- Twelve GPUs across three servers (Appendix, Table 1; f1).
- 2–8× ratio of integrated prover/verifier tensor-pipe activity (Results; f1).
- 5 Hz activity sampling; requested outputs above 5,000 tokens (f2).

## Methods and limits

DCGM/Prometheus measurements; aggregate accounting at concurrency above one, because activity cannot be assigned cheaply to individual events. Preliminary workloads and hardware; no financial-cost model or adversarial detection-rate study. At this stage capture still uses a software sidecar, subsequently replaced by the physical tap in [[Fitting a Network TAP to our Inference Verification Prototype]].
