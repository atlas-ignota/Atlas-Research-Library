---
type: source
kind: post
title: "NovelAI Improvements on Stable Diffusion"
author: ["NovelAI"]
issued: 2022-10-10
publisher: "NovelAI Journal / Anlatan"
link: "https://journal.novelai.net/novelai-improvements-on-stable-diffusion-e10d38db82ac/"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NovelAI Improvements on Stable Diffusion

**Provenance.** Original developer explanation, published four calendar days after the acknowledged October 6 breach. Read the architecture, prompt-encoding and hypernetwork sections; aspect-ratio bucketing was skimmed. The older blog.novelai.net version returned 403; the publisher's journal host worked. These are versions of the same article.

**Who is behind it.** NovelAI/Anlatan engineers describing their commercial image service. Authoritative for their design choices but interested in demonstrating novelty and quality; qualitative comparisons are not independent benchmarks.

## Facts

- The developers say "we modified the model architecture of Stable Diffusion and its training process" (opening). Original technical account, October 10, 2022. The starting architecture was inherited from a public model; NovelAI-specific changes were additional prerequisites. ^f1
- They selected CLIP's penultimate layer rather than its final layer, using its "hidden states" (Using Hidden States of CLIP's Penultimate Layer). Original implementation account, October 2022; matching CLIP-layer behavior matters for comparable local output. ^f2
- Their hypernetworks modify intermediate activations: "modifying the hidden states" (Hypernetworks), distinguished from generating or changing the underlying large model's weights. Original architectural explanation, October 2022. A hypernetwork is therefore a separate asset, not synonymous with the complete main checkpoint. ^f3
- Extended prompt handling required "pad the UC to the same length as the prompt" (prompt-encoding discussion). Original inference requirement, October 2022; prompt preprocessing forms part of the runnable service. ^f4

## Views

- NovelAI says its changes improved generation quality and storytelling use. The reasoning is qualitative experiments with concept disentanglement, composition and prompt length; no independent local-reproduction latency or throughput evaluation is presented. ^v1

## Summary

This article explains why possession of a checkpoint did not automatically reproduce every output of NovelAI's hosted service. A local user also needed correct conditioning, tokenization/prompt processing, sampler configuration and the appropriate supporting components. The documented changes include CLIP-layer selection, handling longer conditioning sequences, training across aspect ratios and optional hypernetwork modules.

The case is especially favorable to a prepared outsider: Stable Diffusion's underlying architecture and software were already public. The breach also exposed source code, according to the company and the local-runner developer's later account. NovelAI's own public technical explanation followed on October 10. Thus rapid local operation cannot isolate what a thief could do with only novel, undocumented model weights.

Hypernetworks require particular care in reconstruction of the timeline. They were an additional capability implemented in the local runner, but its developer explicitly said they were not necessary to reproduce images from the main NovelAI service. Their October 7 support commit should therefore not be mislabeled as the first possible main-model inference or the moment of safeguard removal. The accompanying [[NovelAI Local Reproduction - AUTOMATIC1111 October 2022]] records actual user reproduction and resource claims separately.

## Key numbers

- Published October 10, four calendar days after the acknowledged breach.
- Prompt-encoding discussion describes training prompt lengths through 225 tokens, versus the base CLIP chunk length of 75 usable tokens. These are conditioning limits, not timing measurements.

## Methods and limits

Developer design explanation and examples. No leak receipt time, reverse-engineering duration, exact hardware requirement, quantitative replication study or safety-removal measurement. Training changes and inference prerequisites are distinguished.
