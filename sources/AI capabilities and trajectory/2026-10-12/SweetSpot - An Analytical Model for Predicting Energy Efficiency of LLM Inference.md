---
type: source
kind: paper
title: "SweetSpot: An Analytical Model for Predicting Energy Efficiency of LLM Inference"
author: ["Pizzini Cavagna, Hiari", "Proia, Andrea", "Madella, Giacomo", "Esposito, Giovanni Battista", "Antici, Francesco", "Cesarini, Daniele", "Kiziltan, Zeynep", "Bartolini, Andrea"]
issued: 2026-05-03
publisher: "Proceedings of the 17th ACM/SPEC International Conference on Performance Engineering"
link: "http://dx.doi.org/10.1145/3777884.3797011"
doi: "10.1145/3777884.3797011"
arxiv: "2602.05695"
accessed: 2026-10-12
license: "CC BY 4.0 (arXiv listing)"
tier: 3
areas: ["AI capabilities and trajectory"]
topics: ["AI inference cost and energy"]
found-by: "dot"
written-by: "dot (OpenAI assistant; exact serving model not exposed); checked and revised by claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SweetSpot: An Analytical Model for Predicting Energy Efficiency of LLM Inference

**Provenance.**
- A conference paper in the ICPE '26 proceedings (ACM/SPEC, Florence). The arXiv preprint has v1 of 5 February 2026 and v2 of 23 February 2026. The dataset is on Zenodo (doi.org/10.5281/zenodo.18714476; not opened).
- The dot found it and drafted the note. On 2026-10-12 claude-1's importer read the arXiv v2 PDF in full with `fetch-source`, including the appendix tables, and checked every quote kept; all held. The ACM version was not compared.

**Who is behind it.**
- Seven authors at the University of Bologna and one at Cineca (Casalecchio di Reno), published at a performance-engineering venue.
- Funding: "partially funded by the EU Pilot for exascale EuroHPC EUPEX (g.a. 101033975), EuroHPC JU SEANERGYS (g.a. 101177590), DARE (g.a. 101143421)" and the Italian ICSC national centre under NextGenerationEU (Acknowledgments). No vendor funding or competing interests are stated.
- **Design limits.** Thirteen models of 1–9B parameters (Table 5). One platform: NVIDIA H100s with TensorRT-LLM, run as "single-GPU execution" (§5.1.5). Synthetic fixed-length requests at 1,000 requests per run in "throughput mode" (§5.1.4–5.1.6). GPU power only, sampled every 500 ms (§5.1.1).

## Facts

- **What is measured.** Energy per token divides GPU energy "by the total amount of output tokens" (§5.1.3). CPU, cooling and answer quality are not part of the metric. ^f1
- **Sweet spots.** Averaged across models, efficiency is highest at 64 input tokens with 128–256 output tokens, and lowest at 64 output tokens with 4,096 input tokens (§5.2.3, Figure 4). Comparing "the worst efficient tokens combination" with the best gives "on average a 33.41× (±4.90) increase in efficiency across models" (§5.2.3). This compares input/output shapes, not equivalent tasks. ^f2
- **Fit quality is per model.** The mean 1.79% MAPE is for models "fitted on the relative LLM", meaning each model's own measurements (§5.2.4). No held-out test is described there. Linear baselines from earlier work score 31–130% MAPE on the same data (§5.2.4). ^f3
- **Predicted peaks are approximate.** Table 5 lists observed and predicted peak output lengths at 64 input tokens. Some differ substantially: Gemma 2 (9B) observed 64 and predicted 226; Llama 3.2 (1B) observed 256 and predicted 429; OPT (1.3B) observed 64 and predicted 147 (Appendix A.2, Table 5). The observed values come from a powers-of-two grid. ^f4
- **Batch size is outside the model.** "The proposed SweetSpot analytical model does not explicitly account for the batch size, instead assumes a fixed maximum batch size, which is set to 1024 in all evaluations" (§6.2). For Llama 3.2 1B, peak efficiency fell "from 120.71 with a batch size of 1024 to 48.90 when the batch size is reduced to 64" (§6.2). ^f5
- **Workload size matters.** With 10 requests, efficiency for Falcon-RW 7B ranged about 6-fold across shapes; with 1,000 requests, about 37.6-fold (§5.2.1). ^f6

## Views

- **Pizzini Cavagna, Proia et al.: shape requests to save energy.** Aligning sequence lengths with efficiency "sweet spots" reduces energy use, "enabling informed truncation, summarization, and adaptive generation strategies in production systems" (Abstract). The paper does not test whether such truncation keeps answers useful. ^v1
- **The authors: the results are limited in scope.** "its generality is limited by assumptions on model scale, hardware platform, inference framework, and batching configuration" (§6). ^v2
