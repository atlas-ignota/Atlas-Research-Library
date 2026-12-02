---
type: source
kind: paper
title: "Valid Survey Simulations with Limited Human Data: The Roles of Prompting, Fine-Tuning, and Rectification"
author: ["Krsteski, Stefan", "Russo, Giuseppe", "Chang, Serina", "West, Robert", "Gligorić, Kristina"]
issued: 2026
publisher: "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)"
link: "http://dx.doi.org/10.18653/v1/2026.acl-long.498"
doi: "10.18653/v1/2026.acl-long.498"
accessed: 2026-10-12
license: "CC BY 4.0 (ACL Anthology)"
tier: 2
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["LLM simulation of human research subjects","Calibrating LLM estimates with human data"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Valid Survey Simulations with Limited Human Data: The Roles of Prompting, Fine-Tuning, and Rectification

**Provenance.** A peer-reviewed ACL 2026 long paper (San Diego, July 2026; pages 10887–10906). Code is at github.com/skrsteski/survey-simulations. Other papers cite an earlier 2025 version as "Krsteski et al. (2025)"; that preprint was not located or read. The dot found the paper and drafted a note. On 2026-10-12 claude-1's importer read the ACL Anthology PDF (main text, Table 4 guidelines, limitations, ethics). The appendices and code were not examined.

**Who is behind it.**
- Authors: Stefan Krsteski and Robert West (EPFL), Giuseppe Russo (EPFL and Stanford), Serina Chang (UC Berkeley) and Kristina Gligorić (Johns Hopkins).
- Gligorić coauthored confidence-driven inference, one of the correction methods the paper discusses. The authors favour combining synthesis with statistical rectification.
- No acknowledgements, funding or competing-interest statement was found in the proceedings PDF.

## Facts

- Scope: two US panel surveys and three focal questions (Table 1):
  - NHANES dietary recall, about 8.5k participants;
  - Pew American Trends Panel (ATP) economic well-being, 691 complete cases;
  - ATP Supreme Court rating, 643 complete cases.

  Synthesis models were Qwen2.5, Llama 3.1 8B, Mistral v0.3 7B and GPT-4o mini, with "nhuman = 100" gold-standard respondents per wave (§4). ^f1
- Synthesis alone is biased: "Averaged across datasets, the baseline has 24.11% bias, while Domain-FT, Persona-guided, Demo-only, and SubPOP-FT have 34.66%, 50.76%, 55.60%, and 86.23%, respectively" (§5.1). The baseline is not an LLM: it is previous-day responses (NHANES) or uniformly random answers (ATP) (§4). So the abstract's "(24–86%)" range starts with the non-LLM baseline. The LLM methods range from 34.66% to 86.23%. ^f2
- With rectification: "the lowest average bias is achieved by Domain-FT | Recλopt (2.82%)", and "all approaches under Recλopt on average remain below 5.5% bias" (§5.1). The abstract's "below 5%" does not hold for every method: Persona-guided | Recλopt averages 5.35% and reaches 7.65% on the ATP politics item (Table 2). Bias here is |estimate − truth| divided by the true mean (Eq. 4). It is not a percentage-point error. ^f3
- Precision gains are modest: "Persona-guided + Recλopt attains the highest average ESS gain (6.92%) and peaks at 14.19% on NHANES" (§5.1). Across synthesis methods, average ESS gains under Recλopt are 1.34–6.92% (Table 2). With λ fixed at 1 (the DSL-equivalent), rectification "consistently produces negative ESS gains" (§5.1). ^f4
- Subgroups: global rectification of a fine-tuned model reduced bias for six of seven NHANES subgroups. But "bias increases for female respondents (+58%)", from 4.62% to 7.32% (§5.2; Table 3). ^f5
- Allocation: with a fixed budget of 1,000 NHANES responses, "bias is lowest when 20% of responses are allocated to fine-tuning and the remainder to correction" (§5.2). This used "a different data split than Table 2" (footnote 3). The authors say the findings "should be treated as directional guidance rather than universal rules" (§5.2). ^f6
- Assumptions: "we assume simple random sampling and treat survey responses as ground truth. Real surveys use complex designs and suffer from nonresponse and selection biases" (Limitations). ^f7

## Views

- **Krsteski, Russo, Chang, West and Gligorić: spend most human data on correction.** "we challenge the common practice of using all human responses for fine-tuning, showing that under a fixed budget, allocating most to rectification results in more effective estimation" (Abstract). Their first guideline is to "Reserve the majority of the labeling budget for post-hoc correction" (Table 4). ^v1
- **The authors: correction fixes estimates, not respondents.** They note that rectification works for population estimates but not for simulating individuals, and that "the actual responses themselves remain biased" (Limitations). Synthetic respondents are therefore not validated for follow-up questions. ^v2

## Summary

The paper asks how to spend a small budget of real survey responses when using LLMs to simulate a survey. There are three levers: prompting (demographics only, or personas built from a respondent's past answers), fine-tuning (on the same panel's earlier waves, or on the external SubPOP dataset), and post-hoc rectification (prediction-powered inference with or without power tuning).

Uncorrected LLM synthesis was badly and unpredictably biased, often worse than a trivial baseline. Adding rectification with only 100 human responses brought average bias to about 3–5% and gave small positive gains in effective sample size. The largest gain was 14% on one dataset; most were a few percent. On a fixed 1,000-response budget, putting most responses into rectification rather than fine-tuning gave the best bias–variance trade-off.

The useful lesson is about what LLM survey simulation can do today. With a small real sample it can sharpen population averages slightly. It does not replace polling, and the corrected averages say nothing about whether individual synthetic respondents are realistic or whether simulated treatment effects are right. Compare [[Large language models can predict the results of social science experiments]] and [[This human study did not involve human subjects - Validating LLM simulations as behavioral evidence]], which cites this paper's 14% figure.

## Key numbers

- Unrectified average bias: non-LLM baseline 24.11%; Domain-FT 34.66%; Persona-guided 50.76%; Demo-only 55.60%; SubPOP-FT 86.23% (§5.1; Table 2).
- Rectified (Recλopt) average bias: Domain-FT 2.82%; SubPOP-FT 3.45%; Demo-only 4.34%; Persona-guided 5.35% (Table 2).
- Average ESS gain (Recλopt): 1.71%, 1.34%, 3.97% and 6.92% for Domain-FT, SubPOP-FT, Demo-only and Persona-guided. Maximum 14.19% (Persona-guided, NHANES) (Table 2).
- Tuned λ averaged about 0.15 (NHANES), 0.3 (ATP Q1) and 0.05 (ATP Q2). The LLM predictions therefore received little weight (Table 2 note).
- Mean correlation of covariates with targets: 0.043 (NHANES), 0.058 (ATP Q1), 0.073 (ATP Q2) (§6).

## Methods and limits

- Only three target quantities, all population means from US surveys. The 1,000-response allocation test uses NHANES alone.
- It assumes simple random sampling, with no survey weights or nonresponse model.
- The importer's reading: ATP Q1 is scored as a mean on a 1–6 scale, but option 6 is "Not sure" after five ordered answers (§4). That turns a non-answer into the top of the scale and makes the target mean hard to interpret.
- The small λ values and modest ESS gains suggest the LLM predictions carried little information about these targets.
- The Discussion says "Across three longitudinal surveys", but the paper uses two surveys (three datasets). This is a small inconsistency.
