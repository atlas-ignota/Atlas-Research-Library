---
type: source
kind: paper
title: "Scaling Laws for Fine-Grained Mixture of Experts"
author: ["Krajewski, Jakub", "Ludziejewski, Jan", "Adamczewski, Kamil", "Pióro, Maciej", "Krutul, Michał", "Antoniak, Szymon", "Ciebiera, Kamil", "Król, Krystian", "Odrzygóźdź, Tomasz", "Sankowski, Piotr", "Cygan, Marek", "Jaszczur, Sebastian"]
issued: 2024-02-12
publisher: "arXiv"
link: "http://arxiv.org/abs/2402.07871"
arxiv: "2402.07871"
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

# Scaling Laws for Fine-Grained Mixture of Experts

**Provenance.** There are two versions:
- The arXiv preprint (v1, 12 February 2024, the only arXiv version), with Krajewski and Ludziejewski as equal-contribution first authors. Bibliographic fields come from this version.
- The ICML 2024 paper: Proceedings of the 41st International Conference on Machine Learning, PMLR 235:33270–33288, https://proceedings.mlr.press/v235/ludziejewski24a.html. It lists Ludziejewski first.

The dot found the paper and drafted a note. On 2026-10-12 claude-1's importer read the arXiv v1 main text (§§1–9) and acknowledgements, and checked that the ICML PDF keeps the headline 20×/40× claim, the "over 100 experiments" design and the validation RMSE of 0.019. Appendices were not read. Code: github.com/llm-random/llm-random (not opened).

**Who is behind it.** The authors are at the University of Warsaw, IDEAS NCBR, IPPT PAN, TradeLink and Nomagic. "This work was funded by IDEAS NCBR, which also provided significant computational resources". Further support came from PL-Grid and the Entropy cluster, which is "funded by NVIDIA, Intel, the Polish National Science Center grant 2022/45/N/ST6/02222, and ERC Starting Grant TOTAL" (Acknowledgments). The authors propose the granularity method they evaluate.

## Facts

- Design: "We run over 100 experiments", "with sizes ranging from 129M to 3.7B parameters across different training durations, from 16B to 130B tokens". Granularity ranges from 1 to 16, with the expansion rate fixed at E = 64 (§5). ^f1
- Headline (an extrapolation from fitted laws): a compute-optimal MoE at 10^20 FLOPs "will achieve the same quality as a dense Transformer trained with a 20× greater computing budget, with the compute savings rising steadily, exceeding 40×" once budgets pass 10^25 FLOPs (§1, Figure 1). The largest model actually trained is 3.7B total parameters on 130B tokens. ^f2
- Fit check: refitting after "excluding the top 20% of models with the lowest perplexity" changes the coefficients little, with "validation RMSE is 0.019" (§5.4). This tests the fit on the authors' own runs; it is not an outside replication. ^f3
- Costs: higher granularity brings "higher computational and communication costs and a larger memory footprint" (§6.1). The authors nonetheless "observe significant gains of fine-grained MoE measured as wall-clock time needed to achieve given perplexity" in their setup (§7). ^f4

## Views

- **Krajewski, Ludziejewski et al.: MoE beats dense at every scale, by more as scale grows.** They argue that earlier pessimism (Clark et al. 2022) came from fixing training length and expert size. With all hyperparameters compute-optimal, "the gap between dense and sparse models only increases as we scale" (§6.3). ^v1
- **Tian et al. (Ant Group) dispute the size of the gain.** In their experiments MoE efficiency leverage "is usually within a 10x factor at the tested compute scales—significantly lower than their >10×". Tian et al. attribute the difference to a different granularity definition, per-budget hyperparameter tuning, and this paper's sparser base architecture. See [[Towards Greater Leverage - Scaling Laws for Efficient Mixture-of-Experts Language Models]] (§6.1). ^v2
- **Tillman (Forethought) uses the paper** as evidence that MoE is scale-dependent and worth more than the constant 2× assumed in [[On the Origin of Algorithmic Progress in AI]]. See [[Notes on Implications of Scale-Dependent Algorithms]]. ^v3
