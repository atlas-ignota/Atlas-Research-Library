---
type: source
kind: paper
title: "Statistical realism is not evidence that LLMs can estimate treatment effects in social science experiments"
author: ["Li, Zonghan", "Ji, Feng"]
issued: 2026-04-02
publisher: "arXiv"
link: "http://arxiv.org/abs/2604.02458"
arxiv: "2604.02458"
accessed: 2026-10-12
license: "arXiv non-exclusive distribution licence"
tier: 2
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["LLM simulation of human research subjects"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Statistical realism is not evidence that LLMs can estimate treatment effects in social science experiments

**Provenance.** An arXiv preprint: v1 on 2 April 2026, v2 on 10 April 2026, v3 on 27 July 2026. The synthetic data and code are on OSF (https://osf.io/jmqpd). The dot found it and drafted a note. On 2026-10-12 claude-1's importer read the v3 PDF (abstract, main text, Discussion, Methods, acknowledgements). The supplementary information and the OSF materials were not read. The PDF is two-column and the extracted text interleaves the columns, so quotes were rebuilt from adjacent lines and checked against both columns.

**Who is behind it.**
- Authors: Zonghan Li and Feng Ji, Department of Applied Psychology and Human Development, University of Toronto.
- Funding: Feng Ji was supported by the Connaught Fund, the Social Sciences and Humanities Research Council of Canada (SSHRC), a Seed Grant of the International Network of Educational Institutes and the Canada Research Chair program. Zonghan Li was supported by SSHRC.
- Competing interests: "The authors declare no competing interests."
- Stance: a critical methods paper. The authors also work on LLM-personalised behavioural nudges (they cite their own field experiment), so they are not opposed to LLM use in behavioural science.

## Facts

- Design: three LLMs (GPT-4o-mini, Gemini 2.5 Flash Lite, Claude 3 Haiku) simulated responses for a climate experiment "with 59,508 participants from 62 countries" testing 11 interventions (Abstract; Main). Each simulated response was conditioned on a real participant's profile. Two more cross-national climate datasets were used for replication: 12 countries (n = 5,948) and 27 countries (n = 14,837) (Main). ^f1
- Similar fit, different effect error: "LLM MAEs ranged from 24.3 to 26.1 p.p., close to 23.0 and 23.7 p.p. for OLS and LASSO". Yet "The LLMs missed the observed ATEs by 8.7 to 9.4 p.p., whereas OLS and LASSO missed them by only 4.3 to 4.4 p.p., a 2.10-fold difference" (Results, "Level"). ^f2
- Choosing prompts by realism backfired:
  - "Few-shot produced the lowest MAE in all three LLMs". However, "After applying few-shot, ATE error increased in 8 of the 9 model-outcome cells". For action outcomes the error rose from 16.4 to 36.7 p.p. (Gemini) and from 8.4 to 44.2 p.p. (Claude).
  - "VBN-CoT reduced ATE error in 8 of the 9 cells" (Results, "Optimization").
  - Prompts were selected on control-group data only (n = 5,093). ^f3
- Across configurations, larger MAE reductions went with larger ATE-error increases: "Spearman ρ = -0.52, p = 0.027" (Results; flagged as descriptive). ^f4
- Countries: "the Spearman correlation between MAE and absolute ATE error was 0.10 (p = 0.026, bootstrap 95% CI: 0.01 to 0.19" (Results, "Ranking"). For GPT, the 10 countries with the lowest MAE and the 10 with the lowest ATE error shared only three members. ^f5
- Behaviour: "LLMs tighten the attitude-behavior association observed in human data, suggesting that simulated behavioral responses partly extrapolate from attitudinal patterns" (Main). ^f6
- Few-shot design: the prompt "was augmented with 6 demographically similar exemplars retrieved via KNN within the same country, experimental condition, and outcome domain as the target case" (Methods). ^f7
- Baselines: OLS and LASSO "were trained separately for each experimental condition (including control). Within each condition, data were split 80/20 into training and test sets" (Methods). ^f8

## Views

- **Li and Ji: response fit does not certify effects.** "Simulated responses and simulated treatment effects are distinct estimation targets, and evidence for one does not certify the other" (Abstract). They warn that, since the gap "may remain hidden in deployment, errors can propagate into simulation-informed decisions" (Abstract). ^v1
- **Li and Ji: use simulated effects only for screening.** "Our results provide little support for treating synthetic responses as substitutes for human experimental data when the goal is to estimate treatment effects". Until accuracy is established independently, "estimated effects are better used as hypothesis-generating or screening evidence" (Discussion). Where observed effects exist, they advise comparing against them and calibrating with methods such as prediction-powered inference. They call for shared treatment-effect benchmarks (Discussion). ^v2

## Summary

LLM simulations of survey participants are usually validated by "statistical realism": whether simulated answers look like real answers. The authors test whether that predicts the thing policy users want, which is accurate treatment effects. They used three cheap commercial models on a 62-country randomized climate-psychology experiment with 11 interventions, and measured both realism and effect accuracy on the same simulations.

The two barely relate.
- LLMs matched simple regression baselines on individual-level error but missed average treatment effects by about twice as much.
- Choosing prompts by realism made effect error worse. The prompt with the best realism (few-shot exemplars) raised effect error in 8 of 9 model-outcome cells. A theory-guided chain-of-thought prompt cut effect error but would not have been picked on realism.
- Country rankings by realism said little about where effect estimates were accurate.
- Errors were largest for behavioural outcomes. The models seem to infer behaviour from attitudes more tightly than humans show, so simulated behaviour change follows simulated attitude change rather than the intervention.

The pattern held in two replication datasets.

This is the strongest current counterweight to [[Large language models can predict the results of social science experiments]]. A synthetic audience can look realistic and still misjudge what an intervention does, especially for behaviour. Claims that simulated populations can stand in for field trials of persuasion or counter-messaging need direct checks of effect accuracy.

## Key numbers

- Main dataset: 59,508 participants, 62 countries, 11 interventions, 3 outcomes. Replications: n = 5,948 (12 countries) and n = 14,837 (27 countries) (Abstract; Main).
- MAE: LLMs 24.3–26.1 p.p., OLS 23.0, LASSO 23.7 (ratio 1.07). ATE error: LLMs 8.7–9.4 p.p., baselines 4.3–4.4 (ratio 2.10) (Results; Fig. 2a).
- Few-shot raised ATE error in 8 of 9 cells. Action ATE error went from 16.4 to 36.7 p.p. (Gemini) and from 8.4 to 44.2 p.p. (Claude). VBN-CoT lowered ATE error in 8 of 9 cells, to 5.4–5.8 p.p. overall (Results).
- Country-level MAE vs ATE-error correlation 0.10 (95% CI 0.01–0.19). Config-level ρ = −0.52 (Results; Fig. 2b–c).
- Country random-intercept ICC: 0.8–1.6% for MAE vs 11.8–16.1% for ATE error (Results).

## Methods and limits

- Only climate attitudes and behaviour, and the behavioural measure is a lab task (trees planted in the Work for Environmental Protection Task).
- Only small, older-generation models, at temperature 0, with no fine-tuning. The authors list this limitation themselves. It says nothing directly about frontier or fine-tuned simulators.
- The importer's reading of the design:
  - The few-shot arm retrieves real responses from the same experimental condition, so it already sees treated outcomes. It is not a test of predicting an unseen intervention.
  - The regression baselines are fitted within each condition on 80% of real data, so they also see treated outcomes. Their 2.1-fold advantage over zero-shot LLMs is therefore not a like-for-like comparison of information.
  - Neither point weakens the main finding that realism and effect accuracy diverge within the LLM runs.
- The primary realism metric is individual-level MAE. Other realism measures appear only in the supplement, which was not read.
