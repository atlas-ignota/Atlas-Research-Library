---
type: source
kind: paper
title: "Anvil: Verifying Liveness of Cluster Management Controllers"
author: ["Sun, Xudong","Ma, Wenjie","Gu, Jiawei Tyler","Ma, Zicheng","Chajed, Tej","Howell, Jon","Lattuada, Andrea","Padon, Oded","Suresh, Lalith","Szekeres, Adriana","Xu, Tianyin"]
issued: 2024
publisher: "USENIX OSDI 2024"
link: "https://tianyin.github.io/pub/anvil.pdf"
accessed: 2026-10-13
tier: 2
areas: ["AI infrastructure security"]
topics: ["Formal verification of AI infrastructure","Formal verification effort and specification intent","Formal verification of cloud isolation and control components"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Anvil: Verifying Liveness of Cluster Management Controllers

**Provenance.** Original OSDI paper, found through controller-verification searches; read abstract, evaluation and limitations, especially §§7,9. The author PDF carries proceedings pagination 649 onward.

**Who is behind it.** UIUC, Wisconsin, VMware Research and Feldera researchers. NSF CNS-2145295 and VMware Research Gift support; authors evaluate their own framework. No AI-written implementation evidence was found.

## Facts

- Rust controllers for ZooKeeper, RabbitMQ and FluentBit have proofs of "eventually stable reconciliation" (abstract, p.649; evaluation §7). Implementing and verifying each controller took approximately 2.5 person-months, with proof/code ratios of 4.5–7.4 (§7, p.660). As of 2024; original implementations, proofs and effort estimates. ^f1
- Authors report "We indeed found a bug caused by an incomplete trusted assumption" (§9, p.662), concerning an external ZooKeeper API. As of 2024; original engineering finding. ^f2

## Views

- Sun and colleagues advocate verified controller reconciliation but exclude unrestricted interactions with other custom controllers (§9). Their rationale is managing cluster behavior through a formal environment model. ^v1

## Summary

Anvil models cluster management and connects Rust controller code to temporal specifications using Verus. Its principal property is eventual stable reconciliation: after relevant conditions stabilize, the controller drives resources toward the declared desired state. It additionally checks controller-specific RabbitMQ safety. Table 1 reports approximately 2.5 person-months per controller and proof/code ratios of 4.5–7.4 (p.660).

Library inference: this provides machinery for specifying job lifecycle, resource cleanup and desired-state convergence. Those are useful pieces of an AI-R&D control plane, but they do not answer whether an untrusted job can access unauthorized weights, mutate another agent’s state or survive a shutdown order. Each of those requires its own property and a model that includes the enforcement endpoint.

The external-API bug is especially useful for a containment project: a proof over an incomplete dependency contract can pass while a real controller fails. A pilot should identify API, scheduler, credential-service and device assumptions before accepting controller changes. The article supplies a verified implementation pattern, rather than evidence of verified Kubernetes as a whole or of AI-written controllers in production.

## Key numbers

§7/Table 1, p.660: three controllers; approximately 2.5 person-months each; 4.5–7.4 proof/code ratio. These are project effort estimates, not an AI cost comparison.

## Methods and limits

Trusts environment model, shim, external APIs, verifier, compiler and OS. Eventual reconciliation is a liveness property; it does not subsume all security safety policies.
