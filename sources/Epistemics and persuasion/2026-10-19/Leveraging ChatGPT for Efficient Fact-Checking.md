---
type: "source"
kind: "paper"
title: "Leveraging ChatGPT for Efficient Fact-Checking"
author: ["Hoes, Emma","Altay, Sacha","Bermeo, Juan"]
issued: "2023-04-03"
publisher: "Center for Open Science"
doi: "10.31234/osf.io/qnjkf"
link: "http://dx.doi.org/10.31234/osf.io/qnjkf"
license: "https://creativecommons.org/licenses/by/4.0/legalcode"
tier: 2
bib: "verified"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["AI-assisted fact-checking: performance and deployment"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Leveraging ChatGPT for Efficient Fact-Checking

**Provenance.** Foundational preprint, found from DeVerna’s reference list. Read the complete May 29, 2023 author-hosted PDF: https://www.emmahoes.com/assets/pdf/hoes-altay-chatgpt-factchecking.pdf . Bibliographic issued date follows the OSF record; the read revision is later. Earlier version/title, Using ChatGPT to Fight Misinformation: ChatGPT Nails 72% of 12,000 Verified Claims, is the same evolving work, with different sample and results.

**Who is behind it.** University of Zurich researchers; ERC grant 883121 supported the work. Academic feasibility benchmark of early ChatGPT, not a user-outcome or deployed moderation trial. The author-hosted complete PDF was readable; the OSF download route returned only a JavaScript shell.

## Facts

- Original revised dataset: "21,152 fact-checked statements" from PolitiFact, 2007–2022 (abstract; Methods). Earlier 12,784-claim results must not be combined with this revision. Reported as of 2023-05-29 (read revision). ^f1

- Original six-label task: exact agreement was "29.96% of the time", excluding 152 refusals (§2, p. 4). This denominator differs from the binary task. Reported as of 2023-05-29 (read revision). ^f2

- Original binary task: "68.79%" accuracy among 19,324 answered claims after excluding 1,828 refusals (§2, p. 5). Half-true is mapped with mostly-true and true into the true class; the three lower categories form false. The rounded 69% is conditional on answering under that mapping. Reported as of 2023-05-29 (read revision). ^f3

- Original model/time boundary: GPT-3.5-turbo annotation ran "between April 16th and May 2nd, 2023" (§4.2, p. 9). It does not measure current ChatGPT or Grok. Reported as of 2023-05-29 (read revision). ^f4

## Views

- Hoes, Altay and Bermeo see early LLM checking as potentially useful assistance to human fact-checking, while recognizing imperfect classifications and the need to understand training-data overlap (abstract; discussion). They do not demonstrate that the model can replace professional investigation. ^v1

## Summary

This often-cited early study tests zero-shot classification of a large PolitiFact archive. Its apparent success depends strongly on the task definition. A model can achieve roughly 69% on the coarse true/false grouping while matching the professional six-level verdict in only about 30% of answered cases. The binary mapping includes half-true claims on the true side, and refusals are removed separately for each task. Those choices belong alongside every headline score.

The authors also investigate memorization concerns by examining claims after the model’s training cutoff and claims without prior fact-checking. Such checks address one source of optimism but do not turn professional-label agreement into evidence of independent truth discovery or reader benefit. The work is a historical baseline using GPT-3.5-turbo in April–May 2023. Its initial version had a smaller corpus and a 72% headline result; the later author PDF uses 21,152 claims and 68.79% among answered binary classifications.

## Key numbers

- 21,152 source statements; 152 six-label refusals; exact agreement 29.96% (pp. 1, 4).

- Binary: 19,324 answered / 1,828 refused; accuracy 68.79% (p. 5).

## Methods and limits

Preprint revision; selected professional claims; coarse remapping; task-specific refusal exclusion; historical model; possible training overlap. No exposure, trust, belief or sharing intervention.
