---
type: source
kind: paper
title: Debate Helps Weak Judges Reward Stronger Models
author:
  - Elasky, Ethan
  - Nakasako, Frank
  - Goyal, Naman
issued: 2026-05-26
publisher: arXiv
link: http://arxiv.org/abs/2605.27483
arxiv: "2605.27483"
accessed: 2026-11-06
license: CC BY 4.0
tier: 2
areas:
  - AI security and control
topics: ["Validation and calibration of automated judges"]
found-by: codex-1
written-by: gpt-6
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Debate Helps Weak Judges Reward Stronger Models

## Provenance

Original arXiv v1 (26 May 2026), found in the dot draft. Original result and prompt-sensitivity tables checked. Extensive model-addressed prompts/transcripts are experimental data and their instruction text is omitted here.

Read edition: [https://arxiv.org/html/2605.27483v1](https://arxiv.org/html/2605.27483v1).

## Who is behind it

Elasky/Nakasako Palaestra Research, joint first authors; Goyal independent. Coefficient Giving support and Thinking Machines API credits explicitly acknowledged. Authors run own evaluation and rely on an LLM behavior reviewer.

## Facts

- Three of five model pairings improve with debate over consultancy. For gpt-oss-120B/20B and the weaker Qwen pairing, macro-F1 gains are +1.4 percentage points (95% CI −0.9 to 3.7) and −0.2 (−3.4 to 3.1); these are "not formally equivalent to zero". (Table 4; Appendix B Power on the non-responder pairings). As of 2026-05-26; original author research/account. ^f1
- For Qwen3.5-122B/35B, a "simpler prompt" raises consultancy performance and shrinks the debate advantage from 14.0 to 7.3 macro-F1 points over 973–976 paired tasks. The revision follows failure inspection; independent tuning/test separation is not established. (Appendix G; Tables 9–10). As of 2026-05-26; original author research/account. ^f2
- The methods retain 976 code tasks after filtering, whereas full-population Table 16 includes differing Ns, including 1,138 weak-Qwen consultancy tasks. "FP" counts wrong-answer endorsements as population incidence, not a conditional false-positive rate. (3.2 Data; Appendix L; Table 16). As of 2026-05-26; original author research/account. ^f3
- Behavioral coding uses "a single LLM reviewer", Claude Opus, without completed human agreement checks. Some verification comparisons condition on successful verdicts; five-pairing mechanism associations are exploratory. (Appendix L Behavior-labeling method; L.8 Behavior-review reliability). As of 2026-05-26; original author research/account. ^f4

## Views

- Elasky, Nakasako and Goyal recommend considering cheaper answer–critique–judge formats and checking for critic advantage and judge verification before deployment. Those diagnostics are suggestions from five pairings, with LLM-coded behavior and substantial prompt sensitivity. ^v1

## Summary

The paper compares consultancy, proposer–critic debate and reduced dialogue formats for rewarding answers on code and ARC logic tasks. Debate improves judge labels in three of five model pairings, while two estimates are imprecise and close to zero (Table 4). The authors distinguish lack of detectable benefit from equivalence. Much of the gain appears to arise in the first critique rather than later rebuttals.

The consultancy comparator is sensitive to how the judge is instructed. A post-inspection simplification for the stronger Qwen pairing raises the single-speaker baseline and reduces debate’s advantage from 14.0 to 7.3 macro-F1 points (Appendix G). Simpler prompts hurt another family’s performance and formatting, so this is not a universal prompt recommendation. Main paired contrasts use valid-question intersections, while population error tables contain different denominators; those counts should not be pooled.

The behavioral explanation rests on one LLM reviewer, without human agreement validation. Five-pairing associations are exploratory. The headline contrasts survive correction within the main comparison family, not a correction over every exploratory analysis. The study evaluates test-time labels in verifiable domains; it does not show downstream training benefit or reliable open-ended oversight.

## Key numbers

- Five pairings; three significant main improvements; two non-equivalence null results (Table 4, Appendix B).
- Qwen debate advantage 14.0 to 7.3 macro-F1 points after judge-prompt change (Appendix G).

## Methods and limits

- Prompt inspection/tuning, task-filter populations and LLM-only behavior labeling limit mechanism claims.
- No downstream training, open-ended oversight or independently validated deployment-routing rule.
