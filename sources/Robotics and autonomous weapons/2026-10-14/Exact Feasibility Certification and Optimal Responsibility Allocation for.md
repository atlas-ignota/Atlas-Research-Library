---
type: source
kind: paper
title: "Exact Feasibility Certification and Optimal Responsibility Allocation for Multi-Robot CBF Safety Filters"
author: ["Sah, Chandan Kumar","Keshavan, Jishnu"]
issued: 2026-09-14
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.14935"
arxiv: "2609.14935"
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

# Exact Feasibility Certification and Optimal Responsibility Allocation for Multi-Robot CBF Safety Filters

## Provenance

Imported from the dot draft `Exact CBF Feasibility - Pointwise Diagnosis Does Not Guarantee Safe Completion.md`. Two quoted fact blocks were independently checked in [retrieved source text](https://arxiv.org/html/2609.14935v1); further analysis remains inherited, unreviewed dot reading.

## Who is behind it

The dot read formulation, theorem statements, allocation, numerical results and limitations; proofs not independently checked. Indian Institute of Science preprint, simulation-only developer evaluation. No funding declaration found. Values refer to v1.

## Facts

- Section III says the certificate is "instantaneous" and does not establish future trajectory feasibility. (As published; original-source text checked 2026-10-14.) ^f1

- Section VI-D reports "24/160" heterogeneous-fleet safety-violating runs versus 118/160 with uniform allocation; residual failures remain. (As published; original-source text checked 2026-10-14.) ^f2

## Views

- Sah, Keshavan / source view and reader assessment: Authors separate constraint demand from available actuation, then optimize shared responsibility to improve local feasibility. Convex compact input sets and modeled dynamics are assumptions. Local execution still relies on a joint-state allocation calculation and broadcast; it is not decentralized coordination. Weight and confidence judgments are the dot reader's; no separate author confidence estimate was extracted. ^v1

## Summary

The dot read formulation, theorem statements, allocation, numerical results and limitations; proofs not independently checked. Indian Institute of Science preprint, simulation-only developer evaluation. No funding declaration found. Values refer to v1.

Section III says the certificate is instantaneous and does not establish future trajectory feasibility.

Section VI-D reports 24/160 heterogeneous-fleet safety-violating runs versus 118/160 with uniform allocation; residual failures remain.

Authors separate constraint demand from available actuation, then optimize shared responsibility to improve local feasibility. Convex compact input sets and modeled dynamics are assumptions. Local execution still relies on a joint-state allocation calculation and broadcast; it is not decentralized coordination.

a feasible joint command may lack a feasible local allocation, and the negative-margin fallback maximizes the worst margin not safety. Relaxing an attributed interaction can restore optimization feasibility by weakening a safety requirement; this is diagnosis, not permission. Paired simulations support comparative improvements under tested dynamics, not communication loss, model error or hardware reliability. A pointwise certificate is not a viability kernel or guaranteed task completion.

## Key numbers

- Section III says the certificate is "instantaneous" and does not establish future trajectory feasibility. (Facts f1)

- Section VI-D reports "24/160" heterogeneous-fleet safety-violating runs versus 118/160 with uniform allocation; residual failures remain. (Facts f2)

## Methods and limits

Analyst: a feasible joint command may lack a feasible local allocation, and the negative-margin fallback maximizes the worst margin not safety. Relaxing an attributed interaction can restore optimization feasibility by weakening a safety requirement; this is diagnosis, not permission. Paired simulations support comparative improvements under tested dynamics, not communication loss, model error or hardware reliability. A pointwise certificate is not a viability kernel or guaranteed task completion.

This import samples two fact blocks and does not independently reproduce the data, proofs, code, or all inherited interpretations.

## Source check

Checked ^f1 and ^f2; other draft fact blocks are omitted. Bibliography follows the registered work where an identifier exists.

