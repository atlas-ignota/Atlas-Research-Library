---
type: topic
title: "Deployment and adaptation after model-weight leaks"
areas: ["AI infrastructure security"]
updated: 2026-10-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Deployment and adaptation after model-weight leaks

**Scope.** Observed deployment, conversion, compatibility and adaptation after model-weight leaks, with authorized-release and withdrawal cases as explicit comparators. Separates public architecture, runnable packages, first output, faithful operation, derivative publication and refusal claims. Neighbours: Attacks on AI infrastructure and model weights; Model extraction and weight-exfiltration defenses; Open-weight release governance and staged access; Open-weight safeguards and misuse capability.

**Read this first.** Original source notes include provider descriptions, repository metadata and user testimony, not independent reproductions. Publication, first output, faithful output and harmful capability have different endpoints; calendar differences from public circulation are not receipt-to-operation timers.

## Overview

- **The LLaMA leak occurred in a prepared implementation ecosystem.** Meta had disclosed tokenizer, positional encoding and architecture details before circulation, so the case does not measure reconstruction from unfamiliar bare tensors. [Touvron 2023 f1](../sources/AI%20infrastructure%20security/2026-10-15/LLaMA%20-%20Open%20and%20Efficient%20Foundation%20Language%20Models.md)
- **Contemporaneous accounts document laptop inference within days of LLaMA circulation, without an acquisition-to-run stopwatch.** Willison places his 7B run by March 10 and 13B run by March 11, 2023, but supplies no timed setup or weight-acquisition start. [Willison 2023 f1](../sources/AI%20infrastructure%20security/2026-10-15/LLaMA%20on%20a%20Personal%20Laptop%20-%20Simon%20Willison%20March%202023.md)
- **Broad architectural compatibility leaves runtime work.** Llama 3.1 required RoPE-scaling updates in an existing runner at its authorized release; this comparator does not authenticate inference using a reported pre-release leak. [Srivastav 2024 f1](../sources/AI%20infrastructure%20security/2026-10-15/Llama%203.1%20Runtime%20Compatibility%20-%20July%202024.md)
- **Leaked artifacts may already carry operational instructions.** miqu supplied prompt format and positional settings with quantized weights, reducing the missing steps relative to a bare-checkpoint scenario. [miqudev 2024 f2](../sources/AI%20infrastructure%20security/2026-10-15/miqu%2070b%20-%20Quantized%20Leak%20Publication%20and%20Local%20Use.md)
- **Rapid derivative publication is documented more precisely than comprehensive safeguard removal.** MiquMaid v1 weights appeared 126.19 hours after miqu’s initial public Q2 upload, while creator refusal claims lack controlled denominators. [IkariDev 2023 f2](../sources/AI%20infrastructure%20security/2026-10-15/Noromaid%20Model%20Series%20-%20MiquMaid%20Adaptation%20and%20Refusal%20Claims.md)
- **NovelAI has a dated near-reproduction report, rather than demonstrated exact parity.** A user reported a still-slightly-off image comparison three calendar days after the reported October 2022 breach. [AUTOMATIC1111 contributors 2022 f2](../sources/AI%20infrastructure%20security/2026-10-15/NovelAI%20Local%20Reproduction%20-%20AUTOMATIC1111%20October%202022.md)

## Facts

### Post-publication adaptation and refusal claims

- The early unfiltered Vicuna discussion includes continuing refusal reports on April 14, 2023 and the dataset creator's acknowledgment of filtering; the unfiltered label did not establish complete refusal removal. [AlekseyKorshuk 2023 f3](../sources/AI%20infrastructure%20security/2026-10-15/Early%20Unfiltered%20Vicuna%20-%20April%202023.md)

- MiquMaid v1's retained hub history records weight publication 126.19 hours after miqu's first public Q2 upload; this is a publication-to-derivative interval, without a measured recipient setup time or controlled refusal-removal rate. [IkariDev 2023 f2](../sources/AI%20infrastructure%20security/2026-10-15/Noromaid%20Model%20Series%20-%20MiquMaid%20Adaptation%20and%20Refusal%20Claims.md)

- Hartford describes filtering instruction examples and retraining a base model, an authorized-release adaptation comparator that does not measure timed safeguard removal from a stolen frontier checkpoint. [Hartford 2023 f1](../sources/AI%20infrastructure%20security/2026-10-15/Uncensored%20Models%20-%20Eric%20Hartford%20May%202023.md)

- ChatBIT's accessible abstract identifies LLaMA-13B as its base model. This primary description anchors the military-intelligence adaptation claim, but the full article was inaccessible and does not identify Llama 2. [ChatBIT - Large language model-driven open-source intelligence cogn f1](../sources/AI%20infrastructure%20security/2026-10-17/ChatBIT%20-%20Large%20language%20model-driven%20open-source%20intelligence%20cognition.md).
- Scale announced a Llama-3-based national-security fine-tune exclusively through Donovan in controlled US environments. The authorized-adaptation comparator lacks specified size, independent capability evaluation or public derivative weights. [Defense Llama - Scale launch 2024 f2](../sources/AI%20infrastructure%20security/2026-10-17/Defense%20Llama%20-%20Scale%20launch%202024.md).

### Runtime correctness and consumer hardware

- The March 8 GPTQ-for-LLaMa README reports 4-bit 7B using 4,740 MiB and 13B using 8,410 MiB, against 13,940 MiB for FP16 7B; these developer measurements leave batch/context and peak-memory procedures incompletely specified. [qwopqwop200 2023 f3](../sources/AI%20infrastructure%20security/2026-10-15/GPTQ-for-LLaMa%20-%20March%202023%20Quantization%20and%20GPU%20Memory.md)

- At the authorized July 2024 Llama 3.1 release, llama.cpp contributors said an unchanged broad architecture still required RoPE-scaling updates; this is a compatibility comparator, not authenticated use of a pre-release leak. [Srivastav 2024 f1](../sources/AI%20infrastructure%20security/2026-10-15/Llama%203.1%20Runtime%20Compatibility%20-%20July%202024.md)

- Willison's March 11, 2023 firsthand account places 7B LLaMA inference on his laptop by March 10 and 13B by March 11, without timing setup or weight acquisition. [Willison 2023 f1](../sources/AI%20infrastructure%20security/2026-10-15/LLaMA%20on%20a%20Personal%20Laptop%20-%20Simon%20Willison%20March%202023.md)

- llama.cpp's March 10 developer example reports a 4,017.27 MB 7B model and 61.41 ms/token predict phase, approximately 16.3 tokens/second; that is a sample predict-phase rate rather than independently measured end-to-end service throughput. [Gerganov 2023 f3](../sources/AI%20infrastructure%20security/2026-10-15/llama.cpp%20-%20March%202023%20First-Day%20Inference%20Record.md)

- The January 30 miqu PyTorch conversion prints outputs described as roughly but not entirely matching its llama.cpp Q5 counterpart; this supports basic independent inference rather than lossless reconstruction or measured parity. [152334H 2024 f4](../sources/AI%20infrastructure%20security/2026-10-15/miqu%20PyTorch%20Conversion%20-%20152334H%20January%202024.md)

- Elevory's October 9, 2022 comparison reports a still-slightly-off reproduction of a NovelAI image three calendar days after the reported breach; this is one firsthand output comparison rather than exact parity or a timed receipt-to-run measurement. [AUTOMATIC1111 contributors 2022 f2](../sources/AI%20infrastructure%20security/2026-10-15/NovelAI%20Local%20Reproduction%20-%20AUTOMATIC1111%20October%202022.md)

- Erdogan and colleagues demonstrate quantized TinyAgent function planning for a fixed Mac-tool vocabulary, scoring agreement with reference plan graphs; reported memory and planner latency do not establish unrestricted computer use, whole-task execution time or independently verified application outcomes. [Erdogan 2024 f1, f2, f3, f4](../sources/AI%20infrastructure%20security/2026-10-17/TinyAgent%20-%20Function%20Calling%20at%20the%20Edge.md).

### Public architecture, code and runnable artifacts

- Meta's February 2023 LLaMA paper disclosed tokenizer choice, rotary positional embeddings and architectural dimensions before the public leak; subsequent rapid use concerns a prepared public implementation ecosystem. [Touvron 2023 f1](../sources/AI%20infrastructure%20security/2026-10-15/LLaMA%20-%20Open%20and%20Efficient%20Foundation%20Language%20Models.md)

- miqu's January 27, 2024 README supplied a Mistral prompt format, RoPE settings and llama.cpp handling instructions alongside quantized artifacts; a ready-to-run leaked package can bypass stages assumed in a bare-tensors scenario. [miqudev 2024 f2](../sources/AI%20infrastructure%20security/2026-10-15/miqu%2070b%20-%20Quantized%20Leak%20Publication%20and%20Local%20Use.md)

- NovelAI's October 2022 developer account specifies using CLIP's penultimate-layer hidden states; matching the main checkpoint alone omits an implementation choice needed for comparable local output. [NovelAI 2022 f2](../sources/AI%20infrastructure%20security/2026-10-15/NovelAI%20Improvements%20on%20Stable%20Diffusion.md)

- NovelAI dates its unauthorized GitHub/secondary-repository access to October 6, 2022; its preliminary software/source-code inventory does not establish a complete weight-to-inference chain. [NovelAI team 2022 f1](../sources/AI%20infrastructure%20security/2026-10-15/NovelAI%20Repository%20Breach%20Announcement%20-%20October%202022.md)

### Withdrawal, mirrors and continuing availability

- Ollama's terms provide removal of infringing material and repeat-infringer termination; the reviewed record contains no measured weight-removal or mirror-survival case. [Ollama Inc. 2026 f1](../sources/AI%20infrastructure%20security/2026-10-15/Ollama%20Terms%20of%20Service%20-%20Registry%20removal%20authority%20May%202026.md)

- Pirate Face explicitly says the Penclaw torrent covers a replacement release rather than the removed original weights; replacement availability cannot establish survival of the original. [Pirate Face f1](../sources/AI%20infrastructure%20security/2026-10-15/Pirate%20Face%20Penclaw%20Records%20-%20Replacement%20torrent%20versus%20original%20metadata.md)

- The independent Stable Diffusion v1-5 mirror's safetensors endpoint returned HTTP 200 and 4,265,146,304 bytes on October 15, 2026; this observes availability rather than successful inference. [stable-diffusion-v1-5 f2](../sources/AI%20infrastructure%20security/2026-10-15/Stable%20Diffusion%201.5%20-%20Independent%20surviving%20mirror.md)

## Views

- Ryan Greenblatt expects architecture recovery to be manageable when a weight thief can also steal relevant code; this is an unquantified judgment contingent on additional access, rather than measured tensor-only reconstruction. [Young 2025 v1](../sources/AI%20infrastructure%20security/2026-10-15/How%20useful%20are%20stolen%20weights%20without%20the%20architecture.md)

## Contradictions

Results with different threat models, observation surfaces, populations and endpoints are not pooled into a single success or failure rate.

## Key numbers

Numbers are retained beside their source-specific population and endpoint in Facts.

## Open questions

No directly matching existing Q-note was found in the shared knowledge filename search.

## Gaps

- No measured distribution of attacker acquisition-to-operation time for unknown frontier architectures.
- No complete asset inventory, controlled refusal-removal rate or retained harmful-capability evaluation for these historical derivatives.
- No representative all-recipient hardware, labor, troubleshooting or throughput accounting.

## Sources

- [Large language model-driven open-source intelligence cognition / 大语言模型驱动的开源情报认知](../sources/AI%20infrastructure%20security/2026-10-17/ChatBIT%20-%20Large%20language%20model-driven%20open-source%20intelligence%20cognition.md) · tier 1 · paper · 2024
- [LLaMA: Open and Efficient Foundation Language Models](../sources/AI%20infrastructure%20security/2026-10-15/LLaMA%20-%20Open%20and%20Efficient%20Foundation%20Language%20Models.md) · tier 1 · paper · 2023
- [llama.cpp: first-day README and initial release history, March 10, 2023](../sources/AI%20infrastructure%20security/2026-10-15/llama.cpp%20-%20March%202023%20First-Day%20Inference%20Record.md) · tier 1 · webpage · 2023
- [TinyAgent: Function Calling at the Edge](../sources/AI%20infrastructure%20security/2026-10-17/TinyAgent%20-%20Function%20Calling%20at%20the%20Edge.md) · tier 1 · paper · 2024
- [Defense Llama: The LLM Purpose-Built for American National Security](../sources/AI%20infrastructure%20security/2026-10-17/Defense%20Llama%20-%20Scale%20launch%202024.md) · tier 2 · post · 2024
- [Emulate NovelAI — local reproduction and supporting AUTOMATIC1111 repository records](../sources/AI%20infrastructure%20security/2026-10-15/NovelAI%20Local%20Reproduction%20-%20AUTOMATIC1111%20October%202022.md) · tier 2 · webpage · 2022
- [Feature Request: Proper Llama 3.1 Support in llama.cpp](../sources/AI%20infrastructure%20security/2026-10-15/Llama%203.1%20Runtime%20Compatibility%20-%20July%202024.md) · tier 2 · webpage · 2024
- [GPTQ-for-LLaMa — March 2023 quantization and consumer GPU memory record](../sources/AI%20infrastructure%20security/2026-10-15/GPTQ-for-LLaMa%20-%20March%202023%20Quantization%20and%20GPU%20Memory.md) · tier 2 · webpage · 2023
- [miqu 70b — original model card, publication history and local-use reports](../sources/AI%20infrastructure%20security/2026-10-15/miqu%2070b%20-%20Quantized%20Leak%20Publication%20and%20Local%20Use.md) · tier 2 · webpage · 2024
- [miqu-1-70b-sf — dequantized PyTorch conversion](../sources/AI%20infrastructure%20security/2026-10-15/miqu%20PyTorch%20Conversion%20-%20152334H%20January%202024.md) · tier 2 · webpage · 2024
- [Noromaid model series](../sources/AI%20infrastructure%20security/2026-10-15/Noromaid%20Model%20Series%20-%20MiquMaid%20Adaptation%20and%20Refusal%20Claims.md) · tier 2 · post · 2023
- [NovelAI Improvements on Stable Diffusion](../sources/AI%20infrastructure%20security/2026-10-15/NovelAI%20Improvements%20on%20Stable%20Diffusion.md) · tier 2 · post · 2022
- [Pirate Face provenance listings for Penclaw GLM-5.3 and its removed original](../sources/AI%20infrastructure%20security/2026-10-15/Pirate%20Face%20Penclaw%20Records%20-%20Replacement%20torrent%20versus%20original%20metadata.md) · tier 2 · webpage · undated
- [Stable Diffusion v1-5 Model Card — independent mirror](../sources/AI%20infrastructure%20security/2026-10-15/Stable%20Diffusion%201.5%20-%20Independent%20surviving%20mirror.md) · tier 2 · dataset · undated
- [Uncensored Models](../sources/AI%20infrastructure%20security/2026-10-15/Uncensored%20Models%20-%20Eric%20Hartford%20May%202023.md) · tier 2 · post · 2023
- [\[Announcement\] Proprietary Software & Source Code Leaks](../sources/AI%20infrastructure%20security/2026-10-15/NovelAI%20Repository%20Breach%20Announcement%20-%20October%202022.md) · tier 3 · post · 2022
- [AlekseyKorshuk/vicuna-7b — early unfiltered training and continuing refusal reports](../sources/AI%20infrastructure%20security/2026-10-15/Early%20Unfiltered%20Vicuna%20-%20April%202023.md) · tier 3 · webpage · 2023
- [How useful could stolen AI model weights be without knowing the architecture and activation functions?](../sources/AI%20infrastructure%20security/2026-10-15/How%20useful%20are%20stolen%20weights%20without%20the%20architecture.md) · tier 3 · post · 2025
- [Large language models are having their Stable Diffusion moment](../sources/AI%20infrastructure%20security/2026-10-15/LLaMA%20on%20a%20Personal%20Laptop%20-%20Simon%20Willison%20March%202023.md) · tier 3 · post · 2023
- [Terms of Service](../sources/AI%20infrastructure%20security/2026-10-15/Ollama%20Terms%20of%20Service%20-%20Registry%20removal%20authority%20May%202026.md) · tier 3 · webpage · 2026
