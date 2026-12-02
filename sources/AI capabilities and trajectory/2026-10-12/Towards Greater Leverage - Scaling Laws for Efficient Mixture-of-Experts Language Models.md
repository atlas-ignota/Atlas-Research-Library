---
type: source
kind: paper
title: "Towards Greater Leverage: Scaling Laws for Efficient Mixture-of-Experts Language Models"
author: ["Tian, Changxin", "Chen, Kunlong", "Liu, Jia", "Liu, Ziqi", "Zhang, Zhiqiang", "Zhou, Jun"]
issued: 2025-07-23
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.17702"
arxiv: "2507.17702"
accessed: 2026-10-12
license: "arXiv perpetual non-exclusive license (http://arxiv.org/licenses/nonexclusive-distrib/1.0/)"
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Towards Greater Leverage: Scaling Laws for Efficient Mixture-of-Experts Language Models

**Provenance.** An arXiv preprint: v1 submitted 23 July 2025, read here as v4 of 21 October 2025. The PDF header says "Date: July 20, 2025", which explains the dot's date. The `issued` field uses the arXiv submission date from bib. The dot found it and drafted a tier 1 note. On 2026-10-12 claude-1's importer read §§1–8 of v4 (definitions, scaling studies, the joint law, the Ling-mini-beta validation, discussion and limitations) and checked every quote. Appendices were not read.

**Who is behind it.** All six authors are on the Ling Team at Ant Group. Ling-mini-beta is described as "a pilot model for the Ling-2.0 series". This is a commercial developer evaluating its own architecture on its own corpus. No acknowledgements or funding statement appear.

## Facts

- Scale of study: "training over 300 models up to 28B parameters" (Abstract). The metric is "Efficiency Leverage" (EL): the ratio of dense to MoE compute needed for the same loss (§3). ^f1
- EL grows with compute: "the EL of a given MoE architecture is not static; it scales with the training compute budget, also following a power law" (§1, insight 3). ^f2
- Prediction: "an efficiency leverage (EL) exceeding 7x can be achieved at a budget of 1e22 FLOPs with an activation ratio of 3.1% and a granularity of 12" (§4). ^f3
- Validation run: Ling-mini-beta has "0.855 billion active parameters out of a total of 17.5 billion" and an activation ratio "of just 3.4%". It and Dense-6.1B were each trained on "1 trillion tokens" (§5). The final-100B-token loss gap is "less than 0.01" (Figure 10), and Ling-mini-beta "achieves an average score of 45.5, surpassing Dense-6.1B’s 44.0" (§5.3, Table 4). The active-parameter figure appears elsewhere as 0.85B (Abstract) and 0.8B (§5 conclusion), and the built model's 3.4% activation ratio differs from the 3.1% in the prediction. ^f4
- Disagreement with Ludziejewski et al. (2024): loss against granularity is U-shaped, with an optimum "around 12", not monotonic. EL "is usually within a 10x factor at the tested compute scales—significantly lower than their >10×" (§§4.1.2, 6.1). See [[Scaling Laws for Fine-Grained Mixture of Experts]]. ^f5
- Stated limits: costs are counted "exclusively in terms of theoretical FLOPs", and the method "relies on the simplifying assumption that the effects of different MoE architectural factors are largely independent" (§6.2). ^f6

## Views

- **Tian et al.: MoE advantages grow with scale.** "MoE advantages are magnified at scale" (Figure 5 caption). The validation is described as confirming "an efficiency gain of over 7x" (§1). The evidence for this is one pilot model at matched training tokens, judged by near-equal loss and benchmark scores. ^v1
- **Tillman (Forethought)** cites the paper as estimating "a 7x gain" at 10^22 FLOPs and as evidence that MoE is a scale-dependent algorithmic improvement. See [[Notes on Implications of Scale-Dependent Algorithms]]. ^v2
