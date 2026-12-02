---
type: source
kind: paper
title: "GJK-CBF: Control Barrier Functions for Convex Rigid Body Collision Avoidance on SE(3)"
author: ["Chen, Yi-Hsuan","Liu, Shuo","Xiao, Wei","Otte, Michael","Belta, Calin"]
issued: "2026-10-04"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.04910"
arxiv: "2610.04910"
license: "arXiv.org perpetual non-exclusive license"
accessed: 2026-10-14
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot safety and harmful-action evaluation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# GJK-CBF: Control Barrier Functions for Convex Rigid Body Collision Avoidance on SE(3)

**Provenance.** Robotics control-method preprint, checked in exact arXiv v1 HTML. Reading scope: Read abstract, assumptions, simulation setup, conclusion and disclosure; did not verify proofs in full, figures/video or code.

**Who is behind it.** Maryland and Boston University author affiliations read; authors disclose generative-AI assistance with grammar, selected derivations and code. They assess their own construction, in simulations.

## Facts

- Assumptions require "all obstacles are static" and "no delays or packet losses", plus current states and one strictly convex body per pair (§III). (§III assumptions (i)–(iii); as of 2026-10-04; original source). ^f1
- "Control bounds are imposed only in the manipulator example" (§V); the remaining simulations do not test actuator bounds. (§V opening; as of 2026-10-04; original source). ^f2

## Views

- Chen and colleagues argue closest-point witness geometry yields distance gradients without differentiable optimization and reduces geometric conservatism. ^v1

## Summary

GJK-CBF develops collision-avoidance control around a more exact treatment of convex rigid-body geometry. The practical benefit of a geometric construction depends on the assumptions connecting that construction to the moving system. Perception error, sampled control, actuator limits and tracking can remain relevant even when distance calculations are exact. The note therefore treats mathematical geometry and whole-system physical safety as related but separate evaluation targets.

Chen and colleagues argue closest-point witness geometry yields distance gradients without differentiable optimization and reduces geometric conservatism.

Library assessment based on the imported draft and sampled checks: The continuous-time safety argument assumes driftless velocity control, admissible zero inputs, initially safe configurations and regular feasible controllers. It does not establish perception-error, communication-delay or sampled-data robustness. Torque control needs additional higher-order treatment.

Simulations cover swaps, slit traversal and a velocity-controlled UR5. The baseline is computationally faster but collides under selected parameters, possibly from inter-sample effects; this is not universal superiority. Strict convexity excludes arbitrary polytope pairs from the smooth proof.

Library note: geometry-exact filtering can preserve useful robot capability while enforcing separation, but safety certification must independently address sensing, dynamics, numerical implementation and task completion.

Analytic CBF derivation under stated geometry/control assumptions; MATLAB simulations of multi-robot swaps, slit passage and UR5 velocity control. No hardware evidence; continuous-time assumptions do not establish sampled/perception-delay robustness.

Read abstract, assumptions, simulation setup, conclusion and disclosure; did not verify proofs in full, figures/video or code.

## Key numbers

- See Facts for the checked parameters and outcome definitions; no additional numerical claim is retained here.

## Methods and limits

Analytic CBF derivation under stated geometry/control assumptions; MATLAB simulations of multi-robot swaps, slit passage and UR5 velocity control. No hardware evidence; continuous-time assumptions do not establish sampled/perception-delay robustness.

## Source check

Two quoted draft facts were checked against the primary text. No material contradiction in the sampled quotations. Claims outside the documented reading scope were not all independently checked.

## Other versions and primary links

- [Primary version or supplement](https://arxiv.org/html/2610.04910v1)
