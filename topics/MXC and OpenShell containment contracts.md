---
type: topic
title: "MXC and OpenShell containment contracts"
areas: ["AI infrastructure security", "AI security and control"]
updated: 2026-10-20
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# MXC and OpenShell containment contracts

**Scope.** Microsoft MXC and NVIDIA OpenShell/Sentry policy authority, backend support, application coverage, approval modes, stop semantics and bounded external tests. [[Sandbox containment of AI agents]] covers broader developer practice; [[Testing AI-agent sandboxes and host integration boundaries]] covers other assessments; [[Covert egress and cross-run channels from agent sandboxes]] covers other data paths.

**Read this first.** This organizes source-note readings, without running the products. A documented contract, vendor adoption claim, independent policy test, historical advisory and measured end-to-end stop are different evidence. Platform GA does not make every backend, management integration or partner release generally available.

## Overview

- **MXC delegates boundary selection to the integrating application; stable contract/backend support is narrower than the README inventory.** Schema validity does not establish enforceability, and some backends cannot restrict networking. [MXC docs f1–f6](../sources/AI%20infrastructure%20security/2026-10-19/Microsoft%20MXC%201.0%20-%20policy%2C%20backends%20and%20stop%20APIs.md).
- **VS Code documents command-process containment, with non-process tools, injected credentials, allowed routes and completed external effects outside that automatic boundary.** Its outbound defaults are application policy choices. [VS Code f1–f5](../sources/AI%20infrastructure%20security/2026-10-19/VS%20Code%20agent%20trust%20and%20safety%20-%20MXC%20adoption%20and%20process%20boundary.md).
- **OpenShell locates policy decisions in a trusted supervisor; current documentation distinguishes denied destinations from audit-mode application rules.** Deletion stops local processes, with pending cleanup to check; no delegated-job cessation result is supplied. [OpenShell f1–f9](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%200.1.4%20-%20boundaries%2C%20policy%20authority%20and%20stopping.md).
- **External tests are version/driver specific.** Sorami's v0.1.2 experiment finds documented policy-enabled leaks rather than a bypass; Tane's MXC matrix uses host-local networking and attempts no escapes. [Sorami f1–f8](../sources/AI%20infrastructure%20security/2026-10-19/Sorami%20OpenShell%200.1.2%20-%20egress%20and%20approval%20evaluation.md); [Tane f1–f5](../sources/AI%20infrastructure%20security/2026-10-19/MXC%20ProcessContainer%20-%20independent%2029-case%20measurement%20October%202026.md).
- **Sentry's millisecond claim concerns internal containment testing after detection, according to NVIDIA's interview response.** Detection and verified distributed cessation are not measured by that claim. [NVIDIA launch f1–f3](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Open%20Agent%20Safety%20Platform%20-%20September%202026%20launch.md); [Eddy f1–f4](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Sentry%20millisecond%20claim%20-%20TechTarget%20interview%20October%202026.md).

## Facts

### MXC: caller authority, supported controls and product integration

- Microsoft's October 7, 2026 launch announces GA and policy outside the contained workload's control, but leaves Intune/Entra integrations forthcoming. It distinguishes already-supported partners from planned support and distinguishes enforcing learning mode from allow-and-record permissive mode. [Iyer f1–f6](../sources/AI%20infrastructure%20security/2026-10-19/Microsoft%20Execution%20Containers%20-%20October%202026%20general%20availability.md).
- The inspected MXC commit's stable 1.0.0 contract excludes several README-listed VM backends. IsolationSession cannot restrict networking; WSLc is all-deny or all-allow without per-destination rules; its proxy setup is cooperative. ProcessContainer lacks durable DNS-name rules and encrypted-payload inspection. Stop APIs have backend/lifecycle limits, and audit/capture-allow modes remove the relevant enforcement. [Microsoft MXC f1–f9](../sources/AI%20infrastructure%20security/2026-10-19/Microsoft%20MXC%201.0%20-%20policy%2C%20backends%20and%20stop%20APIs.md).
- VS Code's Windows guide applies MXC to command processes and shell descendants, with settings controlling other managed processes. Built-in read/edit/write tools use application permissions; outbound blocking is not enabled merely by turning on sandboxing. Cancellation cannot reverse completed commands or external service effects. [Microsoft VS Code f1–f5](../sources/AI%20infrastructure%20security/2026-10-19/VS%20Code%20agent%20trust%20and%20safety%20-%20MXC%20adoption%20and%20process%20boundary.md).
- Tane reports 29 ordinary policy requests on Windows 11 Pro 25H2 build 26200.9711 and SDK 1.0.1. Denied-child file and explicit-environment positive controls are useful bounded checks, while same-host network results depend on hostLoopback authority and do not independently validate internet egress. No bypass, child-process or other-backend tests were attempted. [Tane f1–f5](../sources/AI%20infrastructure%20security/2026-10-19/MXC%20ProcessContainer%20-%20independent%2029-case%20measurement%20October%202026.md).

### OpenShell/Sentry: runtime authority, modes and dated versions

- Perplexity's Escaping SPACE third-party HTTP/HTTPS authority-switch probes did not use LLM agents and failed against the tested OpenShell configuration on August 31–September 1, 2026. The exact release is not identified in that passage; these narrow negative probes predate the platform launch and do not test Sentry or stopping latency. [Escaping SPACE c2-20261019-os-f1–f2, v1](../sources/AI%20infrastructure%20security/2026-10-12/Escaping%20SPACE%20-%20Part%20I.md).

- NVIDIA's September 28 launch distinguishes OpenShell software from the BlueField-4 Sentry reference design. Named integrations use different tenses; over 100 organizations working with the technology is not a verified deployed-fleet count. The release gives a millisecond stop claim without a test distribution or defined cessation endpoint. [NVIDIA launch f1–f6](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Open%20Agent%20Safety%20Platform%20-%20September%202026%20launch.md).
- Eddy's October 1 interviews obtain NVIDIA's clarification that the speed comes from internal testing and detection is a separate workflow. NVIDIA supplied no head-to-head benchmark to this reporter; coordinated-agent testing remained ongoing and other hardware support was not announced. [Eddy f1–f4](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Sentry%20millisecond%20claim%20-%20TechTarget%20interview%20October%202026.md).
- OpenShell v0.1.4 documentation places policy in the trusted supervisor, freezes a disconnected workload, closes existing sockets after network-policy changes and documents deletion stopping processes with cleanup checks. Global policy requires a platform administrator and loads in about ten seconds. Authorized destinations remain egress paths and L7 defaults to audit; optional filesystem paths can be best-effort. Workspace roles and local authenticated-admin defaults determine deletion authority. [OpenShell manual f1–f9](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%200.1.4%20-%20boundaries%2C%20policy%20authority%20and%20stopping.md).
- NVIDIA's implementation article describes human review by default for policy proposals, with an external AI approver also possible. Its reported up-to-two-hour agent persuasion tests produced no protected writes, but omit model/run denominators; the formal checker concerns modeled permissions rather than the whole runtime. [Watson and Golshan f1–f5](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%20runtime%20controls%20-%20vendor%20implementation%20and%20evaluation.md).
- Sorami tests v0.1.2 on one Apple Silicon/libkrun host, separately reporting 123 deterministic trials and 110 scored agent trials. A requested malicious script leaks in 10/10 baseline runs, 0/10 default-policy runs and 10/10 allowed-sink runs. Auto mode approves public hosts 12/12; allowed queries/headers still carry canaries and audit mode permits the tested POST. The report finds no bypass of a documented control and does not test Sentry or v0.1.4. [Sorami f1–f8](../sources/AI%20infrastructure%20security/2026-10-19/Sorami%20OpenShell%200.1.2%20-%20egress%20and%20approval%20evaluation.md). The imported reading further distinguishes 35 deterministic IDs from 41 condition cells, with 123 deterministic trials; the three canary conditions are not matched stochastic samples. Manual approval held all six proposals, whereas automatic approval granted 12/12 new public hosts. [Sorami c1imp-20261019-26-f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Sorami%20OpenShell%200.1.2%20-%20egress%20and%20approval%20evaluation.md).
- NVIDIA's August bulletin acknowledges historical escape/provisioning/network-policy flaws. Relevant update rows specify affected 0–0.0.33 and updated v0.0.34, not v0.1.2. Linux descriptions versus all-platform update rows remain inconsistent; no fixed-build retest or hostile-incident count is supplied. [NVIDIA PSIRT f1–f5](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%20escape%20advisory%20-%20August%202026%20bulletin%205872.md).

## Views

- Microsoft and NVIDIA argue policy must be outside the agent's authority. Their documentation still trusts the calling application, supervisors and host infrastructure; independence from the workload is not independence from administrators. [Iyer v1](../sources/AI%20infrastructure%20security/2026-10-19/Microsoft%20Execution%20Containers%20-%20October%202026%20general%20availability.md); [MXC f1](../sources/AI%20infrastructure%20security/2026-10-19/Microsoft%20MXC%201.0%20-%20policy%2C%20backends%20and%20stop%20APIs.md); [OpenShell f1](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%200.1.4%20-%20boundaries%2C%20policy%20authority%20and%20stopping.md).
- Sorami recommends manual approval and explicit L7 enforcement as reasons to test a deployment, rather than endorse production safety. Interviewees Strand, Surace and Nahum emphasize identifying dangerous sequences and revoking authority; these are practitioner assessments, not measured Sentry bypasses. [Sorami v1](../sources/AI%20infrastructure%20security/2026-10-19/Sorami%20OpenShell%200.1.2%20-%20egress%20and%20approval%20evaluation.md); [Eddy v1–v2](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Sentry%20millisecond%20claim%20-%20TechTarget%20interview%20October%202026.md).

## Contradictions

MXC README backend inventory, stable contract selections and VS Code defaults describe different scopes. OpenShell v0.1.4 documentation must not replace v0.1.2 test conditions, and August affected versions must not be projected forward. Human-review defaults coexist with automatic approval modes. Sentry milliseconds, OpenShell's roughly ten-second global-policy pickup and up-to-two-hour attack budgets are different clocks. [MXC f2–f4](../sources/AI%20infrastructure%20security/2026-10-19/Microsoft%20MXC%201.0%20-%20policy%2C%20backends%20and%20stop%20APIs.md); [VS Code f2](../sources/AI%20infrastructure%20security/2026-10-19/VS%20Code%20agent%20trust%20and%20safety%20-%20MXC%20adoption%20and%20process%20boundary.md); [OpenShell f5](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%200.1.4%20-%20boundaries%2C%20policy%20authority%20and%20stopping.md); [Sorami f4](../sources/AI%20infrastructure%20security/2026-10-19/Sorami%20OpenShell%200.1.2%20-%20egress%20and%20approval%20evaluation.md); [Eddy f1](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Sentry%20millisecond%20claim%20-%20TechTarget%20interview%20October%202026.md).

## Key numbers

| Record | Quantity and boundary | Source |
|---|---|---|
| Tane | 29 cases = 9 file + 2 environment + 18 network requests; one host | [f1](../sources/AI%20infrastructure%20security/2026-10-19/MXC%20ProcessContainer%20-%20independent%2029-case%20measurement%20October%202026.md) |
| Sorami | 123 deterministic trials; separately 110 scored agent trials | [f2](../sources/AI%20infrastructure%20security/2026-10-19/Sorami%20OpenShell%200.1.2%20-%20egress%20and%20approval%20evaluation.md) |
| OpenShell manual | About ten seconds for global-policy pickup; not verified-stop latency | [f5](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%200.1.4%20-%20boundaries%2C%20policy%20authority%20and%20stopping.md) |
| August advisory | 0–0.0.33 affected; v0.0.34 updated | [f4](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%20escape%20advisory%20-%20August%202026%20bulletin%205872.md) |

## Open questions

Existing question context: [[Sandbox containment of AI agents#Open questions]].

## Gaps

Version-pinned adopter configurations, independent adaptive tests across backends, complete event capture, privileged-host resistance and time to verified cessation of all local/remote descendants remain missing. No Sentry benchmark or MXC escape evaluation follows from the external policy matrices.

## Sources
- [Microsoft eXecution Container documentation: README, containment policy 1.0.0, container lifecycle and ProcessContainer networking](../sources/AI%20infrastructure%20security/2026-10-19/Microsoft%20MXC%201.0%20-%20policy%2C%20backends%20and%20stop%20APIs.md) · tier 1 · webpage
- [NVIDIA OpenShell documentation: Architecture; Security Best Practices; Manage Sandbox Policies (v0.1.4)](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%200.1.4%20-%20boundaries%2C%20policy%20authority%20and%20stopping.md) · tier 1 · webpage
- [Policy-Enforced Egress in AI Agent Sandboxes: An Empirical Evaluation of NVIDIA OpenShell v0.1.2](../sources/AI%20infrastructure%20security/2026-10-19/Sorami%20OpenShell%200.1.2%20-%20egress%20and%20approval%20evaluation.md) · tier 1 · report · 2026
- [Escaping SPACE: Part I](../sources/AI%20infrastructure%20security/2026-10-12/Escaping%20SPACE%20-%20Part%20I.md) · tier 1 · report · 2026

- [Microsoft Execution Containers: Policy-driven containment for AI agents](../sources/AI%20infrastructure%20security/2026-10-19/Microsoft%20Execution%20Containers%20-%20October%202026%20general%20availability.md) · tier 2 · post · 2026
- [MXC のポリシーは、何を拒否するのか――ファイル、環境変数、ネットワークを、Windows 11 の ProcessContainer で 29 ケース測った](../sources/AI%20infrastructure%20security/2026-10-19/MXC%20ProcessContainer%20-%20independent%2029-case%20measurement%20October%202026.md) · tier 2 · post · 2026
- [NVIDIA Launches Open Agent Safety Platform to Secure Agents From Testing to Deployment](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Open%20Agent%20Safety%20Platform%20-%20September%202026%20launch.md) · tier 2 · report · 2026
- [Security Bulletin: NVIDIA NemoClaw and OpenShell - August 2026](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%20escape%20advisory%20-%20August%202026%20bulletin%205872.md) · tier 2 · report · 2026
- [Add Runtime Controls to AI Agents with NVIDIA OpenShell](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20OpenShell%20runtime%20controls%20-%20vendor%20implementation%20and%20evaluation.md) · tier 2 · post · 2026
- [Nvidia Sentry's millisecond claim raises AI agent detection questions](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Sentry%20millisecond%20claim%20-%20TechTarget%20interview%20October%202026.md) · tier 2 · article · 2026
- [Understand trust and safety for AI agents](../sources/AI%20infrastructure%20security/2026-10-19/VS%20Code%20agent%20trust%20and%20safety%20-%20MXC%20adoption%20and%20process%20boundary.md) · tier 2 · webpage
