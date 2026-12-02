---
type: topic
title: "Attestation evidence, appraisal and admission policies"
areas: ["AI infrastructure security"]
updated: 2026-11-05
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Attestation evidence, appraisal and admission policies

**Scope.** Attestation claim formats, verifier collateral, freshness, reference measurements, service metadata and policy-gated admission. [[Remote attestation of AI inference]] covers binding delivered inference and completed safeguard checks; [[Security assessments of confidential AI serving]] covers implementation and hardware-root failures.

**Read this first.** This organizes existing library source notes and their recorded reading limits, without reopening primary publications or reproducing their artifacts. Documentary specifications, controlled attacks and operational incidents retain their distinct status.

## Overview

- **Statistical self-attestation has a different assurance boundary.** LiteAtt reports 98.7% mean accuracy over 23 curated firmware cases and explicitly disclaims cryptographic security; stack/heap coverage and physical attacks remain outside its evaluation. [Kohli and Sikdar 2026 v1 f1-f3](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/LiteAtt%20-%20Statistical%20Firmware%20Checks%20and%20Measured%20Runtime%20Boundaries.md)

- **PRA-TLS extends caller measurement while retaining a trusted host stack.** Sasaki and colleagues exclude compromise of the kernel and attester daemon; their modeled protocol properties do not prove the complete implementation. [Sasaki 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-20/PRA-TLS%20-%20Client%20Attestation%20Expands%20the%20Trusted%20Base.md)

- **GPU attestation exposes component-level claims.** NVIDIA documents overall success and detached signature, nonce, certificate, revocation and driver/vBIOS measurement checks. [NVIDIA f1](../sources/AI%20infrastructure%20security/2026-10-15/NVIDIA%20GPU%20Attestation%20Claims%20-%20Scope%20and%20Versioning.md)
- **Collateral and revocation policy affect the accepted baseline.** Intel's standard collateral reflects an early-track baseline from twelve months earlier, while unmitigated platforms are usually not revoked. NVIDIA's December 2024 release separately introduced explicit opt-in for certain certificate-held RIMs that previously passed. [Intel 2026 c2i1209-28-f2](../sources/AI%20infrastructure%20security/2026-10-15/Intel%20TCB%20Recovery%20-%20Mitigation%20Evidence%20and%20Acceptance%20Policy.md), [NVIDIA release history f1](../sources/AI%20infrastructure%20security/2026-10-27/Releases%20%E2%80%94%20Cloud%20Services.md)
- **A deployed scheduler can gate admission on policy-matched measurements.** Google describes issuing jobs, data and short-lived task credentials after successful appraisal. [Google Cloud c2i1209-42-f1](../sources/AI%20infrastructure%20security/2026-10-15/Remote%20Attestation%20of%20Disaggregated%20Machines%20-%20Admission%20and%20Recovery%20Gates.md)
- **Runtime evidence needs a specified input boundary.** Google exposes customer runtime measurements without guaranteeing complete application capture. Huang and coauthors' EXIA instead compares protected input hash chains against a verifier-known sequence; its verifier must know every enclave input, and CPU/interrupt integrity remains trusted. [Google Cloud f2](../sources/AI%20infrastructure%20security/2026-10-15/Google%20confidential%20VM%20attestation%20-%20Report%20contents%20and%20identity%20limits.md); [EXIA 2026 f1-f2](../sources/AI%20infrastructure%20security/2026-10-28/EXIA%20-%20Trusted%20Transitions%20for%20Enclaves%20via%20External-Input%20Attestation.md) HPCCFA leaves verification offline, and the V2I pilot evaluates its four-outcome contract retrospectively. [HPCCFA f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/HPCCFA%20-%20Offline%20Verification%20Does%20Not%20Demonstrate%20Live%20Release%20Control.md); [V2I attestation f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Mission-Aware%20Attestation%20-%20Authentic%20Evidence%20Does%20Not%20Bind%20Its%20Consumer.md)

## Facts

### Standards define attestation evidence; appraisal, freshness and safeguard meaning are left to the application

- Anton Sokolov reports that Veraison's tested tpm-enacttrust scheme verifies signatures/PCR digests without binding the signed quote nonce to the expected session nonce. With both a claim-exposure patch and an active comparison policy, one byte-identical quote affirms in its original session but is contraindicated in a fresh session. Only one of five source-audited schemes was tested end-to-end, using emulated swtpm; the paper's August 2026 upstream-PR account does not establish deployed completion of the policy half of the repair. [Veraison Nonce Freshness 2026 v1 f1-f3, v1](../sources/AI%20infrastructure%20security/2026-11-05/Veraison%20Nonce%20Freshness%20-%20Tested%20Repair%20and%20Upstream%20Policy%20Limits.md)

- **RATS roles and the model-release use case.** The Verifier "appraises Evidence via appraisal policies"; evidence, appraisal results and the relying party's decision are separate ([RATS f1](../sources/AI%20infrastructure%20security/2026-10-13/RATS%20Architecture%20-%20RFC%209334.md)). Its ML example "releases either the model or a key to decrypt a model" after attestation ([RATS f2](../sources/AI%20infrastructure%20security/2026-10-13/RATS%20Architecture%20-%20RFC%209334.md)). *Established as architecture:* IETF Informational RFC (2023); the use case is illustrative, with no deployment or price.
- **Freshness and policy limits are stated in the standard itself.** A signed nonce shows Claims were "signed after the nonce was generated", but even fresh evidence leaves "always a race condition possible" ([RATS f3, f4](../sources/AI%20infrastructure%20security/2026-10-13/RATS%20Architecture%20-%20RFC%209334.md)). An attacker who changes appraisal policies, endorsements or reference values means the "integrity of the process is compromised" ([RATS f-c1-20261015-oob-1](../sources/AI%20infrastructure%20security/2026-10-13/RATS%20Architecture%20-%20RFC%209334.md)). *Stated design limits, not measured failure rates.* Point-in-time quotes therefore cannot show continuous behaviour.
- **Token formats exist, and NVIDIA uses one.** EAT (RFC 9711, Standards Track, April 2025) is "either a CBOR Web Token (CWT) or a JSON Web Token (JWT)" ([EAT f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/Entity%20Attestation%20Token%20-%20RFC%209711.md)). NVIDIA's attestation service NRAS advertises "Signed EAT Tokens" ([EAT f3](../sources/AI%20infrastructure%20security/2026-10-13/Entity%20Attestation%20Token%20-%20RFC%209711.md)). NVIDIA's own terms define NRAS as checking device proofs against reference values, not as proving model semantics ([NVIDIA terms v1](../sources/AI%20infrastructure%20security/2026-10-13/NVIDIA%20Confidential%20Computing%20-%20Commercial%20license%20terms.md)). RFC 10013 (July 2026) encodes a "component's sampled state", with name and measurement REQUIRED ([Measured Component f1, f2](../sources/AI%20infrastructure%20security/2026-10-13/EAT%20Measured%20Component%20-%20RFC%2010013.md)). *Standards plus one vendor adoption claim, not exercised in the library.*
- **The inference receipt is an individual draft and a demonstration.** AIR draft-02 (Cyntrisec, July 2026; Datatracker notes no IETF endorsement) carries model and request/response hashes as "Attester-signed Evidence, not an appraisal verdict" ([AIR f1](../sources/AI%20infrastructure%20security/2026-10-13/Attested%20Inference%20Receipt%20-%20AIR%20draft%2002.md)). System-prompt commitments are a "future profile"; the EphemeralML implementation is classed "Demonstration", and only its Nitro path has enforced provenance ([AIR f2, f3](../sources/AI%20infrastructure%20security/2026-10-13/Attested%20Inference%20Receipt%20-%20AIR%20draft%2002.md)). The note's reader found no classifier-completion claim, and GPU evidence and multi-stage pipelines fall outside v1 ([AIR summary](../sources/AI%20infrastructure%20security/2026-10-13/Attested%20Inference%20Receipt%20-%20AIR%20draft%2002.md)). *Builder's own draft; no independent deployment.*
- **Model identity in tokens means file bytes, not executed weights.** The EAT profile for AI agents (Huawei individual draft, expired 27 August 2026) hashes serialized artifacts, "not in-memory tensors" ([EAT AI profile f1, f2](../sources/AI%20infrastructure%20security/2026-10-14/Entity%20Attestation%20Token%20(EAT)%20Profile%20for%20Autonomous%20AI%20Agents.md)). AIR draws the same line between serialized artifact identity and executed arithmetic (§11.5, per [AIR summary](../sources/AI%20infrastructure%20security/2026-10-13/Attested%20Inference%20Receipt%20-%20AIR%20draft%2002.md)). *Draft texts; consistent with each other.*
- **Binding attestation to the TLS channel is solved in prototype; it does not cover computation.** "Separate but Together" binds attestation to the handshake and ephemeral secret through a "linking hash", with verifier-nonce freshness ([RA-TLS c2imp20261015-76-f1](../sources/AI%20infrastructure%20security/2026-10-15/Separate%20but%20Together%20Integrating%20Remote%20Attestation%20into%20TLS.md)). It assumes an attacker compromises the TLS key or the attestation root, "but not both" ([RA-TLS c2imp20261015-76-f2](../sources/AI%20infrastructure%20security/2026-10-15/Separate%20but%20Together%20Integrating%20Remote%20Attestation%20into%20TLS.md)). Verifier appraisal is out of scope. *Peer-reviewed (USENIX ATC 2025) OpenSSL prototype; Arm CCA tested only on an emulator; no production adoption.*

- Sasaki and colleagues' PRA-TLS measures the calling application while trusting firmware, bootloader, kernel and an intact runtime daemon. Its Tamarin model omits enclave attestation details and abstracts TLS. The SGX prototype reports median handshakes of 1,301 ms versus 2.758 ms for standard TLS, with dynamic versus static certificate generation, so the difference is not isolated attestation cost. Crash/reboot continuity remains future work. [Sasaki 2026 f1-f3, v1](../sources/AI%20infrastructure%20security/2026-10-20/PRA-TLS%20-%20Client%20Attestation%20Expands%20the%20Trusted%20Base.md)

- SAGE calibrates a 2.5σ timing threshold using 100 runs and assumed normality; injected-NOP experiments exceed it without self-modifying code. This supports a selected GPU-execution test, not general service attestation. [SAGE: Software-based Attestation for GPU Execution c2imp20261015-79-f1](../sources/AI%20infrastructure%20security/2026-10-15/SAGE%20Software-based%20Attestation%20for%20GPU%20Execution.md).

### Claims, collateral and admission enforcement

- HPCCFA specifies stopping the tracee and retaining a shared-memory block until verification, but its evaluated verifier runs offline on exported traces. The paper explicitly leaves integration into the tracer enclave unfinished; the release-control workflow is a proposal. [HPCCFA f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/HPCCFA%20-%20Offline%20Verification%20Does%20Not%20Demonstrate%20Live%20Release%20Control.md)

- The Kubernetes pod-integrity design trusts control-plane nodes and worker TPMs. It verifies only containerization dependencies, with infrastructure references supplied by the provider and application references by tenants; malicious hosted-service behavior is outside its objective. [Pod integrity f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Kubernetes%20Pod%20Attestation%20-%20Partial%20Coverage%20and%20Trusted%20References.md)

- Nikou et al. retain fifty unloaded trials but only summary statistics from seven loaded trials in a V2I pilot. The four-outcome contract is evaluated offline over recorded verdicts; actual hardware refusals came from the original gate, so retrospective classifications are separate from deployed enforcement. [V2I attestation f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Mission-Aware%20Attestation%20-%20Authentic%20Evidence%20Does%20Not%20Bind%20Its%20Consumer.md)

- **Known-input runtime appraisal has explicit integration and trust requirements.** Huang and coauthors' EXIA protects a hash chain of expected external inputs and compares it with a locally derived reference. The implemented verifier requires all enclave inputs to be known; multi-user use assumes input sharing. Its CPU, authentic interrupts and EXIA machinery are trusted, while transient-execution, microarchitectural side-channel, denial-of-service and physical attacks are excluded. The VEIL/Penglai prototypes require recompilation and SDK/secure-monitor changes. Penglai runs under QEMU: the reported 0.47% overhead concerns training 124M-parameter GPT-2 at batch one, averaged over 40 epochs; inference cases use LeNet-5 and AlexNet. This is a conditional input-integrity prototype, without a frontier-serving or complete safeguard-execution validation. [Huang et al. 2026 f1-f4](../sources/AI%20infrastructure%20security/2026-10-28/EXIA%20-%20Trusted%20Transitions%20for%20Enclaves%20via%20External-Input%20Attestation.md)

- NVIDIA's NRAS release history dates the certificate-held-RIM opt-in change to v3.3, December 5, 2024. Version 3.5, January 29, 2025, lets requests proceed regardless of authorization outcome; v3.5.1, February 6, separately reports cache-invalidation fixes. These are documented service changes, with no test here of relying-party rejection, key withholding or termination of existing workloads. [NVIDIA release history f1-f2](../sources/AI%20infrastructure%20security/2026-10-27/Releases%20%E2%80%94%20Cloud%20Services.md)

- Kohli and Sikdar's LiteAtt v1 reports 98.7% mean accuracy across 23 firmware cases, including other legitimate firmware in the unsafe class. Total latency ranges from 0.27-1.29 ms on Portenta C33 and reaches 4.05 ms on Nano 33 BLE; energy is datasheet-modeled. Assurance is statistical, with stack/heap and side-channel/physical coverage excluded. The differently titled v2 was not substantively read. [LiteAtt 2026 v1 f1-f3; Provenance](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/LiteAtt%20-%20Statistical%20Firmware%20Checks%20and%20Measured%20Runtime%20Boundaries.md)

- Google's TDX token claims include initial-domain and runtime measurements, with rtmr3 covering customer runtime extensions/applications; the schema does not promise that every application records a complete history. [Google Cloud f2](../sources/AI%20infrastructure%20security/2026-10-15/Google%20confidential%20VM%20attestation%20-%20Report%20contents%20and%20identity%20limits.md)

- Intel says a TCB update does not invalidate previous attestations; mitigation and renewed attestation acceptance therefore require separately specified freshness and recovery policies. [Intel 2026 c2i1209-28-f3](../sources/AI%20infrastructure%20security/2026-10-15/Intel%20TCB%20Recovery%20-%20Mitigation%20Evidence%20and%20Acceptance%20Policy.md)

- NVIDIA's GPU Claims schema separates an overall success boolean from detached signature, nonce, certificate/revocation and driver/vBIOS measurement checks; acceptance depends on what the verifier appraises. [NVIDIA f1](../sources/AI%20infrastructure%20security/2026-10-15/NVIDIA%20GPU%20Attestation%20Claims%20-%20Scope%20and%20Versioning.md)

- Google's disaggregated-machine design releases jobs/user data and short-lived credentials only after measurements match machine policy, documenting admission rather than request-level safeguard completion. [Google Cloud c2i1209-42-f1](../sources/AI%20infrastructure%20security/2026-10-15/Remote%20Attestation%20of%20Disaggregated%20Machines%20-%20Admission%20and%20Recovery%20Gates.md)

- **Dang et al.** The evaluated ingestion uses a software responder; hardware-native SPDM and attested I/O belong to the proposed architecture. "software shim" (§3.2, HTML line 132). original implementation description, as of v1; read edition as of 2026-06-08. [EnclaveScale: Hardware-Assisted Edge-DP for Secure Data Centre Power Telemetry f1](../sources/AI%20infrastructure%20security/2026-10-16/EnclaveScale%20-%20Hardware-Assisted%20Edge-DP%20for%20Secure%20Data%20Centre%20Power%20Telemetry.md)

- **Caulfield et al.** Reporting and remediation depend on eventual communication; strict mode stops compromised execution when messages are discarded indefinitely. "eventual communication" (§4.1, printed p.5832 (PDF p.7), lines 440–443). original architectural assumption, as of 2023; read edition as of 2023. [ACFA: Secure Runtime Auditing & Guaranteed Device Healing via Active Control Flow Attestation f1](../sources/AI%20infrastructure%20security/2026-10-16/ACFA%20-%20Secure%20Runtime%20Auditing%20and%20Guaranteed%20Device%20Healing.md)

- Intel’s inspected schedule starts early TCB-R22 collateral on August 11, 2026 and standard TCB-R20 on August 12; standard TCB-R21 is scheduled for February 10, 2027. Standard/unspecified requests normally lag early publication by approximately twelve months. These documentation dates do not demonstrate API execution or relying-party rejection of obsolete states. [Intel TCB recovery f1-f4, v1](../sources/AI%20infrastructure%20security/2026-11-05/Trusted%20Computing%20Base%20Recovery%20Attestation.md)

### Attestation service metadata and retention

- NVIDIA's RIM privacy notice lists IP addresses, device identity and certificates as collected data; this identifies a vendor observation channel without showing that every confidential workload contacts it. [NVIDIA f1](../sources/AI%20infrastructure%20security/2026-10-15/NVIDIA%20RIM%20Service%20-%20GPU%20identity%20collection%20and%20retention.md)

## Views

- Huang and coauthors argue that input-chain mismatches expose malicious input corruption under their assumptions. Their proof excludes reliability failures and assumes benign inputs respect its invariants; its trusted-transition claim therefore retains those qualifications. [EXIA 2026 v1](../sources/AI%20infrastructure%20security/2026-10-28/EXIA%20-%20Trusted%20Transitions%20for%20Enclaves%20via%20External-Input%20Attestation.md)

## Contradictions

Differences in access, hardware, edition and tested endpoint prevent pooling these records into one security or failure rate.

## Key numbers

Numbers appear with their source, population and endpoint in Facts.

## Open questions

No directly matching existing Q-note was found in the shared knowledge filename search.

## Gaps

These interfaces do not provide a common measurement of complete per-response safeguard execution or independently observed fleet-wide enforcement. Appraisal-policy ownership, freshness races, compromised roots and retention remain source-specific.

## Sources

- [ACFA: Secure Runtime Auditing & Guaranteed Device Healing via Active Control Flow Attestation](../sources/AI%20infrastructure%20security/2026-10-16/ACFA%20-%20Secure%20Runtime%20Auditing%20and%20Guaranteed%20Device%20Healing.md) · tier 1 · paper · 2023
- [Attested Inference Receipt (AIR): A COSE/CWT Profile for Confidential AI Inference](../sources/AI%20infrastructure%20security/2026-10-13/Attested%20Inference%20Receipt%20-%20AIR%20draft%2002.md) · tier 2 · standard · 2026
- [Remote attestation of disaggregated machines](../sources/AI%20infrastructure%20security/2026-10-15/Remote%20Attestation%20of%20Disaggregated%20Machines%20-%20Admission%20and%20Recovery%20Gates.md) · tier 2 · report · undated
- [SAGE: Software-based Attestation for GPU Execution](../sources/AI%20infrastructure%20security/2026-10-15/SAGE%20Software-based%20Attestation%20for%20GPU%20Execution.md) · tier 2 · paper · 2022
- [Separate but Together: Integrating Remote Attestation into TLS](../sources/AI%20infrastructure%20security/2026-10-15/Separate%20but%20Together%20Integrating%20Remote%20Attestation%20into%20TLS.md) · tier 2 · paper · 2025
- [Trusted Computing Base Recovery of Intel Trusted Execution Environments](../sources/AI%20infrastructure%20security/2026-10-15/Intel%20TCB%20Recovery%20-%20Mitigation%20Evidence%20and%20Acceptance%20Policy.md) · tier 2 · report · 2026
- [EnclaveScale: Hardware-Assisted Edge-DP for Secure Data Centre Power Telemetry](../sources/AI%20infrastructure%20security/2026-10-16/EnclaveScale%20-%20Hardware-Assisted%20Edge-DP%20for%20Secure%20Data%20Centre%20Power%20Telemetry.md) · tier 3 · paper · 2026
- [Entity Attestation Token (EAT) Measured Component](../sources/AI%20infrastructure%20security/2026-10-13/EAT%20Measured%20Component%20-%20RFC%2010013.md) · tier 3 · standard · 2026
- [Entity Attestation Token (EAT) Profile for Autonomous AI Agents](../sources/AI%20infrastructure%20security/2026-10-14/Entity%20Attestation%20Token%20(EAT)%20Profile%20for%20Autonomous%20AI%20Agents.md) · tier 3 · standard · 2026
- [Google Cloud Attestation token claims](../sources/AI%20infrastructure%20security/2026-10-15/Google%20confidential%20VM%20attestation%20-%20Report%20contents%20and%20identity%20limits.md) · tier 3 · webpage · undated
- [GPU Claims — Advanced Documentation](../sources/AI%20infrastructure%20security/2026-10-15/NVIDIA%20GPU%20Attestation%20Claims%20-%20Scope%20and%20Versioning.md) · tier 3 · webpage · undated
- [Introduction — RIM Service](../sources/AI%20infrastructure%20security/2026-10-15/NVIDIA%20RIM%20Service%20-%20GPU%20identity%20collection%20and%20retention.md) · tier 3 · webpage · undated
- [Product-Specific Terms for NVIDIA Confidential Computing](../sources/AI%20infrastructure%20security/2026-10-13/NVIDIA%20Confidential%20Computing%20-%20Commercial%20license%20terms.md) · tier 3 · webpage · 2026
- [Remote ATtestation procedureS (RATS) Architecture](../sources/AI%20infrastructure%20security/2026-10-13/RATS%20Architecture%20-%20RFC%209334.md) · tier 3 · standard · 2023
- [The Entity Attestation Token (EAT)](../sources/AI%20infrastructure%20security/2026-10-13/Entity%20Attestation%20Token%20-%20RFC%209711.md) · tier 3 · standard · 2025
- [PRA-TLS: Attestation of a Client Application for TEE](../sources/AI%20infrastructure%20security/2026-10-20/PRA-TLS%20-%20Client%20Attestation%20Expands%20the%20Trusted%20Base.md) · tier 2 · paper · 2026
- [LiteAtt: Secure and Seamless IoT Services Using TinyML-based Self-Attestation as a Primitive](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-20/LiteAtt%20-%20Statistical%20Firmware%20Checks%20and%20Measured%20Runtime%20Boundaries.md) · tier 2 · paper · 2026
- [Releases — Cloud Services](../sources/AI%20infrastructure%20security/2026-10-27/Releases%20%E2%80%94%20Cloud%20Services.md) · tier 2 · webpage
- [EXIA: Trusted Transitions for Enclaves via External-Input Attestation](../sources/AI%20infrastructure%20security/2026-10-28/EXIA%20-%20Trusted%20Transitions%20for%20Enclaves%20via%20External-Input%20Attestation.md) · tier 2 · paper · 2026
- [HPCCFA: Leveraging Hardware Performance Counters for Control Flow Attestation](../sources/AI%20infrastructure%20security/2026-11-04/HPCCFA%20-%20Offline%20Verification%20Does%20Not%20Demonstrate%20Live%20Release%20Control.md) · tier 2 · paper · 2026
- [Extending Kubernetes for Pods Integrity Verification](../sources/AI%20infrastructure%20security/2026-11-04/Kubernetes%20Pod%20Attestation%20-%20Partial%20Coverage%20and%20Trusted%20References.md) · tier 2 · paper · 2025
- [Mission-Aware Attestation Envelopes for Time-Critical Autonomous Action: A Hardware-in-the-Loop V2I Study](../sources/AI%20security%20and%20control/2026-11-04/Mission-Aware%20Attestation%20-%20Authentic%20Evidence%20Does%20Not%20Bind%20Its%20Consumer.md) · tier 2 · paper · 2026
- [Trusted Computing Base Recovery Attestation](../sources/AI%20infrastructure%20security/2026-11-05/Trusted%20Computing%20Base%20Recovery%20Attestation.md) · tier 2 · webpage
- [A Challenge-Nonce Freshness Gap in Project Veraison's TPM Reference Schemes, Found by Appraising Application-Layer Action Evidence End-to-End](../sources/AI%20infrastructure%20security/2026-11-05/Veraison%20Nonce%20Freshness%20-%20Tested%20Repair%20and%20Upstream%20Policy%20Limits.md) · tier 2 · paper · 2026
