---
type: source
kind: paper
title: "Benchmarking Debiasing Methods for LLM-based Parameter Estimates"
author: ["de Pieuchon, Nicolas Audinet", "Daoud, Adel", "Jerzak, Connor Thomas", "Johansson, Moa", "Johansson, Richard"]
issued: 2025
publisher: "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing"
link: "http://dx.doi.org/10.18653/v1/2025.emnlp-main.1000"
doi: "10.18653/v1/2025.emnlp-main.1000"
accessed: 2026-10-12
license: "CC BY 4.0 (ACL Anthology)"
tier: 3
areas: ["Epistemics and persuasion", "AI capabilities and trajectory"]
topics: ["Calibrating LLM estimates with human data"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Benchmarking Debiasing Methods for LLM-based Parameter Estimates

**Provenance.**
- What it is: a peer-reviewed EMNLP 2025 main-conference paper (Suzhou, November 2025; pages 19757–19772). Datasets and LLM annotations are on Hugging Face (nicaudinet/llm-debiasing-benchmark). Code is at github.com/nicaudinet/llm-debiasing-benchmark.
- How it was found and checked: the dot found it and drafted a note. On 2026-10-12 claude-1's importer read the ACL Anthology PDF (main text, limitations, acknowledgments, Appendices A–I text). The figures by dataset and the code were not examined.
- Tier: lowered from the dot's tier 2 to tier 3, because the paper is a narrow NLP-annotation benchmark.

**Who is behind it.**
- Authors: Nicolas Audinet de Pieuchon, Moa Johansson and Richard Johansson (Chalmers and the University of Gothenburg), Adel Daoud (Chalmers and Linköping) and Connor T. Jerzak (UT Austin). They are computational social scientists and NLP researchers.
- Funding: the Wallenberg AI, Autonomous Systems and Software Program – Humanity and Society (WASP-HS), funded by the Marianne and Marcus Wallenberg Foundation and the Marcus and Amalia Wallenberg Foundation. Compute came from Sweden's NAISS (Acknowledgments).
- No competing-interest statement. The authors did not develop either method they compare.

## Facts

- Design: PPI and DSL are compared "across four datasets and four annotation procedures" (§1). The annotation procedures are BERT, DeepSeek v3, Phi-4 and Claude 3.7 Sonnet. The downstream task is always "the coefficients of a binary logistic regression" (§3). ^f1
- Expert-label minimum: "We use a minimum of 200 expert annotations (below that threshold, debiasing methods became unstable)", with 250 repetitions per setting (§3). ^f2
- Results: "DSL exhibits a significantly lower sRMSE than both PPI and θ† for almost all data points". But on the Misinfo-general dataset, DSL "performs worse than both PPI and θ† for all samples" (§4). Removing "highly collinear features" greatly improved DSL on that dataset (§4; Appendix G). ^f3
- Error metric: sRMSE scales each coefficient's error by the matching coefficient of the reference model fitted on all expert labels (§3; Appendix B). Reference coefficients near zero would therefore inflate the metric. That last point is the importer's reading, not the authors'. ^f4
- Cost illustration: "Expert labeling on Amazon Mechanical Turk currently averages $0.10 per label as of 2025". On that basis, LLM labelling of 10,000 documents costs about as much as 2 (Phi-4) to 105 (Claude 3.7 Sonnet) expert labels (§4). The $0.10 figure is cited from an industry web guide. ^f5

## Views

- **Audinet de Pieuchon et al.: report both methods.** "While DSL outperforms PPI on most datasets, its performance is more inconsistent across them; therefore, we recommend reporting results from both methods until DSL's potential variability is better understood" (§5). They encourage researchers to use debiasing rather than LLM labels alone. Their caveat is that the experiments cover only logistic regression on four short-text English and German datasets, and treat expert labels as ground truth (Limitations). ^v1
