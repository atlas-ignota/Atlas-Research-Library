---
type: source
kind: paper
title: "Secure and Timely GPU Execution in Cyber-physical Systems"
author: ["Wang, Jinwen", "Wang, Yujie", "Zhang, Ning"]
issued: 2023-11-15
publisher: "Proceedings of the 2023 ACM SIGSAC Conference on Computer and Communications Security"
link: "http://dx.doi.org/10.1145/3576915.3623197"
doi: "10.1145/3576915.3623197"
license: "http://www.acm.org/publications/policies/copyright_policy#Background"
tier: 1
bib: verified
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# Secure and Timely GPU Execution in Cyber-physical Systems

## Provenance
Read the [author PDF](https://cybersecurity.seas.wustl.edu/paper/AvaGPUCCS23.pdf), especially §§3–6 and §9, following searches for malicious preemption bypass. Bibliography verified by DOI helper. Citations use author-PDF pages 1–15; proceedings pagination is 2591–2605. [Artifact](https://github.com/WUSTL-CSPL/AvaGPU). Normal helper failed TLS validation; a read-only local retrieval recovered the actual PDF.

## Who is behind it
Washington University in St. Louis researchers; NSF, Army Research Office and Intel support. Authors evaluate their own security prototype on Jetson AGX Orin.

## Facts
- Instrumented, responsive tasks save registers; "Memory content are preserved" (§5, p.8). As of 2023; original cooperative suspension mechanism. ^f1
- Unresponsive tasks are killed by resetting their hardware channel, erasing target "computational context" (§4.2, p.6); other tasks' memory remains intact. Same edition; original forced fallback, not a saved image of the attacker. ^f2
- The attack uses "five synthetic" tasks, with injected buffer overflows "making loop execute without stopping" (§6.1, p.9), bypassing preemption. Same edition; actual controlled adversarial test. ^f3
- Prose reports victim runtime 6.99 times unattacked runtime, missing its deadline by a factor of 1.36; AvaGPU restores deadline compliance with about 17% overhead (§6.1, p.9). Same edition; original case study; numbers taken from prose rather than flattened Table 3. ^f4

## Views
Authors caution task-killing semantics "may differ by GPU vendors." (§9, p.14). Their proposed portability fallback kills all tasks and resumes trusted ones. This is a suggestion, not evaluated multi-vendor preservation. ^v1

## Summary
AvaGPU places scheduling, GPU management, monitoring and stage-two memory controls in a trusted environment. Signed source instrumentation makes normal GPU tasks check suspension requests, save registers and terminate for later relaunch. Runtime control-flow corruption can bypass those checks, so a secure timer and protected-task progress checks trigger forced channel reset.

The evaluation deliberately constructs that bypass while Autoware performs protected perception work. It demonstrates availability recovery under hostile GPU code and a compromised ordinary operating system, while assuming the secure enforcement layer remains intact.

Its preservation result applies to tasks that execute the inserted context-saving code. The hostile fallback destroys target execution context; it supplies neither a hostile-task checkpoint nor proof that every byte of target global memory was erased.

## Key numbers
§6.1: five attacker tasks and victim-runtime ratios in f3–f4. No fleet stop latency.

## Methods and limits
Integrated Jetson GPU, OP-TEE, trusted compiler/firmware/hardware, known source and task timing assumptions. No datacenter discrete-GPU, many-host, hostile enforcement-layer or hostile-state-preservation test. Full text unavailable: p.1 directs "For all other uses, contact the owner/author(s)."
