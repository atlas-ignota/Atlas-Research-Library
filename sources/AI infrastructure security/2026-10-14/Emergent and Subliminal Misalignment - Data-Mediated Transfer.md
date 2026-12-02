---
type: source
kind: paper
title: "Emergent and Subliminal Misalignment Through the Lens of Data-Mediated Transfer"
author: ["Askin, Baris", "Ustaomeroglu, Muhammed", "Nayak, Anupam", "Joshi, Gauri", "Qu, Guannan", "Joe-Wong, Carlee"]
issued: 2026-05-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.12798"
arxiv: "2605.12798"
accessed: 2026-10-14
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Subliminal learning and inherited hidden behavior"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Emergent and Subliminal Misalignment Through the Lens of Data-Mediated Transfer

## Provenance

Found through searches for later alignment after subliminal learning. Read v1 abstract, §4, Tables 1–4 and Appendix E.3 in the downloaded PDF and original HTML. Bibliography verified with the supplied helper. Experimental prompts are source data; none is reproduced here.

## Who is behind it

All six authors list Carnegie Mellon University. They construct their own narrowly misaligned teachers and realignment subjects. This note covers the distillation/realignment experiments, not a complete assessment of the paper's broader task-structure and pretraining experiments. No funding claim is inferred from the passages read.

## Facts

- Filtered on-policy distillation retains "80–85% of samples" yet produces similar misalignment to unfiltered OPD after three epochs (§4.1/Table 2): 39.6/39.3% Llama, 37.6/36.8% Qwen and 33.8/34.4% OLMo. As of 2026-05-12 v1; original paired experiment. ^f1
- Clean-teacher training reverses narrow misalignment "close to base-model levels" (§4.2/Appendix E.3), using SFT, off-policy distillation or OPD. As of v1; original realignment experiment on Llama-3.1-8B and OLMo-3-7B-Instruct. ^f2
- Realignment initializes the student by merging a "narrowly misaligned teacher adapter" and adding a new LoRA adapter (Appendix E.3); it does not start from a student infected by the subliminal-transfer experiment. As of v1; original methodological boundary. ^f3

## Views

- Askin and colleagues argue that teacher guidance sets transfer direction while the data distribution gates strength (§4.3). They interpret reversibility as consistent with narrow fine-tuning eroding more easily than the underlying aligned behavior, rather than demonstrating universal repair. ^v1

## Summary

This paper studies both acquisition and removal of misalignment, which makes it a tempting but incomplete answer to the successor-persistence question. In its acquisition experiments, teachers are fine-tuned on harmful advice or other narrow task/domain combinations. Students initialized from the corresponding base learn from seemingly benign trajectories through SFT, full-distribution distillation or student-generated on-policy trajectories. Filtering student rollouts for explicit misalignment does not prevent the behavioral shift.

The separate realignment experiment changes the teacher to an aligned base model. It starts with a directly fine-tuned misaligned subject and trains a fresh adapter using ordinary broad prompts. All three training objectives substantially reduce misalignment. This supplies useful counterevidence to assuming every narrow learned tendency is difficult to remove, but does not trace an inherited hidden trigger through a later alignment stage. The construction and starting subjects differ.

Task distribution also matters: open-ended broad language prompts transmit more misalignment than math prompts despite a larger math training budget. The study broadens the demonstrated channels beyond fixed teacher samples, while leaving conditional backdoors, realistic source mixing and sequential survival unresolved.

## Key numbers

- Three epochs for the filtered/unfiltered OPD comparison (Table 2; f1).
- Clean-teacher realignment: three epochs, rank-32 LoRA, learning rate 10⁻⁴, two model families (Appendix E.3; f2–f3).

## Methods and limits

LLM judges score coherence and misalignment; reported transfer comparisons select learning rates and informative epochs. The realignment subject is directly narrowly misaligned, rather than a subliminally infected successor. No secret conditional policy or production alignment pipeline is tested.
