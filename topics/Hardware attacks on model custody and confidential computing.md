---
type: topic
title: "Hardware attacks on model custody and confidential computing"
areas: ["AI infrastructure security"]
updated: 2026-11-17
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Hardware attacks on model custody and confidential computing

**Scope.** Controlled extraction, fault, FPGA, HSM and confidential-computing attacks, including physical-custody prerequisites and remotely exposed hardware boundaries. [[Attacks on AI infrastructure and model weights]] retains service and identity compromise; [[Forensic preservation of GPU clusters and agent runtimes]] covers responder acquisition.

**Read this first.** This organizes existing library source notes and their recorded reading limits, without reopening primary publications or reproducing their artifacts. Documentary specifications, controlled attacks and operational incidents retain their distinct status.

## Overview

- **Edge-device recovery has specific custody assumptions.** DeepFreeze attacks loaded Raspberry Pi host RAM under physical cold-boot access, rather than remote cloud hosts. [Won 2021 f2](../sources/AI%20infrastructure%20security/2026-10-15/DeepFreeze%20-%20Cold%20boot%20model%20recovery%20on%20EdgeML%20devices.md)
- **A reported GPU-TEE break has an architectural boundary.** Mole evaluates shim-style systems and expressly excludes VM-style TEEs; it does not establish a break of H100 confidential computing. [Lu 2025 f2](../sources/AI%20infrastructure%20security/2026-10-15/Mole%20-%20Breaking%20GPU%20TEE%20with%20GPU-Embedded%20MCU.md)
- **FPGA integrity and key secrecy have separate laboratory failures.** Starbleed constructs accepted encrypted configurations, while thermal stimulation recovered a tested UltraScale device’s 256-bit AES key. [Ender 2021 f2](../sources/AI%20infrastructure%20security/2026-10-15/Starbleed%20-%20The%20Unpatchable%20Silicon.md) [Lohrke 2018 f1](../sources/AI%20infrastructure%20security/2026-10-15/Thermal%20laser%20key%20extraction%20from%20UltraScale%20FPGA%20BBRAM.md)
- **Cloud exposure and destructive modification were tested in different settings.** Silicon Heist limits its cloud experiments to non-destructive reads and tests persistent eFuse programming locally. [Klix 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/Silicon%20Heist%20-%20Internal%20configuration%20and%20JTAG%20escalation.md)

- **Eclypsium tests runtime DMA tampering under permissive isolation, while BARE-AI and SANAI retain trusted-monitor and recovery assumptions.** Advisory detection and statistical substitution do not establish exact repair or prevented effects. [Eclypsium f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Trusted%20AI%20Requires%20Trusted%20Infrastructure.md); [BARE-AI f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/BARE-AI%20-%20Detector%20Accuracy%20and%20Hardware%20Cost%20Boundaries.md); [SANAI f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/SANAI%20-%20Clean-Carrier%20Assumptions%20and%20Ungated%20Integrity%20Alerts.md)

- **Fault checks and recovery retain coverage and configuration assumptions.** HASHTAG measures selected checkpoint checks; RADAR recovers part of classifier accuracy with simulated, configuration-dependent overhead. [HASHTAG f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/HASHTAG%20-%20Checkpoint%20Coverage%20and%20Measured%20Verification%20Cost.md); [RADAR f1-f2](../sources/AI%20infrastructure%20security/2026-11-05/RADAR%20-%20Partial%20Accuracy%20Recovery%20and%20Configuration%20Costs.md)

## Facts

### Physical custody, confidential computation and recovered model assets

- Bond and Clayton's historical IBM 4758 demonstration needs about twenty minutes of uninterrupted privileged physical access, Combine_Key_Parts permission and a $995 FPGA board, plus cracking time. The researchers distinguish validated hardware/firmware/OS from the unvalidated CCA interface. Their prose's 16/37-hour cracking sessions disagree with the first printed timestamp interval; the February 2002 account describes compatibility settings that disable fixes, without a post-fix retest. Certification scope and API exposure therefore remain separate claims. [IBM 4758 2001/2002 f1-f4, v1](../sources/AI%20infrastructure%20security/2026-11-05/IBM%204758%20Key%20Extraction%20-%20Certification%20Boundary%20and%20Timing%20Limits.md)

- BARE-AI excludes attacker access to on-die monitor state and compromised trusted firmware. Its mean substitution restores statistical regularity rather than exact original weights; the protection claim retains those hardware and recovery assumptions. [BARE-AI f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/BARE-AI%20-%20Detector%20Accuracy%20and%20Hardware%20Cost%20Boundaries.md)

- SANAI assumes clean parity carriers for its headline localized-fault model. The hardware alert is advisory and never gates the datapath; recovery is performed in software, and area estimates come from synthesis. [SANAI f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/SANAI%20-%20Clean-Carrier%20Assumptions%20and%20Ungated%20Integrity%20Alerts.md)

- Eclypsium demonstrates runtime-weight DMA changes on GH200 while signed disk artifacts and the model-file hash remain unchanged. The direct path requires IOMMU passthrough and permissive PCIe isolation, explicitly differing from default Linux settings. [Eclypsium f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Trusted%20AI%20Requires%20Trusted%20Infrastructure.md)

| Proposition | Evidence and how well established |
|---|---|
| Physical memory manipulation can defeat tested confidential-VM configurations. | DDRop reports forcing TDX guests into debug mode and forging attestation. TDX experiments used logical integrity; cryptographic integrity would block the tested ciphertext/debug effects, and continued quote forgery under that configuration is inferred rather than tested. Physical interposition and privileged host control are prerequisites. The $159 bill of materials is at quantity ten, excluding development/assembly labor; no frontier weights were stolen. [Tested endpoint, cost and integrity boundary (f1, f2; methods)](../sources/AI%20infrastructure%20security/2026-10-13/DDRop%20-%20Native-speed%20DDR5%20writes%20defeated%20confidential%20VMs.md) |
| Extracted attestation keys and relayed evidence can misrepresent inference location. | TEE.fail recovered the Intel PCE's Provisioning Certification Key and demonstrated RTX 3060 inference outside TDX behind relayed H100 attestation. Tests used the researchers' own machines and local/official testnets, with physical interposition and host control. It does not demonstrate breaking H100 memory encryption, stealing a frontier checkpoint, breaching a production cloud or defeating a Level 4 enclosure. [Recovered key and AI assurance bypass (f1–f3; methods)](../sources/AI%20infrastructure%20security/2026-10-13/TEE.fail%20-%20DDR5%20attestation-key%20extraction%20and%20AI%20assurance%20bypass.md) |
| Edge-GPU side channels have recovered only selected parameter subsets. | BarraCUDA's final-2025 results recover 9,564 parameters on Jetson Nano and 288 on Orin Nano, using up to twenty million/three million traces. Whole-model extraction exceeded team resources; extension to datacentre GPUs was proposed. Physical access, profiling, architecture knowledge and controlled inputs constrain the result. The source's bibliographic year identifies its 2023 preprint. [Recovered layers and extension limit (f1, f2, v1; methods)](../sources/AI%20infrastructure%20security/2026-10-13/BarraCUDA%20-%20Partial%20edge-GPU%20model-weight%20extraction.md) |
| Functional reconstruction differs from copying original stored weights. | HyperTheft generates functionality-equivalent surrogate weights. Full moderate-model traces were simulated with Intel Pin after a firmware/kernel incompatibility; actual hardware tests covered protected transformer slices. The full-model and slice experiments cannot be combined into a demonstrated full frontier-model hardware extraction. [Surrogate result and trace implementation (f1, f2)](../sources/AI%20infrastructure%20security/2026-10-13/HyperTheft%20-%20Surrogate%20DNN%20recovery%20from%20ciphertext%20side%20channels.md) |
| Production API extraction has recovered a small output component. | Carlini and colleagues recovered output projections on Ada/Babbage for $4/$12, with aligned RMS errors 5×10⁻⁴/7×10⁻⁴. Larger-model matrix attacks were unimplemented; GPT-3.5 dimensionality was measured and a recovery cost estimated. Revealing historical API features, rank assumptions, symmetry and post-disclosure mitigations constrain extrapolation to current arbitrary APIs. [Measured component, cost and unimplemented attacks (f1, f2; methods)](../sources/AI%20infrastructure%20security/2026-10-13/Stealing%20Part%20of%20a%20Production%20Language%20Model.md) |
| Physical access components carry custody and authentication prerequisites. | Yubico confirms affected ECDSA keys can be recovered with physical possession and specialized equipment, sometimes also requiring another factor. Quarkslab demonstrated key recovery and cloning on particular MIFARE Classic variants; hotel deployment does not establish AI-facility use. Neither supplies a completed frontier-facility entry. [Physical and additional-factor conditions (f1, f2)](../sources/AI%20infrastructure%20security/2026-10-13/Yubico%20ECDSA%20physical%20side-channel%20advisory%20(2024).md) [Specific card tests and deployment boundary (f1, f2)](../sources/AI%20infrastructure%20security/2026-10-13/MIFARE%20Classic%20card%20backdoors%20and%20cloning%20(Quarkslab%202024).md) |
| Observed USB bridging can leave initial delivery unresolved. | ESET's GoldenJackal account covers a government target attacked May 2022–March 2024 and observed USB propagation/collection/exfiltration tools. Investigators could not trace initial compromise. It establishes a bridging mechanism, without an AI target, planted-drive entry or giant checkpoint transfer. [Victim period and unknown delivery (f1, f2)](../sources/AI%20infrastructure%20security/2026-10-13/GoldenJackal%20air-gap%20campaign%20through%20March%202024.md) |

- Lin and colleagues' GPUBreach host-escalation demonstration retains enabled IOMMU but assumes separately recovered KASLR offsets, disabled ECC and Unified Virtual Memory; those are distinct preconditions. [GPUBreach: Privilege Escalation Attacks on GPUs using Rowhammer c2i-20261015-123-f2](../sources/AI%20infrastructure%20security/2026-10-15/GPUBreach%20Privilege%20Escalation%20Attacks%20on%20GPUs%20using%20Rowhammer.md).

- Lin and colleagues report 94 detected-uncorrectable errors and one silent-data-corruption event with ECC enabled on an A6000; the much larger ECC-off campaigns and this ECC-on result have different configurations. [GPUThor: Amplifying Rowhammer Attacks via Non-Uniform Patterns to Exploit ECC-Protected GPUs c2i-20261015-124-f1](../sources/AI%20infrastructure%20security/2026-10-15/GPUThor%20Amplifying%20Rowhammer%20Attacks%20via%20Non-Uniform%20Patterns%20to%20Exploit%20ECC-Protected%20GPUs.md).

- Lin and colleagues' GPUHammer threat model requires disabled ECC, co-location on the same GPU and RAPIDS Memory Manager allocation; the attack evidence is hardware and configuration dependent. [GPUHammer: Rowhammer Attacks on GPU Memories are Practical c2i-20261015-174-f1](../sources/AI%20infrastructure%20security/2026-10-15/GPUHammer%20Rowhammer%20Attacks%20on%20GPU%20Memories%20are%20Practical.md).

- Sorensen and Khlaaf's LeftoverLocals requires a co-resident application or user able to run GPU compute; it is not a remote-only compromise demonstration. [LeftoverLocals: Listening to LLM Responses Through Leaked GPU Local Memory c2i-20261015-176-f1](../sources/AI%20infrastructure%20security/2026-10-15/LeftoverLocals%20Listening%20to%20LLM%20Responses%20Through%20Leaked%20GPU%20Local%20Memory.md).

- Won and colleagues' DeepFreeze assumes physical access to a loaded EdgeML device and attacks Raspberry Pi host RAM under cold-boot conditions; it does not demonstrate remote public-cloud recovery. [Won 2021 f2](../sources/AI%20infrastructure%20security/2026-10-15/DeepFreeze%20-%20Cold%20boot%20model%20recovery%20on%20EdgeML%20devices.md)

- The Hermes authors match reconstructed-model test accuracy on 10,000 images across small/MNIST and VGG/ResNet cases on older NVIDIA platforms; the attack requires physical host access and does not demonstrate frontier-checkpoint recovery. [Zhu 2020 f2](../sources/AI%20infrastructure%20security/2026-10-15/Hermes%20Attack%20-%20Lossless%20DNN%20recovery%20from%20PCIe%20traffic.md)

- Mole targets academic shim-style GPU TEEs, experimentally StrongBox on RK3588 with Pixel 8 validation; the authors exclude VM-style TEEs, so this is not a demonstrated H100 confidential-computing break. [Lu 2025 f2](../sources/AI%20infrastructure%20security/2026-10-15/Mole%20-%20Breaking%20GPU%20TEE%20with%20GPU-Embedded%20MCU.md)

- Klix and colleagues limited cloud-FPGA experiments to non-destructive reads; persistent eFuse programming was tested locally, separating cloud privilege exposure from irreversible cloud modification. [Klix 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/Silicon%20Heist%20-%20Internal%20configuration%20and%20JTAG%20escalation.md)

- Zhang and colleagues' SNPeek reports a 497-kbit/s Wasm covert channel among three privacy applications on SEV-SNP hardware; this colluding workload does not demonstrate passive identification of arbitrary GPU models. [Zhang 2026 f2](../sources/AI%20infrastructure%20security/2026-10-15/SNPeek%20-%20CPU%20side%20channels%20in%20real%20confidential%20VMs.md)

- Ender, Moradi and Paar's Starbleed constructs arbitrary accepted encrypted FPGA configurations with valid authentication tags, extending the tested failure from bitstream secrecy to integrity. [Ender 2021 f2](../sources/AI%20infrastructure%20security/2026-10-15/Starbleed%20-%20The%20Unpatchable%20Silicon.md)

- Bittner and colleagues' Tegra X2 voltage faults reopened a manufacturing UART loader and enabled Secure/TZ-mode execution under prepared physical access. [Bittner 2021 f1](../sources/AI%20infrastructure%20security/2026-10-15/The%20Forgotten%20Threat%20of%20Voltage%20Glitching%20-%20Tegra%20X2.md)

- Lohrke and colleagues recovered an UltraScale FPGA's 256-bit AES key from battery-backed SRAM by thermal laser stimulation, a laboratory custody failure beyond software/boot-only checks. [Lohrke 2018 f1](../sources/AI%20infrastructure%20security/2026-10-15/Thermal%20laser%20key%20extraction%20from%20UltraScale%20FPGA%20BBRAM.md)

- Bond, Cvrček and Murdoch recovered an application key in clear from the tested Luna CA³; this privileged-recovery analogy warrants checking HSM recovery authority without establishing weight compromise. [Bond 2004 c2i1209-58-f1](../sources/AI%20infrastructure%20security/2026-10-15/Unwrapping%20the%20Chrysalis%20-%20Historical%20HSM%20Custody%20and%20Privileged-Role%20Boundaries.md)

- Markettos and colleagues define separate per-device IOMMU mappings yet demonstrate residual Linux attacks through shared pages and mapping lifetimes. Nominal IOMMU enablement does not establish the security of driver memory exposure or completed revocation before reuse. [Markettos 2019 f1](../sources/AI%20infrastructure%20security/2026-10-16/Thunderclap%20-%20Exploring%20Vulnerabilities%20in%20Operating%20System%20IOMMU%20Protection.md)

- Rakin and colleagues' DeepSteal tests quantized eight-bit victim models using a DDR3 memory-leakage setup and some labelled training data. Its co-resident attacker is denied victim prediction access; the experiment does not demonstrate extraction from a modern GPU cluster. [DeepSteal - Advanced Model Extractions Leveraging Efficient Weight  f2](../sources/AI%20infrastructure%20security/2026-10-16/DeepSteal%20-%20Advanced%20Model%20Extractions%20Leveraging%20Efficient%20Weight%20Stealing%20in%20Memories.md).
- AMD confirms authenticated crafted-IOCTL access to arbitrary ports or physical addresses, potentially enabling execution. The bulletin identifies driver boundaries and mitigation versions without establishing exploitation against a datacentre deployment. [AMD-SB-6009 - Radeon utility driver privilege vulnerability f1](../sources/AI%20infrastructure%20security/2026-10-17/AMD-SB-6009%20-%20Radeon%20utility%20driver%20privilege%20vulnerability.md).
- AWS denies finding modified chips or hardware during its acquisition assessment in response to The Big Hack. This is the company's response to a disputed report; the underlying assessment remains unavailable. [AWS response to The Big Hack (2018) f1](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20response%20to%20The%20Big%20Hack%20(2018).md).
- Zhou and colleagues explicitly limit backside optical Trojan-detection results to simulations and identify undetectable changes. The sub-0.1%-area result does not establish fabricated-chip screening performance. [Backside optical Trojan detection - simulation limits (2021) f1](../sources/AI%20infrastructure%20security/2026-10-17/Backside%20optical%20Trojan%20detection%20-%20simulation%20limits%20(2021).md).
- DHS said it had no reason to doubt companies' October 2018 responses to alleged supply-chain compromise. This official position is distinct from a published independent hardware examination proving implant presence or absence. [DHS statement on alleged supply-chain compromise (2018) f1](../sources/AI%20infrastructure%20security/2026-10-17/DHS%20statement%20on%20alleged%20supply-chain%20compromise%20(2018).md).
- ESET lists an AMD firmware-update utility driver in EDR-killer indicators based on telemetry and investigations. This abuse lead does not demonstrate firmware-integrity failure, GPU persistence or resistance to AI-host shutdown. [EDR killers explained - ESET AMD driver observation f2](../sources/AI%20infrastructure%20security/2026-10-17/EDR%20killers%20explained%20-%20ESET%20AMD%20driver%20observation.md).

- Javaheripi and Koushanfar's HASHTAG detects 96.2% of tested MobileNetV2 fault attacks with three checkpoints and 100% with five. Jetson TX2 measurements give a 0.7-ms ResNet18 check against 198.5-ms GPU inference. Selected checkpoints and protected-reference assumptions qualify these 2021 classifier results; they establish neither exhaustive changed-weight coverage nor deployed LLM detection delay. [HASHTAG 2021 f1-f2; Methods](../sources/AI%20infrastructure%20security/2026-11-05/HASHTAG%20-%20Checkpoint%20Coverage%20and%20Measured%20Verification%20Cost.md)

- RADAR's 2021 ResNet18 experiment improves accuracy after ten bit corruptions from 0.18% to 60.69%, below the clean 69.79%. Interleaved timing overhead is 1.83% for ResNet18 and 5.27% for ResNet20 in gem5; the smaller 0.58% ResNet18 figure excludes interleaving. This is partial functional recovery under protected-reference/kernel assumptions, rather than restored original weights or measured production latency. [RADAR v1 f1-f2; Summary](../sources/AI%20infrastructure%20security/2026-11-05/RADAR%20-%20Partial%20Accuracy%20Recovery%20and%20Configuration%20Costs.md)

## Views

## Contradictions

Differences in access, hardware, edition and tested endpoint prevent pooling these records into one security or failure rate.

## Key numbers

Numbers appear with their source, population and endpoint in Facts.

## Open questions

No directly matching existing Q-note was found in the shared knowledge filename search.

## Gaps

No included result establishes complete frontier-checkpoint theft followed by independently verified serving. Prepared physical access, chosen hardware, colluding workloads and component recovery must remain attached to each result.

## Sources

- [BarraCUDA: Edge GPUs do Leak DNN Weights](../sources/AI%20infrastructure%20security/2026-10-13/BarraCUDA%20-%20Partial%20edge-GPU%20model-weight%20extraction.md) · tier 1 · paper · 2023
- [DDRop: Active Memory Interposer Attacks on Confidential VMs by Dropping DDR5 Writes](../sources/AI%20infrastructure%20security/2026-10-13/DDRop%20-%20Native-speed%20DDR5%20writes%20defeated%20confidential%20VMs.md) · tier 1 · paper · 2026
- [HyperTheft: Thieving Model Weights from TEE-Shielded Neural Networks via Ciphertext Side Channels](../sources/AI%20infrastructure%20security/2026-10-13/HyperTheft%20-%20Surrogate%20DNN%20recovery%20from%20ciphertext%20side%20channels.md) · tier 1 · paper · 2024
- [Key Extraction Using Thermal Laser Stimulation](../sources/AI%20infrastructure%20security/2026-10-15/Thermal%20laser%20key%20extraction%20from%20UltraScale%20FPGA%20BBRAM.md) · tier 1 · paper · 2018
- [Mole: Breaking GPU TEE with GPU-Embedded MCU](../sources/AI%20infrastructure%20security/2026-10-15/Mole%20-%20Breaking%20GPU%20TEE%20with%20GPU-Embedded%20MCU.md) · tier 1 · paper · 2025
- [Stealing Part of a Production Language Model](../sources/AI%20infrastructure%20security/2026-10-13/Stealing%20Part%20of%20a%20Production%20Language%20Model.md) · tier 1 · paper · 2024
- [TEE.Fail: Breaking Trusted Execution Environments via DDR5 Memory Bus Interposition](../sources/AI%20infrastructure%20security/2026-10-13/TEE.fail%20-%20DDR5%20attestation-key%20extraction%20and%20AI%20assurance%20bypass.md) · tier 1 · paper · 2026
- [Statement from DHS Press Secretary on Recent Media Reports of Potential Supply Chain Compromise](../sources/AI%20infrastructure%20security/2026-10-17/DHS%20statement%20on%20alleged%20supply-chain%20compromise%20(2018).md) · tier 1 · post · 2018
- [HASHTAG: Hash Signatures for Online Detection of Fault-Injection Attacks on Deep Neural Networks](../sources/AI%20infrastructure%20security/2026-11-05/HASHTAG%20-%20Checkpoint%20Coverage%20and%20Measured%20Verification%20Cost.md) · tier 1 · paper · 2021
- [RADAR: Run-time Adversarial Weight Attack Detection and Accuracy Recovery](../sources/AI%20infrastructure%20security/2026-11-05/RADAR%20-%20Partial%20Accuracy%20Recovery%20and%20Configuration%20Costs.md) · tier 1 · paper · 2021
- [DeepFreeze: Cold Boot Attacks and High Fidelity Model Recovery on Commercial EdgeML Device](../sources/AI%20infrastructure%20security/2026-10-15/DeepFreeze%20-%20Cold%20boot%20model%20recovery%20on%20EdgeML%20devices.md) · tier 2 · paper · 2021
- [GPUBreach: Privilege Escalation Attacks on GPUs using Rowhammer](../sources/AI%20infrastructure%20security/2026-10-15/GPUBreach%20Privilege%20Escalation%20Attacks%20on%20GPUs%20using%20Rowhammer.md) · tier 2 · paper · 2026
- [GPUHammer: Rowhammer Attacks on GPU Memories are Practical](../sources/AI%20infrastructure%20security/2026-10-15/GPUHammer%20Rowhammer%20Attacks%20on%20GPU%20Memories%20are%20Practical.md) · tier 2 · paper · 2025
- [GPUThor: Amplifying Rowhammer Attacks via Non-Uniform Patterns to Exploit ECC-Protected GPUs](../sources/AI%20infrastructure%20security/2026-10-15/GPUThor%20Amplifying%20Rowhammer%20Attacks%20via%20Non-Uniform%20Patterns%20to%20Exploit%20ECC-Protected%20GPUs.md) · tier 2 · paper · 2026
- [Hermes Attack: Steal DNN Models with Lossless Inference Accuracy](../sources/AI%20infrastructure%20security/2026-10-15/Hermes%20Attack%20-%20Lossless%20DNN%20recovery%20from%20PCIe%20traffic.md) · tier 2 · paper · 2020
- [LeftoverLocals: Listening to LLM Responses Through Leaked GPU Local Memory](../sources/AI%20infrastructure%20security/2026-10-15/LeftoverLocals%20Listening%20to%20LLM%20Responses%20Through%20Leaked%20GPU%20Local%20Memory.md) · tier 2 · paper · 2024
- [Silicon Heist: (Ransom) Attacks for Cloud FPGAs via Privilege Escalation](../sources/AI%20infrastructure%20security/2026-10-15/Silicon%20Heist%20-%20Internal%20configuration%20and%20JTAG%20escalation.md) · tier 2 · paper · 2026
- [The Forgotten Threat of Voltage Glitching: A Case Study on Nvidia Tegra X2 SoCs](../sources/AI%20infrastructure%20security/2026-10-15/The%20Forgotten%20Threat%20of%20Voltage%20Glitching%20-%20Tegra%20X2.md) · tier 2 · paper · 2021
- [The Unpatchable Silicon: A Full Break of the Bitstream Encryption of Xilinx 7-Series FPGAs](../sources/AI%20infrastructure%20security/2026-10-15/Starbleed%20-%20The%20Unpatchable%20Silicon.md) · tier 2 · paper · 2021
- [Unwrapping the Chrysalis](../sources/AI%20infrastructure%20security/2026-10-15/Unwrapping%20the%20Chrysalis%20-%20Historical%20HSM%20Custody%20and%20Privileged-Role%20Boundaries.md) · tier 2 · report · 2004
- [DeepSteal: Advanced Model Extractions Leveraging Efficient Weight Stealing in Memories](../sources/AI%20infrastructure%20security/2026-10-16/DeepSteal%20-%20Advanced%20Model%20Extractions%20Leveraging%20Efficient%20Weight%20Stealing%20in%20Memories.md) · tier 2 · paper · 2021
- [Setting the Record Straight on Bloomberg BusinessWeek’s Erroneous Article](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20response%20to%20The%20Big%20Hack%20(2018).md) · tier 2 · post · 2018
- [Hardware Trojan Detection Using Backside Optical Imaging](../sources/AI%20infrastructure%20security/2026-10-17/Backside%20optical%20Trojan%20detection%20-%20simulation%20limits%20(2021).md) · tier 2 · paper · 2021
- [Mind the (air) gap: GoldenJackal gooses government guardrails](../sources/AI%20infrastructure%20security/2026-10-13/GoldenJackal%20air-gap%20campaign%20through%20March%202024.md) · tier 2 · report · 2024
- [BARE-AI: Bit-Flip Attack Resilience in AI Hardware through Built-in Performance Monitors](../sources/AI%20infrastructure%20security/2026-11-04/BARE-AI%20-%20Detector%20Accuracy%20and%20Hardware%20Cost%20Boundaries.md) · tier 2 · paper · 2026
- [SANAI: Secure ECC Distributed Keyed Parity Embedded in Weights for Protecting Neural Networks against Bit-Flip Attacks](../sources/AI%20infrastructure%20security/2026-11-04/SANAI%20-%20Clean-Carrier%20Assumptions%20and%20Ungated%20Integrity%20Alerts.md) · tier 2 · paper · 2026
- [Trusted AI Requires Trusted Infrastructure](../sources/AI%20infrastructure%20security/2026-11-04/Trusted%20AI%20Requires%20Trusted%20Infrastructure.md) · tier 2 · report · 2026
- [Extracting a 3DES key from an IBM 4758](../sources/AI%20infrastructure%20security/2026-11-05/IBM%204758%20Key%20Extraction%20-%20Certification%20Boundary%20and%20Timing%20Limits.md) · tier 2 · report · 2001
- [MIFARE Classic: exposing the static encrypted nonce variant... and a few hardware backdoors](../sources/AI%20infrastructure%20security/2026-10-13/MIFARE%20Classic%20card%20backdoors%20and%20cloning%20(Quarkslab%202024).md) · tier 3 · post · 2024
- [Security Advisory YSA-2024-03](../sources/AI%20infrastructure%20security/2026-10-13/Yubico%20ECDSA%20physical%20side-channel%20advisory%20(2024).md) · tier 3 · webpage · 2024
- [SNPeek: Side-Channel Analysis for Privacy Applications on Confidential VMs](../sources/AI%20infrastructure%20security/2026-10-15/SNPeek%20-%20CPU%20side%20channels%20in%20real%20confidential%20VMs.md) · tier 3 · paper · 2026
- [Thunderclap: Exploring Vulnerabilities in Operating System IOMMU Protection via DMA from Untrustworthy Peripherals](../sources/AI%20infrastructure%20security/2026-10-16/Thunderclap%20-%20Exploring%20Vulnerabilities%20in%20Operating%20System%20IOMMU%20Protection.md) · tier 3 · paper · 2019
- [AMD Radeon™ Graphics Kernel Driver Privilege Management Vulnerability](../sources/AI%20infrastructure%20security/2026-10-17/AMD-SB-6009%20-%20Radeon%20utility%20driver%20privilege%20vulnerability.md) · tier 3 · webpage · 2023
- [EDR killers explained: Beyond the drivers](../sources/AI%20infrastructure%20security/2026-10-17/EDR%20killers%20explained%20-%20ESET%20AMD%20driver%20observation.md) · tier 3 · article · 2026
