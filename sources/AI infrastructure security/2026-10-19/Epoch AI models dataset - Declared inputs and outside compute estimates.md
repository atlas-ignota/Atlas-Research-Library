---
type: source
kind: dataset
title: "Data on AI models — October 16, 2026 export"
author: ["Epoch AI"]
publisher: "Epoch AI"
link: "https://epoch.ai/data/ai-models"
accessed: 2026-10-19
tier: 2
areas: ["AI infrastructure security"]
topics: ["Training compute declarations and estimation"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
license: "Creative Commons Attribution (linked CC BY 4.0)"
status: unreviewed
standing: noncanonical
---

# Data on AI models — October 16, 2026 export

**Provenance.** Read the primary dataset landing page, documentation and selected rows of the notable-model CSV downloaded October 19, 2026. The page labels the export updated October 16. No issue date inferred from the generated access-year citation.

**Who is behind it.** Epoch AI curates this dataset and its uncertainty labels. Estimates may rely on providers, leaks or benchmark inference; Epoch is independent of a model's developer but the inputs need not be independent of that developer. Read the per-row notes rather than interpreting all numbers as separately measured training runs.

## Facts

- The page says "Where possible, we collect details such as training compute directly from publications" (FAQ, How do you estimate details like training compute?). As read 2026-10-19; original explanation. ^f1
- Llama 3.1-405B has 3.8e25 FLOP, Confident. Its exact compute note begins "Stated in paper." and checks "6 * 405B * 15.6T training tokens = 3.8e25" (CSV, Model=Llama 3.1-405B, Training compute notes). As downloaded 2026-10-19; repeats Meta's declaration and reconstructs it from Meta's inputs. See [[The Llama 3 Herd of Models - Data filtering practice]]. ^f2
- DeepSeek-V3 has 3.3e24 FLOP, Confident, with note "6 × 37B × 14.8T = 3.29e24 pretraining FLOPs, 1e22 posttrainining FLOPs" (CSV, exact model row). As downloaded 2026-10-19; Epoch's derived FLOP quantity, based on developer-reported ingredients, rather than an absolute developer FLOP declaration. The note links a separate calculation document not read this run. See [[DeepSeek-V3 Technical Report]]. ^f3
- GPT-6 Astra has 9.4e26 FLOP, Likely. Epoch explains "~100k GB200s over 90 days at 25% FP8 MFU" and a notebook "yielding a CI of ~[5e26, 2e27] FLOP" (CSV, GPT-6 Astra, Training compute notes). As downloaded 2026-10-19; Epoch reconstruction from attributed hardware disclosures plus duration/utilization assumptions. The notes do not state the CI confidence level; do not substitute the generic ±10x category for this range or label it regulator-verified. The linked notebook was not independently executed. ^f4
- Grok-2 has 2.96e25 FLOP and a note that it is based on "xAI statements comparing Grok-2 compute to GPT-4 and Grok-3" (CSV, Grok-2). PaLM 2's 7.34e24 uses 340B parameters and 3.6T tokens, while the notes explicitly say "Not reported." about compute (CSV, PaLM 2). As downloaded 2026-10-19; relative developer statements and reconstruction, respectively. ^f5
- Gemini 4 Argon and GPT-6.1 Sol have empty Training compute (FLOP) and Training compute notes cells even though Confidence says "Confident" (CSV, those model rows). As downloaded 2026-10-19; original database entries. The label must not be used to invent a missing compute estimate. ^f6

## Views

- Epoch calls the collection "non-exhaustive" (Documentation on dataset page). Coverage is constrained by public information; a missing estimate does not establish a small training run. ^v1

## Summary

The live dataset provides a practical source trail for comparisons, while illustrating why apparent matches should be checked for shared provenance. Llama's value is expressly taken from the paper and agrees with a parameter/token calculation. DeepSeek's quantity is derived from published active parameters and tokens, with a post-training increment. Neither record demonstrates a meter-level audit of developer declarations.

Astra is a contrasting case: OpenAI's public system card does not supply an absolute compute total in the training section read this run, while Epoch estimates a total from hardware information and assumptions. The CSV gives both a central value and a more specific notebook interval; its generic Likely label is a separate uncertainty description. A comparison cannot be formed by treating the Epoch number as the developer's figure. Grok-2 and PaLM 2 illustrate further provenance differences: relative-compute claims versus architecture-based calculation.

The snapshot is useful precisely because records change. The October 16 export lacks the documented method column, but includes free-text calculation notes. A reproducible comparison should preserve those notes, row identity and snapshot date, and should not treat a model-level confidence label as filling an empty compute cell. No downloaded row contains an EU notification receipt, notified figure, assessment or designation decision.

## Key numbers

- Llama 3.1-405B 3.8e25; DeepSeek-V3 3.3e24; Astra 9.4e26 FLOP (f2–f4).
- Astra notebook interval as quoted by Epoch: approximately 5e26–2e27 FLOP, confidence level unstated in row (f4).

## Methods and limits

Selected records checked by CSV column names, avoiding flattened-table alignment. Linked derivation notebooks/documents were not executed or read, except the plain notes reproduced here. This is a dated public snapshot, not a comprehensive census or notification ledger.
