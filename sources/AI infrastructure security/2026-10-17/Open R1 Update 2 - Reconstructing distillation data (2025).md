---
type: "source"
kind: "post"
accessed: "2026-10-17"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Open R1: Update #2"
author: ["Ben Allal, Loubna","Tunstall, Lewis","Lozhkov, Anton","Bakouch, Elie","Penedo, Guilherme","Kydlicek, Hynek","Martín Blázquez, Gabriel"]
issued: "2025-02-10"
publisher: "Hugging Face"
link: "https://huggingface.co/blog/open-r1/update-2"
---

# Open R1: Update #2

**Provenance.** Team progress article read, including generation, filtering and evaluation. Earlier [project announcement](https://huggingface.co/blog/open-r1) and later [Update #3](https://huggingface.co/blog/open-r1/update-3) distinguish planned reconstruction from completed results.

**Who is behind it.** Hugging Face researchers promoting an open reconstruction effort, with Numina collaboration and self-reported evaluations.

## Facts

- Original distillation traces "have not been released publicly" (OpenR1-Math-220k section). The team generated 800k R1 traces for 400k math problems, retaining approximately 220k problems (same section). As of February 10, 2025; original reconstruction work, not the recovered original dataset. ^f1
- Generation used "512 H100s" and took "just a few days" (Data generation). The article distinguishes initial 15 from improved 25 generations/hour/H100; do not combine these into one measured throughput. As of February 2025; original team account. ^f2
- Student training used the "default (94k problems)" split and three epochs of fine-tuning a Qwen2.5-Math-Instruct model (performance section). It did not train on all 220k retained problems for this result. As of February 2025; original protocol. ^f3

## Views

- Authors treat the dataset as an initial approximation needing further filtering and refinement; reconstructing the underlying RL process remains a separate project. ^v1

## Summary

The February 10 update appeared 21 days after DeepSeek's January 20 release. It shows how released teacher weights allow outsiders to replace an unpublished distillation dataset and train a smaller student. It does not recover the teacher's original RL recipe. Existing teacher and student weights are essential inputs.

## Key numbers

800k traces; 400k inputs; roughly 220k retained problems; 94k-problem training split. Calendar release-to-update interval: 21 days.

## Methods and limits

Progress report, not an independent replication audit. Benchmark approximations are not full-model equivalence. No unauthorized access alleged.
