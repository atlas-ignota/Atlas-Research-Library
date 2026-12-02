---
type: topic
title: "On-device model recovery, reuse and protection"
areas: ["AI infrastructure security"]
updated: 2026-10-20
written-by: "gpt-6 (Codex)"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# On-device model recovery, reuse and protection

**Scope.** Static and runtime access to models shipped with applications, useful reuse or modification, and software/TEE protections. [[Model extraction and weight-exfiltration defenses]] covers the broader extraction literature; [[Physical side channels against neural-network accelerators]] covers measured electrical/EM leakage. Distributed weight bytes, faithful independent inference, app-process reuse and authorized assets are separate endpoints.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **Runtime reuse can succeed without a portable understood model.** DeMistify reports matching reused service outputs in 1,250 of 1,511 filtered ML apps through instrumentation of the original process ([Ren et al. f2-f3](../sources/AI%20infrastructure%20security/2026-10-19/DEMISTIFY%20-%20On-device%20model%20stealing%20and%20reuse.md)).

- **Saving tensors does not establish coherent independent inference.** Apple teardown and Chrome Nano reports explicitly retain failed assembled inference; the Chrome bridge continues using Chrome's runtime ([Yu f3](../sources/AI%20infrastructure%20security/2026-10-19/Apple%20foundation%20model%20teardown%20-%20Recovered%20weights%20and%20unresolved%20inference.md), [RESONEO f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Chrome%20Gemini%20Nano%20v3%20-%20RESONEO%20extraction%20without%20coherent%20inference.md), [nano-openai f1](../sources/AI%20infrastructure%20security/2026-10-19/nano-openai%20-%20Gemini%20Nano%20bridge%20retaining%20Chrome%20runtime.md)).

- **Static obfuscation has measured runtime attacks.** DynaMO's tool recovers information from earlier obfuscation and its revised defense reduces the tool's reported extraction without eliminating it ([Zhou et al. f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/DynaMO%20-%20Runtime-resistant%20mobile%20model%20obfuscation.md)); ModelObfuscator also excludes query attacks ([Zhou et al. f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/ModelObfuscator%20-%20Mobile%20model%20concealment%20and%20measured%20costs.md)).

- **TEE results retain their workloads, baselines and excluded attacks.** DarkneTZ tests partial classifier protection, ShadowNet excludes TEE side channels and integrity, and TZ-LLM excludes physical-memory and side-channel attacks ([DarkneTZ f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/DarkneTZ%20-%20Partial%20TrustZone%20protection%20and%20its%20cost%20boundary.md), [ShadowNet f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/ShadowNet%20-%20On-device%20CNN%20protection%20and%20measured%20overhead.md), [TZ-LLM f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/TZ-LLM%20-%20Complete%20model%20protection%20with%20TrustZone.md)).

## Facts

### Asset recovery versus faithful execution

- Yu's evolving Apple teardown mounts shipped unencrypted Cryptex images and reports dense/sparse backbone assets, while explicitly saying a coherent from-weights forward pass does not follow. It is an unreviewed recovery claim with unresolved inference ([Yu f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Apple%20foundation%20model%20teardown%20-%20Recovered%20weights%20and%20unresolved%20inference.md)).
- Apple's authorized adapter toolkit includes optimized system weights and external notebook/Python inference, with use limited to adapter training. Those authorized assets do not establish theft of shipping device assets ([Apple f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Apple%20Foundation%20Models%20adapter%20training%20-%20Authorized%20weight%20access.md)).
- RESONEO reports 847 recovered tensors and a loadable GGUF from Chrome's roughly 4 GB artifact, but reports incoherent output. File conversion and execution therefore do not validate reconstructed model function ([RESONEO 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Chrome%20Gemini%20Nano%20v3%20-%20RESONEO%20extraction%20without%20coherent%20inference.md)).
- A pseudonymous early Gemini Nano card lists a 1.78 GB weights.bin and claims MediaPipe loadability; it supplies no benchmark or independently verified inference transcript ([wave-on-discord f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/Gemini%20Nano%20extracted%20from%20Chrome%20-%20Original%20community%20model%20card.md)).
- The Gemini Nano 2 Safetensors converter publishes a weight-conversion claim without inference code or full functionality; its later firsthand discussion says reconstructed outputs were incoherent. Host parameter metadata is not a capability test ([QuietImpostor f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Gemini%20Nano%20Safetensors%20-%20Chrome%20weight%20conversion.md)).
- The nano-openai bridge launches headless Chrome and exposes the built-in Prompt API; external clients retain Chrome for inference. Its MIT licence covers bridge code rather than the model ([nano-openai f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/nano-openai%20-%20Gemini%20Nano%20bridge%20retaining%20Chrome%20runtime.md)).

### Recovery, service reuse and modification studies

- DeMistify's September 2021 corpus yields 1,250/1,511 successfully reused ML apps (82.73%) by Frida invocation of sliced app functions. This is validated app-process service reuse, rather than universal standalone model export ([Ren et al. 2024 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/DEMISTIFY%20-%20On-device%20model%20stealing%20and%20reuse.md)).
- Skyld reports capturing Google Photos models during decryption and extracting embedded assets, with illustrative depth/segmentation outputs. Its twenty runtime interceptions overlap unverified static counts; app version, complete artifacts and independent replication are absent ([Skyld 2025 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Google%20Photos%20model%20extraction%20-%20Skyld%202025.md)).
- Sun and colleagues find plaintext models in 602 of 1,468 detected ML apps in a 46,753-app corpus. Their dynamic test has a printed inconsistency: eighteen of twenty-nine is about 62.1%, while the paper says 66%; it is not a rate across all encrypted apps ([Sun et al. f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/Mind%20Your%20Weights%20-%20Model%20protection%20in%20mobile%20apps.md)).
- Nayan and colleagues obtain 16.5K models, about 3K unique by hash, from roughly 210K APKs; plaintext extraction differs for unique/all-model denominators. Their ShadowNet reproduction could not use the collected real-world models ([Nayan et al. 2024 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/SoK%20-%20On-device%20ML%20model%20extraction%20research%20and%20practice.md)).
- THEMIS reports successful watermark injection and rebuilt-app operability in 327/403 apps (81.14%). Its encrypted-subset extraction percentage has a different denominator, and Model Rooting means writable serialization rather than OS root ([Huang et al. 2025 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/THEMIS%20-%20Modification%20of%20deployed%20on-device%20models.md)).

### Protection mechanisms and measured costs

- Hua and colleagues' ACSAC 2025 presentation on hardware binding/reversible obfuscation excludes runtime plaintext-weight access, physical tampering and key extraction. An appendix acknowledges that linear transformations preserve relative weight directions, a reverse-engineering weakness; this is a restricted-model proposal with an author-disclosed limitation, without an independent security audit. [Hardware-bound transformer 2025 f1-f2, v1](../sources/AI%20infrastructure%20security/2026-10-20/Securing%20On-device%20Transformer%20with%20Hardware%20Binding%20and%20Reversible%20Obfuscation.md)

- ModelObfuscator moves parameters into a customized runtime and reports 108.8 versus 110.2 seconds per 1,000 inputs over ten vision models. Small model files do not remove resident weights, and the method explicitly excludes query attacks ([Zhou et al. 2023 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/ModelObfuscator%20-%20Mobile%20model%20concealment%20and%20measured%20costs.md)).
- DynaMO reports earlier-obfuscation weight extraction of 98.76%, reduced to 52.52% against coupled operators using its tool. These are recovered weight-object metrics under the study's error threshold; neither is verified whole-model inference equivalence ([Zhou et al. 2024 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/DynaMO%20-%20Runtime-resistant%20mobile%20model%20obfuscation.md)).
- DarkneTZ places only the last layer of six ImageNet classifiers in TrustZone in its main setup. Its under-3% membership-attack protection case differs from up-to-tenfold CPU time when more feasible layers and one-time startup are included ([Mo et al. 2020 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/DarkneTZ%20-%20Partial%20TrustZone%20protection%20and%20its%20cost%20boundary.md)).
- MLCapsule provisions after SGX attestation on a PC and reports convolution-layer overhead averaging about 1.2 times, peaking at 2.3; dense-layer costs depend strongly on compiler settings. These are component costs, not a whole-network slowdown ([Hanzlik et al. f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/MLCapsule%20-%20Guarded%20offline%20deployment%20on%20PCs.md)).
- ShadowNet masks linear weights for untrusted accelerators and keeps restoration/nonlinearity in a TEE, excluding inference integrity and TEE side channels. Its stated added CPU time implies about 1.6-2.6 times total baseline time in the reported configurations ([Sun et al. 2023 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/ShadowNet%20-%20On-device%20CNN%20protection%20and%20measured%20overhead.md)).
- TZ-LLM evaluates 1.1B-8B models on RK3588/TrustZone. TTFT slowdown is 5.2-28.3% against a flash-restoration comparator; preloaded-memory comparisons are substantially different. Physical memory, side-channel and cryptographic attacks remain excluded ([Wang et al. 2025 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/TZ-LLM%20-%20Complete%20model%20protection%20with%20TrustZone.md)).

## Views

- Huang and colleagues' 2026 review separates obfuscation, authorization, TEEs and watermarking and argues that compatible executable components retain opportunities for runtime reconstruction. This is a review taxonomy and argument, not a new extraction prevalence measurement ([Huang et al. 2026 f1-f3, v1](../sources/AI%20infrastructure%20security/2026-10-19/SoK%20-%20Mobile%20on-device%20AI%20attack%20and%20defense%20landscape%202026.md)).

## Contradictions

The source populations and endpoints differ; no pooled result is inferred.

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

No dedicated existing Q-note identified in this organizing pass.

## Gaps

No cited extraction fraction is a population estimate for current generative models. Device/app privileges, version, recovered asset, continued runtime dependency, output agreement and model size remain necessary qualifiers; vendor and community claims lack independent replication in these readings.

## Sources

- [Mind Your Weight(s): A Large-scale Study on Insufficient Machine Learning Model Protection in Mobile Apps](../sources/AI%20infrastructure%20security/2026-10-19/Mind%20Your%20Weights%20-%20Model%20protection%20in%20mobile%20apps.md) · tier 1 · paper · 2020
- [ShadowNet: A Secure and Efficient On-device Model Inference System for Convolutional Neural Networks](../sources/AI%20infrastructure%20security/2026-10-19/ShadowNet%20-%20On-device%20CNN%20protection%20and%20measured%20overhead.md) · tier 1 · paper · 2023
- [SoK: All You Need to Know About On-Device ML Model Extraction - The Gap Between Research and Practice](../sources/AI%20infrastructure%20security/2026-10-19/SoK%20-%20On-device%20ML%20model%20extraction%20research%20and%20practice.md) · tier 1 · paper · 2024
- [THEMIS: Towards Practical Intellectual Property Protection for Post-Deployment On-Device Deep Learning Models](../sources/AI%20infrastructure%20security/2026-10-19/THEMIS%20-%20Modification%20of%20deployed%20on-device%20models.md) · tier 1 · paper · 2025
- [TZ-LLM: Protecting On-Device Large Language Models with Arm TrustZone](../sources/AI%20infrastructure%20security/2026-10-19/TZ-LLM%20-%20Complete%20model%20protection%20with%20TrustZone.md) · tier 1 · paper · 2025

- [A Teardown of Apple's On-Device Foundation Models: Architecture, Quantization, and Container Formats of the FM_GenerativeModels Asset Set](../sources/AI%20infrastructure%20security/2026-10-19/Apple%20foundation%20model%20teardown%20-%20Recovered%20weights%20and%20unresolved%20inference.md) · tier 3 · report
- [Foundation Models adapter training](../sources/AI%20infrastructure%20security/2026-10-19/Apple%20Foundation%20Models%20adapter%20training%20-%20Authorized%20weight%20access.md) · tier 3 · webpage
- [How I reverse-engineered Chrome's hidden AI model](../sources/AI%20infrastructure%20security/2026-10-19/Chrome%20Gemini%20Nano%20v3%20-%20RESONEO%20extraction%20without%20coherent%20inference.md) · tier 2 · post · 2026
- [DarkneTZ: Towards Model Privacy at the Edge using Trusted Execution Environments](../sources/AI%20infrastructure%20security/2026-10-19/DarkneTZ%20-%20Partial%20TrustZone%20protection%20and%20its%20cost%20boundary.md) · tier 2 · paper · 2020
- [DEMISTIFY: Identifying On-device Machine Learning Models Stealing and Reuse Vulnerabilities in Mobile Apps](../sources/AI%20infrastructure%20security/2026-10-19/DEMISTIFY%20-%20On-device%20model%20stealing%20and%20reuse.md) · tier 2 · paper · 2024
- [DynaMO: Protecting Mobile DL Models through Coupling Obfuscated DL Operators](../sources/AI%20infrastructure%20security/2026-10-19/DynaMO%20-%20Runtime-resistant%20mobile%20model%20obfuscation.md) · tier 2 · paper · 2024
- [Gemini Nano extracted from Chrome](../sources/AI%20infrastructure%20security/2026-10-19/Gemini%20Nano%20extracted%20from%20Chrome%20-%20Original%20community%20model%20card.md) · tier 3 · dataset
- [Gemini Nano Safetensors](../sources/AI%20infrastructure%20security/2026-10-19/Gemini%20Nano%20Safetensors%20-%20Chrome%20weight%20conversion.md) · tier 3 · dataset · 2024
- [Google Photos' AI Models: The Secret Sauce That Can Be Stolen](../sources/AI%20infrastructure%20security/2026-10-19/Google%20Photos%20model%20extraction%20-%20Skyld%202025.md) · tier 2 · post · 2025
- [MLCapsule: Guarded Offline Deployment of Machine Learning as a Service](../sources/AI%20infrastructure%20security/2026-10-19/MLCapsule%20-%20Guarded%20offline%20deployment%20on%20PCs.md) · tier 2 · paper · 2018
- [ModelObfuscator: Obfuscating Model Information to Protect Deployed ML-Based Systems](../sources/AI%20infrastructure%20security/2026-10-19/ModelObfuscator%20-%20Mobile%20model%20concealment%20and%20measured%20costs.md) · tier 2 · paper · 2023
- [nano-openai](../sources/AI%20infrastructure%20security/2026-10-19/nano-openai%20-%20Gemini%20Nano%20bridge%20retaining%20Chrome%20runtime.md) · tier 3 · webpage
- [SoK: Attack and Defense Landscape of Mobile On-device AI Systems](../sources/AI%20infrastructure%20security/2026-10-19/SoK%20-%20Mobile%20on-device%20AI%20attack%20and%20defense%20landscape%202026.md) · tier 2 · paper · 2026
- [Securing On-device Transformer with Hardware Binding and Reversible Obfuscation](../sources/AI%20infrastructure%20security/2026-10-20/Securing%20On-device%20Transformer%20with%20Hardware%20Binding%20and%20Reversible%20Obfuscation.md) · tier 2 · report · 2025
