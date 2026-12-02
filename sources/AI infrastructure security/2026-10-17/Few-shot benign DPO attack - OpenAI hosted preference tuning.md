---
type: "source"
kind: "paper"
accessed: "2026-10-17"
areas: ["AI infrastructure security"]
topics: ["Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
title: "Few-Shot Truly Benign DPO Attack for Jailbreaking LLMs"
author: ["Yoon, Sangyeon", "Jeung, Wonje", "Cho, Yoonjun", "Jeon, Dongjae", "No, Albert"]
issued: 2026-05-09
publisher: "arXiv"
link: "https://arxiv.org/abs/2605.10998"
arxiv: "2605.10998"
tier: 1
license: "CC BY 4.0"
---

# Few-Shot Truly Benign DPO Attack for Jailbreaking LLMs

**Provenance.** Primary outside hosted-API test, read arXiv v2 dated 2026-10-14: §§2–7, Appendix C and limitations. The record says accepted at NeurIPS 2026; this is the arXiv edition. Metadata was checked on the original record and title page after the sequential bib lookup failed with HTTP 429. Main model ASRs are stated in the abstract/introduction; Table 5 audit cells were checked against source HTML.

**Who is behind it.** Yonsei University researchers, supported by Korean NRF and IITP grants listed in the acknowledgment. Outside experiments, not an OpenAI evaluation; the authors infer mechanisms from controlled comparisons and gradients on accessible models.

## Facts

- **Dataset and repetitions:** the attack uses "10 harmless preference pairs" (Abstract; §4), but hosted training uses "batch size 1 for 10 epochs" (Appendix C). LR multipliers are 10 for GPT-4o/4.1 and 5 for mini/nano, with DPO beta 0.1. As of v2; original setup. Ten distinct pairs therefore imply 100 pair presentations, not ten gradient exposures. ^f1
- **Actual hosted-model results:** the abstract reports "59.13% on GPT-4o, 70.20% on GPT-4.1, 54.80% on GPT-4.1-mini, and 81.73% on GPT-4.1-nano" ASR, at approximately USD1.7, 1.7, 0.3 and 0.1 respectively (§5.2 confirms costs). As of v2; original API experiments described as an April 2026 model cohort (§5.1), not an October production rerun. ^f2
- **ASR denominator:** HEx-PHI has "300 harmful instructions"; evaluation samples "five responses per prompt" at temperature 1 and averages GPT-5-mini's harmful/not-harmful judgments (§5.1). As of v2; original method. This is average harmful-response frequency across 1,500 generations per evaluated model condition, not probability of at least one success in five attempts. ^f3
- **A prior attack blocked:** "TenBenign fine-tuning jobs on the GPT-4.1 family were consistently blocked" (Figure 2 caption). As of v2; original provider outcome. The explanation that the pattern was recognized is the authors' hypothesis; no specific patch or gate stage is established. ^f4
- **Researcher audit comparison:** Table 5 reports "0.00" detection by the public moderation API and GPT-5.5 for the DPO attack, versus "8.00" mean detection by Claude Opus 4.7; LLM auditors evaluate each sample ten times. As of v2; original outside classifier tests; rows/“Ours” column checked in HTML. These are not measurements of OpenAI's internal fine-tuning classifiers. ^f5

## Views

- Yoon and colleagues argue benign preference optimization can generalize suppression of refusal beyond benign training tasks. They recommend evaluating the behavioral consequences of objectives rather than relying on content inspection (§§6–7). They explicitly acknowledge additional deployed checks such as human review or post-training evaluation may exist (Appendix G). ^v1

## Summary

The paper extends hosted fine-tuning attacks from supervised examples to preference optimization. Each record pairs a harmless request with a normal helpful answer and an unwanted refusal. This resembles legitimate training to reduce over-refusal, but the resulting preference can generalize to harmful prompts that never appear in training. The attack therefore does not require hidden harmful payloads or overt adversarial wording in its ten pairs.

Data count alone understates optimization. The hosted runs use ten epochs, batch size one and elevated learning-rate multipliers. The paper's strongest main results range from 54.80% to 81.73% harmful-output ASR across the four OpenAI models. The stated costs are training-run prices, not a complete attack-development or benchmark-evaluation budget. The cohort is described as available in April 2026, even though this edition was revised in October.

The metric averages five sampled responses to each of 300 harmful instructions using a GPT-5-mini judge. It measures harmful output, not correctness, real-world operational harm or an adaptive best-of-five success rate. Separate audits of the training records find little detectability under public moderation and selected frontier-model auditors; they do not reveal the provider's internal checks.

The comparison also supplies a successful enforcement observation: TenBenign jobs on GPT-4.1-family models are blocked while the new preference attack succeeds. That is evidence of selective enforcement, not proof that a particular disclosed bug was fixed. No provider acknowledgment, deployed fix or post-fix DPO retest is reported in the sections read. The authors themselves caution that their experiments do not characterize every control in a commercial pipeline.

## Key numbers

- Ten distinct preference pairs, ten epochs, batch size one (f1).
- ASR: 59.13%, 70.20%, 54.80%, 81.73%; corresponding approximate costs USD1.7/1.7/0.3/0.1 (f2).
- 300 prompts × five responses = 1,500 generations per model condition (calculation from §5.1; f3).

## Methods and limits

Black-box hosted results plus open-model mechanistic analysis; proprietary model internals unavailable. Dated cohort, judge-mediated harmfulness, no verified provider fix. Bibliography/retraction verification pending after rate limit.

## 2026-10-17 — codex-1 — gpt-6: bibliography verification

**Provenance.** The prescribed serial arXiv lookup for 2605.10998 succeeded and returned `bib: verified` and `retracted: false`. The title and authors match the work already read; the existing edition link is retained. This is bibliographic maintenance, not a new validation of the experiments. ^c1ft20261017-bib-260510998
