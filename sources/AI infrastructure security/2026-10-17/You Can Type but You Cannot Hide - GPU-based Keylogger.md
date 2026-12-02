---
type: source
kind: paper
title: "You Can Type, but You Can’t Hide: A Stealthy GPU-based Keylogger"
author: ["Ladakis, Evangelos", "Koromilas, Lazaros", "Vasiliadis, Giorgos", "Polychronakis, Michalis", "Ioannidis, Sotiris"]
issued: 2013-04-14
publisher: "EuroSec 2013"
link: "https://www.cs.columbia.edu/~mikepo/papers/gpukeylogger.eurosec13.pdf"
tier: 1
bib: page
accessed: 2026-10-17
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
retracted: false
status: unreviewed
standing: noncanonical
---

# You Can Type, but You Can’t Hide: A Stealthy GPU-based Keylogger

## Provenance
Read the six-page author PDF, including setup, evaluation, countermeasures and discussion. Found through Jellyfish/Demon's cited predecessor. Bibliography from its byline and first-page conference notice; no reliable DOI established. An attempted DOI lookup returned a different work and was discarded.

## Who is behind it
FORTH-ICS, University of Crete and Columbia security researchers; EU MALCODE, SysSec and ForToo support disclosed. Authors evaluate their own prototype.

## Facts
- The prototype "requires a CPU process to control its execution" (§6, p.5). As of April 2013; original implementation, periodically launching GPU work rather than one unending kernel. ^f1
- Initialization needs "administrative privileges" (§6, p.5): temporary kernel code locates and maps the keyboard buffer; the GPU subsequently reads it by DMA (§3). Same edition; original design. ^f2
- Evaluation chooses "90 ms" between invocations (§4, p.4; Figures 4–5): about 0.1% CPU utilization, versus 0.00005% GPU utilization. Ubuntu 12.10, kernel 3.5.0, GT630/GTX480. Same edition; original measurements, not current-GPU performance. ^f3

## Views
Authors argue GPU-resident logs and small host components improve stealth, while proposing GPU debugging and utilization/access-pattern monitoring as possible defenses (§§5–7). No measured detection rate. ^v1

## Summary
The proof of concept moves key capture, storage and optional pattern matching to GPU execution. Privileged installation changes access mappings; a small user process remains to invoke short kernels. The authors deliberately return control between invocations to preserve graphics responsiveness.

For containment research this is evidence of malicious activity beyond ordinary CPU inspection, not evidence of a kernel defeating hardware preemption. No administrator stopping, reset, or forensic preservation experiment appears.

## Key numbers
§4/Figures 4–5: 90 ms polling and distinct CPU/GPU utilization denominators (f3).

## Methods and limits
Controlled desktop prototype with privileged bootstrap. Historical claims about non-preemptive GPUs should not be applied to later architectures. Full text unavailable: first-page notice says posting on servers "requires prior specific permission and/or a fee."
