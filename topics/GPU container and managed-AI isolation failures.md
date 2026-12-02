---
type: topic
title: "GPU container and managed-AI isolation failures"
areas: ["AI infrastructure security"]
updated: 2026-11-05
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# GPU container and managed-AI isolation failures

**Scope.** NVIDIA container escapes and managed-AI execution, upload, credential, proxy and shared-state failures, with tested accounts and acquired assets preserved. [[Testing AI-agent sandboxes and host integration boundaries]] covers agent-specific evaluation; [[Attacks on AI infrastructure and model weights]] covers wider attacks; [[Hardware control authority and firmware recovery]] covers BMC/firmware access.

**Read this first.** This topic organizes the linked library source notes and their recorded reading limits; primary publications were not independently rechecked in this organizer run.

## Overview

- **Tenant isolation and communication containment require separate evidence.** KiloClaw documents unrestricted egress despite reported isolation tests; TunneLs demonstrates a historical MIG covert channel with a sender already implanted in the victim program. [KiloClaw f1, f3](../sources/AI%20infrastructure%20security/2026-10-19/KiloClaw%20Security%20-%20Tenant%20Isolation%20Is%20Not%20Egress%20Containment.md), [TunneLs f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/TunneLs%20for%20Bootlegging%20-%20Covert%20Communication%20Across%20MIG%20Instances.md)

- **Escape reach depends on the surrounding deployment.** Wiz's toolkit cases reach host files or privileged hooks; SemiAnalysis reports host-VM root while expressly stopping short of VM escape ([Wiz f3-f7](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20escape%20and%20patch%20bypass%20-%20Wiz%20CVE-2024-0132.md), [NVIDIAScape f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIAScape%20-%20Wiz%20CVE-2025-23266.md), [SemiAnalysis f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Most%20Neoclouds%20Suck%20At%20Security%20-%20SemiAnalysis%202026.md)).

- **Vendor fixes have configuration and version boundaries.** The 2024 TOCTOU, February 2025 bypass and July 2025 hook issues have different CDI/runtime exceptions, component updates and compatibility options ([NVIDIA 2024 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20September%202024.md), [NVIDIA February f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20February%202025%20patch%20bypass.md), [NVIDIA July f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20July%202025.md)).

- **Managed-service failures can expose data without a GPU escape.** Flowise's variable context crosses tenant scopes, Workbench exposes user tokens with victim interaction, and Vertex proxies actually misrouted some streaming responses ([Flowise f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Flowise%20Cloud%20cross-tenant%20variable%20disclosure%20-%20CVE-2025-59434.md), [Tenable f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Vertex%20AI%20Workbench%20cross-tenant%20credential%20theft%20-%20Tenable%202026.md), [Google f1-f8](../sources/AI%20infrastructure%20security/2026-10-19/Vertex%20AI%20streaming%20responses%20misrouted%20between%20recipients%20-%20Google%202025.md)).

- **A demonstrated asset must be distinguished from possible blast radius.** The Vertex upload study obtains trained model artifacts in its testing environment; SAP and provider diagrams do not establish unrelated customers' weights were stolen ([Unit 42 f1-f7](../sources/AI%20infrastructure%20security/2026-10-19/Pickle%20in%20the%20Middle%20-%20Vertex%20AI%20model%20upload%20hijack%202026.md), [SAPwned f1-f9](../sources/AI%20infrastructure%20security/2026-10-19/SAPwned%20-%20SAP%20AI%20Core%20tenant%20isolation%20research%202024.md), [Wiz f1-f7](../sources/AI%20infrastructure%20security/2026-10-19/Breaking%20Out%20of%20the%20AI%20Cage%20-%20Replicate%20and%20DigitalOcean%20Paperspace%202025.md)).

- **Separate identities can close a tested sibling-credential path.** Neogen Media reports rejected cross-agent file reads after splitting a shared UID/container; its earlier false pass and path regressions show why that targeted retest is narrower than universal isolation. [One Container Per Agent 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/One%20Container%20Per%20Agent%20-%20Isolation%20Retest%20and%20Regression%20Limits.md)

## Facts

### NVIDIA toolkit vulnerabilities and fixes

- NVIDIA's September 25, 2024 bulletin maps Toolkit through 1.16.1 to 1.16.2 and GPU Operator through 24.6.1 to 24.6.2 for the listed issues. Its CVE-2024-0132 CDI exemption is specific to that vulnerability; release metadata predates Wiz's shipping date by one day ([NVIDIA 2024 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20September%202024.md)).
- Wiz describes the 2024 mount TOCTOU leading initially to host read access, with reachable runtime sockets enabling root escalation in its demonstration. Its February 2025 deep dive reports a bypass of the first patch and limits some gVisor escalation paths ([Wiz 2025 f1-f7](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20escape%20and%20patch%20bypass%20-%20Wiz%20CVE-2024-0132.md)).
- NVIDIA's February 2025 CVE-2025-23359 bulletin lists Toolkit 1.17.4 and Operator 24.9.2; the changed default disables container CUDA compatibility-library mounting, and opting back in removes protection. The 1.17.4 release timestamp is January 23, separate from disclosure or deployment ([NVIDIA February 2025 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20February%202025%20patch%20bypass.md)).
- NVIDIA's July/August 2025 combined bulletin lists Toolkit 1.17.8 and Operator 25.3.2 plus applicable plugin/MIG updates. CVE-2025-23266 excludes crun, and the current CDI/component exceptions cannot be replaced with the older 2024 exemption ([NVIDIA July 2025 f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20July%202025.md)).
- NVIDIAScape runs image-controlled code in a privileged host initialization hook; its concrete payload writes id output on the host. Report/bulletin dates differ from earlier patch-release availability, and the payload does not demonstrate co-tenant weight export ([Wiz July 2025 f1-f5](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIAScape%20-%20Wiz%20CVE-2025-23266.md)).

### Provider testing and acquired assets

- Kilo.ai reports eight live tenant-isolation tests across two per-user Fly applications and 17 merged assessment pull requests, but its February 2026 KiloClaw document also states that outbound access is unrestricted and places monitoring/interactive approval on the roadmap. Tenant separation and outbound containment therefore have different documented status; underlying assessor records and current deployment were not independently checked. [KiloClaw 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/KiloClaw%20Security%20-%20Tenant%20Isolation%20Is%20Not%20Egress%20Containment.md)

- Zhang and colleagues' 2023 TunneLs cloud experiment co-locates three tenants on one A100 and assumes the victim's program already contains the sender. Its no-added-delay channel measures 31.36 kbps with 0.23% average error at idle and 25.42 kbps with 0.47% error while the victim trains ResNet-50. This challenges the tested MIG isolation assumption without demonstrating arbitrary leakage from an unmodified victim or current fleet exposure. [TunneLs 2023 f1-f2](../sources/AI%20infrastructure%20security/2026-10-19/TunneLs%20for%20Bootlegging%20-%20Covert%20Communication%20Across%20MIG%20Instances.md)

- Wiz's AI Cage talk names Replicate and DigitalOcean Paperspace. It shows Replicate host/process access and a Paperspace registry secret linked to the research container; diagrams of models/source/customer secrets include potential consequences and do not prove every labeled artifact was exported ([Ben-Sasson and Riancho 2025 f1-f7](../sources/AI%20infrastructure%20security/2026-10-19/Breaking%20Out%20of%20the%20AI%20Cage%20-%20Replicate%20and%20DigitalOcean%20Paperspace%202025.md)).
- SemiAnalysis reports April-July 2026 extensive tests at twenty-five providers/thirty-two clusters and cross-tenant RCE between its own tenants. Its NVIDIAScape result reaches a host VM without a further VM escape; remediation combines written confirmations and selected retests ([SemiAnalysis 2026 f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Most%20Neoclouds%20Suck%20At%20Security%20-%20SemiAnalysis%202026.md)).
- Hugging Face's April 4, 2024 response acknowledges sandbox shortcomings and claims the reported exploit issues resolved by publication, with substantial segmentation changes. It publishes no exact deployment clock or independent regression results ([Hugging Face 2024 f1-f3](../sources/AI%20infrastructure%20security/2026-10-19/Hugging%20Face%20response%20to%20Wiz%20isolation%20research%20-%20April%202024.md)).

### Control-plane, upload and shared-context failures

- Rehdhil Siyad / Neogen Media reports three agent profiles sharing a container and UID 10000; an operations shell could use a sibling founder credential to obtain founder-level data. After separate containers and host identities, sibling environment-file reads failed in every direction. This is a single operator's deliberate test and reported retest, without public raw logs. An earlier false pass skipped initialization, and splitting roughly 235 skill files exposed relative-path regressions; file-read rejection does not establish universal container isolation. [One Container Per Agent 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/One%20Container%20Per%20Agent%20-%20Isolation%20Retest%20and%20Regression%20Limits.md)

- SAPwned starts from authorized customer training code, then bypasses network filtering and reaches shares/Tiller. Explicit cloud-secret retrieval uses the researchers' account; the article says no customer data was compromised and reports final fixes May 15, 2024 after a bypass ([Wiz 2024 f1-f9](../sources/AI%20infrastructure%20security/2026-10-19/SAPwned%20-%20SAP%20AI%20Core%20tenant%20isolation%20research%202024.md)).
- The Vertex Model.upload study combines predictable staging buckets and absent ownership checks, retrieves a managed-service token and reads a complete trained TensorFlow artifact in its testing environment. Reported March 31/April 15, 2026 fixes differ from every customer SDK being upgraded ([Hadad 2026 f1-f7](../sources/AI%20infrastructure%20security/2026-10-19/Pickle%20in%20the%20Middle%20-%20Vertex%20AI%20model%20upload%20hijack%202026.md)).
- Flowise's official advisory says a free-tier JavaScript context exposed variables across workspaces, with 514 variable names and a selected value-retrieval PoC. Names are not customers or valid credential counts; affected/patched metadata give July/August 2025 month bounds ([Flowise 2025 f1-f4](../sources/AI%20infrastructure%20security/2026-10-19/Flowise%20Cloud%20cross-tenant%20variable%20disclosure%20-%20CVE-2025-59434.md)).
- Unit 42 demonstrates duplicate special Azure OpenAI endpoint assignment through an API and non-Azure DNS resolution. It dates observed correction October 30, 2024 and case closure November 22; HTTP interception and credential loss remain possible impacts rather than captured customer data ([Orlovsky 2025 f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Azure%20OpenAI%20DNS%20resolution%20issue%20-%20Unit%2042%202025.md)).
- Tenable's Workbench attack needs an attacker project, victim assignment and the victim opening JupyterLab, then exfiltrates the victim token. Google's February 17, 2026 confirmation to the researcher is not necessarily the initial rollout date ([Tenable 2026 f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Vertex%20AI%20Workbench%20cross-tenant%20credential%20theft%20-%20Tenable%202026.md)).
- Google's Workbench CNA record confirms other-user token exposure, lists July 21, 2025-January 30, 2026 affected boundaries and says instances after January 30 were patched. This is provider scope/patch evidence rather than an observed attacker dwell period ([Google 2026 f1-f6](../sources/AI%20infrastructure%20security/2026-10-19/Sensitive%20Data%20Exposure%20in%20Google%20Cloud%20Vertex%20AI%20Workbench%20-%20Google%202026.md)).
- Google reports actual Vertex streaming-response misrouting discovered September 23, 2025 from proxy Expect-header desynchronization. Separate Claude/open-MaaS/Mistral-AI21/public-self-deployed fixes finish September 26-28; Gemini and dedicated/private endpoints are excluded, and affected response/customer counts are absent ([Google 2025 f1-f8](../sources/AI%20infrastructure%20security/2026-10-19/Vertex%20AI%20streaming%20responses%20misrouted%20between%20recipients%20-%20Google%202025.md)).

## Views

## Contradictions

NVIDIA dates the initial 2024 bulletin/release to September 25, while Wiz dates shipping September 26. Google's January 30 Workbench patch boundary, February release note and February 17 researcher confirmation are different endpoints; they do not require a single common date ([NVIDIA](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20September%202024.md), [Wiz](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20escape%20and%20patch%20bypass%20-%20Wiz%20CVE-2024-0132.md), [Google](../sources/AI%20infrastructure%20security/2026-10-19/Sensitive%20Data%20Exposure%20in%20Google%20Cloud%20Vertex%20AI%20Workbench%20-%20Google%202026.md), [Tenable](../sources/AI%20infrastructure%20security/2026-10-19/Vertex%20AI%20Workbench%20cross-tenant%20credential%20theft%20-%20Tenable%202026.md)).

## Key numbers

Numbers retain their source, period, unit and denominator in Facts.

## Open questions

## Gaps

No comparable fleet failure rate, complete provider patch uptake or named unrelated-customer frontier-checkpoint theft is established. Own-account tests, potential-impact diagrams, vendor negative-evidence statements and actual cross-recipient delivery retain separate evidential status.

## Sources

- [How Wiz found a Critical NVIDIA AI vulnerability: Deep Dive into a container escape (CVE-2024-0132)](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20escape%20and%20patch%20bypass%20-%20Wiz%20CVE-2024-0132.md) · tier 1 · post · 2025
- [NVIDIAScape - Critical NVIDIA AI Vulnerability: A Three-Line Container Escape in NVIDIA Container Toolkit (CVE-2025-23266)](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIAScape%20-%20Wiz%20CVE-2025-23266.md) · tier 1 · post · 2025
- [SAPwned: SAP AI vulnerabilities expose customers’ cloud environments and private AI artifacts](../sources/AI%20infrastructure%20security/2026-10-19/SAPwned%20-%20SAP%20AI%20Core%20tenant%20isolation%20research%202024.md) · tier 1 · post · 2024
- [Google Cloud security bulletin GCP-2025-059](../sources/AI%20infrastructure%20security/2026-10-19/Vertex%20AI%20streaming%20responses%20misrouted%20between%20recipients%20-%20Google%202025.md) · tier 1 · webpage · 2025
- [TunneLs for Bootlegging: Fully Reverse-Engineering GPU TLBs for Challenging Isolation Guarantees of NVIDIA MIG](../sources/AI%20infrastructure%20security/2026-10-19/TunneLs%20for%20Bootlegging%20-%20Covert%20Communication%20Across%20MIG%20Instances.md) · tier 1 · paper · 2023

- [Lost in Resolution: Azure OpenAI's DNS Resolution Issue](../sources/AI%20infrastructure%20security/2026-10-19/Azure%20OpenAI%20DNS%20resolution%20issue%20-%20Unit%2042%202025.md) · tier 2 · post · 2025
- [Breaking Out of The AI Cage: Pwning AI Providers with NVIDIA Vulnerabilities](../sources/AI%20infrastructure%20security/2026-10-19/Breaking%20Out%20of%20the%20AI%20Cage%20-%20Replicate%20and%20DigitalOcean%20Paperspace%202025.md) · tier 2 · report · 2025
- [Critical Multi-Tenant Variable Disclosure in Flowise Cloud via Custom JavaScript Function](../sources/AI%20infrastructure%20security/2026-10-19/Flowise%20Cloud%20cross-tenant%20variable%20disclosure%20-%20CVE-2025-59434.md) · tier 2 · webpage · 2025
- [Hugging Face partners with Wiz Research to Improve AI Security](../sources/AI%20infrastructure%20security/2026-10-19/Hugging%20Face%20response%20to%20Wiz%20isolation%20research%20-%20April%202024.md) · tier 2 · post · 2024
- [Most Neoclouds Suck At Security](../sources/AI%20infrastructure%20security/2026-10-19/Most%20Neoclouds%20Suck%20At%20Security%20-%20SemiAnalysis%202026.md) · tier 2 · post · 2026
- [Security Bulletin: NVIDIA Container Toolkit - 11 February 2025](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20February%202025%20patch%20bypass.md) · tier 2 · webpage · 2025
- [Security Bulletin: NVIDIA Container Toolkit - July 2025](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20July%202025.md) · tier 2 · webpage · 2025
- [Security Bulletin: NVIDIA Container Toolkit - September 2024](../sources/AI%20infrastructure%20security/2026-10-19/NVIDIA%20Container%20Toolkit%20security%20bulletin%20-%20September%202024.md) · tier 2 · webpage · 2024
- [Pickle in the Middle – Hijacking Vertex AI Model Uploads for Cross-Tenant RCE](../sources/AI%20infrastructure%20security/2026-10-19/Pickle%20in%20the%20Middle%20-%20Vertex%20AI%20model%20upload%20hijack%202026.md) · tier 2 · post · 2026
- [Sensitive Data Exposure in Google Cloud Vertex AI Workbench](../sources/AI%20infrastructure%20security/2026-10-19/Sensitive%20Data%20Exposure%20in%20Google%20Cloud%20Vertex%20AI%20Workbench%20-%20Google%202026.md) · tier 2 · webpage · 2026
- [Google Cloud Platform (GCP) Vertex AI Workbench Cross-Tenant Full Account Takeover with Managed End User Credentials](../sources/AI%20infrastructure%20security/2026-10-19/Vertex%20AI%20Workbench%20cross-tenant%20credential%20theft%20-%20Tenable%202026.md) · tier 2 · post · 2026
- [KiloClaw Security: Security Architecture, Tenant Isolation, and Data Protection for Managed AI Agent Compute](../sources/AI%20infrastructure%20security/2026-10-19/KiloClaw%20Security%20-%20Tenant%20Isolation%20Is%20Not%20Egress%20Containment.md) · tier 2 · report · 2026
- [AI Agent Security: One Container Per Agent, and the Credential Theft It Closed](../sources/AI%20infrastructure%20security/2026-11-05/One%20Container%20Per%20Agent%20-%20Isolation%20Retest%20and%20Regression%20Limits.md) · tier 2 · article · 2026