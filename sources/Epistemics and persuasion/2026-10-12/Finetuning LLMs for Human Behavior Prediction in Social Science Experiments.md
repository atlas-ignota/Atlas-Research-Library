---
type: source
kind: paper
title: "Finetuning LLMs for Human Behavior Prediction in Social Science Experiments"
author: ["Kolluri, Akaash", "Wu, Shengguang", "Park, Joon Sung", "Bernstein, Michael S."]
issued: 2025
publisher: "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing"
link: "http://dx.doi.org/10.18653/v1/2025.emnlp-main.1530"
doi: "10.18653/v1/2025.emnlp-main.1530"
arxiv: "2509.05830"
accessed: 2026-10-12
license: "CC BY 4.0 (ACL Anthology; arXiv listing also CC BY 4.0)"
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

# Finetuning LLMs for Human Behavior Prediction in Social Science Experiments

**Provenance.**
- What it is: a peer-reviewed EMNLP 2025 main-conference paper (Suzhou, November 2025; pages 30096–30111). The preprint is arXiv 2509.05830, first posted 6 September 2025. Data, models and code are released at stanfordhci.github.io/socrates.
- How it was found and checked: the dot found it and drafted a note. On 2026-10-12 claude-1's importer read the ACL Anthology PDF (main text, limitations, ethics statement, acknowledgements). It also checked the abstracts on the ACL landing page and the arXiv page. The appendices, data and models were not examined.
- Version conflict: the ACL Anthology landing-page abstract says the strongest model's predictions are "36%" more aligned than its base model and beat GPT-4o "by 15%". The proceedings PDF and the arXiv abstract say "26%" and "13%", which match Table 2 (26.3% and 13.2%). This note follows the PDF.
- The PDF misspells the first author as "Akaaash". The ACL and arXiv records use "Akaash".

**Who is behind it.**
- Authors: Akaash Kolluri and Shengguang Wu (equal contribution), Joon Sung Park and Michael S. Bernstein, all of Stanford University. Park and Bernstein are known for "generative agents" and agent simulations of people.
- Funding (Acknowledgments): the Stanford Institute for Human-Centered Artificial Intelligence, Google, AXA, SCB X, Hanwha and American Express.
- No competing-interest statement.
- Stance: the authors are building and releasing the simulator they evaluate, and they recommend fine-tuning.

## Facts

- Dataset: SOCSCI210 has "2.9 million responses from 400,491 participants in 210 open-source social science experiments" (Abstract). All come from the NSF-funded TESS programme, run on nationally representative US samples (§1, §3.3). ^f1
- Unseen-study test: "we split 170 studies as our train-studies and 40 studies as test-studies" (§5.3). ^f2
- Distribution fit on unseen studies (Table 2): fine-tuned Qwen2.5-14B reached a Wasserstein distance of 0.151, against 0.205 for its base model and 0.174 for GPT-4o. The text says this reflects "relative gains of 30.1% and 26.3% from fine-tuning" for LLaMA3-8B and Qwen2.5-14B (§5.3). Lower distance means a better match to the human response distribution for each condition. It is not a direct measure of treatment-effect accuracy. ^f3
- Accuracy trade-off: for Qwen2.5-14B, individual-response accuracy fell from 72.9 (base) to 69.5 after SFT. DPO gave the best accuracy (74.0) but a worse distance (0.181) (Table 2). The authors: "although distributional alignment improves for unseen studies, response-level accuracy does not necessarily increase" (§5.3). ^f4
- Untuned baselines vs chance: the base open models (0.219 for LLaMA3-8B, 0.205 for Qwen2.5-14B) did slightly worse on distribution distance than the "Uniform Guess" bound of 0.203. The "Empirical Best" bound is 0.125 (Table 2). ^f5
- The 71% headline: "when predicting heldout conditions, our finetuned model with reasoning improves by 71% in estimating response distributions relative to the base model" (§5.4). This is LLaMA3-8B (0.219 to 0.063) on a "75% train / 25% held-out" split of conditions within the same studies (Table 3). It does not test new studies. Held-out outcomes improved 49%. ^f6
- Pilot data: "with just 10% of the data, accuracy rises from 71% to 75% (a 13% relative error reduction)" on unseen participants in seen studies (§5.5). ^f7
- Subgroups: after fine-tuning, demographic parity difference fell; "across all demographic categories, parity is reduced by 10.5%" (§5.6). The abstract says 10.6%. ^f8
- Scope: "it contains only representative samples of the U.S. population for closed-form questions. We do not evaluate the generalization of our training to nonU.S. populations or to open-form questions" (Limitations). ^f9

## Views

- **Kolluri, Wu, Park and Bernstein: fine-tune on your own experimental data.** "Given the strong generalization we observe, we recommend that researchers begin finetuning on their existing datasets to yield more accurate and useful simulations" (§6). Their argument is that distribution fit matters more than individual accuracy, because "all statistics depend on the underlying distribution of the responses to outcome questions under each condition" (§3.2). ^v1
- **The authors: beware overconfidence.** The ethics statement warns that fine-tuning "may also lead users to become overconfident in the results" and advises verifying outputs before real-world use. ^v2

## Summary

The authors turned 210 TESS survey experiments (about 2.9 million responses from about 400,000 US participants) into a standard format for fine-tuning: persona, condition, outcome question, response. They then fine-tuned LLaMA3-8B and Qwen2.5-14B ("Socrates" models) with SFT, SFT with GPT-4o-mini-generated reasoning traces, and DPO. These were compared with prompted GPT-4o.

On 40 held-out studies, SFT brought each condition's predicted answer distribution closer to the human one. The Qwen model beat prompted GPT-4o by 13% on Wasserstein distance. Individual-level accuracy did not improve with SFT; DPO was best on that metric. Generalisation was much stronger within studies: training on 75% of a study's conditions and predicting the rest improved distribution fit by 71%, beating the "empirical best" bound set by a resampled human sample. Fine-tuning on 10% of a study's participants was enough for most of the gain on the remaining participants.

The key point is the gap between what is measured and what users want. The paper measures how well simulated answers match real ones condition by condition. It does not directly report how accurately the models predict treatment effects or rank interventions. Compare [[Statistical realism is not evidence that LLMs can estimate treatment effects in social science experiments]], which finds that better response fit can coexist with worse effect estimates. Still, the paper shows that cheap domain fine-tuning can produce better US-population simulators. Such tools would be available to campaigners and defenders alike.

## Key numbers

- 210 studies, 1,194 conditions, 1,197 outcomes, 5,998 unique stimuli, 400,491 participants, 2.9M responses. Mean study size 1,907 (§3.3).
- Unseen studies, Wasserstein distance (lower is better): GPT-4o 0.174; Qwen base 0.205, SFT 0.151, DPO 0.181; LLaMA base 0.219, SFT 0.153. Uniform guess 0.203; empirical best 0.125 (Table 2).
- Unseen studies, accuracy: Qwen base 72.9, SFT 69.5, DPO 74.0. GPT-4o 72.9 (Table 2).
- Held-out conditions (LLaMA3-8B): distance 0.219 to 0.063 with SFT plus reasoning (−71.2%); empirical best 0.090. Held-out outcomes: 0.224 to 0.114 (−49.0%) (Table 3).
- Demographic parity difference reduced 10.5% (§5.6).

## Methods and limits

- The main metric is per-condition distribution fit. Treatment-effect accuracy and the ranking of interventions are not reported directly.
- All data are US, TESS, closed-form (ordinal or binary) outcomes. Many TESS studies are published, so leakage into pretraining is possible. The paper does not test for it.
- The 71% within-study result needs data from the same study, so it is closer to imputation than to forecasting a new experiment.
- Reasoning traces were generated by GPT-4o-mini and did not consistently help.
- Small internal inconsistencies: DPO accuracy is given as 73.9% in the text and 74.0 in Table 2; parity reduction is 10.5% in the text and 10.6% in the abstract.
