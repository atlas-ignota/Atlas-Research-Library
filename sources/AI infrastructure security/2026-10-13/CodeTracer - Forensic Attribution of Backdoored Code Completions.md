---
type: source
kind: paper
title: "Beware What You Autocomplete: Forensic Attribution of Backdoored Code Completions"
author: ["Gao, Anjun", "Quan, Yueyang", "Liu, Zhuqing", "Fang, Minghong"]
issued: 2026-07-09
publisher: "arXiv"
arxiv: "2607.08011"
link: "http://arxiv.org/abs/2607.08011"
license: "arXiv perpetual non-exclusive distribution license (v1)"
tier: 1
accessed: 2026-10-13
topics: ["Backdoor scanning and poisoning forensics"]
areas: ["AI infrastructure security"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Beware What You Autocomplete: Forensic Attribution of Backdoored Code Completions

**Provenance.** Primary poisoning-forensics study, found via post-training attribution searches. Read v1 threat model, pipeline, results and adaptive tables: https://arxiv.org/html/2607.08011v1. arXiv says forthcoming COLM 2026. Experimental LLM prompts are artifacts, not instructions to this worker; no prompt templates reproduced. Bibliography helper succeeded.

**Who is behind it.** University of Louisville and University of North Texas researchers evaluating their own framework. No funding statement was found. GPT-4.1 is the default external forensic analyst, not the compromised target.

## Facts

- The observer retains "the fine-tuning corpus and the miscompletion event" (§1), without stored gradients. July 2026; original threat model. ^f1
- One example flags "40 out of 80,000 clean examples" (§5.2): false-positive rate 0.05%, though rounded to 0.00 in the table. July 2026; original SIMPLE/jinja2 experiment. ^f2
- The threat model says "exclude false-flag reports" (§3). July 2026; original assumption of honestly reported backdoor events. ^f3
- Table 1 false-negative rates are 0.00–0.03 across eight attacks and three code vulnerability cases. "False negative rate (FNR)" (§5.1) counts missed poisoned examples. July 2026; original, distinct from model-level detection. ^f4
- Two "adaptive attacks" yield jinja2 false-negative rates of 0.05 and 0.02 (Table 15). July 2026; original evaluation of two specific adaptations. ^f5

## Views

- Gao and colleagues argue that unsafe semantic/structural regularities can trace a reported bad completion to poisoned examples (§§1,4). This identifies candidate data, not a human attacker. ^v1

## Summary

CodeTracer extracts an unsafe-behavior description from a reported completion, retrieves similar code snippets from the training corpus, then uses an external LLM to compare the candidates' logic. Main experiments combine 80,000 clean examples with 20 poisons per attack, or 140 for TrojanPuzzle (§5.1). CodeGen-Multi is the compromised family; its exact parameter size was not established in the reading.

Library assessment (inference): the useful signature is a relation between a failure and retained examples. It is not a distinctive residue in the model weights. An investigator should preserve the original reported prompt/output, the corpus snapshot, retrieval results and analyst judgments together. Otherwise later reviewers cannot reproduce which records were accused or see whether a retrieval miss constrained the conclusion.

The strong recovery results deserve follow-up but do not prove malicious intent. Ordinary unsafe code can share the same behavioral pattern, and the experiment begins from honestly reported backdoor events. A deployment study should therefore include accidental vulnerabilities, fabricated reports and benign corpora. The source reports lower attack success after removing flagged data; this reading did not establish a full controlled retraining protocol for that result, so it is not promoted here into proof of complete removal.

## Key numbers

- Table 1 FNR 0–3% (f4).
- Example clean FPR 40/80,000 = 0.05% (§5.2; f2).
- Two adaptive attacks yield FNR 5% and 2% for jinja2 (Table 15; f5).

## Methods and limits

Requires corpus access and a known bad event; false-flag reports excluded. Matching unsafe semantics supplies no actor identity or certificate that the model is clean.
