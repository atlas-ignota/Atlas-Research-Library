---
type: "source"
kind: "post"
title: "An Inference Verification Prototype — Stage 1"
author: ["Amodo Design"]
issued: "2026-06-29"
publisher: "Amodo Design Notes"
link: "https://amododesign.com/notes/2026-06-29-inference-verification-prototype/"
accessed: "2026-10-14"
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI workload verification and covert compute"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# An Inference Verification Prototype — Stage 1

**Provenance.** Original Amodo notebook, read by tracing the later tap pilot backward. Read architecture, methodology, results, threshold discussion and conclusions. [Code](https://github.com/Amodo-Design/Inference-Recomputation-Prototype) was not run. Related September reports are separate works, linked below.

**Who is behind it.** Amodo engineers report their own DiFR implementation and selected dishonest-model tests. This is developer-run attack testing with an engineering vendor's interest in successful verification, rather than an independent adversarial campaign.

## Facts

- An eight-H100 SXM server is split into four prover and four verifier GPUs. Testing covers "37,500 prompt runs across 6 different prover-verifier pairs" (Deployment Server; Testing Results). June 2026; original experiment. ^f1
- Compared pairs include model-family/size substitutions, an appended-domain fine-tune and a trigger-conditioned append fine-tune (Testing Methodology). The report says "This demo ignores completeness" (Background). June 2026; original scope. ^f2
- A static τ=0.1 threshold rejects many honest Qwen outputs; wrong-model outputs shorter than five tokens can pass (Figs.8–11). Thresholds must be set "empirically for each model" (Testing Results). June 2026; original threshold analysis. ^f3
- Checking only after response completion lets long outputs appear temporarily in the chat UI even when verification fails (Limitations). The report says outputs are "temporarily visible". June 2026; original release-path disclosure. ^f4

## Views

- Amodo argues that token-DiFR can identify the tested model substitutions and selected post-training changes, while explicitly stating that its attack coverage is limited (Conclusions). ^v1

## Summary

The prototype integrates reference-model verification into an ordinary chat application. The prover commits prompts, outputs and sampling settings; the verifier recomputes token probabilities using the declared model and compares a clipped average deviation score with a threshold. This tests whether the observed response is consistent with the agreed model and execution settings.

The selected dishonest models include different model families, different sizes within a family and fine-tunes that append a string either unconditionally or on a trigger. The trigger-conditioned model can differ from the reference even on prompts without the trigger, so some dormant modifications are detectable in these tests. The paper does not show that every latent backdoor changes the checked probability distribution enough to be found.

Calibration is consequential. A single threshold borrowed from an earlier experiment caused honest rejection, and short answers can coincide across different models. The text uses inconsistent false-negative terminology; the relevant events are an honest response being rejected and a dishonest model being accepted. Averaged deviation also does not itself establish that all model weights match.

The demonstration provides useful adversarial examples and integration experience. It does not account for unused compute, omitted requests or covert learning alongside valid inference. It also lacks an independent physical measurement path. Later reports improve the ledger architecture, resource measurement and capture boundary; this initial result should be read as an implemented response-consistency test with selected attacks.

## Key numbers

- Eight 80 GB H100 SXMs; four per side; 37,500 prompt runs/six pairs (f1).
- Initial τ=0.1 and clipping Δmax=10 (Testing Methodology); short-output issue below five tokens (f3).
- September's [[Scaling Recomputation Inference Verification]] supplies a more carefully defined 2–8× resource ratio than this post's utilization-based preliminary claim.

## Methods and limits

Open WebUI/vLLM/FastAPI integration, seeded PromptBench inputs, selected LoRA-trained attack models and a static decision threshold. No completeness guarantee, broad adaptive attacker, production prevalence calibration or independent red team. The later [[Fitting a Network TAP to our Inference Verification Prototype]] changes the capture boundary.
