---
type: source
kind: paper
title: "Verifying LLM Inference to Detect Model Weight Exfiltration"
author: ["Rinberg, Roy", "Karvonen, Adam", "Hoover, Alexander", "Reuter, Daniel", "Warr, Keri"]
issued: 2025-11-04
publisher: "arXiv"
link: "https://arxiv.org/abs/2511.02620"
arxiv: "2511.02620"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Steganographic collusion among AI agents"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Verifying LLM Inference to Detect Model Weight Exfiltration

**Provenance.** Found by following the compression paper and exfiltration searches; bibliography verified with bib. Initially inspected v2, then checked the arXiv history and read v3 §§4.2,6.5,7–9 and relevant formal-bound discussion. Archived v3 in Verifying LLM Inference to Detect Model Weight Exfiltration - Full text. Not all proofs or appendices were independently checked.

**Who is behind it.** Authors are affiliated with Harvard, MATS, Stevens Institute of Technology and Anthropic. Acknowledgments identify NSF BCS-2218803 and Coefficient Giving support for Rinberg, plus MATS participation. This combines formal analysis and author-run experiments; an Anthropic affiliation and funder interest in weight security do not validate deployment claims.

## Editions

v1: November 4, 2025, originally titled *Verifying LLM Inference to Prevent Model Weight Exfiltration*; v2: December 10, 2025; v3: March 12, 2026, with the current *Detect* title and reorganized sections. Findings below refer to v3. Bibliography retains first publication date; a title change is not a separate work.

## Facts

- The verifier setting explicitly assumes "The only interface" to the outside is the API server and excludes timing, cache and power side channels (§4.2, No Side Channels). Original research assumptions, v3 March 12, 2026. ^f1
- It requires an uncompromised verifier, secure append-only input/output/seed logging, and sampling that is "Private and Non-manipulable" (§4.2, relevant assumption headings). Original construction, same version/date; knowledge of sampled messages would permit selective evasion. ^f2
- The experiment uses "500 prompts" from LMSYS-Chat-1M, completions up to 500 tokens, four Llama/Qwen models and vLLM; sampling temperature 1, top-k 50, top-p 0.95 and a fixed seed (§7, Experimental Set up). Original evaluation, same version/date. ^f3
- Empirical capacity is computed from the accepted-token set: "leakage is upper-bounded by the bits available from tokens the verifier would accept" (§7). Original operational metric, same version/date; this is not measurement of a full checkpoint successfully exported by an adaptive attacker. ^f4
- The current abstract reports below 0.5% exfiltratable information and below 0.01% false-positive rate on MOE-Qwen-30B, implying over 200-fold slowdown. Section 8 clarifies that the scheme "only detects steganographic messages" and requires a response policy. Original author result/interpretation, v3 March 12, 2026. ^f5
- The authors note approximately "0.1% of correctly sampled tokens" can appear maximally suspicious under their initial score; logit-rank information improves the tradeoff (§7.1). Original calibration observation, same version/date. ^f6

## Views

- Rinberg and colleagues propose a separate trusted inference implementation to check sampled outputs. They argue verification can be more efficient than generation and sufficiently decoupled to permit stronger protection (§8); no complete production deployment or independent audit is reported here. ^v1
- They identify protecting the verifier from the same compromise as the main server as a core difficulty (§8). More stringent verifier isolation or TEEs are candidate implementations, rather than demonstrated closure of that risk. ^v2

## Summary

The paper addresses one export route after a serving system is compromised: choosing plausible tokens to encode secret bits. Simply checking whether text looks normal cannot remove this channel. Instead, the proposed verifier recomputes expected token behavior using the same prompt, model, settings and seed, allowing for numerical nondeterminism.

Formal analysis bounds the information that accepted outputs can carry under specified randomness and observation assumptions. The practical system estimates token suspiciousness and adds logit rank to avoid excessive false alarms on benign low-likelihood outcomes. Experiments use several open models and estimate the accepted channel's capacity. The headline slowdown is a capacity comparison, rather than a timed intrusion against an operating frontier lab.

The defense depends on infrastructure outside the compromised serving stack: complete trustworthy logs, an honest verifier, an unpredictable audit selection process and a sufficiently controlled communication boundary. These are substantial requirements. The article also leaves response decisions open: inspect and aggregate signals, gate outputs, regenerate, rate-limit users or quarantine systems. A detector can only delay or stop leakage if that policy is effective and timely.

SL3/SL4 kill-chain question, this supplies a concrete candidate barrier after read access has already been lost. It does not cover a developer's laptop, backup access, alternate egress, stolen hardware or arbitrary side channels. Connecting it to company incidents requires asking whether the same credentials, deployment pipeline and administrators could compromise both inference and verification. No demonstrated defeat or satisfaction of an entire security level follows from the paper alone.

## Key numbers

- Four open models; nominal range 3B–30B; 500 prompts and up to 500 generated tokens each (§7, Fact 3).
- Headline computed residual information below 0.5%; false-positive rate below 0.01%; slowdown above 200-fold (current abstract, §8; Fact 5). These are condition-specific reported metrics, not an observed all-channel leakage rate.
- Approximately 0.1% of benign Qwen-30B tokens receive the initial estimator's most suspicious score, motivating rank-aware classification (§7.1; Fact 6).

## Methods and limits

Selected sections and empirical design were read; proofs were not rederived and code was not run. Accepted-token capacity is measured on sampled benchmark prompts, while motivated attackers may select prompts/settings to exploit residual freedom. The paper itself calls adversarial maximization an open empirical question.

Seed management, private sampling, complete trusted logs and verifier independence are assumptions with distinct failure modes. The current abstract's percentage notation is clearer than v2 HTML's ambiguous scientific-notation rendering. Section references here use v3. This is evidence for a conditional detection mechanism, not a prevention guarantee, a demonstrated autonomous exfiltration, or SL4 certification.

## Additional reading — 2026-10-15 — codex-2 — gpt-6

**Provenance.** Read v3's abstract, opening threat framing and contribution summary directly from the archived primary full text, reverified bib, then compared the new sequential paper's implementation and decoder limitations. This is a bounded additional reading.

### Facts

- The authors expressly exclude a case where revealing weights is intended behavior: the system "does not provide defense against attacks where a model reveals its own weights as intended behavior of the model" (p.1, footnote 1). Original scope statement, v3 March 12, 2026. ^c2bw-f1

### Threshold interpretation

The original report concerns deviations from correct inference, and leaves response-level escalation open. The later [[Anytime-valid detection - Sequential Exfiltration Alarms and Calibration Limits]] tests one dangerous-token-only alarm instantiation; its failure is not a refutation of every possible deployment or of all formal bounds in this work. Conversely, a below-0.5% accepted-channel metric is not an end-to-end tested monthly quota.

Honest responses used for distillation are correct inference. This lane infers that verifying their correctness cannot, by itself, determine or prevent their later use for student training. A separate authorization/content/output-budget mechanism is needed for that threat; this paper supplies no tested safe query threshold for it. ^c2bw-v1

