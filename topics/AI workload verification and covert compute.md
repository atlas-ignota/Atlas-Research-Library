---
type: topic
title: "AI workload verification and covert compute"
areas: ["AI infrastructure security"]
updated: 2026-11-05
written-by: gpt-6
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# AI workload verification and covert compute

**Scope.** Experiments and designs for identifying declared computation, recomputation, physical signals, hidden work and undeclared facilities. [[Compute thresholds and hardware verification]] covers thresholds and chip policy; [[Remote attestation of AI inference]] covers request-level receipts. [[Undeclared compute discovery and mining enforcement]] collects facility-discovery and mining-enforcement evidence.

**Read this first.** Source-note editions, methods and verification limits apply. This pass does not recheck originals or reproduce experiments.

## Overview

- **Declared-work prototypes have limited coverage.** SASH prices greedy 8B inference proofs; SeGaDev remains unbuilt, and Blackwell benchmarks performance without auditing security. [SASH f1, f2, f8](../sources/AI%20policy%20and%20governance/2026-10-12/Towards%20Proving%20Frontier-Scale%20LLM%20Inference.md) [SeGaDev f4, f6](../sources/AI%20policy%20and%20governance/2026-10-12/Fingerprinting%20All%20AI%20Cluster%20IO%20Without%20Mutually%20Trusted%20Processors.md) [Blackwell f1, f3, f4](../sources/AI%20policy%20and%20governance/2026-10-12/Blackwell%20Confidential%20Computing%20-%20Performance%20Is%20Not%20Security%20Certification.md) Gradient auditing separately demonstrates clean-copy evasion of an audited-state check. [Kuehne-Schlinkert 2026 f2](../sources/AI%20infrastructure%20security/2026-11-05/Gradient%20Auditing%20-%20Clean-Copy%20Evasion%20and%20State%20Binding.md).

- **Telemetry is evadable.** The cited classifier reports 98.21% accuracy and 3.06% false positives, with white-box evasion up to 94%; tests use at most eight GPUs. [Telemetry f1–f3](../sources/AI%20infrastructure%20security/2026-10-12/Detecting%20Hidden%20ML%20Training%20With%20Zero-Overhead%20Telemetry.md)

- **Power audits leave room for hidden work.** The matched-energy bound permits at least 0.41 of peak; the authors supply no facility-level, multi-device version. [Power f1–f4](../sources/AI%20infrastructure%20security/2026-10-14/Can%20Power%20Draw%20Constrain%20Covert%20Compute.md)

- **Architecture signals depend on observer access and transfer.** InferNet requires executable/profiler access; MagTracer degrades on unfamiliar GPUs and graphics load. [Anwar 2023 f1](../sources/AI%20infrastructure%20security/2026-10-15/InferNet%20-%20Aggregate%20profiler%20fingerprints%20and%20their%20access%20limits.md) [Xiao 2023 f2](../sources/AI%20infrastructure%20security/2026-10-15/MagTracer%20-%20Device%20Transfer%20Limits%20Physical%20Workload%20Detection.md)

## Facts

- **Builders grade their own systems.** Prover and confidential-computing figures come from SASH, Lagrange Labs and Confidential.ai, unaudited. Readiness ratings (Ansari, Harack et al., IAPS) are author judgement, not elicitation or tests.

- **Telemetry spots ordinary training but is evadable.** 98.21% accuracy and 3.06% false positives across nine GPU models without adversaries; white-box attacks reached "up to 94% evasion" before retraining, 43–87% detection after; tests used "up to only 8 GPUs". · [Telemetry f1–f3](../sources/AI%20infrastructure%20security/2026-10-12/Detecting%20Hidden%20ML%20Training%20With%20Zero-Overhead%20Telemetry.md) · MIRI/UVA workshop paper, own classifier

- **Power audits leave much room.** With the on-die energy counter, matched-energy schedules hide work of at least 0.41 of declared-format peak (relaxed bound 1.16); further conditions shrink it to 0.059, one of them "an assumption"; "We do not offer a facility-level, multi-device version". · [Power f1–f4](../sources/AI%20infrastructure%20security/2026-10-14/Can%20Power%20Draw%20Constrain%20Covert%20Compute.md) · Preprint (Oct 2026); A100 lab measurements plus model

- **Finding facilities.** Intelligence services can probably locate data centres "as small as around 10,000 H100-equivalents"; "below 100, it may start to become quite difficult". A modelled 100,000-H100 underwater cluster (150–200 MW, 75–100 pods) needs only ~0.17 m/s currents to stay under a 0.3°C surface anomaly; passive acoustics reach 5–20 km; its authors rank underground and disguised land sites as likelier. · [MIRI v2](../sources/AI%20infrastructure%20security/2026-10-12/An%20International%20Agreement%20to%20Prevent%20the%20Premature%20Creation%20of%20Artificial%20Superintelligence.md), [Underwater f1–f3, v1](../sources/AI%20infrastructure%20security/2026-10-14/Could%20Underwater%20Data%20Centers%20Pose%20a%20Risk%20to%20AI%20Treaty%20Verification.md) · Judgement; order-of-magnitude desk engineering

- **Advanced chips are a tiny share.** Data-centre AI chips were "less than 1 in 400,000 (0.00026%) of every chip produced" in 2022. · [Sastry](../sources/AI%20infrastructure%20security/2026-10-12/Computing%20Power%20and%20the%20Governance%20of%20Artificial%20Intelligence.md) (Key numbers) · Authors' estimate; printed percentage slightly off

- **The field's map, mid-2025.** Data-centre computation rules: "No" today, "Yes" after five years of serious effort; computational emergency detection "No" to "Maybe". Both routes (on-chip confidential computing; network hardware making commitments) depend on commitments, a neutral mutually verified data centre, hardware inspection and cutting-edge security. Off-chip mechanisms might take "as little as several months"; zero-knowledge proofs were "impractical to apply at scale". Assumes decentralised training works "with minimal efficiency losses". · [Harack f2–f7](../sources/AI%20policy%20and%20governance/2026-10-12/Verification%20for%20International%20AI%20Governance.md) · 27-author synthesis (July 2025) from literature and conversations

- **zkLLM:** LLaMA-2-13B proved in 803 s, verified in 3.95 s, 188 kB proof, on an A100 at sequence length 2,048. · [zkLLM f1, f2](../sources/AI%20infrastructure%20security/2026-10-12/zkLLM%20-%20Zero%20Knowledge%20Proofs%20for%20Large%20Language%20Models.md) · Peer-reviewed (CCS 2024); submitted runs only

- **SASH: an 8B request in about an hour.** 4,096-token prompt, 512-token answer: 1.0–1.5 h and $3.37–5.01 on one H100, excluding 13 minutes of witness extraction; about 1,100× vLLM and 400× HF serving cost (46–122× for answer tokens). Cryptography is about 5% of the time; perplexity rises 7.0%. · [SASH f1–f4](../sources/AI%20policy%20and%20governance/2026-10-12/Towards%20Proving%20Frontier-Scale%20LLM%20Inference.md) · Builder's measurement (Sept 2026); two requests, one model, one GPU

- **SASH: not yet a verifier.** "not yet zero-knowledge in the formal sense"; "this is not an audit"; 236 negative controls all rejected. "Nothing yet ties a proof to what the certifier recorded"; providers sample and serve bf16 or fp8, and greedy decoding gave two continuations in three runs. A 405B request is projected at 16–24 h and $53–80; earlier estimates ran from about 10,000× to 500,000× the inference. · [SASH f5–f9](../sources/AI%20policy%20and%20governance/2026-10-12/Towards%20Proving%20Frontier-Scale%20LLM%20Inference.md) · Same; candid limits; frontier figures projected

- **DeepProve: small models on CPUs.** GPT-2 (124M) and Gemma 3 (270M) at about 174 and 86 tokens a minute (127 and 64 on the primary machine), about 24× slower than plaintext; 1,855 tokens a minute with 16 workers is simulated; seed sampling is not proved; above 3B parameters would likely need "over a terabyte of RAM". Its "proof of non-hallucination" certifies a detector with 68.69% AUROC. · [DeepProve f1–f8](../sources/AI%20policy%20and%20governance/2026-10-12/DeepProve%20-%20Verifiable%20End-to-End%20Large%20Language%20Model%20Inference.md) · Vendor-led (Lagrange Labs); CCS 2026, minor revision

- **SeGaDev hashes all cluster traffic without a jointly trusted processor**, via passive optical taps and coin-flip protocols, for API inference traffic, assuming physical monitoring forces traffic through the gateway. Residual output channel ≈0.1 bit per token, ~40 Mbit/s for 200,000 GPUs; faked failures ≈1 kbit/day. "Empirical validation of the setup is still required"; worst-case drives ~€22.5m a year for 100,000 GPUs; a demonstrator costs "a small team of engineers for a few months". · [SeGaDev f1–f8](../sources/AI%20policy%20and%20governance/2026-10-12/Fingerprinting%20All%20AI%20Cluster%20IO%20Without%20Mutually%20Trusted%20Processors.md) · Design proposal; ICML 2026 workshop poster

- **SASH's network logger is desk-scale.** Two DGX Sparks stand in for data centre and recomputation cluster, Raspberry Pis for logger and frontend; "there is no means to monitor the security of the recomputation cluster". An FPGA gateway and zero-knowledge recomputation are plans; the demo repository runs a 270M model on CPU, mode unstated. · [CNL f1–f4, f6](../sources/AI%20policy%20and%20governance/2026-10-12/Internationalising%20AI%20Verification.md) · Implementer's launch post (June 2026); code not audited

- **Blackwell confidential computing: performance only.** One host, eight B200s: tuned inference loses 1–3% (stock stacks 30–40%); eight-GPU training about 10–13%, 1.24× for dense delayed-FP8 (Table 21); NVLink encryption costs 10–18% of bandwidth; GPUDirect RDMA "is blocked outright", so multi-node is unmeasured. "It does not audit any security property", nor attestation or startup. · [Blackwell f1–f6](../sources/AI%20policy%20and%20governance/2026-10-12/Blackwell%20Confidential%20Computing%20-%20Performance%20Is%20Not%20Security%20Certification.md) · Confidential.ai authors, own study (v2, Sept 2026)

- **Inference-time "readiness" means substrate.** Ratings mean "substrate availability, not governance-grade completeness"; vendor checks were "keyword-level, not line-by-line". · [Inference-time taxonomy f1, f2](../sources/AI%20policy%20and%20governance/2026-10-12/Inference-Time%20Governance%20Taxonomy%20-%20Available%20Components%20and%20Weak%20Validation.md) · Single-author preprint (Sept 2026), partly read

### Facility and attestation designs

- Heim proposes an evaluation cluster of 128–512 state-of-the-art GPUs; this is a design specification rather than installed capacity or a measured future-model requirement. [Heim 2024 f1](../sources/AI%20infrastructure%20security/2026-10-14/A%20Trusted%20AI%20Compute%20Cluster%20for%20AI%20Verification%20and%20Evaluation.md).

- Lucid Labs labels its retrofit kit hypothetical and its programme Stage 2 of 4; illustrative receipts are not completed adversarial validation records. [Lucid Computing undated f1](../sources/AI%20infrastructure%20security/2026-10-14/Red-teaming%20at%20Lucid%20Labs%20-%20validation%20cluster.md).

- Gloria Z's TEE governance design distinguishes accuracy, policy adherence and completeness: attesting one confidential VM does not stop its host launching another that bypasses safeguards, and vendor-generated attestation-key provenance remains a trust dependency. The post provides no deployed multi-cloud completeness test. [Gloria Z 2026 f1–f3](../sources/AI%20infrastructure%20security/2026-10-18/On%20TEEs%20for%20Privacy-Preserving%20Monitoring%20in%20AI%20Governance.md)

### Recomputation prototypes

- TeleSparse's October 2025 CPU experiments reduce ResNet-20/CIFAR-100 proving time from 564 to 307 seconds at 50% sparsity versus EZKL, with ZK accuracy falling 67.9% to 67.2%. Weight commitments are included in the verification key; architecture, inputs, outputs and sparsity-ratio leakage remain public. These transformed/quantized-model proofs neither establish an organizational approval workflow nor detect every undeclared workload. [Maheri et al. 2025 f1-f3; Methods and limits](../sources/AI%20infrastructure%20security/2026-10-22/TeleSparse%20-%20Private-Weight%20Verification%20Costs%20and%20Commitment%20Limits.md)

- Amodo's Stage 1 splits eight H100 SXM GPUs equally between prover and verifier and reports 37,500 prompt runs over six prover–verifier pairs; it is a developer-run experiment. [Amodo Design 2026 f1](../sources/AI%20infrastructure%20security/2026-10-14/An%20Inference%20Verification%20Prototype%20-%20Stage%201.md).

- DiFR reports quantization detection AUC above .999 within 300 output tokens in controlled misconfiguration tests; sampled output replay does not establish absence of undeclared work. [DiFR: Inference Verification Despite Nondeterminism f2](../sources/AI%20infrastructure%20security/2026-10-15/DiFR%20-%20Inference%20Verification%20Despite%20Nondeterminism.md).

- Attestable labels its Gemma 4 31B throughput figures alpha results; the public announcement provides self-reported performance without linked code or an external audit. [Proving LLMs at Scale f1](../sources/AI%20infrastructure%20security/2026-10-15/Proving%20LLMs%20at%20Scale%20-%20Attestable.md).

- Bit-Exact AI Inference reports zero replay differences for Qwen3-4B on A100 at sequence lengths 32 and 250; selected deterministic replay checks declared computation rather than completeness of captured or undeclared work. [Bit-Exact AI Inference Verification Without Performance Tradeoffs c2imp20261015-15-f2](../sources/AI%20infrastructure%20security/2026-10-15/Bit-Exact%20AI%20Inference%20Verification%20Without%20Performance%20Tradeoffs.md).

- Amodo's September cluster has eight H100 SXMs and four H200 NVLs and reports a 2–8-times verifier performance advantage; the measured tensor-pipe ratio is not a financial cost ratio. [Amodo Design 2026 f1](../sources/AI%20infrastructure%20security/2026-10-14/Scaling%20Recomputation%20Inference%20Verification.md).

- Jin and colleagues' AFTUNE verification occurs after execution; online auditing can expose sampling preferences, so replay checks do not establish prevention before computation's effects. [Jin 2026 f1](../sources/AI%20infrastructure%20security/2026-10-15/Trusting%20What%20You%20Cannot%20See%20-%20auditable%20fine-tuning%20and%20inference.md)

### Interconnect and evidence capture

- The interconnect prototype uses two nodes with two A100 PCIe GPUs per node, without NVLink, InfiniBand or GPUDirect RDMA; its hardware scope is explicit. [Scher / Sarbakysh 2026 f1](../sources/AI%20infrastructure%20security/2026-10-14/De-risking%20Interconnect%20Limits%20for%20AI%20Verification.md).

- Amodo's optical-tap pilot isolates a single prover link with no other uplink, and colocates front-end and verifier; this is a laboratory topology rather than an audited production inventory. [Amodo Design 2026 f1](../sources/AI%20infrastructure%20security/2026-10-14/Fitting%20a%20Network%20TAP%20to%20our%20Inference%20Verification%20Prototype.md).

- The network-hashing experiment drives actual arriving packets through a 400G DAC link to a DPDK hashing receiver, distinct from its static-buffer tests. [Amodo Design 2026 f1](../sources/AI%20infrastructure%20security/2026-10-14/Network%20Traffic%20Hashing.md).

- Lucid Computing describes Traffic Shaping as not yet implemented or red-teamed and says a proof of concept was being developed; its workload-classification mechanism remains a design-stage proposal. [Traffic Shaping for Workload Classification c2i-20261015-166-f1](../sources/AI%20infrastructure%20security/2026-10-15/Traffic%20Shaping%20for%20Workload%20Classification.md).

### Undeclared facilities and concealment

- SIEVE estimates at least 7,150 daily ice trucks for one GW of heat and around 360 for 50 MW, calling the calculation a floor; these are logistics estimates rather than observations. [Cosio 2026 f1](../sources/AI%20infrastructure%20security/2026-10-14/SIEVE%20-%20Can%20an%20AI%20Data%20Center%20Hide%20Its%20Heat.md).

### Power and side-channel measurement

- Cankur and colleagues join 10-second GPU telemetry to Slurm allocation/time records because counters lack job IDs. Their March 1-April 1, 2025 Perlmutter analysis retains 75,703 filtered jobs; selection and sampling limit independent identity attribution or complete unauthorized-work detection. [Cankur et al. 2026 edition f1-f3, v1](../sources/AI%20infrastructure%20security/2026-10-20/Characterizing%20Production%20GPU%20Workloads%20using%20System-wide%20Telemetry%20Data.md)

- Zhang and colleagues' platform-inference study reports 83.9% accuracy across 18 mixed GPU/arithmetic/kernel labels using 256 requests in its white-box setting. The language-model method uses top-256 logits and combines four responses per SVM sample; held-out-model transfer ranges from 22.7% to 60.3% against 25% chance. Matched-setting accuracy therefore does not establish reliable hardware verification from ordinary generated text alone. [Hardware and Software Platform Inference 2025 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Hardware%20and%20Software%20Platform%20Inference.md)

- GPU timing and memory puzzles test T4/H100 hardware, but the authors call usage signals heuristic indicators rather than proofs; they do not establish enforceable compute accounting. [Monfared / Ganji 2026 f1](../sources/AI%20infrastructure%20security/2026-10-14/Timing%20and%20Memory%20Telemetry%20on%20GPUs%20for%20AI%20Governance.md).

- Physical side-channel identification collects 930 genuine and 680 adversarial five-second recordings on one H200; every training trace includes an optimizer update, a consequential sampling condition. [Gargiulo / Kulp 2026 f1](../sources/AI%20infrastructure%20security/2026-10-14/Workload%20Identification%20with%20Physical%20Side%20Channels%20for%20AI%20Governance.md).

- Feng and colleagues' CJ-Sniffer unauthorized-versus-user-initiated mining recall is 8.75% at zero legitimate background load versus 95.51% at 50% load; mining detection and authorization classification differ. [Feng 2022 f3](../sources/AI%20infrastructure%20security/2026-10-15/CJ-Sniffer%20-%20Measurement%20and%20Content-Agnostic%20Detection%20of%20Cryptojacking%20Traffic.md)

- Park and colleagues' CryptoGuard reports roughly 85 seconds collection plus classification across 100 cases, including two roughly 35-second collections; inference alone understates the warning clock. [Park 2025 f1](../sources/AI%20infrastructure%20security/2026-10-15/CryptoGuard%20-%20Detection%20pipeline%20timing%20and%20response%20limits.md)

- Arefin and Serwadda assign unseen variants into represented families at 42%, with an introductory 41% discrepancy; this does not establish exact identification of an unfamiliar architecture. [Arefin 2021 f3](../sources/AI%20infrastructure%20security/2026-10-15/Deep%20Neural%20Exposure%20-%20GPU%20power%20fingerprints%20and%20unseen%20variants.md)

- Hu and colleagues' DeepSniffer uses K40 performance counters to emulate bus snooping; architectural reconstruction assumes a rich observer rather than ordinary provider metadata or a deployed physical tap. [Hu 2020 f1](../sources/AI%20infrastructure%20security/2026-10-15/DeepSniffer%20-%20Architecture%20reconstruction%20from%20memory%20and%20execution%20hints.md)

- Russo and colleagues' field detector runs every three hours over overlapping thirty-minute windows; among 52 positives at roughly 100,000 endpoints over two weeks, five conversations were confirmed mining and 47 remained unconfirmed. [Russo 2021 f2](../sources/AI%20infrastructure%20security/2026-10-15/Detection%20of%20illicit%20cryptomining%20using%20network%20metadata.md)

- Patwari and colleagues classify held-out variants from represented families at 87.2%; this is neither arbitrary unknown-family discovery nor exact-checkpoint recognition. [Patwari 2022 f2](../sources/AI%20infrastructure%20security/2026-10-15/DNN%20architecture%20fingerprinting%20on%20edge%20devices%20-%20Unknown%20variants%20and%20noise.md)

- Ahmadi et al. report normalized layer edit error increasing from 0.05 to 1.8 under DNN-Alias; this author-run architecture-recovery experiment measures reconstruction error, rather than undetected-deployment rates. [Ahmadi 2023 f2](../sources/AI%20infrastructure%20security/2026-10-15/DNN-Alias%20-%20Layer%20balancing%20against%20adaptive%20architecture%20recovery.md)

- Vercellino et al.'s whole-facility planning simulations omit cooling and power-distribution losses; their node-level measurements and one-year simulations are not direct whole-facility metering. [Vercellino 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/Facility%20Power%20Profiles%20-%20Node%20Measurement%20Is%20Not%20Facility%20Verification.md)

- Maia et al.'s magnetic side-channel attack requires known-size queries and physical signal collection, without host code execution; it does not establish architecture classification from ordinary cloud telemetry. [Maia 2022 f2](../sources/AI%20infrastructure%20security/2026-10-15/GPU%20magnetic%20side%20channel%20-%20Architecture%20recovery%20before%20Hopper.md)

- Yang et al.'s measurement protocol reduces mean energy error from 39.27% to 4.89% across nine selected benchmarks and three cases; the 34.38 difference is percentage points, and external reference measurements also have limits. [Yang 2023 f2](../sources/AI%20infrastructure%20security/2026-10-15/GPU%20Power%20Telemetry%20-%20Sampling%20Is%20Not%20Continuous%20Ground%20Truth.md)

- InferNet assumes a runnable target executable and access to profilers such as nvprof; its architecture results do not establish passive identification of an inaccessible tenant from ordinary external telemetry. [Anwar 2023 f1](../sources/AI%20infrastructure%20security/2026-10-15/InferNet%20-%20Aggregate%20profiler%20fingerprints%20and%20their%20access%20limits.md)

- MagTracer's GTX1080 Ti-to-13-GPU transfer averages 83.3% true positives, but reaches only 49% on RTX3070; concurrent intensive graphics can also push true positives below 50%, qualifying within-device detector scores. [Xiao 2023 f2](../sources/AI%20infrastructure%20security/2026-10-15/MagTracer%20-%20Device%20Transfer%20Limits%20Physical%20Workload%20Detection.md)

- Tahir et al.'s covert-mining detector samples CPU processes for two seconds but uses a 120-second GPU training window because nvprof lacked live periodic sampling; the CPU sampling interval is not a demonstrated GPU onset-to-alert clock. [Tahir 2017 f1](../sources/AI%20infrastructure%20security/2026-10-15/Mining%20on%20Someone%20Else%E2%80%99s%20Dime%20-%20MineGuard.md)

- ModelSpy's reported 97.6% segmentation counts time steps and its aggregate 94% hyperparameter result counts matching parameters; neither percentage is an exact-model or complete-weight recovery success rate. [Xiao 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/ModelSpy%20-%20Architecture%20Leakage%20Is%20Not%20Deployment%20Verification.md)

- Li et al.'s NeurObfuscator example reports normalized layer edit error 2.44 at 2% inference-latency overhead; this selected architecture-disguise result is not an undetected-deployment percentage or an adaptive-defense guarantee. [Li 2021 f1](../sources/AI%20infrastructure%20security/2026-10-15/NeurObfuscator%20-%20Deliberate%20architecture%20disguise%20and%20author%20correction.md)

- NeuroUnlock reduces mean held-out generated-CNN layer edit error from 0.62 to 0.20 after learning to undo NeurObfuscator; this adaptive recovery assumes privileged profiling and access to the obfuscation tool. [Ahmadi 2022 f2](../sources/AI%20infrastructure%20security/2026-10-15/NeuroUnlock%20-%20Adaptive%20recovery%20of%20obfuscated%20architectures.md)

- Kim and colleagues' TIMESLICE-SANDWICH reports 94.40% mean F1 among 20 known training-model candidates on three RTX GPUs; disjoint input images do not establish unknown-model or confidential-GPU verification. [Kim 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/TIMESLICE-SANDWICH%20-%20Training%20model%20identity%20and%20changing%20background%20load.md)

- Zhou and colleagues distinguish trace-level from program-disjoint hardware-counter validation: 962 benign and 962 malicious programs ran 32 times each. Splitting traces from the same program across train/test permits overlap, so apparent malware classification need not identify malicious intent on unfamiliar workloads. [Zhou 2018 f2](../sources/AI%20infrastructure%20security/2026-10-16/Hardware%20Performance%20Counters%20Can%20Detect%20Malware%20-%20Myth%20or%20Fact.md)

- Pedersen and colleagues report fleet-efficiency correlation r=0.53 across 608 H100 production jobs; excluding 82 jobs after identifying FLOPs errors raises r to 0.78. This diagnostics result is sensitive to accounting and selection, rather than validation of workload identity or absence of hidden compute. [Pedersen 2026 f1](../sources/AI%20infrastructure%20security/2026-10-16/Instant%20GPU%20Efficiency%20Visibility%20at%20Fleet%20Scale.md)

- Almusaddar and colleagues assume ShadowScope’s PMU commands and data are protected from tampering, while its collector uses the victim CUDA context. Kernel-validation telemetry therefore depends on collection integrity and context access rather than providing an independent boundary by itself. [Almusaddar 2025 f1](../sources/AI%20infrastructure%20security/2026-10-16/ShadowScope%20-%20GPU%20Monitoring%20and%20Validation%20via%20Composable%20Side%20Channel%20Signals.md)

- Xu and colleagues' Wave prototype checks model-size promises using trusted GPU counters, assuming single-GPU execution; distributed inference and several serving optimizations are excluded. Its controlled tests report no observed false positives, while the best H100 counter collection still exceeds 1,196% overhead, and the authors explicitly withhold deployment readiness. [Xu et al. 2026 f1–f4](../sources/AI%20infrastructure%20security/2026-10-18/Wave%20-%20Privacy-Preserving%20Model%20Oversight.md)

- Zou and colleagues classify kernel entries from 83 applications/kernels on K40/P100/V100 with architecture-specific retraining and a 50/25/25 train/validation/test split. Fused-trace RNN accuracy is 93%/97%/93%; real HPC-system evaluation remains future work. [GPU computation fingerprints 2019 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/GPU%20Fingerprinting%20-%20Historical%20Workload%20Detection%20Limits.md)

### Research-use restrictions and semantic auditors

- Basu reports 44 pool-accepted non-AI shares (3 NVIDIA, 41 AMD) on the tested Pearl protocol. This demonstrates acceptance of non-AI work rather than network-wide absence of useful AI; the ordinary-miner payout observation is a separate experiment. [Basu 2026 f1-f3, v1](../sources/AI%20infrastructure%20security/2026-10-20/The%20Usefulness%20Gap%20in%20Proof-of-Useful-Work%20-%20Computation%20Is%20Not%20Purpose.md)

- The Fall 2026 GPU-communication mentorship listing says mentees will implement a training detector; it is a prospective project rather than completed detection evidence. [Monitoring GPU Communication Patterns for LLM Training Detection f1](../sources/AI%20infrastructure%20security/2026-10-15/Monitoring%20GPU%20Communication%20Patterns%20for%20LLM%20Training%20Detection%20-%20SPAR.md).

- Pacing AI Requires Proof proposes both approved-computation proofs and residual-capacity accounting, explicitly distinguishing proof of some work from proof of all work; this remains a design. [Pacing AI Requires Proof f1](../sources/AI%20infrastructure%20security/2026-10-15/Pacing%20AI%20Requires%20Proof%20-%20Attestable.md).

- Agentic Witnessing audits 21 repositories against five questions using emulated TEEs and attestation; this experiment does not demonstrate hardware-attested auditing. [Agentic Witnessing: Pragmatic and Scalable TEE-Enabled Privacy-Preserving Auditing f1](../sources/AI%20infrastructure%20security/2026-10-15/Agentic%20Witnessing%20-%20Emulated%20TEE%20semantic%20audits.md).

- Inspector Agents reports 15 successful adaptive attacks across 60 development rounds followed by patches; these rounds do not constitute a held-out final attack-success estimate. [Inspector Agents f2](../sources/AI%20infrastructure%20security/2026-10-15/Inspector%20Agents%20-%20Workload%20log%20prototype.md).

- The AI Verification programme describes a 32-GPU instrumented cluster; its workplan still includes integrating discrete components into a system. [AI Verification — Verifying High-Stakes AI Agreements f1](../sources/AI%20infrastructure%20security/2026-10-15/Amodo%20AI%20verification%20-%20Integration%20milestones%20and%20public%20status.md).

- Sun and colleagues adapt a frozen model through continuous-prompt input and masked-position-logit output; that residual-learning example assumes a stronger API than token input/output. [Sun 2022 f1](../sources/AI%20infrastructure%20security/2026-10-15/Black-Box%20Tuning%20for%20Language-Model-as-a-Service.md)

- Google's Coral arrangement accelerates the inference backbone while training the last layer on the CPU; an inference-only accelerator can coexist with host-side adaptation. [Tank 2019 f1](../sources/AI%20infrastructure%20security/2026-10-15/Coral%20transfer%20learning%20-%20Inference%20backbone%20and%20CPU%20training%20head.md)

- Amaral and colleagues' QScheduler uses the INT8 NPU only for forward passes while a CPU estimates gradients and updates weights, demonstrating learning when mutable host state remains available. [Amaral 2026 f1](../sources/AI%20infrastructure%20security/2026-10-15/QScheduler%20-%20Zeroth-order%20training%20on%20an%20INT8%20inference%20NPU.md)

- Taalas advertises LoRA support alongside HC1's hardwired base model, without establishing on-chip adapter optimization; model-specific inference silicon alone does not certify an adaptation bound. [Bajic f2](../sources/AI%20infrastructure%20security/2026-10-15/The%20path%20to%20ubiquitous%20AI%20-%20Taalas%20hardwired%20models%20and%20LoRA%20support.md)

- Kuehne-Schlinkert's small federated-client experiment detects 48/48 tested attacker instances using checksum auditing, but catches an implemented clean-copy response 0/48 times. Section VI-E also refers to 72 instances, an unresolved denominator conflict. Matching audited state therefore does not bind the check to the attacked computation; trusted-execution/proof remedies remain proposals. [Gradient Auditing v1 f1-f2; v1](../sources/AI%20infrastructure%20security/2026-11-05/Gradient%20Auditing%20-%20Clean-Copy%20Evasion%20and%20State%20Binding.md)

## Views

- Kimpson, Baker, Graham · Integrated power alone weakly constrains hidden work; stronger assurance needs other channels and workload restrictions. · MATS/Oxford preprint · [Power v1](../sources/AI%20infrastructure%20security/2026-10-14/Can%20Power%20Draw%20Constrain%20Covert%20Compute.md)

- Harack, Trager et al. (AIGI) · Many agreements are verifiable without speculative advances; data-centre rules "within a few years" with serious effort; absent political will, computations "will remain largely unverifiable"; verification needs enforcement too; track AI chips now. Licence control by prover, verifier or many parties carries different sovereignty costs. · Field's core authors on their own agenda · [Harack v1, v3, v5, v6, v10](../sources/AI%20policy%20and%20governance/2026-10-12/Verification%20for%20International%20AI%20Governance.md)

- Berrang (SASH) · Price per proof matters more than overhead: one proof per 10,000 requests checks a million a day for $340–500; sampling works only if the draw is unpredictable and answers are committed first; engineering could bring proving "closer to twelve minutes"; TEEs are "a sensible starting point for a first agreement"; matching what providers serve is the main gap. · Builder; also works on TEEs (disclosed) · [SASH v1–v5](../sources/AI%20policy%20and%20governance/2026-10-12/Towards%20Proving%20Frontier-Scale%20LLM%20Inference.md)

- Cankaya et al.; SASH and coauthors · Output steganography "dominates all other residual channels by orders of magnitude"; build a tap demonstrator soon; start with inference verification for "visible wins"; verification R&D must be international. · Design authors; implementer seeking staff · [SeGaDev v1–v4](../sources/AI%20policy%20and%20governance/2026-10-12/Fingerprinting%20All%20AI%20Cluster%20IO%20Without%20Mutually%20Trusted%20Processors.md), [CNL v1–v3](../sources/AI%20policy%20and%20governance/2026-10-12/Internationalising%20AI%20Verification.md)

- Lu recommends bounded disclosures of objectively defined compute metrics and privacy-preserving collection, while warning that easy-to-measure metadata may correlate poorly with substantive danger. Her constitutional analysis is conditional legal scholarship, with no implemented or benchmarked monitoring system. [Lu 2025 f2, v1–v2](../sources/AI%20infrastructure%20security/2026-10-18/Compute%20Monitoring%20-%20Reviving%20the%20Encryption%20Backdoor%20Debate.md)

## Contradictions

- **Detector error tolerance.** "even a 5% error rate may be prohibitively high" (Cloud v4) against a telemetry classifier with 3.06% false positives that misses 13–57% of unseen attacks ([Telemetry f1, f2](../sources/AI%20infrastructure%20security/2026-10-12/Detecting%20Hidden%20ML%20Training%20With%20Zero-Overhead%20Telemetry.md)).

- **How costly are proofs of inference?** "impractical to apply at scale" in July 2025 (Harack f6); prior estimates of 10,000–500,000× (SASH f9); SASH's measured 400–1,100× for one greedy 8B request ([SASH f2](../sources/AI%20policy%20and%20governance/2026-10-12/Towards%20Proving%20Frontier-Scale%20LLM%20Inference.md)). The statements proved differ, so this is an update, not a refutation; zkLLM, DeepProve and SASH measure different things and are not one speed trend.

- **How fast is DeepProve?** Its Lagrange-led authors call it "the first system" for end-to-end verified LLM inference, 20–60× faster than the state of the art, using other papers' numbers ([DeepProve v1](../sources/AI%20policy%20and%20governance/2026-10-12/DeepProve%20-%20Verifiable%20End-to-End%20Large%20Language%20Model%20Inference.md)); Berrang says its tokens a minute "count all positions of one concatenated pass and exclude witness generation" (SASH f10).

- **Is confidential computing a starting point?** Berrang calls TEEs "a sensible starting point" (SASH v4); Harack et al. list confidential-computing robustness among unmet R&D (v5); O'Gara et al. say current TEEs are not assured against an operator with physical access ([HEM v6](../sources/AI%20infrastructure%20security/2026-10-12/Hardware-Enabled%20Mechanisms%20for%20Verifying%20Responsible%20AI%20Development.md)). The Blackwell study measures overhead, not robustness.

## Key numbers

Numbers and denominators appear with each source in Facts.

## Open questions

- Agenda items (AI infrastructure security), with what the library now has:

- How costly is it to hide large-scale AI compute, and which verification mechanisms have been prototyped or red-teamed? Partly answered: Rahman prices distributed hardware; the power and underwater papers bound two detection routes; SASH and the FPGA project have prototypes; individual telemetry and auditor mechanisms have bounded adversarial tests, while no independent end-to-end system red team is recorded.

- Who builds provers or attestation for declared workloads? SASH (prover; logger), Lagrange Labs (DeepProve), the SeGaDev authors (design only), Berkeley-AI-Risk (inference-only FPGA).

- Which attestation mechanisms exist, including that a safety classifier ran? DeepProve proves a hallucination detector ran (f6); see [[Remote attestation of AI inference]].

- How could an AI agreement be evaded? SeGaDev quantifies covert channels; Rahman models distributed evasion; the power paper bounds hidden work inside declared hardware.

- How trustworthy are hardware roots of trust and confidential computing on accelerators? Open; the Blackwell study addresses cost only.

- Deep-research prompt 6 (Verifying how large-scale AI compute is used).

- Verifying International Agreements on AI: RAND's six verification layers (Baker et al., 2025); SeGaDev targets its subgoals 1A and 2A; SASH cites its 500,000× proof-cost estimate.

- Mechanisms to Verify International Agreements About AI Development: MIRI's 2024 map with lead times; inference monitoring tractable only if weights stay in a few secured data centres.

- How to hide a data center; Key problems in AI infrastructure security (Chaver: "are there privacy-preserving ways to monitor for rogue deployments?"); Updates in AI Verification (2026 timeline, including the Netherlands' hardware-verification research agenda, 24 September 2026); Faster AI Diffusion Through Hardware-Based Verification (IFP, 2025; not yet read for the vault).

## Gaps

- No field recall or false-positive trade-off measured at an actual AI compute provider; no multi-node, custom-CUDA or non-NVIDIA telemetry test.

- No measured end-to-end price of evasion. Rahman models distributed hardware cost only; nothing prices falsified ownership, compromised meters, colluding or uncovered providers, or a dark facility.

- Independent end-to-end assurance remains missing. Batch-proof implementation and delivered-response limits are in [[Verifiable LLM inference protocols and checking assumptions]]. SeGaDev and neutral data-centre proposals remain unbuilt.

## Sources

- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](../sources/AI%20infrastructure%20security/2026-10-12/An%20International%20Agreement%20to%20Prevent%20the%20Premature%20Creation%20of%20Artificial%20Superintelligence.md) · tier 1 · paper · 2025
- [Benchmarking Confidential Computing Performance on NVIDIA Blackwell GPUs](../sources/AI%20policy%20and%20governance/2026-10-12/Blackwell%20Confidential%20Computing%20-%20Performance%20Is%20Not%20Security%20Certification.md) · tier 1 · paper · 2026
- [Can Power Draw Constrain Covert Compute? Limits of Analogue Verification for AI Governance](../sources/AI%20infrastructure%20security/2026-10-14/Can%20Power%20Draw%20Constrain%20Covert%20Compute.md) · tier 1 · paper · 2026
- [Computing Power and the Governance of Artificial Intelligence](../sources/AI%20infrastructure%20security/2026-10-12/Computing%20Power%20and%20the%20Governance%20of%20Artificial%20Intelligence.md) · tier 1 · paper · 2024
- [Could Underwater Data Centers Pose a Risk to AI Treaty Verification?](../sources/AI%20infrastructure%20security/2026-10-14/Could%20Underwater%20Data%20Centers%20Pose%20a%20Risk%20to%20AI%20Treaty%20Verification.md) · tier 1 · paper · 2026
- [Detecting Hidden ML Training With Zero-Overhead Telemetry](../sources/AI%20infrastructure%20security/2026-10-12/Detecting%20Hidden%20ML%20Training%20With%20Zero-Overhead%20Telemetry.md) · tier 1 · paper · 2026
- [Detection of illicit cryptomining using network metadata](../sources/AI%20infrastructure%20security/2026-10-15/Detection%20of%20illicit%20cryptomining%20using%20network%20metadata.md) · tier 1 · paper · 2021
- [DiFR: Inference Verification Despite Nondeterminism](../sources/AI%20infrastructure%20security/2026-10-15/DiFR%20-%20Inference%20Verification%20Despite%20Nondeterminism.md) · tier 1 · paper · 2025
- [Fitting a Network TAP to our Inference Verification Prototype](../sources/AI%20infrastructure%20security/2026-10-14/Fitting%20a%20Network%20TAP%20to%20our%20Inference%20Verification%20Prototype.md) · tier 1 · post · 2026
- [Hardware-Enabled Mechanisms for Verifying Responsible AI Development](../sources/AI%20infrastructure%20security/2026-10-12/Hardware-Enabled%20Mechanisms%20for%20Verifying%20Responsible%20AI%20Development.md) · tier 1 · paper · 2025
- [InferNet: Exploiting Aggregate GPU Profiles as Side-Channel for DNN Architecture Inference](../sources/AI%20infrastructure%20security/2026-10-15/InferNet%20-%20Aggregate%20profiler%20fingerprints%20and%20their%20access%20limits.md) · tier 1 · paper · 2023
- [Trusting What You Cannot See: Auditable Fine-Tuning and Inference for Proprietary AI](../sources/AI%20infrastructure%20security/2026-10-15/Trusting%20What%20You%20Cannot%20See%20-%20auditable%20fine-tuning%20and%20inference.md) · tier 1 · paper · 2026
- [Verification for International AI Governance](../sources/AI%20policy%20and%20governance/2026-10-12/Verification%20for%20International%20AI%20Governance.md) · tier 1 · report · 2025
- [Workload Identification with Physical Side Channels for AI Governance](../sources/AI%20infrastructure%20security/2026-10-14/Workload%20Identification%20with%20Physical%20Side%20Channels%20for%20AI%20Governance.md) · tier 1 · paper · 2026
- [Wave: Leveraging Architecture Observation for Privacy-Preserving Model Oversight](../sources/AI%20infrastructure%20security/2026-10-18/Wave%20-%20Privacy-Preserving%20Model%20Oversight.md) · tier 1 · paper · 2026
- [Hardware and Software Platform Inference](../sources/AI%20infrastructure%20security/2026-10-19/Hardware%20and%20Software%20Platform%20Inference.md) · tier 1 · paper · 2024
- [Characterizing Production GPU Workloads using System-wide Telemetry Data](../sources/AI%20infrastructure%20security/2026-10-20/Characterizing%20Production%20GPU%20Workloads%20using%20System-wide%20Telemetry%20Data.md) · tier 1 · paper · 2025
- [The Usefulness Gap in Proof-of-Useful-Work: An Empirical Study of Pearl's cuPOW Protocol](../sources/AI%20infrastructure%20security/2026-10-20/The%20Usefulness%20Gap%20in%20Proof-of-Useful-Work%20-%20Computation%20Is%20Not%20Purpose.md) · tier 1 · paper · 2026
- [Quantization-Tolerant Gradient Auditing for Active Inference-Attack Detection in Federated Learning](../sources/AI%20infrastructure%20security/2026-11-05/Gradient%20Auditing%20-%20Clean-Copy%20Evasion%20and%20State%20Binding.md) · tier 1 · paper · 2026
- [Fingerprinting Anomalous Computation with RNN for GPU-Accelerated HPC Machines](../sources/AI%20infrastructure%20security/2026-11-05/GPU%20Fingerprinting%20-%20Historical%20Workload%20Detection%20Limits.md) · tier 1 · paper · 2019
- [A Trusted AI Compute Cluster for AI Verification and Evaluation](../sources/AI%20infrastructure%20security/2026-10-14/A%20Trusted%20AI%20Compute%20Cluster%20for%20AI%20Verification%20and%20Evaluation.md) · tier 2 · post · 2024
- [Agentic Witnessing: Pragmatic and Scalable TEE-Enabled Privacy-Preserving Auditing](../sources/AI%20infrastructure%20security/2026-10-15/Agentic%20Witnessing%20-%20Emulated%20TEE%20semantic%20audits.md) · tier 2 · paper · 2026
- [AI Verification — Verifying High-Stakes AI Agreements](../sources/AI%20infrastructure%20security/2026-10-15/Amodo%20AI%20verification%20-%20Integration%20milestones%20and%20public%20status.md) · tier 2 · webpage · undated
- [An Inference Verification Prototype — Stage 1](../sources/AI%20infrastructure%20security/2026-10-14/An%20Inference%20Verification%20Prototype%20-%20Stage%201.md) · tier 2 · post · 2026
- [Bit-Exact AI Inference Verification Without Performance Tradeoffs](../sources/AI%20infrastructure%20security/2026-10-15/Bit-Exact%20AI%20Inference%20Verification%20Without%20Performance%20Tradeoffs.md) · tier 2 · paper · 2026
- [Black-Box Tuning for Language-Model-as-a-Service](../sources/AI%20infrastructure%20security/2026-10-15/Black-Box%20Tuning%20for%20Language-Model-as-a-Service.md) · tier 2 · paper · 2022
- [CJ-Sniffer: Measurement and Content-Agnostic Detection of Cryptojacking Traffic](../sources/AI%20infrastructure%20security/2026-10-15/CJ-Sniffer%20-%20Measurement%20and%20Content-Agnostic%20Detection%20of%20Cryptojacking%20Traffic.md) · tier 2 · paper · 2022
- [CryptoGuard: Lightweight Hybrid Detection and Response to Host-based Cryptojackers in Linux Cloud Environments](../sources/AI%20infrastructure%20security/2026-10-15/CryptoGuard%20-%20Detection%20pipeline%20timing%20and%20response%20limits.md) · tier 2 · paper · 2025
- [De-risking Interconnect Limits for AI Verification](../sources/AI%20infrastructure%20security/2026-10-14/De-risking%20Interconnect%20Limits%20for%20AI%20Verification.md) · tier 2 · report · 2026
- [Deep Neural Exposure: You Can Run, But Not Hide Your Neural Network Architecture!](../sources/AI%20infrastructure%20security/2026-10-15/Deep%20Neural%20Exposure%20-%20GPU%20power%20fingerprints%20and%20unseen%20variants.md) · tier 2 · paper · 2021
- [DeepProve: Verifiable End-to-End Large Language Model Inference](../sources/AI%20policy%20and%20governance/2026-10-12/DeepProve%20-%20Verifiable%20End-to-End%20Large%20Language%20Model%20Inference.md) · tier 2 · paper · 2026
- [DeepSniffer: A DNN Model Extraction Framework Based on Learning Architectural Hints](../sources/AI%20infrastructure%20security/2026-10-15/DeepSniffer%20-%20Architecture%20reconstruction%20from%20memory%20and%20execution%20hints.md) · tier 2 · paper · 2020
- [DNN Model Architecture Fingerprinting Attack on CPU-GPU Edge Devices](../sources/AI%20infrastructure%20security/2026-10-15/DNN%20architecture%20fingerprinting%20on%20edge%20devices%20-%20Unknown%20variants%20and%20noise.md) · tier 2 · paper · 2022
- [DNN-Alias: Deep Neural Network Protection Against Side-Channel Attacks via Layer Balancing](../sources/AI%20infrastructure%20security/2026-10-15/DNN-Alias%20-%20Layer%20balancing%20against%20adaptive%20architecture%20recovery.md) · tier 2 · paper · 2023
- [Fingerprinting All AI Cluster I/O Without Mutually Trusted Processors](../sources/AI%20policy%20and%20governance/2026-10-12/Fingerprinting%20All%20AI%20Cluster%20IO%20Without%20Mutually%20Trusted%20Processors.md) · tier 2 · paper · 2026
- [Inspector Agents](../sources/AI%20infrastructure%20security/2026-10-15/Inspector%20Agents%20-%20Workload%20log%20prototype.md) · tier 2 · post · 2026
- [MagTracer: Detecting GPU Cryptojacking Attacks via Magnetic Leakage Signals](../sources/AI%20infrastructure%20security/2026-10-15/MagTracer%20-%20Device%20Transfer%20Limits%20Physical%20Workload%20Detection.md) · tier 2 · paper · 2023
- [Measurement of Generative AI Workload Power Profiles for Whole-Facility Data Center Infrastructure Planning](../sources/AI%20infrastructure%20security/2026-10-15/Facility%20Power%20Profiles%20-%20Node%20Measurement%20Is%20Not%20Facility%20Verification.md) · tier 2 · paper · 2026
- [Mining on Someone Else’s Dime: Mitigating Covert Mining Operations in Clouds and Enterprises](../sources/AI%20infrastructure%20security/2026-10-15/Mining%20on%20Someone%20Else%E2%80%99s%20Dime%20-%20MineGuard.md) · tier 2 · paper · 2017
- [Network Traffic Hashing](../sources/AI%20infrastructure%20security/2026-10-14/Network%20Traffic%20Hashing.md) · tier 2 · post · 2026
- [NeurObfuscator: A Full-stack Obfuscation Tool to Mitigate Neural Architecture Stealing](../sources/AI%20infrastructure%20security/2026-10-15/NeurObfuscator%20-%20Deliberate%20architecture%20disguise%20and%20author%20correction.md) · tier 2 · paper · 2021
- [NeuroUnlock: Unlocking the Architecture of Obfuscated Deep Neural Networks](../sources/AI%20infrastructure%20security/2026-10-15/NeuroUnlock%20-%20Adaptive%20recovery%20of%20obfuscated%20architectures.md) · tier 2 · paper · 2022
- [Pacing AI Requires Proof](../sources/AI%20infrastructure%20security/2026-10-15/Pacing%20AI%20Requires%20Proof%20-%20Attestable.md) · tier 2 · post · undated
- [Part-time Power Measurements: nvidia-smi's Lack of Attention](../sources/AI%20infrastructure%20security/2026-10-15/GPU%20Power%20Telemetry%20-%20Sampling%20Is%20Not%20Continuous%20Ground%20Truth.md) · tier 2 · paper · 2023
- [Peering Inside the Black-Box: Long-Range and Scalable Model Architecture Snooping via GPU Electromagnetic Side-Channel](../sources/AI%20infrastructure%20security/2026-10-15/ModelSpy%20-%20Architecture%20Leakage%20Is%20Not%20Deployment%20Verification.md) · tier 2 · paper · 2026
- [Proving LLMs at Scale](../sources/AI%20infrastructure%20security/2026-10-15/Proving%20LLMs%20at%20Scale%20-%20Attestable.md) · tier 2 · post · undated
- [QScheduler: Adaptive Gradient Sampling for Zeroth-Order On-Device Training on INT8 NPUs](../sources/AI%20infrastructure%20security/2026-10-15/QScheduler%20-%20Zeroth-order%20training%20on%20an%20INT8%20inference%20NPU.md) · tier 2 · paper · 2026
- [Scaling Recomputation Inference Verification](../sources/AI%20infrastructure%20security/2026-10-14/Scaling%20Recomputation%20Inference%20Verification.md) · tier 2 · post · 2026
- [The path to ubiquitous AI](../sources/AI%20infrastructure%20security/2026-10-15/The%20path%20to%20ubiquitous%20AI%20-%20Taalas%20hardwired%20models%20and%20LoRA%20support.md) · tier 2 · post · undated
- [TIMESLICE-SANDWICH: A GPU Side-Channel Attack Exploiting Time-Sliced Scheduling](../sources/AI%20infrastructure%20security/2026-10-15/TIMESLICE-SANDWICH%20-%20Training%20model%20identity%20and%20changing%20background%20load.md) · tier 2 · paper · 2026
- [Timing and Memory Telemetry on GPUs for AI Governance](../sources/AI%20infrastructure%20security/2026-10-14/Timing%20and%20Memory%20Telemetry%20on%20GPUs%20for%20AI%20Governance.md) · tier 2 · paper · 2026
- [Towards Proving Frontier-Scale LLM Inference: Experimental results from our open-source ZKP prover measurement prototype](../sources/AI%20policy%20and%20governance/2026-10-12/Towards%20Proving%20Frontier-Scale%20LLM%20Inference.md) · tier 2 · report · 2026
- [Traffic Shaping for Workload Classification](../sources/AI%20infrastructure%20security/2026-10-15/Traffic%20Shaping%20for%20Workload%20Classification.md) · tier 2 · post · 2026
- [zkLLM: Zero Knowledge Proofs for Large Language Models](../sources/AI%20infrastructure%20security/2026-10-12/zkLLM%20-%20Zero%20Knowledge%20Proofs%20for%20Large%20Language%20Models.md) · tier 2 · paper · 2024
- [Beyond Training: A Feasibility Taxonomy for Inference-Time AI Governance](../sources/AI%20policy%20and%20governance/2026-10-12/Inference-Time%20Governance%20Taxonomy%20-%20Available%20Components%20and%20Weak%20Validation.md) · tier 3 · paper · 2026
- [Can one hear the shape of a neural network?: Snooping the GPU via Magnetic Side Channel](../sources/AI%20infrastructure%20security/2026-10-15/GPU%20magnetic%20side%20channel%20-%20Architecture%20recovery%20before%20Hopper.md) · tier 3 · paper · 2022
- [Coral summer updates: Post-training quant support, TF Lite delegate, and new models!](../sources/AI%20infrastructure%20security/2026-10-15/Coral%20transfer%20learning%20-%20Inference%20backbone%20and%20CPU%20training%20head.md) · tier 3 · post · 2019
- [Hardware Performance Counters Can Detect Malware: Myth or Fact?](../sources/AI%20infrastructure%20security/2026-10-16/Hardware%20Performance%20Counters%20Can%20Detect%20Malware%20-%20Myth%20or%20Fact.md) · tier 3 · paper · 2018
- [Instant GPU Efficiency Visibility at Fleet Scale](../sources/AI%20infrastructure%20security/2026-10-16/Instant%20GPU%20Efficiency%20Visibility%20at%20Fleet%20Scale.md) · tier 3 · paper · 2026
- [Internationalising AI Verification](../sources/AI%20policy%20and%20governance/2026-10-12/Internationalising%20AI%20Verification.md) · tier 3 · post · 2026
- [Monitoring GPU Communication Patterns for LLM Training Detection](../sources/AI%20infrastructure%20security/2026-10-15/Monitoring%20GPU%20Communication%20Patterns%20for%20LLM%20Training%20Detection%20-%20SPAR.md) · tier 3 · webpage · undated
- [Red-teaming at Lucid Labs](../sources/AI%20infrastructure%20security/2026-10-14/Red-teaming%20at%20Lucid%20Labs%20-%20validation%20cluster.md) · tier 3 · webpage · undated
- [ShadowScope: GPU Monitoring and Validation via Composable Side Channel Signals](../sources/AI%20infrastructure%20security/2026-10-16/ShadowScope%20-%20GPU%20Monitoring%20and%20Validation%20via%20Composable%20Side%20Channel%20Signals.md) · tier 3 · paper · 2025
- [SIEVE: Can an AI Data Center Hide Its Heat?](../sources/AI%20infrastructure%20security/2026-10-14/SIEVE%20-%20Can%20an%20AI%20Data%20Center%20Hide%20Its%20Heat.md) · tier 3 · post · 2026
- [Compute Monitoring: Reviving the Encryption Backdoor Debate](../sources/AI%20infrastructure%20security/2026-10-18/Compute%20Monitoring%20-%20Reviving%20the%20Encryption%20Backdoor%20Debate.md) · tier 2 · article · 2025
- [On TEEs for Privacy-Preserving Monitoring in AI Governance](../sources/AI%20infrastructure%20security/2026-10-18/On%20TEEs%20for%20Privacy-Preserving%20Monitoring%20in%20AI%20Governance.md) · tier 2 · post · 2026
- [TeleSparse: Practical Privacy-Preserving Verification of Deep Neural Networks](../sources/AI%20infrastructure%20security/2026-10-22/TeleSparse%20-%20Private-Weight%20Verification%20Costs%20and%20Commitment%20Limits.md) · tier 2 · paper · 2025
