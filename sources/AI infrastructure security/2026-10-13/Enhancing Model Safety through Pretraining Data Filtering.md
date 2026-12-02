---
type: source
accessed: 2026-10-13
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
status: unreviewed
standing: noncanonical
kind: post
title: "Enhancing Model Safety through Pretraining Data Filtering"
author: ["Chen, Yanda", "Tucker, Mycal", "Panickssery, Nina", "Wang, Tony", "Mosconi, Francesco", "Gopal, Anjali", "Denison, Carson", "Petrini, Linda", "Leike, Jan", "Perez, Ethan", "Sharma, Mrinank"]
issued: 2025-08-19
publisher: "Anthropic Alignment Science Blog"
link: "https://alignment.anthropic.com/2025/pretraining-data-filtering/"
tier: 2
bib: page
retracted: false
---

# Enhancing Model Safety through Pretraining Data Filtering

**Provenance.** Primary lab experiment; read classifier setup, paired pretraining, results and stated distribution-shift explanation.

**Who is behind it.** Anthropic researchers assess their own research filtering approach. This post does not establish deployment in a production Claude training run.

## Facts

- The classifier assessment used "synthetic labeled documents" (Classifier evaluation). As of August 2025; original experimental dataset. ^f1
- At threshold 0.939, paired medium-size pretraining changes harmful multiple-choice accuracy "from 33.7±0.4% to 30.8±0.4%" against 25% chance (Introduction/Full results). Original experiment; August 2025. ^f2
- Adding the expensive prompted reranker "slightly increases it"—CBRN performance (Comparison between different filters). Original observed result; August 2025. ^f3
- Prompted and small fine-tuned classifiers score "0.96" and "0.94" F1, respectively (Classifier evaluation), on synthetic data. Original experiment; August 2025. ^f4

## Views

- Chen and colleagues attribute the reranker's disappointing outcome tentatively to distribution shift between synthetic evaluation and actual pretraining documents; they favor the fine-tuned classifier alone (Comparison). ^v1

## Summary

The team scores documents and pretrains matched models from scratch after removing high-scoring material. It explores inexpensive classifiers, a fine-tuned small language model, prompted Claude and combinations. A selected threshold reduces WMDP accuracy above a chance baseline while largely preserving measured useful capabilities. This is a controlled capability-removal experiment, not an adaptive poisoning red team.

A filter can look accurate on the documents used to validate it, yet select a corpus whose effect differs once a new model is trained. In this study the attempted two-stage improvement performs worse downstream. That gives Chaver's project a concrete reason to require a complete ingestion-to-training test rather than only a classifier benchmark.

The same distinction applies to security claims. Removing overt harmful knowledge and resisting an adversary's hidden behavioral payload are different objectives. A poisoning evaluation should state which objective it probes, and should test plausible transformations, mixtures and languages at realistic false-positive costs. This post supplies a research recipe and a caution about synthetic validation; it does not show attacker access, production filter deployment, audit coverage or resistant treatment of secret triggers.

## Key numbers

- Prompted/small fine-tuned classifier F1: 0.96/0.94 (Classifier evaluation; synthetic corpus).
- Threshold 0.939; WMDP 33.7±0.4%→30.8±0.4%; chance 25% (Full results; f2). The advertised 33% is reduction of excess accuracy above chance, not 33 percentage points.

## Methods and limits

Matched dataset example counts and paired pretraining; undisclosed exact model size. WMDP is a multiple-choice proxy. No adaptive poison admission or frontier pipeline security audit.
