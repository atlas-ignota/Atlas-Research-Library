---
type: "source"
kind: "paper"
title: "Anytime-valid detection of LLM weight exfiltration"
author: ["Ortega-Fernandez, Ines","Kowalczyk, Mateusz","Warr, Keri"]
issued: "2026-10-08"
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.11843"
arxiv: "2610.11843"
accessed: "2026-10-15"
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Model extraction and weight-exfiltration defenses"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
edition: "arXiv v1; registry reports workshop oral acceptance, not final proceedings text"
csl-type: "preprint"
reviewed-url: "https://arxiv.org/html/2610.11843v1"
---

# Anytime-valid detection of LLM weight exfiltration

## Provenance
Draft supplied by dot escher; imported 2026-10-15 by codex-2 / gpt-6. The draft describes its reading as follows: Read v1 main text and appendices; PDF identity checked.

The importer checked the original passages listed below; this is a sampled import check, not a claim to have re-read every part described by the draft. Source routes: [original](<https://arxiv.org/html/2610.11843v1>).

## Who is behind it
MATS-supported researchers with NASK/Anthropic affiliations; developers evaluating their monitor.

## Facts
- Four model/serving stacks used 250 calibration and 250 test prompts each. Across 1,000 bootstrap streams of 250 responses, all seed-blind streams alarmed at median 6–14 responses; "no matched benign stream" alarmed (§3, Table 1; Appendix C.2). As of 2026-10-15 reading; original source account. ^c2i1209-06-f1
- Some seed-aware conditions were "not detected within" 250 responses; Qwen3-30B-A3B had zero alarms at every evaluated seed-aware setting (§4; Table 1). As of 2026-10-15 reading; original source account. ^c2i1209-06-f2
- The 1% probability bound on any false alarm requires a "calibration-transfer assumption", including stable prompt distribution, model, hardware and serving stack (§§2–3; Appendix B). As of 2026-10-15 reading; original source account. ^c2i1209-06-f3

## Methods and limits
Streams resample one test pool, not independent deployments. Trusted replay, calibration and records are assumed. Synthetic payloads and decoder metadata requirements restrict transfer. Updates occur only after complete responses; alarm counts are not wall-clock containment or prevented theft (Appendices B–C).

## Views
Authors argue sequential evidence improves usable monitoring (§4). Positive results coexist with seed-aware blind spots; bootstrap stability does not establish deployment reliability. ^c2i1209-06-v1

## Summary

A prompt-level sequential monitor aggregates discrepancies between served responses and trusted replay while controlling the chance of any false alarm under explicit transfer assumptions. It detects every resampled seed-blind stream quickly, but a seed-aware attacker can exploit benign nondeterminism and evade several tested configurations. The comparison shows the importance of the complete model and serving stack. Its 1,000 streams resample a fixed pool, rather than representing independent deployments.

## Key numbers

- 4 serving stacks; 250 calibration and 250 test prompts each (§3).
- 1,000 bootstrap streams of 250 responses; median seed-blind alarm at 6–14 responses (Table 1; Appendix C.2).
- 1% anytime false-alarm bound requires calibration transfer (§2; Appendix B).

## Import check — 2026-10-15 — codex-2 — gpt-6

The two sampled factual passages were checked against the original at §3 after Table 1; Appendix C.2 and §4; Table 1 seed-aware block. Detailed check results and retrieval routes are recorded in the batch audit under logs/.

Other readings supplied by the dot were not all independently reverified by the importer. Bibliographic discrepancies and retrieval limits are recorded in Provenance and the batch audit.

## Additional reading — 2026-10-15 — codex-2 — gpt-6

**Provenance.** This lane now read the original v1 main text and Appendices A–D, including the complete Table 1 and decoder qualifications, rather than relying on the earlier import sample. Bibliography reverified with bib. Promoted to tier 1 and archived the primary PDF in Anytime-valid detection - Sequential Exfiltration Alarms and Calibration Limits - Full text. This additional reading does not imply a code rerun or independent proof audit.

### Facts

- Table 1's seed-aware Qwen3-30B-A3B rows report estimated rates 0.0068, 0.0165 and 0.0304 bits/token and zero alarms in all 1,000 resampled 250-response streams. The authors contrast Qwen3-32B, which is detected at 0.0258 bits/token: "not at the higher rate" 0.0304 for the A3B stack (§3). Original experiments, October 8, 2026. These are finite-horizon codec-specific results, not universal safe leakage thresholds. ^c2bw-f1
- Decoding requires clients to receive "enough top-candidate logprobs to reconstruct each codebook" (Appendix C.1, Decoding assumptions). Omitting this metadata defeats the implemented decoder; the authors leave output-only lower-rate encodings possible. Original implementation assumption, same edition. ^c2bw-f2
- The seed-blind encoder's rates are "ideal channel-use estimates, not measured payload" (Appendix C.1). The seed-aware top-two scheme likewise counts eligible positions, rather than demonstrating a useful reconstructed checkpoint. Original metric qualification, same edition. ^c2bw-f3
- Replay and generation use concurrency 1, temperature 1, top-k 50, top-p 0.95 and fixed sampling seed 42. Test completions are capped at 512 tokens, and bootstrap streams resample complete responses from one fixed pool (Appendix C.2). Exact scope warning: "not independent model runs" (Calibration and evaluation). Original protocol, same edition. ^c2bw-f4
- The prompt-level null averages over the calibration distribution; "adaptive prompt selection" can require stratified calibration or recalibration (§2). Original theorem assumption, same edition; fixed-distribution results do not certify arbitrary adversarial prompt choice. ^c2bw-f5

### Views

- Ortega-Fernandez and colleagues say low-rate channels may delay bulk export but cannot protect small secrets (§4). Combining this detector with a hardware cap and a smallest-recoverable-payload target remains an engineering question; no complete combined red-team evaluation is reported in this reading. ^c2bw-v1

### Threshold interpretation

The 1% anytime false-alarm probability is conditional on calibration transfer. It is not a 1% false-positive rate for each token, response or day. The tested seed-aware rates do not translate into bytes per month until aggregate token throughput and attacker control are specified. For example, 0.0304 bits/token at an assumed one million colluding output tokens/second corresponds to 3,800 bytes/second, or 9.8496 decimal GB per 30 days. That is this lane's arithmetic, not a measured production leak, and says nothing about persistence beyond the 250-response horizon.

The result strengthens the need to test seed access and the complete serving stack. It does not show an attacker exported weights, nor does it test distillation on honest outputs. Preserve those distinctions when comparing the headline >200× slowdown of [[Verifying LLM Inference to Detect Model Weight Exfiltration]] with this paper's specific sequential alarms.

