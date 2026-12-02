---
type: topic
title: "Verifiable LLM inference protocols and checking assumptions"
areas: ["AI infrastructure security","AI security and control"]
updated: 2026-11-06
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Verifiable LLM inference protocols and checking assumptions

**Scope.** Learned statistical checks (including historical image-classifier comparators), tensor commitments and cryptographic proofs intended to verify remote LLM computation, with setup trust, checked positions, numerical encoding and per-query error kept explicit. [[Remote attestation of AI inference]] covers hardware attestation, deployed services and request-to-response binding; [[LLM fingerprinting, watermarking and lineage attribution]] covers behavioral identity and ancestry; [[AI workload verification and covert compute]] covers broader declared-compute assurance.

**Read this first.** This organizes source-note readings of author evaluations and stated protocol limits. No implementation, security proof or benchmark was independently reproduced. Classification accuracy, selective-check performance and a proof of quantized computation establish different claims.

## Overview

- **Canary detection depends on the noise and attacker model.** Cihangiroglu and Nocera report perfect ranking across 72 full-detector configurations at the modeled noise floor, but near-chance Pythia-160M ranking at synthetic noise 0.2; adaptive canary-aware attackers remain untested. [Peer-to-peer integrity 2026 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-27/Peer-to-Peer%20Inference%20Integrity%20-%20Canary%20Ranking%20and%20Simulation%20Limits.md)

- **CommitLLM's project description leaves arbitrary-position attention verification open.** Commitment precedes sampled openings; deep audits disclose retained activations, and missing-trace enforcement is a proposed policy. [CommitLLM f1-f3, v1](../sources/AI%20infrastructure%20security/2026-10-27/CommitLLM%20-%20Official%20Site%20Assurance%20Boundaries.md)

- **VeriLLM's headline efficiency retains unresolved trust and cost-accounting qualifications.** Its ten-node prototype reports 0.78% overhead, while component timings and differently stated honest-verifier assumptions need clarification. [VeriLLM fourth edition f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/VeriLLM%20-%20Measured%20Overhead%20and%20Unresolved%20Assurance%20Assumptions.md)

- **SVIP's authors explicitly characterize their verifier as statistical.** Its held-out prompt/secret tests report per-query errors, while prompt-and-completion representation binding remains future work. [Sun 2026 v3 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-10-20/SVIP%20-%20Towards%20Verifiable%20Inference%20of%20Open-source%20Large%20Language%20Models.md)
- **Approximately 99% noise-classification accuracy is not 99% whole-request assurance.** Pal and colleagues acknowledge imperfect soundness and completeness and distinguish their privacy-assisted statistical protocol from ZK guarantees. [Pal 2026 f1; v1-v2](../sources/AI%20infrastructure%20security/2026-10-20/Privacy-Preserving%20Mechanisms%20Enable%20Cheap%20Verifiable%20Inference%20of%20LLMs.md)
- **Commitment and proof claims retain trusted-setup and representation boundaries.** TensorCommitments uses a trusted parameter generator and signed model, and is not fully zero knowledge; zkGPT reuses a weight commitment but cannot directly prove floating-point inference. [Baser 2026 v2 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/TensorCommitments%20-%20A%20Lightweight%20Verifiable%20Inference%20for%20Language%20Models.md), [Qu 2025 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/zkGPT%20-%20An%20Efficient%20Non-interactive%20Zero-knowledge%20Proof%20Framework%20for%20LLM%20Inference.md) FlashProve adds a 400B-MoE prototype, while leaving batched zero knowledge, GPU-code equivalence and faithful delivered-response logging outside its demonstrated guarantees. [FlashProve f1-f5](../sources/AI%20infrastructure%20security/2026-11-05/FlashProve%20-%20Checked%20Tokens%2C%20Formal%20Coverage%20and%20Post-hoc%20Limits.md) Anchuri and colleagues assume a correct approved-model commitment; sparse tampering can give only 1/N hit probability on one sampled path. [Anchuri et al. 2026 f1](../sources/AI%20infrastructure%20security/2026-11-06/Lightweight%20Inference%20Proofs%20-%20Trace%20Separation%20and%20Sparse-Tampering%20Limits.md)

## Facts

### Learned checks and measured error

- Dong and colleagues' Fusion hides labeled public samples and duplicated private queries inside secure inference, checking public accuracy and duplicate consistency. Its theorem assumes a malicious server, semi-honest client and underlying secure-inference functionality; the source reading leaves the treatment of threshold-tolerated public errors unresolved. Selection of 100 public samples through 50-group tests on six datasets is calibration, without measured adaptive-provider rejection or externally approved model identity. [Dong et al. 2023 f1-f3](../sources/AI%20infrastructure%20security/2026-11-06/Fusion%20-%20Hidden%20Samples%20and%20Conditional%20Inference%20Assurance.md)

- Cihangiroglu and Nocera insert secret canaries and compare reference activations to rank inference shards. The full detector's AUROC 1.000 covers 72 factorial configurations at the modeled noise floor; 408 total configurations include ablations and substudies. Pythia-160M falls to AUROC 0.46 at synthetic noise 0.2. The 124M-410M experiments use modeled Gaussian noise and attackers tampering on every query, without adaptive canary discrimination; they do not measure cryptographic correctness or prevented harm. [Peer-to-peer integrity 2026 f1-f2, v1; Summary](../sources/AI%20infrastructure%20security/2026-10-27/Peer-to-Peer%20Inference%20Integrity%20-%20Canary%20Ranking%20and%20Simulation%20Limits.md)

- SumMark's authors limit their guarantee to summary-channel consistency. A separately generated final answer needs additional coupling or deployment attestation, while non-extraction of the auditor's keys/carriers/adapter material is a provisioning assumption rather than an implemented result. [SumMark 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/SUMMARK%20-%20Summary%20Identity%20Is%20Not%20Answer%20Provenance.md)

- Sun and colleagues' SVIP evaluates 10,000 held-out prompts with thirty randomly sampled secrets per prompt, reporting honest rejection below 5% and smaller-model acceptance below 3% per query in that setting. The authors disclaim a strict cryptographic guarantee and focus on prompt-side hidden representations; future prompt/completion binding is outside the measured claim. [Sun 2026 v3 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-10-20/SVIP%20-%20Towards%20Verifiable%20Inference%20of%20Open-source%20Large%20Language%20Models.md)
- Pal and colleagues' learned noise-prediction module reaches approximately 99% classification accuracy across 100 noise classes on Llama-3.2-1B/FineWeb-Edu. Appendix F specifies 40,000 samples and an 80/20 train-validation split; empirical module accuracy does not measure whole-request verification soundness. [Pal 2026 f1](../sources/AI%20infrastructure%20security/2026-10-20/Privacy-Preserving%20Mechanisms%20Enable%20Cheap%20Verifiable%20Inference%20of%20LLMs.md)

- Historical image-classifier comparator CheckNet keeps CrossCheck group membership secret from the untrusted device. Its ten-class AlexNet example assigns HashCheck approximately 1% of inference MACs and 2.9 kB extra communication; threshold-swept ROC results leave the production operating point unspecified. This is author-evaluated statistical checking. [CheckNet 2019 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-11-05/CheckNet%20-%20Inference%20Checks%20and%20Verifier%20Trust%20Limits.md)

### Setup, selective checking and numerical targets

- Anchuri and colleagues assume the approved model commitment is correct, then sample committed trace paths. Their sparse single-node example has only 1/N hit probability per path, for maximum layer width N; general soundness remains partly open. In a 120-input simple-ANN reconstruction test, all-layer passage changes from 0% at tolerance 0.0001 to 73.3% at 0.1 for all three methods. Selected trace separation does not establish every-output correctness; LLM prompt/attempt counts also disagree internally. [Anchuri et al. 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-11-06/Lightweight%20Inference%20Proofs%20-%20Trace%20Separation%20and%20Sparse-Tampering%20Limits.md)

- CommitLLM's official homepage describes challenges to token positions and layers after trace commitment, while leaving attention verification at arbitrary positions open on the stated path. Routine prefix/KV checks are statistical; deep audits open the retained window and can reveal intermediate activations. This is the developer's design account, without a paper, proof, repository or deployment audit in the source reading. [CommitLLM f1-f3; Methods](../sources/AI%20infrastructure%20security/2026-10-27/CommitLLM%20-%20Official%20Site%20Assurance%20Boundaries.md)

- Lim and Yong's Seal, Then Sample 70B run seals 163 chunks and proves five. With two anchors and three draws from 161 candidates, one fixed invalid candidate is sampled with probability 3/161; its soundness claim is conditional on encoded relations and authentication/sampling assumptions. This is selective-check coverage, without a general whole-service inference guarantee. [Seal, Then Sample f1–f2](../sources/AI%20infrastructure%20security/2026-10-20/Seal%20Then%20Sample%20-%20Sampled%20Proofs%20and%20Deployment%20Boundaries.md).

- Lycklama and colleagues' Artemis binds an inference proof's model witness to an external commitment, with witness commitment preceding verifier challenges. Its KZG variant needs trusted setup while IPA permits transparent setup; endorsement of the designated commitment remains external to the proof. [Artemis 2025 edition f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-20/Artemis%20-%20Efficient%20Commit-and-Prove%20SNARKs%20for%20zkML.md)
- Arc links training, inference and private post-hoc auditing through commitments and receipts; inference aborts on a mismatch with the requested model commitment. It assumes honest input/output and computing participants, with protocol-specific thresholds, and requires identifiable abort rather than guaranteed completion or public culprit identification. [Arc 2024 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/Holding%20Secrets%20Accountable%20-%20Auditing%20Privacy-Preserving%20Machine%20Learning.md)

- Baser and colleagues' TensorCommitments assumes a trusted entity creates public parameters with hidden setup trapdoors and supplies a signed model. Selective activation checks require prover-side GPU access to full activations; the authors explicitly state the scheme is not fully zero knowledge. Detailed performance-table alignment and inference soundness were not independently audited in the source reading. [Baser 2026 v2 f1-f2; Methods and limits](../sources/AI%20infrastructure%20security/2026-10-20/TensorCommitments%20-%20A%20Lightweight%20Verifiable%20Inference%20for%20Language%20Models.md)
- Qu and colleagues' zkGPT commits weights once in preprocessing and separately commits user-dependent intermediate results and lookup queries. Its reliance on quantization makes it unsuitable for directly proving floating-point inference. The source reading describes public input/output embeddings, leaving rendered-text and full-service binding separate; detailed performance tables were not independently checked. [Qu 2025 f1-f2; Methods and limits](../sources/AI%20infrastructure%20security/2026-10-20/zkGPT%20-%20An%20Efficient%20Non-interactive%20Zero-knowledge%20Proof%20Framework%20for%20LLM%20Inference.md)

### Runtime comparisons and unequal assurance assumptions

- Fusion's ResNet50 batch uses 512 queries, five copies and 100 public samples. Per query, Table VI reports 10.117 GiB and 5.173 LAN/8.678 WAN minutes, versus SCIHE's 3.988 LAN/10.204 WAN minutes. The advantage depends on the link condition and retains Fusion's statistical-checking assumptions. [Dong et al. 2023 f4](../sources/AI%20infrastructure%20security/2026-11-06/Fusion%20-%20Hidden%20Samples%20and%20Conditional%20Inference%20Assurance.md)

- Wang and colleagues' VeriLLM v4 reports 0.78% verification overhead on a hybrid ten-node, 1 Gbps LAN cluster with a local Hardhat testnet. Table 4 separately lists 33 ms verifier prefill and 15 ms commit/reveal. The introduction requires a global honest majority, while Appendix B requires at least one honest verifier per task; the source reading leaves their relationship and timing accounting unresolved. These are author prototype results without independent implementation validation. [VeriLLM fourth edition f1-f3; Methods and limits](../sources/AI%20infrastructure%20security/2026-10-20/VeriLLM%20-%20Measured%20Overhead%20and%20Unresolved%20Assurance%20Assumptions.md)

- The same 70B example reports 1,259 seconds for seal/prove while excluding 48,706 seconds for integer-trace generation; its per-inference subtotal is 50,011.3 seconds on a 2 TB host. Most timings are single observations. Authenticated registration and challenge ordering remain deployment obligations, so the packaging time is neither full pipeline cost nor deployed request binding. [Seal, Then Sample f1, v1 and Who is behind it](../sources/AI%20infrastructure%20security/2026-10-20/Seal%20Then%20Sample%20-%20Sampled%20Proofs%20and%20Deployment%20Boundaries.md).

- Pal and colleagues report approximately fifteen-fold faster generation/prover runtime for Protocol 2 with SIGMA than zkLLM on Llama-2-7B using the same A100 and response lengths 1, 2, 5, 10, 50 and 100 tokens. Their prompt has 128 original plus three sentinel tokens versus zkLLM's 128; LAN/WAN assumptions and amortized trusted preparation qualify costs. The authors state the guarantees are not directly comparable: SMPC non-collusion and empirical learned checks differ from ZK soundness. [Pal 2026 f2; v2; Summary](../sources/AI%20infrastructure%20security/2026-10-20/Privacy-Preserving%20Mechanisms%20Enable%20Cheap%20Verifiable%20Inference%20of%20LLMs.md)

- FlashProve tests integer-converted 4-bit Llama 4 Maverick (400B parameters, 128 experts). A 24-request batch takes about 223 seconds: 110 tokens/s counts all 1,024 processed tokens per request while the initial proof checks one following token. Checking every reply token reportedly changes no measured speed; counting checked tokens gives 39.1 tokens/s. Batch zero knowledge and GPU-code/Lean equivalence remain unproved; post-hoc proofs require faithful delivery logs and permit incorrect responses before checking. [FlashProve 2026 f1-f5](../sources/AI%20infrastructure%20security/2026-11-05/FlashProve%20-%20Checked%20Tokens%2C%20Formal%20Coverage%20and%20Post-hoc%20Limits.md)

## Views

- Sun and colleagues favor an empirical efficiency/security tradeoff; Pal and colleagues propose privacy mechanisms to hide sentinel and noise checks while acknowledging imperfect soundness/completeness. Baser and colleagues advocate tensor-native commitments and layer selection; Qu and colleagues optimize arithmetic and lookup proofs for quantized inference. These are protocol authors' assessments, with no independent deployed-service validation in the retained readings. [Sun v1](../sources/AI%20infrastructure%20security/2026-10-20/SVIP%20-%20Towards%20Verifiable%20Inference%20of%20Open-source%20Large%20Language%20Models.md), [Pal v1-v2](../sources/AI%20infrastructure%20security/2026-10-20/Privacy-Preserving%20Mechanisms%20Enable%20Cheap%20Verifiable%20Inference%20of%20LLMs.md), [Baser v1](../sources/AI%20infrastructure%20security/2026-10-20/TensorCommitments%20-%20A%20Lightweight%20Verifiable%20Inference%20for%20Language%20Models.md), [Qu v1](../sources/AI%20infrastructure%20security/2026-10-20/zkGPT%20-%20An%20Efficient%20Non-interactive%20Zero-knowledge%20Proof%20Framework%20for%20LLM%20Inference.md)

## Contradictions

The papers' statistical errors, setup assumptions, proof targets and benchmark conditions differ. Their results do not establish a common assurance level or a matched speed ranking.

## Key numbers

- SVIP: 10,000 prompts × thirty secrets; reported per-query honest rejection below 5% and smaller-model acceptance below 3%. [Sun f1](../sources/AI%20infrastructure%20security/2026-10-20/SVIP%20-%20Towards%20Verifiable%20Inference%20of%20Open-source%20Large%20Language%20Models.md)
- Privacy-assisted checking: approximately 99% classification across 100 noise classes, rather than measured whole-request assurance; approximately fifteen-fold runtime comparison under different guarantees. [Pal f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/Privacy-Preserving%20Mechanisms%20Enable%20Cheap%20Verifiable%20Inference%20of%20LLMs.md)

## Open questions

## Gaps

- Independent implementation and proof audits, adaptive-provider evaluation and numerical equivalence to the model actually served.
- Complete input/output and released-text binding, prospective deployment checks and matched costs at a specified assurance target.

## Sources

- [zkGPT: An Efficient Non-interactive Zero-knowledge Proof Framework for LLM Inference](../sources/AI%20infrastructure%20security/2026-10-20/zkGPT%20-%20An%20Efficient%20Non-interactive%20Zero-knowledge%20Proof%20Framework%20for%20LLM%20Inference.md) · tier 1 · paper · 2025
- [Holding Secrets Accountable: Auditing Privacy-Preserving Machine Learning](../sources/AI%20infrastructure%20security/2026-10-20/Holding%20Secrets%20Accountable%20-%20Auditing%20Privacy-Preserving%20Machine%20Learning.md) · tier 1 · paper · 2024
- [Auditor-Assisted Summary-Channel Verification for Hosted LLM Identity Substitution](../sources/AI%20infrastructure%20security/2026-10-20/SUMMARK%20-%20Summary%20Identity%20Is%20Not%20Answer%20Provenance.md) · tier 1 · paper · 2026
- [Seal, Then Sample: Sampled Layerwise Proofs for Verifiable LLM Inference from GPT-2 to 70B](../sources/AI%20infrastructure%20security/2026-10-20/Seal%20Then%20Sample%20-%20Sampled%20Proofs%20and%20Deployment%20Boundaries.md) · tier 1 · paper · 2026
- [FlashProve: an open-source library for provable inference](../sources/AI%20infrastructure%20security/2026-11-05/FlashProve%20-%20Checked%20Tokens%2C%20Formal%20Coverage%20and%20Post-hoc%20Limits.md) · tier 1 · report · 2026
- [CheckNet: Secure Inference on Untrusted Devices](../sources/AI%20infrastructure%20security/2026-11-05/CheckNet%20-%20Inference%20Checks%20and%20Verifier%20Trust%20Limits.md) · tier 1 · paper · 2019
- [Privacy-Preserving Mechanisms Enable Cheap Verifiable Inference of LLMs](../sources/AI%20infrastructure%20security/2026-10-20/Privacy-Preserving%20Mechanisms%20Enable%20Cheap%20Verifiable%20Inference%20of%20LLMs.md) · tier 2 · paper · 2026
- [SVIP: Towards Verifiable Inference of Open-source Large Language Models](../sources/AI%20infrastructure%20security/2026-10-20/SVIP%20-%20Towards%20Verifiable%20Inference%20of%20Open-source%20Large%20Language%20Models.md) · tier 2 · paper · 2024
- [TensorCommitments: A Lightweight Verifiable Inference for Language Models](../sources/AI%20infrastructure%20security/2026-10-20/TensorCommitments%20-%20A%20Lightweight%20Verifiable%20Inference%20for%20Language%20Models.md) · tier 2 · paper · 2026
- [Artemis: Efficient Commit-and-Prove SNARKs for zkML](../sources/AI%20infrastructure%20security/2026-10-20/Artemis%20-%20Efficient%20Commit-and-Prove%20SNARKs%20for%20zkML.md) · tier 2 · paper · 2024
- [VeriLLM: A Lightweight Framework for Publicly Verifiable Decentralized Inference](../sources/AI%20infrastructure%20security/2026-10-20/VeriLLM%20-%20Measured%20Overhead%20and%20Unresolved%20Assurance%20Assumptions.md) · tier 2 · paper · 2025
- [CommitLLM — Verifiable execution for LLM inference](../sources/AI%20infrastructure%20security/2026-10-27/CommitLLM%20-%20Official%20Site%20Assurance%20Boundaries.md) · tier 2 · webpage
- [Integrity of peer-to-peer distributed LLM inference under malicious nodes](../sources/AI%20infrastructure%20security/2026-10-27/Peer-to-Peer%20Inference%20Integrity%20-%20Canary%20Ranking%20and%20Simulation%20Limits.md) · tier 2 · paper · 2026
- [Fusion: Efficient and Secure Inference Resilient to Malicious Servers](../sources/AI%20infrastructure%20security/2026-11-06/Fusion%20-%20Hidden%20Samples%20and%20Conditional%20Inference%20Assurance.md) · tier 2 · paper · 2023
- [Towards Verifiable AI with Lightweight Cryptographic Proofs of Inference](../sources/AI%20infrastructure%20security/2026-11-06/Lightweight%20Inference%20Proofs%20-%20Trace%20Separation%20and%20Sparse-Tampering%20Limits.md) · tier 2 · paper · 2026
