---
type: topic
title: "AI surveillance cost and authoritarian control"
areas: ["Internal power seizure", "AI infrastructure security"]
updated: 2026-10-17
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# AI surveillance cost and authoritarian control

**Scope.** This note covers four things:
- what AI-enabled mass surveillance would cost in inference compute, from benchmarks of text classification, speech transcription, camera re-identification, video queries and periodic LLM analysis, with the hardware and cloud prices used;
- which proposed compute thresholds such workloads would meet;
- what real deployments show: WeChat's image filtering, Microsoft's withdrawal of services, six state and private systems, and a 135-country misuse count;
- the literature on AI-enabled authoritarianism (including a geographers' framework) and on public openness to it, plus one proposal for AI-run surveillance as a safeguard (Forethought's "nightwatchman").

It answers the AI infrastructure security catastrophes-step item on the inference cost of surveillance, and bears on Internal power seizure. Neighbours: [[Catastrophe analyses of rogue AI deployments]] (stable totalitarianism and lock-in), [[Compute thresholds and hardware verification]], [[Stolen compute and exposed AI inference servers]], [[Insider controls in nuclear and classified programmes]] and [[Automation, economic insecurity and democratic backlash]] (how automation and economic insecurity shape voting and withdrawal, and the economic routes to democratic erosion).

**Read this first.**
- **The cited benchmarks do not measure a complete surveillance system.** The per-person arithmetic below applies scenario assumptions to engineering benchmarks:
  - a Hugging Face sentiment-classification post, on hosting Hugging Face sells;
  - the faster-whisper README, run on a consumer GPU by the maintainers;
  - NVIDIA's own tracking KPI page;
  - Epoch's modelled rack throughput.

  Prices are the seller's list prices; hardware figures are the vendor's specifications.
- **The units differ and must not be merged** ([L10] in `lessons/AI infrastructure security.md`): per text input, per audio-hour, per camera stream, per request, per continuously supervised person. Stage costs do not add up to a surveillance system. People are not a throughput unit; camera density and duty cycle are assumptions.
- **Task validity is thin.** The classifier scored about 58% on a sanity check of a sentiment task. The tracker's accuracy was tested on 8 people and 7 cameras. NoScope's speedups exclude video decoding. None tests detecting political organisation.
- **The large anchors are conditional and dated.** Bostrom's $140 per person-year (2019) is an affordability condition for a whole surveillance-and-response apparatus. Finnveden et al.'s 8 A100s at $10 an hour (2022) is a premise for brain-equivalent AI.
- **The deployment evidence is indirect.**
  - Citizen Lab's WeChat work is black-box testing from 2019.
  - Microsoft's account is the company's own.
  - Sania et al. code six cases from English-language journalism and NGO reports, looking only for enabling features.
  - Barez et al. is a position paper with some uncited claims.
  - Pew's figures come from a short read of a 2023 survey.
  - The GIRAI misuse count is a rights-based index whose authors warn of detection bias.
- **Two later sources are argument only.**
  - Dekeyser, Lynch and Maalsen's framework is a partial note: only the abstract and Crossref record could be read. It is a different work from Sania et al. and Barez et al.; do not merge the three.
  - Delaney and Taylor's "nightwatchman" is a normative Forethought essay about space colonisation. It gives no costs, probabilities or feasibility estimates, and its footnotes did not render.

## Overview

- **HuggingFace and NVIDIA report narrow benchmark workloads.** Short-text classification and camera tracking have specified hardware and accuracy tests; the scenario arithmetic in Facts does not establish a minimum resource requirement for population control. [HF classification f1](../sources/AI%20infrastructure%20security/2026-10-12/1%20Billion%20Classifications.md) [NVIDIA f1](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md)
- **The incoming institutional accounts retain an enforcement boundary.** Lian argues that police, soldiers and local officials remain needed for physical coercion; this is an abstract-level argument rather than a measured manpower estimate. [Authoritarian AI’s Last-Mile Problem f1](../sources/Internal%20power%20seizure/2026-10-14/Authoritarian%20AI%E2%80%99s%20Last-Mile%20Problem.md)
- **Anastasopoulos and Lian distinguish identification from threat prediction.** Their discussion is not an empirically established ceiling on authoritarian AI. [The Limits of Authoritarian AI f1](../sources/Internal%20power%20seizure/2026-10-14/The%20Limits%20of%20Authoritarian%20AI.md)
- **The AshCenter reports organizing work rather than completed impact.** Its three working groups and deliverables are activity evidence. [AI for Democracy Movements: Toward a New Agenda f2](../sources/The%20field/2026-10-14/AI%20for%20Democracy%20Movements%20Toward%20a%20New%20Agenda.md)

- **AI-tocracy estimates a bounded marginal procurement effect.** Prior public-security AI procurement halves the fine-weather effect on news-derived unrest at a one-standard-deviation increase; this is a China-specific interaction estimate, not a halving of all unrest. [Beraja 2023 f2](../sources/Internal%20power%20seizure/2026-10-16/AI-tocracy.md)

## Facts

**Benchmarks and prices (stage inputs)**

| Fact | Sources | How well established |
|---|---|---|
| **Short-text classification.** Classifying a billion inputs cost $253.82: DistilBERT on one L4 at $0.80 an hour, batch 64, 448 virtual users. Inputs averaged about 100 tokens. Accuracy on the sanity check was about 58%. | [HF classification f1](../sources/AI%20infrastructure%20security/2026-10-12/1%20Billion%20Classifications.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/1%20Billion%20Classifications.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/1%20Billion%20Classifications.md) | Engineering blog (February 2025) on the seller's hosting; extrapolated from short load tests; sentiment task |
| **Speech transcription.** faster-whisper transcribed 13 minutes of audio in 16 seconds (large-v2, INT8, batch 8, beam 5, 4,500 MB VRAM) on an RTX 3070 Ti 8GB. Unbatched INT8 took 59 seconds. A small model on an i7-12700K CPU took 51 seconds. | [Whisper f1](../sources/AI%20infrastructure%20security/2026-10-12/Faster%20Whisper%20transcription%20with%20CTranslate2.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Faster%20Whisper%20transcription%20with%20CTranslate2.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Faster%20Whisper%20transcription%20with%20CTranslate2.md) | Maintainers' benchmark of their own software; one file; offline |
| **Camera tracking and re-identification.** NVIDIA's workflow handles 15 30-fps streams per L4 and 21 per A100, in scenes of about 20 objects. A transformer pair reaches six streams on an H100. Accuracy was tested on 8 people, 7 cameras and 10 minutes each: HOTA 62.910%, IDF1 88.195%. | [NVIDIA f1](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md) | Vendor grading its own models and hardware; tiny accuracy set |
| **Video query cascades.** NoScope reports 40–5400× higher throughput at 99% accuracy against a reference model, on seven fixed-angle videos. Timing excludes decoding, on at most one P100 and 32 CPU cores. | [NoScope f1](../sources/AI%20infrastructure%20security/2026-10-12/NoScope%20-%20Optimizing%20Neural%20Network%20Queries%20over%20Video%20at%20Scale.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/NoScope%20-%20Optimizing%20Neural%20Network%20Queries%20over%20Video%20at%20Scale.md) | Peer-reviewed systems paper (2017); binary queries |
| **Periodic LLM analysis.** Epoch models a GB200 NVL72 rack (72 chips, 13.4 TB HBM) at 400k, 110k and 9k output tokens a second for 8k, 25k and 128k input with 1k output. It calibrates on 111 runs of Kimi K2.5. | [Epoch f1](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md) | Modelled prediction; calibration runs not reproduced |
| **Hardware and price.** An L4 has 24 GB at 300 GB/s, 242 FP16 TFLOPS with sparsity (121 dense) and a 72 W TDP. Hugging Face lists one AWS-backed L4 at $0.8 an hour (GCP-backed $0.70) and one A100 at $2.5. Some instance types need users to "request a quota". | [L4 f1](../sources/AI%20infrastructure%20security/2026-10-12/NVIDIA%20L4%20Tensor%20Core%20GPU.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/NVIDIA%20L4%20Tensor%20Core%20GPU.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/NVIDIA%20L4%20Tensor%20Core%20GPU.md), [HF price f1](../sources/AI%20infrastructure%20security/2026-10-12/Inference%20Endpoints%20Pricing%20-%20Hugging%20Face.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Inference%20Endpoints%20Pricing%20-%20Hugging%20Face.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Inference%20Endpoints%20Pricing%20-%20Hugging%20Face.md) | Vendor specifications; seller's list prices; capacity not guaranteed |

**Scenario arithmetic for 100 million people (codex-1 lane, not observed deployments)**

The arithmetic assumes 365 days and sustained benchmark throughput, with no reserve capacity. It excludes collection, identity resolution, storage, networking, review and enforcement.

| Workload assumed | Devices | Cost | Inputs |
|---|---|---|---|
| Ten short text classifications per person per day | 13.22 L4s on average (317.275 L4-hours per billion inputs) | $0.000926 per person-year; about $92,644 a year | [HF classification summary](../sources/AI%20infrastructure%20security/2026-10-12/1%20Billion%20Classifications.md) |
| Ten audio minutes per person per day | about 14,245 RTX 3070 Ti equivalents | not priced (no observed rental rate) | [Whisper summary](../sources/AI%20infrastructure%20security/2026-10-12/Faster%20Whisper%20transcription%20with%20CTranslate2.md) |
| One audio hour per person per day | about 85,470 RTX 3070 Ti equivalents (0.02051 GPU-hours per audio-hour) | not priced | [Whisper summary](../sources/AI%20infrastructure%20security/2026-10-12/Faster%20Whisper%20transcription%20with%20CTranslate2.md) |
| One camera per 100 residents, continuous | about 66,667 L4s | $4.672 per resident-year ($467.20 per camera-year) | [NVIDIA summary](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md) |
| One camera per 1,000 residents | about 6,667 L4s | $0.4672 per resident-year | [NVIDIA summary](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md) |
| One request per person per day, 8k in and 1k out | 208 GB200s (three racks: 216) | no tariff | [Epoch summary](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md) |
| The same request with 128k input | 9,259 GB200s | no tariff | [Epoch summary](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md) |
| One brain-equivalent AI per person (2022 premise) | 800 million A100s | $87,600 per person-year; $8.76 trillion a year | [Lock-in](../sources/AI%20infrastructure%20security/2026-10-12/AGI%20and%20Lock-in.md) (summary and codex-1 cost qualification) |
| Bostrom's whole-apparatus condition | not specified | $140 per person-year; $14 billion a year | [VWH f1](../sources/AI%20infrastructure%20security/2026-10-12/The%20Vulnerable%20World%20Hypothesis.md), [summary](../sources/AI%20infrastructure%20security/2026-10-12/The%20Vulnerable%20World%20Hypothesis.md) |

**Anchors from the risk literature**

| Fact | Sources | How well established |
|---|---|---|
| **Bostrom's conditional.** If the cost fell to "around US$140" per person-year, worldwide monitoring would take under 1% of world GDP. The imagined device streams audio and video to the cloud, "machine-interpreted in real time", with human review and physical response. | [VWH f1](../sources/AI%20infrastructure%20security/2026-10-12/The%20Vulnerable%20World%20Hypothesis.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/The%20Vulnerable%20World%20Hypothesis.md) | Philosophy paper (2019); hypothetical |
| **Finnveden et al.'s premise.** About $10 an hour rented 8 A100s in 2022, which the report links to brain-equivalent compute. A dominant institution could later afford an aligned AGI per person, given cheaper compute and more wealth. | [Lock-in f1](../sources/AI%20infrastructure%20security/2026-10-12/AGI%20and%20Lock-in.md), [v3](../sources/AI%20infrastructure%20security/2026-10-12/AGI%20and%20Lock-in.md) | Forethought report; repeats 2022 prices; future affordability, not present cost |

**Thresholds the workloads would meet**

| Fact | Sources | How well established |
|---|---|---|
| **MIRI's draft covers inference hardware.** Clusters above 15,824 TFLOP/s of capacity or 1,280 GB of accelerator memory are covered. The notes include hardware configurable for "training or running AIs". | [MIRI f5](../sources/AI%20infrastructure%20security/2026-10-12/An%20International%20Agreement%20to%20Prevent%20the%20Premature%20Creation%20of%20Artificial%20Superintelligence.md) | Draft treaty (v3, May 2026) |
| **IAPS's example trigger.** Providers would do due diligence on "new users renting >1,000 chips for three months". The chip type is unspecified and the figure is illustrative. | [IAPS f3](../sources/AI%20infrastructure%20security/2026-10-12/Deployment%20Corrections%20-%20An%20incident%20response%20framework%20for%20frontier%20AI%20models.md) | Proposal (2023) |
| **A KYC scheme that excludes inference.** "We do not answer the question of inference compute." | [KYC f3](../sources/AI%20infrastructure%20security/2026-10-12/Oversight%20for%20Frontier%20AI%20through%20a%20Know-Your-Customer%20Scheme%20for%20Compute%20Providers.md) | Proposal (2023) |

**Deployed systems and provider control**

| Fact | Sources | How well established |
|---|---|---|
| **WeChat filters images by hash.** New images are queued for automatic OCR and visual analysis. Once an image is judged sensitive, its MD5 hash is blocked on later sends, "seconds later". 27 of 29 still-filtered Qzone images were also censored in WeChat. No index of non-sensitive hashes was found, so the saving applies to sensitive files only. | [Citizen Lab f1](../sources/AI%20infrastructure%20security/2026-10-12/Cant%20Picture%20This%202%20-%20WeChat%20realtime%20image%20filtering.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Cant%20Picture%20This%202%20-%20WeChat%20realtime%20image%20filtering.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Cant%20Picture%20This%202%20-%20WeChat%20realtime%20image%20filtering.md), [f4](../sources/AI%20infrastructure%20security/2026-10-12/Cant%20Picture%20This%202%20-%20WeChat%20realtime%20image%20filtering.md) | Black-box experiments (2019); no resource telemetry |
| **Microsoft withdrew services.** On 25 September 2025 Microsoft said it "has ceased and disabled a set of services" to a unit in Israel's defence ministry. The review used business records; Microsoft says it never accessed the customer's content. The evidence concerned "Azure storage capacity in the Netherlands" and use of AI services. | [Microsoft f1](../sources/AI%20infrastructure%20security/2026-10-12/Update%20on%20ongoing%20Microsoft%20review%20-%20September%202025.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/Update%20on%20ongoing%20Microsoft%20review%20-%20September%202025.md), [f3](../sources/AI%20infrastructure%20security/2026-10-12/Update%20on%20ongoing%20Microsoft%20review%20-%20September%202025.md) | Company statement; shutdown not independently verified; no compute bill |
| **A developer refused domestic mass surveillance.** Per press reports, in February 2026 Anthropic refused a Department of Defense demand for unrestricted access, citing red lines that include no mass domestic surveillance. The Department then designated Anthropic a supply-chain risk. | [Abiri f3](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md) | Law essay repeating TechCrunch and CNBC |
| **Six deployed systems across regimes.** Sania et al. study FlockSafety ALPR (US), live facial-recognition vans (UK), SlimmeCheck (Amsterdam), Lavender (Israel, Gaza), IJOP (Xinjiang) and Sfera (Moscow Metro), coded on ten lifecycle stages. Most sources were read in July–August 2025. Only SlimmeCheck was formally dismantled. Only SlimmeCheck and the UK vans had third-party evaluations. | [Sania f1](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md), [f2](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md), [f3](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md), [f7](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md), [f8](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md) | Preprint (June 2026); cases chosen by English documentation; secondary sources |
| **Case details repeated from journalism.** Lavender: "a 10% identification error margin" and about 20 seconds of analyst checking per target. Flock: cameras "in over 6,000 cities". Sfera: 141 Moscow residents identified and detained over protests, as of 2022. IJOP: "simple rules-based logic" determines detentions. | [Sania f6](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md) | Repeats +972 Magazine, Flock's product page, OVD-Info and investigative reports |
| **Scale claims in an agenda paper.** China's Sharp Eyes integrates "over 200 million AI-enabled cameras" (repeating Feldstein 2019). Amazon Ring had "more than 1,300" US police partnerships (no citation). Palantir's European public contracts grew to "hundreds of millions" of euros by 2024 (citing a 2021 article). | [Barez f4](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md) | Position paper; secondary and unevenly cited |
| **Government misuse is widespread.** GIRAI found "credible evidence of misuse in 35 of 135 countries", more than half of it mass biometric surveillance. The 35 include China, the United States, the United Kingdom, Israel and India (data to September 2025). | [GIRAI f4](../sources/AI%20policy%20and%20governance/2026-10-12/Global%20Index%20on%20Responsible%20AI%20-%202026%20Report.md) | Rights-based index; detection bias favours opaque states |

**Public openness to authoritarian rule**

| Fact | Sources | How well established |
|---|---|---|
| **A 31% median.** Pew surveyed 27,285 adults outside the US (February–May 2023) and 3,576 in the US, weighted to each country's adult population. Support means calling at least one of two systems good: a strong leader unconstrained by parliament or courts, or military rule. A median of 31% across 24 nations did so, from 85% in India to 8% in Sweden, and support tends to be higher in middle-income countries. | [Pew f1](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md), [f2](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md), [f3](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md) | Pew short read of its survey; prompted approval; median of country results, not population-weighted |
| **Who supports it.** In most of the 18 countries asked about ideology, people on the right are more supportive. UK: 47% of those below median income against 27% at or above it. US: 38% of under-30s against 26% of those 65 and older. | [Pew f4](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md) | Same |
| **Few want to replace democracy.** Asked how to improve democracy, "few people suggest overturning their system"; only in Greece, Israel and Spain did 1% volunteer it. | [Pew f5](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md) | Same; open-ended answers |

The income gradient above, and the political-science evidence on how automation and economic insecurity shape populist voting and political withdrawal, are covered in [[Automation, economic insecurity and democratic backlash]].

**Research agendas for resistance**

| Fact | Sources | How well established |
|---|---|---|
| **Barez et al.'s agenda.** Privacy preservation, formal interpretability and adversarial user tooling, under "Explainable-by-Design, Privacy-by-Default"; none is evaluated. Four gaps: evidence, capability, deployment ("public-sector AI systems almost never ship with safeguards enabled by default") and asymmetry. Stated limits: encryption or differential privacy "does not stop coercive endpoints", and cloaking "shifts responsibility onto individuals". | [Barez f1](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md), [f2](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md), [f5](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md) | Position paper (May 2025), under review; no funding statement |
| **Sania et al.'s design limits.** Enabling features were coded before countervailing ones, which were left for later work. With six cases, the findings "cannot be widely generalized". | [Sania f4](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md), [f9](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md) | Authors' own caveats |

**Frameworks and proposals (argument only)**

| Fact | Sources | How well established |
|---|---|---|
| **A geographers' framework.** The article is "a call for investigating the deepening alignment of artificial intelligence and authoritarian politics". It names three features of AI that shape authoritarianism, "(selective) inhumanisation, the cult of intelligence and scaling", and examines three levels: the techno-material, "the ideological and the everyday". | [Dekeyser f1](../sources/Internal%20power%20seizure/2026-10-12/AI%20Authoritarianism%20-%20Towards%20an%20Analytical%20Framework.md), [f2](../sources/Internal%20power%20seizure/2026-10-12/AI%20Authoritarianism%20-%20Towards%20an%20Analytical%20Framework.md), [f3](../sources/Internal%20power%20seizure/2026-10-12/AI%20Authoritarianism%20-%20Towards%20an%20Analytical%20Framework.md) | Peer-reviewed intervention, online November 2025, print June 2026 ([f4](../sources/Internal%20power%20seizure/2026-10-12/AI%20Authoritarianism%20-%20Towards%20an%20Analytical%20Framework.md)); abstract only; whether it reports data is unknown |
| **A nightwatchman on every probe.** "Every probe leaving the solar system would be required to carry an ASI nightwatchman", which "would maintain a decisive strategic advantage in the colony established by the probe". It would stop probes leaving without a copy, enforce anti-racing rules, possibly collect taxes, and take policy updates "from legitimate authorities". | [Nightwatchman f1](../sources/AI%20policy%20and%20governance/2026-10-12/A%20nightwatchman%20on%20every%20probe%20-%20Superintelligent%20surveillance%20to%20prevent%20galactic%20anarchy.md) | Forethought essay (September 2026); develops an idea credited to the AI Futures Project's "AI 2040" supplement, not read |
| **What it is meant to stop.** Unconstrained expansion ("burning the cosmic commons"), galactic existential risks such as false vacuum decay, and astronomical suffering. | [Nightwatchman f2](../sources/AI%20policy%20and%20governance/2026-10-12/A%20nightwatchman%20on%20every%20probe%20-%20Superintelligent%20surveillance%20to%20prevent%20galactic%20anarchy.md) | Authors' motivation |
| **Drawbacks the authors list.** "It’s a lock-in event". "It introduces a single point of vulnerability among all the colonies". Diverse designs cut correlated bugs but raise the chance that one design is flawed. "Surveillance would probably have to be fairly extensive", perhaps covering every large industrial facility. | [Nightwatchman f3](../sources/AI%20policy%20and%20governance/2026-10-12/A%20nightwatchman%20on%20every%20probe%20-%20Superintelligent%20surveillance%20to%20prevent%20galactic%20anarchy.md) | Authors' own list |
| **No endorsement today.** "Currently, we shouldn’t trust any government with this power", because counter-terrorism surveillance is dual-use. | [Nightwatchman f4](../sources/AI%20policy%20and%20governance/2026-10-12/A%20nightwatchman%20on%20every%20probe%20-%20Superintelligent%20surveillance%20to%20prevent%20galactic%20anarchy.md) | Authors' statement |

### Democracy movements and institutional responses

- The Ash Center reports three democracy-movement working groups with deliverables and work begun by March 2026; this workshop progress account supplies no completed impact evaluation. [AI for Democracy Movements: Toward a New Agenda f2](../sources/The%20field/2026-10-14/AI%20for%20Democracy%20Movements%20Toward%20a%20New%20Agenda.md)

### Surveillance procurement and observed political unrest

- AI-tocracy estimates that a one-standard-deviation increase in prior public-security AI procurement halves the fine-weather effect on news-derived political unrest in China. This is an interaction estimate using 2014–2020 events, rather than halving all unrest or establishing permanent authoritarian lock-in. [Beraja 2023 f2](../sources/Internal%20power%20seizure/2026-10-16/AI-tocracy.md)

## Views

| Who | View | Weight | Source |
|---|---|---|---|
| Bostrom | Ubiquitous monitoring risks "turnkey totalitarianism" even if activation is never intended. Building it would take "many years". | Philosopher (FHI), 2019; not a coup timeline | [VWH v1](../sources/AI%20infrastructure%20security/2026-10-12/The%20Vulnerable%20World%20Hypothesis.md), [v2](../sources/AI%20infrastructure%20security/2026-10-12/The%20Vulnerable%20World%20Hypothesis.md) |
| Finnveden, Riedel, Shulman | AGI removes totalitarianism's reliance on human supporters. One aligned AGI per person becomes affordable later. | Forethought (high-taste); argues feasibility, not likelihood | [Lock-in v2](../sources/AI%20infrastructure%20security/2026-10-12/AGI%20and%20Lock-in.md), [v3](../sources/AI%20infrastructure%20security/2026-10-12/AGI%20and%20Lock-in.md) |
| Puri (RAND) | For "mass surveillance, etc.", scale "certainly does directly increase severity", so compute metering helps there, unlike for pathogen design. | Position paper arguing against reliance on thresholds | [Puri v2](../sources/AI%20infrastructure%20security/2026-10-12/Small%20models%2C%20big%20threats%20-%20Characterizing%20safety%20challenges%20from%20low-compute%20AI%20models.md) |
| Sania, Ziosi, Barez | Fragmented private systems are "an underscrutinized mode of authoritarian risk". The risk does not need AGI. Set performance red lines before pilots and limit data sharing between agencies. | Academic; BERI-funded; fragmentation rests on one case | [Sania v1](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md), [v2](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md), [v3](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md) |
| Barez et al. | Technical safeguards give courts "an empirical foothold", but "Technical safeguards alone cannot abolish illiberal practices". Democracies are not insulated. Conferences and funders should open tracks for defensive ML. | Oxford-led position paper | [Barez v1](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md), [v2](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md), [v3](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md) |
| Smith (Microsoft) | Contractual restrictions and service withdrawal enforce privacy. | Company explaining its own conduct; no measured effect | [Microsoft v1](../sources/AI%20infrastructure%20security/2026-10-12/Update%20on%20ongoing%20Microsoft%20review%20-%20September%202025.md) |
| Abiri | In the Department of Defense dispute "The actual constraints were contractual, not constitutional"; a corporate document "cannot constrain state power". | Law professor; advocacy | [Abiri v3](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md) |
| Pew (Silver, Fetterolf) | Large shares in many countries are "open to nondemocratic alternatives". | Nonpartisan survey organisation; descriptive | [Pew v1](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md) |
| GIRAI authors | Safety is governed as a technical measure while "material harms remain undergoverned". | Rights-based index authors | [GIRAI v2](../sources/AI%20policy%20and%20governance/2026-10-12/Global%20Index%20on%20Responsible%20AI%20-%202026%20Report.md) |
| Dekeyser, Lynch, Maalsen | AI is "not simply extending, but actively modulating, key dynamics of authoritarianism". Because "both AI and authoritarianism are relational practices", researchers should "trace these relations across multiple sites and actors". | Geographers, not AI technical researchers; Australian Research Council funding; abstract only, supporting cases unread | [Dekeyser v1](../sources/Internal%20power%20seizure/2026-10-12/AI%20Authoritarianism%20-%20Towards%20an%20Analytical%20Framework.md), [v2](../sources/Internal%20power%20seizure/2026-10-12/AI%20Authoritarianism%20-%20Towards%20an%20Analytical%20Framework.md) |
| Delaney and Taylor (Forethought) | Governance that "relies on observing and punishing wrongdoing across millions of light-years is doomed to failure", so enforcement must be local and preventive. The nightwatchman "may be close to the minimum amount of lock-in necessary to avoid catastrophe". Without guarantees that it enforces only a narrow code, "we would probably oppose it". | Organisation on direction; normative longtermist essay; no cost, feasibility or probability | [Nightwatchman v1](../sources/AI%20policy%20and%20governance/2026-10-12/A%20nightwatchman%20on%20every%20probe%20-%20Superintelligent%20surveillance%20to%20prevent%20galactic%20anarchy.md), [v2](../sources/AI%20policy%20and%20governance/2026-10-12/A%20nightwatchman%20on%20every%20probe%20-%20Superintelligent%20surveillance%20to%20prevent%20galactic%20anarchy.md), [v3](../sources/AI%20policy%20and%20governance/2026-10-12/A%20nightwatchman%20on%20every%20probe%20-%20Superintelligent%20surveillance%20to%20prevent%20galactic%20anarchy.md) |
| Benchmark authors (Thomas; faster-whisper maintainers; NVIDIA; Kang et al.) | Batch and benchmark per workload; compare speed only at matched quality; expect domain shift and dropped frames; cascades transfer only to fixed-angle binary queries. | Domain experts on mechanisms; none claims surveillance validity | [HF v1](../sources/AI%20infrastructure%20security/2026-10-12/1%20Billion%20Classifications.md), [Whisper v1](../sources/AI%20infrastructure%20security/2026-10-12/Faster%20Whisper%20transcription%20with%20CTranslate2.md), [NVIDIA v1](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md), [NoScope v1](../sources/AI%20infrastructure%20security/2026-10-12/NoScope%20-%20Optimizing%20Neural%20Network%20Queries%20over%20Video%20at%20Scale.md) |

**Where they agree.**
- Surveillance capacity is growing and is not confined to autocracies (Sania, Barez, GIRAI).
- No cost source validates a population-control capability; each warns that task, accuracy or duty cycle limits transfer.
- Technical or contractual controls alone cannot bind state power (Barez v1, Abiri v3; Sania et al. concede their measures cannot remove the risk).
- No source would trust a present-day government with comprehensive AI surveillance. Even Delaney and Taylor, who propose AI-run surveillance for space colonies, say so (Nightwatchman f4).

**Where they disagree.**
- **Surveillance as safeguard or threat.** Delaney and Taylor argue that extensive AI surveillance may be the minimum lock-in needed to avoid catastrophe, if it can be proven narrow (Nightwatchman v2, v3). Bostrom treats ubiquitous monitoring as a conditional response that risks "turnkey totalitarianism" (VWH v1). Sania et al. and Barez et al. treat surveillance features as enabling authoritarianism now.
- **Does AI change authoritarianism in kind?** Dekeyser et al. say AI is "actively modulating" its dynamics (Dekeyser v1). Finnveden et al. say AGI removes a regime's reliance on human supporters (Lock-in v2). Against this, Sania et al. report that "simple rules-based logic" drives IJOP detentions (Sania f6).

### Surveillance, prediction and human enforcement

- Nagawa argues in an abstract that bureaucratic resistance partly depends on politicians’ inability to observe officials perfectly; no AI-monitoring effect is measured. [Will AI Surveillance End Bureaucratic Autonomy? f1](../sources/Internal%20power%20seizure/2026-10-14/Will%20AI%20Surveillance%20End%20Bureaucratic%20Autonomy.md)

- Lian argues in an abstract that police, soldiers and local officials remain indispensable for physical coercion despite AI-assisted observation and prediction; no manpower requirement is measured. [Authoritarian AI’s Last-Mile Problem f1](../sources/Internal%20power%20seizure/2026-10-14/Authoritarian%20AI%E2%80%99s%20Last-Mile%20Problem.md)

- Anastasopoulos and Lian distinguish identifying known people in controlled settings from predicting population threats without prior suspects; this is not an empirically established repression ceiling. [The Limits of Authoritarian AI f1](../sources/Internal%20power%20seizure/2026-10-14/The%20Limits%20of%20Authoritarian%20AI.md)

## Contradictions

- **Pew: 64% or 31%?** Forethought's essay cites Pew for 64% of people in 24 countries calling strongman or military rule good ([AGI and World Government f6](../sources/AI%20policy%20and%20governance/2026-10-12/AGI%20and%20World%20Government.md)). The Pew short read gives a median of 31% and has no 64% figure ([Pew f3](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md)). The essay's footnote lists 22 countries, not 24.
- **IJOP: machine learning or rules?** Barez et al. place IJOP among statistical-ML surveillance deployments ([Barez summary](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md)). Sania et al., who use Barez et al.'s framework, report that "simple rules-based logic" determines IJOP detentions ([Sania f6](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md)).
- **Barez et al.'s causal claim.** The abstract says these features "now amplify authoritarian power"; the introduction neither asserts nor denies a central causal role for ML ([Barez f3](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md)).
- **Sania et al.'s hypothesis.** They expected enabling features to vary by regime type; they found patterns regardless of regime ([Sania f5](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md)).
- **Dekeyser et al.: draft claims removed at import.** The importer could read only the abstract and Crossref record. The dot's two quoted body facts (a data-availability statement and a Section 1 phrase) and its critiques of Sections 1 and 3 could not be checked and were dropped (note's provenance). Nothing from the article's body should be cited until the full text is read.
- **Internal inconsistencies and metadata.**
  - Barez et al. support a 2024 Palantir figure with a 2021 source, and Amazon Ring's count has no citation ([f4](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md)).
  - The Vulnerable World Hypothesis: `bib` gives 2019-09-06, while the printed issue is November 2019 (note provenance).
  - Citizen Lab's page lists three authors; its suggested citation lists two (note provenance).
  - The NVIDIA KPI note says no publication date is shown, then records the footer "Last updated on Feb 03, 2026" (note provenance).

## Key numbers

| Measure | Value | Source |
|---|---|---|
| Text classification cost | $253.82 per billion inputs (L4 at $0.80/h) | [HF classification f1](../sources/AI%20infrastructure%20security/2026-10-12/1%20Billion%20Classifications.md) |
| Classifier sanity-check accuracy | about 58% | [f3](../sources/AI%20infrastructure%20security/2026-10-12/1%20Billion%20Classifications.md) |
| Transcription speed | 13 min of audio in 16 s (RTX 3070 Ti, batched INT8) | [Whisper f1](../sources/AI%20infrastructure%20security/2026-10-12/Faster%20Whisper%20transcription%20with%20CTranslate2.md) |
| Camera streams per GPU | 15 per L4; 21 per A100 | [NVIDIA f1](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md) |
| Re-identification accuracy test | 8 people, 7 cameras; IDF1 88.195% | [NVIDIA f3](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md) |
| Video cascade speedup | 40–5400×, decoding excluded | [NoScope f1](../sources/AI%20infrastructure%20security/2026-10-12/NoScope%20-%20Optimizing%20Neural%20Network%20Queries%20over%20Video%20at%20Scale.md) |
| Modelled rack output | 400k / 110k / 9k tokens/s | [Epoch f2](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md) |
| L4 memory; dense FP16 | 24 GB; 121 TFLOP/s | [L4 f1](../sources/AI%20infrastructure%20security/2026-10-12/NVIDIA%20L4%20Tensor%20Core%20GPU.md), [f2](../sources/AI%20infrastructure%20security/2026-10-12/NVIDIA%20L4%20Tensor%20Core%20GPU.md) |
| L4 list price | $0.8/h (AWS-backed); $0.70/h (GCP-backed) | [HF price f1](../sources/AI%20infrastructure%20security/2026-10-12/Inference%20Endpoints%20Pricing%20-%20Hugging%20Face.md) |
| Bostrom's condition | $140 per person-year | [VWH f1](../sources/AI%20infrastructure%20security/2026-10-12/The%20Vulnerable%20World%20Hypothesis.md) |
| Lock-in hardware premise | 8 A100s at ~$10/h (2022) | [Lock-in f1](../sources/AI%20infrastructure%20security/2026-10-12/AGI%20and%20Lock-in.md) |
| MIRI cluster lines | > 15,824 TFLOP/s or > 1,280 GB | [MIRI f5](../sources/AI%20infrastructure%20security/2026-10-12/An%20International%20Agreement%20to%20Prevent%20the%20Premature%20Creation%20of%20Artificial%20Superintelligence.md) |
| IAPS illustrative trigger | > 1,000 chips for three months | [IAPS f3](../sources/AI%20infrastructure%20security/2026-10-12/Deployment%20Corrections%20-%20An%20incident%20response%20framework%20for%20frontier%20AI%20models.md) |
| Countries with credible government AI misuse | 35 of 135 | [GIRAI f4](../sources/AI%20policy%20and%20governance/2026-10-12/Global%20Index%20on%20Responsible%20AI%20-%202026%20Report.md) |
| Support for authoritarian systems | median 31% (85% India to 8% Sweden) | [Pew f3](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md) |
| Volunteered overturning democracy | at most 1% (Greece, Israel, Spain) | [Pew f5](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md) |
| Studied systems dismantled | 1 of 6 (SlimmeCheck) | [Sania f7](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md) |

## Open questions

- Agenda items (AI infrastructure security):
  - "What would AI-enabled mass surveillance or population control cost in inference compute, and could an insider-run or stolen-weights deployment do it below proposed monitoring thresholds?" (covered 2026-10-12; this note);
  - "Which catastrophes have analysts traced from a rogue deployment (loss of control, stable totalitarianism, catastrophic misuse)…" (covered 2026-10-12);
  - "What catastrophes do analysts trace from tampered or secretly loyal models deployed in military, government or critical systems, including AI-enabled coups…" (open).
- Agenda item (AI security and control): "Who inside a frontier AI developer can change security and safety policies, restore revoked access, remove auditors…" (open). It turns on the same powers as AI-enabled coups.
- The library has no `agenda/Internal power seizure.md`.
- Remaining measurement questions:
  - What reliability and data-access requirements separate cheap information scanning from population control sufficient for a coup or durable lock-in?
  - Can an independent evaluation measure total inference demand for periodic versus continuous monitoring, at a stated population and false-positive and false-negative target?
  - Proposal: cost-per-person claims should name observed coverage and downstream decision accuracy, and quote cost per camera-hour, audio-hour or input separately.
- What would show that an AI enforcer applies only a narrow code? Delaney and Taylor make provable narrowness their crux and expect it "will likely eventually be possible" ([Nightwatchman v3](../sources/AI%20policy%20and%20governance/2026-10-12/A%20nightwatchman%20on%20every%20probe%20-%20Superintelligent%20surveillance%20to%20prevent%20galactic%20anarchy.md)). The library holds no evidence either way.
- Whether automation-exposed or economically insecure groups would resist or acquiesce in democratic erosion is taken up in [[Automation, economic insecurity and democratic backlash]].
- None of the `20 knowledge/` Q- notes bears directly.

## Gaps

- No reconciled workload trace from any deployed surveillance or censorship system: what was analysed, how often, at what accuracy and cost, and what action followed.
- No task-valid benchmark for detecting political organisation or linking messages to people.
- AI-tocracy estimates an interaction between prior public-security AI procurement and weather-associated unrest in China. Generalization to other regimes, long-run lock-in and the complete enforcement apparatus remains unmeasured. [AI-tocracy f2](../sources/Internal%20power%20seizure/2026-10-16/AI-tocracy.md)
- Microsoft's withdrawal has no independent confirmation. No source shows a comparable lever for self-hosted or stolen weights.
- Not read, though named in the notes or logs:
  - Pew's full 2023 survey report;
  - Sania et al.'s appendix Tables 2–3 and OVD-Info's 2022 report;
  - the values in Barez et al.'s Figure 1;
  - The Guardian's August 2025 investigation behind Microsoft's review;
  - SemiAnalysis InferenceX runs behind Epoch's model;
  - the VIVA and BlazeIt video-analytics papers;
  - Dekeyser et al.'s full text (Wiley returned 403; no Wayback snapshot; the Girona, Recercat, UOC and Southampton copies were blocked or metadata-only);
  - the AI Futures Project's "AI 2040" space governance supplement, credited with the nightwatchman idea, and the nightwatchman essay's footnotes and PDF.

## Sources

- [1 Billion Classifications](../sources/AI%20infrastructure%20security/2026-10-12/1%20Billion%20Classifications.md) · tier 1 · post · 2025
- [An International Agreement to Prevent the Premature Creation of Artificial Superintelligence](../sources/AI%20infrastructure%20security/2026-10-12/An%20International%20Agreement%20to%20Prevent%20the%20Premature%20Creation%20of%20Artificial%20Superintelligence.md) · tier 1 · paper · 2025
- [Deployment Corrections: An incident response framework for frontier AI models](../sources/AI%20infrastructure%20security/2026-10-12/Deployment%20Corrections%20-%20An%20incident%20response%20framework%20for%20frontier%20AI%20models.md) · tier 1 · report · 2023
- [Faster Whisper transcription with CTranslate2](../sources/AI%20infrastructure%20security/2026-10-12/Faster%20Whisper%20transcription%20with%20CTranslate2.md) · tier 1 · webpage · undated
- [KPI](../sources/AI%20infrastructure%20security/2026-10-12/Multi-Camera%20Tracking%20KPI%20-%20NVIDIA.md) · tier 1 · webpage · undated
- [Oversight for Frontier AI through a Know-Your-Customer Scheme for Compute Providers](../sources/AI%20infrastructure%20security/2026-10-12/Oversight%20for%20Frontier%20AI%20through%20a%20Know-Your-Customer%20Scheme%20for%20Compute%20Providers.md) · tier 1 · paper · 2023
- [The Vulnerable World Hypothesis](../sources/AI%20infrastructure%20security/2026-10-12/The%20Vulnerable%20World%20Hypothesis.md) · tier 1 · paper · 2019
- [(Can’t) Picture This 2: An Analysis of WeChat’s Realtime Image Filtering in Chats](../sources/AI%20infrastructure%20security/2026-10-12/Cant%20Picture%20This%202%20-%20WeChat%20realtime%20image%20filtering.md) · tier 2 · report · 2019
- [AGI and Lock-in](../sources/AI%20infrastructure%20security/2026-10-12/AGI%20and%20Lock-in.md) · tier 2 · report · 2022
- [AGI and World Government](../sources/AI%20policy%20and%20governance/2026-10-12/AGI%20and%20World%20Government.md) · tier 2 · post · 2026
- [AI for Democracy Movements: Toward a New Agenda](../sources/The%20field/2026-10-14/AI%20for%20Democracy%20Movements%20Toward%20a%20New%20Agenda.md) · tier 2 · report · 2026
- [AI-tocracy](../sources/Internal%20power%20seizure/2026-10-16/AI-tocracy.md) · tier 2 · paper · 2023
- [From Democracies to Autocracies: How AI Systems Enable Authoritarianism by Design](../sources/Internal%20power%20seizure/2026-10-12/From%20Democracies%20to%20Autocracies%20-%20How%20AI%20Systems%20Enable%20Authoritarianism%20by%20Design.md) · tier 2 · paper · 2026
- [Global Index on Responsible AI: 2026 Report](../sources/AI%20policy%20and%20governance/2026-10-12/Global%20Index%20on%20Responsible%20AI%20-%202026%20Report.md) · tier 2 · report · 2026
- [Is a compute crunch coming?](../sources/AI%20infrastructure%20security/2026-10-12/Is%20a%20compute%20crunch%20coming.md) · tier 2 · post · 2026
- [Small models, big threats: Characterizing safety challenges from low-compute AI models](../sources/AI%20infrastructure%20security/2026-10-12/Small%20models%2C%20big%20threats%20-%20Characterizing%20safety%20challenges%20from%20low-compute%20AI%20models.md) · tier 2 · paper · 2026
- [The Limits of Authoritarian AI](../sources/Internal%20power%20seizure/2026-10-14/The%20Limits%20of%20Authoritarian%20AI.md) · tier 2 · article · 2026
- [Toward Resisting AI-Enabled Authoritarianism](../sources/Internal%20power%20seizure/2026-10-12/Toward%20Resisting%20AI-Enabled%20Authoritarianism.md) · tier 2 · paper · 2025
- [A nightwatchman on every probe: Superintelligent surveillance to prevent galactic anarchy](../sources/AI%20policy%20and%20governance/2026-10-12/A%20nightwatchman%20on%20every%20probe%20-%20Superintelligent%20surveillance%20to%20prevent%20galactic%20anarchy.md) · tier 3 · post · 2026
- [AI Authoritarianism: Towards an Analytical Framework](../sources/Internal%20power%20seizure/2026-10-12/AI%20Authoritarianism%20-%20Towards%20an%20Analytical%20Framework.md) · tier 3 · paper · 2025
- [Authoritarian AI’s Last-Mile Problem](../sources/Internal%20power%20seizure/2026-10-14/Authoritarian%20AI%E2%80%99s%20Last-Mile%20Problem.md) · tier 3 · article · 2026
- [Corporations Constituting Intelligence](../sources/AI%20policy%20and%20governance/2026-10-12/Corporations%20Constituting%20Intelligence.md) · tier 3 · article · 2026
- [NoScope: Optimizing Neural Network Queries over Video at Scale](../sources/AI%20infrastructure%20security/2026-10-12/NoScope%20-%20Optimizing%20Neural%20Network%20Queries%20over%20Video%20at%20Scale.md) · tier 3 · paper · 2017
- [NVIDIA L4 Tensor Core GPU](../sources/AI%20infrastructure%20security/2026-10-12/NVIDIA%20L4%20Tensor%20Core%20GPU.md) · tier 3 · webpage · undated
- [Pricing](../sources/AI%20infrastructure%20security/2026-10-12/Inference%20Endpoints%20Pricing%20-%20Hugging%20Face.md) · tier 3 · webpage · undated
- [Update on ongoing Microsoft review](../sources/AI%20infrastructure%20security/2026-10-12/Update%20on%20ongoing%20Microsoft%20review%20-%20September%202025.md) · tier 3 · post · 2025
- [Who likes authoritarianism, and how do they want to change their government?](../sources/Internal%20power%20seizure/2026-10-12/Who%20Likes%20Authoritarianism%2C%20and%20How%20Do%20They%20Want%20to%20Change%20Their%20Government.md) · tier 3 · article · 2024
- [Will AI Surveillance End Bureaucratic Autonomy?](../sources/Internal%20power%20seizure/2026-10-14/Will%20AI%20Surveillance%20End%20Bureaucratic%20Autonomy.md) · tier 3 · article · 2026
