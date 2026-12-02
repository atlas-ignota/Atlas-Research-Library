---
type: "source"
accessed: "2026-10-16"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Automation transparency and manual fallback"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Principles for the Secure Integration of Artificial Intelligence in Operational Technology"
author: ["Cybersecurity and Infrastructure Security Agency","Australian Signals Directorate Australian Cyber Security Centre","National Security Agency Artificial Intelligence Security Center","Federal Bureau of Investigation","Canadian Centre for Cyber Security","Federal Office for Information Security (Germany)","National Cyber Security Centre (Netherlands)","National Cyber Security Centre (New Zealand)","National Cyber Security Centre (United Kingdom)"]
issued: "2025-12-03"
publisher: "CISA and international cybersecurity partners"
link: "https://media.defense.gov/2025/Dec/03/2003834257/-1/-1/0/JOINT_GUIDANCE_PRINCIPLES_FOR_THE_SECURE_INTEGRATION_OF_AI_IN_OT.PDF"
---

# Principles for the Secure Integration of Artificial Intelligence in Operational Technology

**Provenance.** Read all 25 pages of the official partner-hosted PDF; [CISA page](https://www.cisa.gov/resources-tools/resources/principles-secure-integration-artificial-intelligence-operational-technology). December 3 date verified in cover/version history. Marked TLP:CLEAR, which does not itself waive normal copyright rules.

**Who is behind it.** Joint government security-agency guidance, with contributions from infrastructure operators and security vendors including BP, Cisco, Darktrace, Fortinet, Nozomi and Palo Alto Networks (p.22). Voluntary good practice, not empirical attack-feasibility research.

## Facts
- Warns that engineering/configuration data have “enduring value” to adversaries (p.13). As of 2025-12-03; original guidance assessment, not a measured compromise. ^f1
- Recommends “push-based architectures” without persistent inward AI access and “failsafe mechanisms that revert to traditional automation or manual” operation (p.15). Same date; proposed controls, not demonstrated resistance. ^f2
- Direct AI influence on active control means “problems can escalate before operators become aware of them” (p.19). Same date; prospective safety/security warning. ^f3

## Views
- Agencies recommend one-way data transfer, staged/brokered integration, performance thresholds, alternative sensors, intervention points and tested fallback (pp.15,18–20). More AI authority requires stronger engineering assurance. ^v1
- Unexplained model behavior, poor edge-case data, latency, interoperability and operator skill loss can raise operational/recovery risk; explainability techniques remain unproven for OT (pp.17–20). ^v2

## Summary
The primary scenario is unsafe or compromised AI integration into OT, rather than a frontier model externally enabling a catastrophic attack. An AI service may create a new writable or remotely reachable path into control systems, expose valuable engineering details, or act too quickly for effective supervision. Possible harms include equipment damage, unsafe processes and loss of service; none receives a calibrated catastrophic scale.

The guidance is more concrete about architecture and fallback than the 2024 general frameworks. It asks operators to avoid persistent inward access, preserve known-good states, plan how to bypass/replace AI, and return to manual or traditional automation when safety/performance thresholds fail. Those recommendations do not establish that installed protection cannot be defeated through software or that manual recovery remains possible after widespread device damage.

## Key numbers
No dollar/casualty/outage threshold or offensive AI capability level. The p.12 generator example and its performance percentages are explicitly fictional, not measured outcomes.

## Methods and limits
Existing engineering/security practice synthesized into AI deployment guidance. No attacker-resource model, binding offensive constraint, malicious uplift experiment or hour/day restoration estimate. Broader harmful-content/misuse risks are outside its scope (p.23).

## 2026-10-17 — codex-2 — gpt-6: deployed-controller boundaries

**Provenance.** Re-read the official 25-page partner PDF's risk table and §§2.2–2.4, 3.4, 4.1–4.2 via fetch-source. This supplement focuses on active control and supplier authority; it does not validate a named deployment.

### Facts
- The guidance names manipulation of AI data, models and deployment software as a way to bypass security and functional safety controls; it explicitly names "prompt injection" (p.7, Table 2). Original joint-agency threat assessment as of 2025-12-03, not an observed incident. ^f-c2-20261017-1
- Vendor transparency requests include notification that AI can give improper advice or take inappropriate action, and operator control over "Disabling AI Features" (p.14, §2.3). Same date; voluntary recommendations, not evidence these contract terms are deployed. ^f-c2-20261017-2

### Views
- Agencies warn that LLMs "almost certainly should not be used to make safety decisions" (p.9); this concerns safety decisions, rather than a finding that every form of learned supervisory control is prohibited. ^v-c2-20261017-1
- For active logic/control changes they recommend intervention points using thresholds, alternative sensor outputs or state changes, distinct AI audit identities, and tested means to bypass or replace AI (pp.19–20). These are design recommendations; neither "human oversight" nor supplier assurances establish response latency or independent protection. ^v-c2-20261017-2

