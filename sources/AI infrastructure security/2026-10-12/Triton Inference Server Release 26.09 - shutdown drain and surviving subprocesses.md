---
type: source
kind: webpage
title: "Triton Inference Server Release 26.09"
author: ["NVIDIA Corporation"]
publisher: "NVIDIA Triton Inference Server Documentation"
link: "https://docs.nvidia.com/deeplearning/triton-inference-server/release-notes/rel-26-09.html"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["Agent cancellation and process cleanup"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Triton Inference Server Release 26.09

**Provenance.** Read release notes, release-pinned [core shutdown implementation](https://github.com/triton-inference-server/core/blob/r26.09/src/server.cc), and linked [vLLM issue #6766](https://github.com/vllm-project/vllm/issues/6766). Found through inference-specific shutdown verification. No initial publication day verified; release identifier retained.

**Who is behind it.** NVIDIA publishes its own server behavior and known issues. vLLM issue is an original user's reproducer, not an independently audited inference-survival incident.

## Facts

- Initialized-server shutdown waits for tracked inference to drain, then unloads models; its normal drain branch succeeds only when model and non-inference counters are zero. Its log says "All models are stopped, unloading models" (InferenceServer::Stop, core/src/server.cc). As of r26.09; source-code semantics, not a fresh runtime result. ^f1
- Timeout returns an internal error: "Exit timeout expired. Exiting immediately." Health checks become unavailable earlier at SERVER_EXITING (Stop, IsLive, IsReady). As of r26.09; original code. ^f2
- Release notes warn that in default model-control mode "after server shutdown, vllm related sub-processes are not killed" (Known Issues). As of 26.09; original vendor warning. ^f3
- The linked July 25, 2024 vLLM report shows two remaining processes described as in the "sleeping state" after the parent is killed (issue body). Original reproducer; this demonstrates reported process persistence, not continued inference. ^f4
- NVIDIA's compatibility table pairs container 26.09 with Triton "2.73.0" (release notes, version compatibility table). As of that release; original publisher version record. ^f5

## Views

- NVIDIA recommends a Ray executor configuration for the documented tensor-parallel vLLM problem (Known Issues). No general cessation guarantee or confidence estimate supplied. ^v1

## Summary

Triton's ordinary shutdown path distinguishes unavailable health endpoints from completed drain. It consults tracked in-flight model state, unloads models and checks remaining model/non-inference activity. The same release documents surviving vLLM subprocesses. The earlier reproducer reports sleeping processes, without demonstrating that they keep serving inference.

**Library interpretation.** A convincing inference-stop record needs more than a dead endpoint. Capture the relevant drain outcome, the counters defining that outcome, process state and restart-controller state. Match every observation to a server version, backend configuration and resource identity. This keeps health failure, drained tracked work and backend-child cessation separate.

Read the exact code path before interpreting success. Stop also has early returns for a server that is not ready and for absent server context. A success value from those branches is not an executed normal-drain check. This is a direct limitation visible in the implementation, not evidence of an incident.

For a challenge exercise, enqueue requests, initiate shutdown and record whether accepted requests finish, further requests are rejected and backend children disappear. Then try the configurations carrying known caveats. Independently inventory the actual processes and compute resources.

## Key numbers

- Release compatibility table: container 26.09 uses Triton 2.73.0 (^f5).
- Two surviving processes in the linked original report (^f4); no measured continued-inference duration.

## Methods and limits

Code/documentation/reproducer read; no fresh execution or CI results. Tracked drain is not an inventory of every child, credential, controller or external payload.
