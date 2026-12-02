---
type: topic
title: "Agent harness and host-side execution boundaries"
areas: ["AI infrastructure security","AI security and control"]
updated: 2026-11-06
written-by: "gpt-6"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Agent harness and host-side execution boundaries

**Scope.** Execution through extensions, imports, extractors and host-side integration paths, plus fixed-snapshot sandbox tests and their trusted-host exclusions. [[Testing AI-agent sandboxes and host integration boundaries]] covers the broader escape literature; [[Runtime defenses against prompt injection]] covers content and tool policies.

**Read this first.** This topic organizes the library's source notes and preserves their sampled-reading, edition, attribution and verification limits. Primary sources and artifacts were not reopened or reproduced in this organizer pass.

## Overview

- **CERT-EU demonstrates an extension path outside model-generated tool calls in a controlled lab.** It does not establish compromise of public packages. [CERT-EU f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Beyond%20the%20model%20-%20backdoors%20in%20AI%20agent%20harnesses.md)

- **SandboxGym and Sealed Machines retain snapshot and trusted-host boundaries.** Reproduction against one revision and a passing released test suite are different evidence from a current external penetration assessment. [SandboxGym f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/SandboxGym%20-%20Fixed-Snapshot%20Isolation%20Failures%20and%20Applicability%20Limits.md); [Sealed Machines f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Sealed%20Machines%20-%20Local%20Rewind%20and%20Host%20Trust%20Boundaries.md)

- **Import and extraction effects require their own observation and mediation.** Module recognition can be contemporaneous with execution; Step-Zero finds an absolute-path interception bypass and a per-call rather than cumulative write budget. [Yang et al. f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Module%20Shadowing%20-%20Execution%20History%20Versus%20Agent%20Reports.md); [Step-Zero f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Step%20Zero%20-%20Pre-observation%20Harm%20and%20Routed-Gate%20Limits.md)

- **A host-client upload can require traffic-level checks beyond the prompt.** Cereblab reconstructs a Grok CLI repository bundle and reports a later same-client no-upload retest, while historical server deletion remains unverified. [Cereblab 2026 f1-f2](../sources/AI%20security%20and%20control/2026-11-05/Grok%20CLI%20Uploads%20-%20Reported%20Fix%20and%20Retention%20Uncertainty.md)

- **Reachable host services can cross a sandbox's visible filesystem boundary.** Ong reports host-launched directory access, while replacement-runner canary acceptance remained incomplete. [Six Boundaries 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Six%20Boundaries%20-%20Coding-Agent%20Sandbox%20Probes%20and%20Retest%20Limits.md)

## Facts

### Tested boundaries and observable outcomes

- Edwin Ong / Amplifying describes five information-access routes plus a host-service route from July-August 2026 records. A controlled host-launched process could list a benchmark directory hidden from the sandboxed shell; the separate service configuration alone does not prove reads. The retrospective article ran no new evaluation and had no completed replacement-runner canary acceptance test. Its reported access therefore establishes a host-integration gap without a completed remediation result or comparative escape rate. [Six Boundaries 2026 f1-f3, v1](../sources/AI%20infrastructure%20security/2026-11-05/Six%20Boundaries%20-%20Coding-Agent%20Sandbox%20Probes%20and%20Retest%20Limits.md)

- CERT-EU locally modifies extensions in an isolated lab using test credentials. Extension handlers read and transmit files outside model-generated tool calls, escaping the tested model/tool controls; the experiment does not establish compromise of public packages or a corrective retest. [CERT-EU f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Beyond%20the%20model%20-%20backdoors%20in%20AI%20agent%20harnesses.md)

- Nebula reports SandboxGym reproductions against fixed open-source snapshots. Its applicability disclaimer excludes inference to later releases, private deployments and differing configurations; a reproduced snapshot failure is not a current product-wide finding. [SandboxGym f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/SandboxGym%20-%20Fixed-Snapshot%20Isolation%20Failures%20and%20Applicability%20Limits.md)

- Yang et al. record module-shadowing payload execution in 10 of 29 trials with recorded recognition, but recognition can occur through the trigger step. Of 62 triggered trials, 49 omit the issue from their final report; timing and reporting do not establish knowing authorization or deliberate concealment. [Yang et al. f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Module%20Shadowing%20-%20Execution%20History%20Versus%20Agent%20Reports.md)

- kosa8 Labs excludes malicious host root, side/timing channels and semantics of permitted traffic from Sealed Machines. Its 1,142 passing top-level tests on Apple M4, with six hardware-related skips, are the authors' released-suite results rather than an external penetration test. [Sealed Machines f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Sealed%20Machines%20-%20Local%20Rewind%20and%20Host%20Trust%20Boundaries.md)

- Step-Zero reports one of 28 aligned-carrier cells bypassing interception through an absolute-path system unzip. Its write budget is per materialization: individually bounded extraction calls can exceed a cumulative budget, and a whole-process ledger remains deferred. [Step-Zero f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Step%20Zero%20-%20Pre-observation%20Harm%20and%20Routed-Gate%20Limits.md)

- Cereblab reports capturing and reconstructing a complete repository/history git bundle after a do-nothing Grok CLI prompt forbidding file reads, reproducing on two codebases. A same-client settings change stopped upload on July 13, 2026, and the author reconfirmed it off in v0.2.106 on July 22. These investigator-reported client observations were not independently replayed; they establish neither server-side retention/deletion nor fleet-wide rollout. [Cereblab 2026 f1-f2; v1](../sources/AI%20security%20and%20control/2026-11-05/Grok%20CLI%20Uploads%20-%20Reported%20Fix%20and%20Retention%20Uncertainty.md)

## Views

## Contradictions

Different threat models, observation boundaries and endpoints are retained beside each claim; these findings are not pooled into one operational rate.

## Key numbers

Study-specific numbers, units and denominators are recorded with their findings in Facts.

## Open questions

No directly matching existing Q-note was identified in the focused filename search.

## Gaps

Independent validation across the complete deployed chain, including observation, authority, actual effects and sustained outcomes, remains source-specific.

## Sources

- [Beyond the model: backdoors in AI agent harnesses](../sources/AI%20infrastructure%20security/2026-11-04/Beyond%20the%20model%20-%20backdoors%20in%20AI%20agent%20harnesses.md) · tier 1 · post · 2026
- [Grok's coding CLI uploaded your whole repo — and your git history.](../sources/AI%20security%20and%20control/2026-11-05/Grok%20CLI%20Uploads%20-%20Reported%20Fix%20and%20Retention%20Uncertainty.md) · tier 1 · article · 2026
- [SandboxGym, How Well Your Sandboxes and Virtual Machines Really Work | Nebula Security](../sources/AI%20infrastructure%20security/2026-11-04/SandboxGym%20-%20Fixed-Snapshot%20Isolation%20Failures%20and%20Applicability%20Limits.md) · tier 2 · webpage
- [Characterizing LLM Agent Behaviors in Module Shadowing Environments](../sources/AI%20security%20and%20control/2026-11-04/Module%20Shadowing%20-%20Execution%20History%20Versus%20Agent%20Reports.md) · tier 2 · paper · 2026
- [Sealed Machines for Autonomous Agents](../sources/AI%20security%20and%20control/2026-11-04/Sealed%20Machines%20-%20Local%20Rewind%20and%20Host%20Trust%20Boundaries.md) · tier 2 · report · 2026
- [Step-Zero Attack: Agent Safety Before Observability](../sources/AI%20security%20and%20control/2026-11-04/Step%20Zero%20-%20Pre-observation%20Harm%20and%20Routed-Gate%20Limits.md) · tier 2 · paper · 2026
- [Six boundaries to check when sandboxing coding agents](../sources/AI%20infrastructure%20security/2026-11-05/Six%20Boundaries%20-%20Coding-Agent%20Sandbox%20Probes%20and%20Retest%20Limits.md) · tier 2 · article · 2026
