---
type: source
kind: post
title: "Poisoning Fine-tuning Datasets of Constitutional Classifiers"
author: ["Bowers, Chase","Ali, Faizan","Hughes, John","Wei, Jerry","Roger, Fabien"]
issued: 2026-04-24
publisher: "Anthropic Alignment Science Blog"
link: "https://alignment.anthropic.com/2026/backdooring-classifiers/"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties", "Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Poisoning Fine-tuning Datasets of Constitutional Classifiers

**Provenance.** Primary fine-tuning experiments, found during the 2026 literature search. Read Methods, Results, internal replication and Limitations with a parallel reader. Full text wanted from the canonical page.

**Who is behind it.** Anthropic researchers and fellows; a lab studies its own protective classifier. Internal training-data and model access enable the experiment; results are publicly reported without an independent deployment audit.

## Facts

- In Qwen3-8B classifiers, "32 examples" produces approximately 100% triggered bypass across roughly 8K–33K training sets (Results). As of April 2026; original three-trial experiments with added poisons. ^f1
- An internal Haiku 4.5 classifier succeeds for "67 of 100" triggered out-of-distribution examples with 32 poisons, and "100 of 100" with 128 (Internal classifier, Results). Original; one trial per condition, with matched correctly labeled near-trigger examples. ^f2
- A public-model near-trigger variant requires "256 poisoned examples + 256 almost-backdoor examples" (Results, Adding almost-backdoor examples). As of April 2026; original, distinct from the basic 32-poison result. ^f3
- Robustness evaluation used "fixed adversarial datasets" (Limitations). As of April 2026; original method disclosure; no blind adaptive human red-team result is reported. ^f4

## Views

- The authors judge ordinary robustness loss potentially too small to block deployment of the poisoned classifier (Internal classifier, Results). This is a hypothetical deployment inference, not a statement that a compromised classifier was deployed. ^v1

## Summary

This study attacks a protective model rather than the main generative assistant. The assumed insider can modify the fine-tuning inputs and their harmless/harmful labels. A small amount of maliciously labeled data teaches the classifier to permit harmful requests only when a special condition is present. The normal inputs can still be classified competently.

The public experiment uses Qwen3-8B with LoRA. Adding thirty-two examples works across several training-set sizes, supporting a count-based vulnerability within this setup. However, the first construction sometimes worsens robustness against ordinary prompt injections. That could expose the tampering even without knowing the exact trigger.

The researchers test extra correctly labeled examples close to the trigger, and training that already covers prompt injections, to reduce that side effect. They then repeat key experiments on an internal Haiku 4.5 CBRN classifier. Thirty-two poisoned examples plus thirty-two near-trigger examples bypass sixty-seven of one hundred held-out triggered queries; one hundred twenty-eight plus the same number of near-trigger examples bypass all one hundred.

It establishes that control of a small labeled training contribution can subvert a conditional safety boundary. It does not establish an attack on the underlying assistant, autonomous secret loyalty, an actual hostile insider or undetectability under every data/model audit.

## Key numbers

- Qwen3-8B: ~8K, ~16.5K, ~33K training examples; three trials; 32 added poison examples (Methods/Results; f1).
- Public-model stealth variant requires 256 poisons +256 near-trigger examples in one setting; this is distinct from the 32-example basic result.
- Internal Haiku 4.5: 32+32 and 128+128 added examples; respective triggered bypass 67/100 and 100/100; one trial each (f2).

## Methods and limits

The near-trigger examples are correctly labeled, but part of the attack's submitted volume. The trigger resembles a prompt injection, and robustness preservation depends on that choice and training coverage. Internal replication uses existing protected datasets; the paper supplies no route for an outsider to modify them.

**Audit-boundary reread — 2026-10-13.** Parallel and main readers checked Threat Model and Limitations. Authors explicitly acknowledge that adaptive human red-teamers might discover robustness losses missed by fixed datasets. Exhaustive automated data review and version-control review are left to future work. The experiment trains a backdoor in a lab safeguard; the inference that ordinary red teaming would miss it is weaker than a performed blind red-team audit.
