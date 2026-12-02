---
type: source
kind: post
title: "Alpaca: A Strong, Replicable Instruction-Following Model"
author: ["Taori, Rohan", "Gulrajani, Ishaan", "Zhang, Tianyi", "Dubois, Yann", "Li, Xuechen", "Guestrin, Carlos", "Liang, Percy", "Hashimoto, Tatsunori B."]
issued: 2023-03-13
publisher: "Stanford CRFM"
link: "https://crfm.stanford.edu/2023/03/13/alpaca.html"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Alpaca: A Strong, Replicable Instruction-Following Model

**Provenance.** Original March 13 Stanford release post, read in full through fetch-source. The accompanying code/data release is https://github.com/tatsu-lab/stanford_alpaca. The present page also has an undated later demo-closure update.

**Who is behind it.** Stanford CRFM/NLP researchers, supported by Stanford HAI and the NLP group. They trained and evaluated their own model; the preliminary human evaluation used student authors. It is not evidence that Stanford obtained LLaMA illicitly.

## Facts

- The model uses "52K instruction-following demonstrations" (opening and Training recipe), generated using text-davinci-003. Original March 13, 2023 disclosure. ^f1
- Training "took 3 hours on 8 80GB A100s" (Training recipe); the developers estimate under $100 for that compute and under $500 for generated data. Original report, March 13; excludes labor and setup. ^f2
- The launch supplied recipe, data and training code; weights were prospective: "intend to release the model weights in the future" (Overview). Original launch description, March 13. Do not describe this as a March 13 public checkpoint upload. ^f3
- The team used a separate moderation API and output watermarking in its demo (Release decision). They acknowledged mitigation could be circumvented after local weight release or independent training. Original architecture/policy description, March 13; no timed stripping experiment. ^f4

## Views

- The authors judged research benefits to exceed release risks, while saying "we have not designed adequate safety measures" (Overview). Their single-turn qualitative comparison is explicitly preliminary. ^v1

## Summary

By March 13, roughly ten to eleven days after LLaMA's March 2–3 public circulation, an outside academic group had trained a useful instruction-following derivative and published a reproducible recipe. The three-hour figure is training runtime on substantial GPU hardware. It does not measure the period from receiving weights to producing a working model, and the post does not identify Stanford's acquisition route.

Beyond LLaMA weights, this result required suitable instruction data, access to another model to generate it, a training framework, distributed/mixed-precision training, GPUs and evaluation work. Publishing the resulting data and code reduced these prerequisites for subsequent users. [[Alpaca-LoRA - March 2023 Consumer GPU Fine-Tuning]] documents the next shift toward consumer training hardware.

The base model and the hosted demonstration also had different safety boundaries. Filtering demo requests through an external moderation API does not place that filter in local model weights. Fine-tuning the base model is therefore not evidence of removing a pre-existing frontier assistant's safety training. The launch is a dated adaptation endpoint and a change in who could reproduce that adaptation; its claims of model quality and release safety remain the authors' judgments.

## Key numbers

- Training recipe: 52K generated examples; under $500 data generation; 3 hours on eight 80GB A100s; estimated training compute under $100.
- Assets released: recipe, data, code and demo on March 13; no public weight upload established by this post.

## Methods and limits

Original self-report; no stopwatch from weight receipt, no theft attribution and no safeguard-removal test. The live article includes later updates. API-filter and watermark evasion are distinct from altering learned refusal behavior.
