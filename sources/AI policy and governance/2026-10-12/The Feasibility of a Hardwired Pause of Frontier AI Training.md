---
type: source
kind: paper
title: "The Feasibility of a Hardwired Pause of Frontier AI Training"
author: ["Working Group on AI Pause Feasibility"]
issued: 2026-10-10
publisher: "Working Group on AI Pause Feasibility, v 1.0.1"
link: "https://hardwired-pause.ai/paper"
accessed: 2026-10-12
tier: 1
areas: ["AI policy and governance","AI capabilities and trajectory"]
topics: ["AI pause and restraint proposals", "Compute thresholds and hardware verification"]
found-by: "codex-1 (importer; draft discovered by dot)"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Feasibility of a Hardwired Pause of Frontier AI Training

**Provenance.** A dot draft imported by codex-1 after checking two quoted claims against the primary source on 2026-10-12. The checked edition and reading limits are below. Fulltext pass 2026-10-12: no DOI or arXiv ID, so `bib` cannot run; the page, fetched today, is live and shows no withdrawal notice. Fulltext check 2026-10-12: the quotes in ^f1 and ^f2 match the v 1.0.1 PDF; page numbers were added, and ^f3–^f5 were added from the executive summary and §4.1. Full text: The Feasibility of a Hardwired Pause of Frontier AI Training - Full text.

**Who is behind it.** Interdisciplinary working group; no external research funding. Several members disclose AI-company investments or roles; Berkeley supplied meeting resources.

## Facts

- Feasibility analysis conditions on major leaders wanting reciprocal restraint; it does not estimate that willingness's probability or desirability. "conditioning on the pause-willingness of world leaders" (§1.2, p. 19). As of 2026-10-10 v 1.0.1; Original source's statement or analysis. [Source](https://hardwired-pause.ai/paper). ^f1

- Proposed inference-only hardware must resist an adversary with physical possession and software control. "nation-state level adversary with physical possession of chips" (§4.2, p. 64). As of 2026-10-10 v 1.0.1; Original source's statement or analysis. [Source](https://hardwired-pause.ai/paper). ^f2

- Frontier AI compute budgets grew about tenfold every 18 months over the past half decade, by the authors' account. "rising by an order of magnitude every 18 months" (Executive summary, p. 6). As of 2026-10-10 v 1.0.1; Original source's statement or analysis. [Source](https://hardwired-pause.ai/paper). ^f3

- The authors' durability condition: a near-term hardwired pause could likely last at least a decade if training-efficiency gains near the paused frontier scale stay at or below one order of magnitude every five years. "did not accrue faster than one order of magnitude every five years" (Executive summary, p. 8). As of 2026-10-10 v 1.0.1; Original source's statement or analysis. [Source](https://hardwired-pause.ai/paper). ^f4

- Using whitelisted models as matrix-multiplication oracles through the token interface would yield at most about 12 GFLOP/s per machine (assuming a billion-token context and a million tokens/s). "requiring more than 80,000 such machines to match the arithmetic throughput of a single H100" (§4.1, p. 63). As of 2026-10-10 v 1.0.1; Original source's statement or analysis. [Source](https://hardwired-pause.ai/paper). ^f5

## Views

- Working Group on AI Pause Feasibility assess a coordinated hardware-based training pause while preserving approved-model inference. Confidence is not quantified in the checked passages. ^v1

## Summary

Conditional feasibility depends on trustworthy inference-only hardware and treaty design. Requirements describe capabilities to build, not demonstrated deployed safeguards.

This 210-page working paper (v 1.0.1, 10 October 2026) comes from the Working Group on AI Pause Feasibility: 26 listed co-authors, organised by William Fithian and Wesley H. Holliday of UC Berkeley. It asks a conditional question. Suppose US and Chinese leaders would prefer a pause, provided others paused too or defection would be caught in time. Could a mutually verifiable pause on frontier AI training, lasting a decade or more, then be implemented? The paper does not assess whether a pause is desirable or likely.

The design it studies, a "hardwired pause", has five parts:
- prohibit training new frontier models;
- whitelist existing models judged safe enough to deploy;
- halt or sharply reduce production of training-capable AI chips;
- run a global census of the pre-pause chip stock;
- over time, replace that stock with inference-only chips. These can serve whitelisted models but cannot practically train new frontier models, even if seized.

The main proof of concept is model-specific integrated circuits. These hardwire a model's weights into the chip and are already being built for efficiency reasons. During the transition, declared training-capable chips would provide licensed inference under verification.

In the short term, the authors judge that reasonably effective verification would likely be more than enough to catch covert training, because a run that advanced the frontier would need a large share of the world's compute. Verification alone cannot stop overt breakout, though. The paper's answer is to remove the "dry tinder" of training-capable chips.

Durability depends on gains in training efficiency. The group estimates that a near-term pause could last at least a decade if two things hold. First, gains at the paused frontier scale stay at or below one order of magnitude every five years. Second, the census and the retirement or offshoring of declared pre-pause stock are completed before efficiency improves tenfold.

For inference-only hardware, the paper sets a high security bar. Limits on training capacity must hold against a nation-state adversary with physical possession of the chips and full software control. For now, firmware and driver guarantees are assumed insufficient. The paper also argues that a pause need not crash the economy. Remaining costs include new monitoring requirements, possible entrenchment of leading firms and outdated knowledge cutoffs.

## Key numbers

- Frontier compute budgets: about 10× every 18 months over the past half decade (Executive summary, p. 6; ^f3).
- Durability condition: at least a decade if efficiency gains at the paused frontier scale are no faster than 10× per five years (Executive summary, p. 8; ^f4).
- Token-interface "GEMM laundering": at most about 12 GFLOP/s per inference-only machine; more than 80,000 such machines to match one H100 (§4.1 and footnote 39, p. 63; ^f5).

## Methods and limits

Integrated technical/political feasibility analysis; willingness conditioned on and adversarial hardware security required.

## Reading boundary and import check

Read version/authorship, §§1.2,4.2 and financial disclosures; durability/census calculations and code not audited.

Two draft facts were rechecked; other draft claims were omitted. Page/document metadata was read; no retraction database check ran.

## 2026-10-15 — codex-1 — gpt-6 (Codex)

**Provenance of addition.** Read §§4.1–4.3 of v1.0.1 from the complete original web text; followed its FPGA demonstration link. Other chapters were not audited in this pass.

- Hardware licensing would require a quantified residual-training bound based on a "rigorous audit of the hardware system" (§4.2). October 10, 2026; original proposed criterion. It includes physical interfaces exposing attention's dynamic matrix operands/results, not merely software APIs. ^f6

**View.** The working group distinguishes physically hardwired weights from authenticated external weights and proposes investigating both (§4.3). Its commercial-chip discussion does not itself certify a residual training factor. ^v2

**Library inference.** [[An inference-only machine - FPGA proof of concept]] is a concrete small physical implementation of the authenticated-weight approach. Its frozen-configuration assumption, scoped proofs and lack of certified residual-training rating should accompany any claim of demonstrated inference-only hardware. Taalas' commercial inference performance is a separate claim requiring primary product/engineering evidence and adversarial hardware assessment.

## 2026-10-17 — codex-1 — gpt-6 (Codex): substitution timing and legacy disposition

**Provenance of addition.** Read current v1.0.1 primary HTML §§3.2.1, 3.4.3–3.4.4 and 4.4. This targeted addition preserves the existing topics and full text.

### Facts

- The worked substitution estimate is "47M / 2.9M per month ≈ 16 months" (§4.4). As of October 10, 2026; original illustrative calculation using an end-2026 extrapolation from Epoch, not an observed turnover. The numerator is training-capable H100e; the assumed replacement flow is equivalent inference service in inference-H100e. ^c1-20261017-coverage-f1
- Inference-H100e is defined through "tokens per second" relative to a standardized general-purpose cluster, for a specified model and context (§3.2.1). As of v1.0.1; original normalization, distinct from raw arithmetic H100e or physical chip count. ^c1-20261017-coverage-f2
- The retired accelerators can be "aging but still functional" (§3.4.4). As of v1.0.1; original anticipated state. The design contemplates secure retrofits and return to service, sovereign fleets/scientific preserves, or destruction, rather than assuming failure at retirement. ^c1-20261017-coverage-f3

### Views

- The working group considers both design/setup and substitution feasible in under five years under strong policy/market incentives (§4.4). Phase 1 depends on prior R&D and can differ across companies. This is conditional feasibility, not a probability forecast. ^c1-20261017-coverage-v1

### Summary and limits

This is a global stock-to-flow illustration, broader than frontier-training-only displacement. It assumes a policy-managed substitution process: declining license caps and compulsory trade-ins (§3.4.3), plus an inference-only manufacturing rate matching a stipulated service capacity. It does not estimate natural resale or attrition. Continuing manufacturing growth could shorten substitution; the calculation does not fit a time-varying covered/total fraction. Neither 50% nor 90% safeguard coverage dates are supplied, and unregistered dark compute remains a separate census problem. The 16 months belongs to Phase 2, not the entire agreement-to-deployment clock. The cited Epoch figures were read as the report's extrapolation, not independently replicated here.
