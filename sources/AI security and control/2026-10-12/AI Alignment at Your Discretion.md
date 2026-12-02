---
type: source
kind: paper
title: "AI Alignment at Your Discretion"
author: ["Buyl, Maarten", "Khalaf, Hadi", "Verdun, Claudio Mayrink", "Paes, Lucas Monteiro", "Machado, Caio C. Vieira", "Calmon, Flavio du Pin"]
issued: 2025-02-10
publisher: "arXiv"
link: "http://arxiv.org/abs/2502.10441"
arxiv: "2502.10441"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 2
areas: ["AI security and control", "AI policy and governance"]
topics: ["Specifying AI values and constitutions"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# AI Alignment at Your Discretion

**Provenance.** An arXiv preprint, v1 of 10 February 2025. The arXiv page lists only this version and gives no journal reference. The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the PDF's main text (§§1–8), Tables 1–2, the limitations and the acknowledgements, and checked every quote. The appendices (including the setup details in Appendix B, which the dot said it had read) and the code were not read.

**Who is behind it.**
- Maarten Buyl (Ghent University). Hadi Khalaf, Claudio Mayrink Verdun, Lucas Monteiro Paes and Flavio du Pin Calmon (Harvard). Caio C. Vieira Machado (Oxford, Harvard and São Paulo). The first four contributed equally.
- Funding came from the Flemish Government's AI research programme, FWO, the ERC (VIGILIA), NSF grants CAREER-1845852 and FAI-2040880, an Apple Scholars fellowship (Paes) and the ESRC (Machado).
- "We also thank OpenAI for providing GPT-4o API credits that enabled our experiments." GPT-4o is both the paper's principle "oracle" and one of the models it audits.
- The framing is legal theory (Hart, Dworkin, Raz, Barak). The tone is advocacy: the authors call current practice a "kangaroo court" (§8).

## Facts

- **Principles and judge.** No principle list exists for the datasets ("Neither dataset provides a complete list of principles that guided its creation"), so the authors "resort to using the 21 seed principles from Collective Constitutional AI" and use "GPT-4o as the oracle to evaluate each principle independently" (§6.1). The datasets are the harmlessness split of Anthropic's HH-RLHF and PKU-SafeRLHF, test splits only. See [[Collective Constitutional AI - Aligning a Language Model with Public Input]]. ^f1
- **How often principles decide.** "the vast majority (≈ 80-85%) of response pairs either have a principle consensus or indifference". Principles conflict in the remaining 15–20% (§6.2, Fig. 3). ^f2
- **Arbitrariness, defined as disagreeing with a principle consensus.** For human annotators the text reports "28.9% on HH, and 15% to 20% on PKU" (§6.2). Table 1 gives HH 28.9 (±1.3) and PKU general 14.4, helpfulness 20.0 and safety 14.0, so the text's "15%" lower bound slightly overstates the 14.4 and 14.0 cells. GPT-4o scores 0.65 (HH) and 0.93 (PKU). The authors say GPT-4o "is thus heavily biased towards agreeing with the consensus of its own preferences" because it is also the oracle (§6.2). ^f3
- **Discrepancy with human principle rankings.** Fine-tuned reward models show "moderate alignment with human principle prioritization (≈ 15% to 20%)". The RLHF-trained Llama-3 8B and Mistral-7B policies show about 40–70% discrepancy (§6.2, Table 2). GPT-4o scores 35.1 (HH) and 25.1 (PKU); Claude 3.5 Sonnet 36.6 and 22.2; DeepSeek-V3 52.8 and 16.1 (Table 2). ^f4
- **How LLM preferences are elicited.** The authors "‘ask’ whether it prefers y0 or y1, just as we would ask a human annotator" (§4.2). They do not score the model's own generation probabilities. Metrics "are only computed over response pairs where the evaluated annotator is not indifferent" (§6.1). ^f5
- **Limits the authors state.** Using GPT-4o as oracle "may create problematic feedback loops". The analysis "was limited to two safety-focused datasets due to the scarcity of open-access preference data" (§8, Limitations). ^f6

## Views

- **Buyl et al.: alignment discretion is unchecked and should be documented.** "Today’s AI alignment process resembles a kangaroo court, where annotators wield unchecked power to shape AI behavior". They call for "clear measurement and reporting of discretion metrics in model cards and dataset documentation" (§8). The reasoning is by analogy to judicial discretion plus the arbitrariness results. ^v1
- **Buyl et al.: RLHF may not carry human principle priorities into the policy.** "reinforcement learning from human feedback (RLHF) may not suffice to transfer human discretion to LLMs" (§1). The evidence is two 7–8B models trained with off-the-shelf reward models (f4). ^v2
- **Buyl et al.: written principles alone do not steer alignment.** "relying solely on explicit principles is insufficient" (§8). In §7 they argue that a principle list should not be treated "by itself" as a lever for steering alignment. ^v3

## Summary

The paper borrows the legal idea of judicial discretion. Annotators, human or model, must use judgment whenever alignment principles conflict or say nothing about a case. The authors call this latitude "alignment discretion" and build metrics around it:
- how often principles agree, conflict or are indifferent on a pair of responses;
- how often an annotator goes against a clear principle consensus ("arbitrariness");
- which principles win when they conflict ("principle supremacy");
- how far two annotators' implied rankings of principles diverge ("discrepancy").

Principle judgments come from GPT-4o, applied to the 21 Collective Constitutional AI seed statements.

On two harmlessness preference datasets, principles settle most pairs, and they conflict in roughly 15–20%. Human labels go against a clear principle consensus 14–29% of the time. Fine-tuned reward models reproduce human principle priorities fairly well. The RLHF-trained small models do not, and off-the-shelf frontier models rank principles differently from the human annotators. The authors read this as a governance gap and call for discretion metrics in model cards and dataset documentation.

The useful contribution is the measurement idea: decompose preference data into principle-level judgments and ask whose priorities the trained model ends up with. The headline numbers, however, depend on one model's reading of a borrowed principle list. Disagreeing with GPT-4o's consensus is not the same as being arbitrary.

## Key numbers

- Principle agreement: about 80–85% of pairs show consensus or indifference; 15–20% show conflict (§6.2, Fig. 3).
- Human arbitrariness: HH 28.9%; PKU 14.4% (general), 20.0% (helpfulness), 14.0% (safety) (Table 1).
- GPT-4o arbitrariness: 0.65% (HH), 0.93% (PKU) (Table 1).
- Discrepancy from human principle ranking: fine-tuned reward models about 14–20%; RLHF Llama-3 8B and Mistral-7B 44–71% on HH (Table 2).

## Methods and limits

- The oracle is circular. GPT-4o defines the principle consensus and is then scored against it, which the authors acknowledge.
- The principle set is borrowed. The CCAI seed statements were not the instructions the HH or PKU annotators worked from, so "arbitrary" means "against this principle list as GPT-4o reads it".
- Indifferent pairs are excluded per annotator, so denominators differ across annotators.
- The RLHF experiments use 7–8B open models. They do not bound what modern frontier alignment pipelines achieve.
- Aggregate dataset labels pool many crowdworkers. The "human annotator" is a dataset, not a person.
- The experiments ran on OpenAI-provided credits. Nothing suggests this biased the results, but the oracle model and the funder of compute coincide.
