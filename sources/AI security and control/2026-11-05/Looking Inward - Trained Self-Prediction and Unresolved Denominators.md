---
type: "source"
kind: "paper"
title: "Looking Inward: Language Models Can Learn About Themselves by Introspection"
author: ["Binder, Felix J","Chua, James","Korbak, Tomek","Sleight, Henry","Hughes, John","Long, Robert","Perez, Ethan","Turpin, Miles","Evans, Owain"]
issued: "2024-10-17"
publisher: "arXiv"
arxiv: "2410.13787"
link: "http://arxiv.org/abs/2410.13787"
license: "arXiv perpetual non-exclusive distribution license"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas: ["AI security and control"]
topics: ["Model self-reports and introspective access"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Looking Inward: Language Models Can Learn About Themselves by Introspection

**Provenance.** Imported from dot escher 2026-11-04/Looking Inward - Trained Self-Prediction and Unresolved Denominators.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2410.13787v1). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** The collaboration includes Truthful AI, Anthropic, MATS, Speechmatics, Eleos AI, Scale AI and university affiliations. The authors evaluate fine-tuned self-prediction; no independent replication or artifact execution was performed.

## Facts

- After fine-tuning, "Llama 70B predicts its own behavior more accurately (48.5%) than GPT-4o (31.8%)"; the reverse comparison gives GPT-4o 49.4% versus Llama 36.6% (§3.2.2). Original held-out-task evaluation in arXiv v1, October 17, 2024; this is trained behavioral prediction, not spontaneous explanation. ^f1
- The baseline predicts "the most common response for a particular type of question" (§2.2). Its success depends on the response distribution rather than a universal 50% chance baseline. Original methodology in the 2024 v1; the inspected evaluation denominator remains unresolved. ^f2

## Views

The authors interpret the self-prediction advantage as evidence for introspection. The causal mechanism and reliability of ordinary self-explanations are not established by the checked comparisons. ^v1

## Summary

The paper trains models to predict their own behavior and compares those predictions with predictions made by a different model. Both directions of the headline comparison favor the self-predicting model in the reported held-out tasks. The authors interpret this as evidence for introspection. The operational result is narrower: fine-tuned prediction of particular behaviors does not show that ordinary self-narration truthfully reveals internal goals or mechanisms. Baselines depend on the most common response for each question type, so a universal chance rate would misstate the task. Exclusion rules also matter: prompts whose object-level response is noncompliant are excluded, while noncompliant predictions count as wrong. The inspected text did not resolve the headline evaluation denominator, and separate calibration samples should not be substituted for it. Complex-task and generalization limits remain. This source is useful for distinguishing a measured self-prediction advantage from stronger, unestablished claims about reliable introspective explanations.

Authors interpret self-prediction advantage as evidence for introspection. Library inference: trained prediction of narrow behavior is not trustworthy ordinary self-narration. The headline evaluation denominator remains unresolved in inspected text; 1,000 prompts ×20 samples describes separate calibration. Complex-task/generalization failures and unproven mechanism limit oversight claims.

## Key numbers

- Self/cross predictions: Llama 48.5%/31.8%; GPT-4o 49.4%/36.6% (§3.2.2).

## Methods and limits

Targeted reading of §§2.2, 3.2.1–3.2.2, A.1.6 and title affiliations. Other publication editions were not compared.

## Full-text handling

Looking Inward - Trained Self-Prediction and Unresolved Denominators - Full text

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2410.13787v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. ^c1bib-20261105
