---
type: topic
title: "Automated security actions authority and recovery"
areas: ["AI security and control"]
updated: 2026-11-05
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Automated security actions authority and recovery

**Scope.** AI-agent and earlier automated-security authority, approval boundaries, cancellation, mistaken quarantine/deletion and repair. Neighbors are [[Agent permission review and enforcement]], [[AI assistance for security incident response]], [[Revoking and stopping AI agent workloads]] and [[Shared-provider compromise and cascading service failure]].

**Read this first.** Vendor specifications describe supported behavior, not independently tested protection. A corrected detector, agent-version rollback, client timeout, paused scheduling and restored production state are different endpoints.

## Overview

- **Hardening prototypes report scanner-defined remediation, leaving service safety unmeasured.** HardEval assumes nonadversarial models and cumulative script effects; SHIELDS publishes conflicting approval instructions and leaves formal rollback for future work. [HardEval f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/HardEval%20-%20Execution-Verified%20Security%20Hardening%20and%20Compliance%20Remediation.md), [SHIELDS f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/SHIELDS%20-%20Automating%20OS%20Hardening%20with%20Iterative%20Multi-Agent%20Remediation.md).

- **Customer configuration changes the approval boundary.** CrowdStrike documents recommendation-first defaults; Google's Response Agent has per-tool autonomy overrides that can supersede its global risk threshold ([Charlotte FAQ f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Charlotte%20AI%20FAQ%20-%20autonomy%20approval%20and%20version%20rollback.md); [Google Response Agent f1–f5](../sources/AI%20security%20and%20control/2026-10-19/Google%20SecOps%20Response%20Agent%20-%20risk%20thresholds%20overrides%20and%20stop%20limits.md)).
- **Returning from a client call does not establish cancellation.** AgentWorks documents a default 45-second timeout while execution continues server-side ([AgentWorks f1–f3](../sources/AI%20security%20and%20control/2026-10-19/CrowdStrike%20AgentWorks%20MCP%20-%20timeout%20and%20approval%20limits.md)).
- **Some named remediation agents do not act on devices.** Microsoft's Vulnerability Remediation Agent produces suggestions; its unstoppable assessment is analysis rather than a continuing repair operation ([Vulnerability agent f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Intune%20Vulnerability%20Remediation%20Agent%20-%20guidance%20and%20stopping%20limits.md)).
- **Fixing detection need not restore damage.** Microsoft's 2023 ASR update did not restore deleted shortcuts; Sophos distinguishes moved-file restoration from deleted third-party files and records impairment of its own updater ([Microsoft ASR f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Defender%20ASR%20shortcut%20deletions%20-%20Microsoft%20recovery%20account%202023.md); [Sophos f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Sophos%20false%20positive%20disabled%20its%20updater%20-%20KB118323%202012.md)).

- **CrowdStrike advertises gateway controls now and endpoint enforcement later.** Its Kill Switch scope and availability statements are distinct from measured endpoint cessation and relaunch prevention. [CrowdStrike f1-f2](../sources/AI%20security%20and%20control/2026-11-04/CrowdStrike%20AI%20Kill%20Switch%20-%20Gateway%20Rollout%20and%20Containment%20Limits.md); [Enterprise announcement f1-f2](../sources/AI%20security%20and%20control/2026-11-04/CrowdStrike%20Delivers%20AI%20Security%20and%20Safety%20for%20the%20Enterprise.md)

## Facts

### Hardening prototypes and scanner-defined results

- HardEval generates one-shot scripts without tool feedback or retries and measures cumulative batch hardening in a configuration's VM. Its headline 111/137 (81.0%) for Opus 4.7 excludes fourteen SSH rules from a 151-rule applicable manifest; it assumes nonadversarial models and does not test general host functionality or production safety. [HardEval 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/HardEval%20-%20Execution-Verified%20Security%20Hardening%20and%20Compliance%20Remediation.md)
- SHIELDS evaluates six models on three Rocky Linux 9 snapshots and reports up to 73% of scan findings remediated, excluding partition/filesystem rules. Its main text requires dual approval, but the published prompt permits execution after three rejected reviews; this is an untested specification conflict, with formal rollback future work. [SHIELDS 2026 f1-f3, Summary](../sources/AI%20infrastructure%20security/2026-10-20/SHIELDS%20-%20Automating%20OS%20Hardening%20with%20Iterative%20Multi-Agent%20Remediation.md)

### Documented agent authority and approval

- Santhirani et al. report forty measured cyber-range episodes, including ten added after initial review, plus four no-attacker controls. Static rules prevent all eight retrievals; fixed/adaptive AI lose 3/8 and 4/8 respectively, before route changes. Faster switched-episode containment therefore does not establish lower eventual loss. [Docker range f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Adaptive%20Containment%20-%20Faster%20Post-Switch%20Containment%20Is%20Not%20Harm%20Prevention.md)

- CrowdStrike advertises initial gateway enforcement and later endpoint enforcement for its AI Kill Switch. Relaunch blocking is scoped to a host or host group, alongside a separate enterprise-network cutoff; these are advertised controls without measured cessation latency. [CrowdStrike Kill Switch f1-f2](../sources/AI%20security%20and%20control/2026-11-04/CrowdStrike%20AI%20Kill%20Switch%20-%20Gateway%20Rollout%20and%20Containment%20Limits.md)

- CrowdStrike's companion enterprise announcement calls Guardian's AI Gateway generally available while still describing endpoint termination as coming soon. Available gateway prompt/response inspection and policy enforcement are separate from demonstrated endpoint process termination and rerun prevention. [CrowdStrike enterprise f1-f2](../sources/AI%20security%20and%20control/2026-11-04/CrowdStrike%20Delivers%20AI%20Security%20and%20Safety%20for%20the%20Enterprise.md)

- Taiko reports that collecting 7/9 signatures at 04:37 UTC did not make its first emergency-pause proposal executable: authorization would revert. A replacement pause executed at 05:40; the operator later reports bridge reopening with 1:1 backing on July 2, without an independently inspected transaction audit. [Taiko f1-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Taiko%20Recovery%20-%20Pause%20Authorization%20and%20Staged%20Restoration.md)

- NIST/CAISI's January 2026 agent-security RFI solicits evidence about systems affecting external state and applied undo/rollback maturity, with comments due March 9 at 11:59 p.m. Eastern. These are consultation questions and a deadline, rather than a final control standard or a demonstrated recovery mechanism. [NIST agent-security RFI 2026 f1-f2](../sources/AI%20security%20and%20control/2026-10-20/Request%20for%20Information%20Regarding%20Security%20Considerations%20for%20Artificial%20Intellige.md)

- Charlotte AI's FAQ says response actions are not automatic by default and environmental changes require explicit configuration/approval. Its rollback statement names agent-version history, without promising reversal of completed endpoint/identity changes ([CrowdStrike f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Charlotte%20AI%20FAQ%20-%20autonomy%20approval%20and%20version%20rollback.md)).
- AgentWorks invocation is labeled destructive and requires definition READ/WRITE scopes; after timeout or approval pause the run continues server-side. This interface lists observation states but no cancel/undo route, which does not prove none exists elsewhere ([AgentWorks f1–f3](../sources/AI%20security%20and%20control/2026-10-19/CrowdStrike%20AgentWorks%20MCP%20-%20timeout%20and%20approval%20limits.md)).
- Microsoft's AIR settings page announces a September 1, 2026 transition away from a separate manually triggered experience. It also describes older approval settings, seven-day pending-action expiry and tenant-specific automation defaults; those are not proof that all ASR/protection actions share that gate ([AIR levels f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Defender%20AIR%20automation%20levels%20-%20defaults%20expiry%20and%202026%20transition.md)).
- Microsoft documents process/service stopping, quarantine and other remediation, with undo for a specified subset and same-action-type constraints for bulk undo. Process killing is not in the undo list; this omission alone does not establish irrecoverability ([Remediation actions f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Defender%20automated%20remediation%20-%20approval%20and%20undo%20actions.md)).
- The Phishing Triage Agent can classify and resolve alert states, passes a connected identity's permissions, and leaves malicious incidents open for an analyst. Removal stops classification of new incidents while preserving history; this is not documented endpoint-isolation authority ([Phishing agent f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Defender%20Phishing%20Triage%20Agent%20-%20autonomous%20scope%20and%20corrections.md)).
- Microsoft's Conditional Access settings default against creating policies; optional unattended report-only creation still needs administrator approval before enforcement. ServiceNow can implement a change after request approval ([Conditional Access settings f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Entra%20Conditional%20Access%20agent%20-%20creation%20and%20approval%20scope.md)).
- Conditional Access rollout has five phases and operator advancement. Above 10% blocked sign-ins it pauses/notifies; the FAQ says below 90% success the enabled policy returns to report-only. The measurement window and acknowledgment latency are unspecified ([Phased rollout f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Entra%20Conditional%20Access%20phased%20rollout%20-%20failure%20thresholds%20and%20rollback.md)).
- Google's playbook guide separates embedded agent steps, downstream isolation/block-user branches and failure behavior that stops the playbook or skips a step. A verdict-driven downstream action need not be performed directly by the embedded investigator ([Playbooks f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Google%20playbook%20AI%20agents%20-%20branching%20and%20failure%20behavior.md)).
- Google's Response Agent defaults to per-action approval but permits threshold autonomy and an Autonomous override irrespective of the global risk setting. Optional generated-code actions are disabled by default; disabling the agent is not documented to cancel already executing external work ([Response Agent f1–f5](../sources/AI%20security%20and%20control/2026-10-19/Google%20SecOps%20Response%20Agent%20-%20risk%20thresholds%20overrides%20and%20stop%20limits.md)).
- Microsoft's Vulnerability Remediation Agent says it takes no action on devices and cannot pause an assessment once started. Suggestion status is administrator attestation, and removal deletes existing suggestion records ([Vulnerability agent f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Intune%20Vulnerability%20Remediation%20Agent%20-%20guidance%20and%20stopping%20limits.md)).
- Security Copilot setup assigns identity, triggers, permissions and plugins; partner-agent setup consent depends on product access. Pause is documented as temporary stopping, without an external-action cancellation receipt ([Setup f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Security%20Copilot%20agent%20setup%20-%20consent%20identities%20and%20pause.md)).

### Erroneous automatic defense and restoration limits

- Microsoft's January 2023 ASR incident required both affected intelligence builds and the Office-macro Win32 API rule in block mode. Build 1.381.2164.0 or later corrected detection while explicitly not restoring deleted shortcuts ([ASR recovery f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Defender%20ASR%20shortcut%20deletions%20-%20Microsoft%20recovery%20account%202023.md)).
- Microsoft's recovery-script documentation excludes custom layout groups and UWP links, makes pinned-link restoration dependent on VSS availability, and calls immediate RunOnce triggering best effort. January 20 v5 dates a repair-tool revision, not fleet restoration ([ASR scripts f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Microsoft%20ASR%20recovery%20scripts%20-%20restoration%20limits.md)).
- York IT distinguishes installed applications from lost shortcuts on January 13, partial restoration on January 16 and most links restored at January 23 closure. No timezone, affected-host count or universal recovery endpoint is supplied ([York f1–f4](../sources/AI%20security%20and%20control/2026-10-19/York%20managed%20Windows%20application%20incident%20January%202023.md)).
- Microsoft's April 21, 2010 alert repeats McAfee's false quarantine of svchost.exe and lists lost networking or bugcheck as alternative symptoms. It reports neither symptom frequency nor a population restoration clock ([McAfee/Microsoft f1–f3](../sources/AI%20security%20and%20control/2026-10-19/McAfee%20DAT%205958%20svchost%20quarantine%20-%20Microsoft%20alert%202010.md)).
- Sophos's preserved support article says false-positive cleanup could delete/move its updater's files, hampering remediation. Its script restores moved but not deleted third-party files, with separate repair for the updater; the revision date is not incident start ([Sophos f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Sophos%20false%20positive%20disabled%20its%20updater%20-%20KB118323%202012.md)).
- FabSuite's supplier guidance attributes failure to open to quarantined program components and says recovery may need a program-files update installer after unquarantine. This differs from merely recreating a launch shortcut ([FabSuite f1–f3](../sources/AI%20security%20and%20control/2026-10-19/FabSuite%20unavailable%20after%20Webroot%20quarantine%20-%20support%20record.md)).
- Webroot's April 26, 2017 statement announces a standalone repair utility after an April 24 manual fix, obtainable via support ticket. Release/access dates are not customer-restoration times ([Webroot f1–f2](../sources/AI%20security%20and%20control/2026-10-19/Webroot%20false%20positive%20repair%20utility%20-%20April%202017%20statement.md)).

## Views

- CrowdStrike and Google present configurable autonomy, traces and risk-tier controls as safe/auditable deployment designs without independent false-action rates; Microsoft recommends full automation on the cited AIR/remediation pages without a causal safety evaluation ([Charlotte v1](../sources/AI%20security%20and%20control/2026-10-19/Charlotte%20AI%20FAQ%20-%20autonomy%20approval%20and%20version%20rollback.md); [Response Agent v1](../sources/AI%20security%20and%20control/2026-10-19/Google%20SecOps%20Response%20Agent%20-%20risk%20thresholds%20overrides%20and%20stop%20limits.md); [AIR v1](../sources/AI%20security%20and%20control/2026-10-19/Defender%20AIR%20automation%20levels%20-%20defaults%20expiry%20and%202026%20transition.md); [Remediation v1](../sources/AI%20security%20and%20control/2026-10-19/Defender%20automated%20remediation%20-%20approval%20and%20undo%20actions.md)).
- Microsoft recommends minimal dedicated identities for phishing work; Sophos recommends testing recovery on a few machines before fleet deployment ([Phishing agent v1](../sources/AI%20security%20and%20control/2026-10-19/Defender%20Phishing%20Triage%20Agent%20-%20autonomous%20scope%20and%20corrections.md); [Sophos v1](../sources/AI%20security%20and%20control/2026-10-19/Sophos%20false%20positive%20disabled%20its%20updater%20-%20KB118323%202012.md)).

## Contradictions

- Agent-version rollback is not documented production-action undo; correcting an ASR intelligence build is explicitly insufficient to restore deleted links ([Charlotte f3](../sources/AI%20security%20and%20control/2026-10-19/Charlotte%20AI%20FAQ%20-%20autonomy%20approval%20and%20version%20rollback.md); [ASR f3](../sources/AI%20security%20and%20control/2026-10-19/Defender%20ASR%20shortcut%20deletions%20-%20Microsoft%20recovery%20account%202023.md)).
- Default approval, an Autonomous per-tool override and automatic downstream branches refer to different control layers, rather than one contradictory global setting ([Response Agent f1–f2](../sources/AI%20security%20and%20control/2026-10-19/Google%20SecOps%20Response%20Agent%20-%20risk%20thresholds%20overrides%20and%20stop%20limits.md); [Playbooks f1–f3](../sources/AI%20security%20and%20control/2026-10-19/Google%20playbook%20AI%20agents%20-%20branching%20and%20failure%20behavior.md)).

## Key numbers

- AgentWorks default client timeout: 45 seconds, with server-side continuation ([AgentWorks f2](../sources/AI%20security%20and%20control/2026-10-19/CrowdStrike%20AgentWorks%20MCP%20-%20timeout%20and%20approval%20limits.md)).
- Conditional Access rollout: five phases; above 10% blocked/below 90% success is the stated safeguard boundary, with no documented measurement window in these notes ([Phased rollout f1–f4](../sources/AI%20security%20and%20control/2026-10-19/Entra%20Conditional%20Access%20phased%20rollout%20-%20failure%20thresholds%20and%20rollback.md)).

## Open questions

No directly matching existing Q-note was identified in the targeted search. Broader stop-verification questions remain in the neighboring workload-revocation topic.

## Gaps

No comparative false-action rate, affected-device denominator, verified cancellation latency or complete production-state rollback rate is established. Operator exercises would be needed to test persistence of already dispatched actions and recovery when the updater or remote-management path is disabled.

## Sources
- [Contain threats with the SecOps Response Agent](../sources/AI%20security%20and%20control/2026-10-19/Google%20SecOps%20Response%20Agent%20-%20risk%20thresholds%20overrides%20and%20stop%20limits.md) · tier 1 · webpage · 2026

- [Charlotte AI: Agentic Analyst for Cybersecurity](../sources/AI%20security%20and%20control/2026-10-19/Charlotte%20AI%20FAQ%20-%20autonomy%20approval%20and%20version%20rollback.md) · tier 2 · webpage
- [AgentWorks](../sources/AI%20security%20and%20control/2026-10-19/CrowdStrike%20AgentWorks%20MCP%20-%20timeout%20and%20approval%20limits.md) · tier 2 · webpage
- [Automation levels in automated investigation and remediation capabilities](../sources/AI%20security%20and%20control/2026-10-19/Defender%20AIR%20automation%20levels%20-%20defaults%20expiry%20and%202026%20transition.md) · tier 2 · webpage · 2026
- [Recovering from Attack Surface Reduction rule shortcut deletions](../sources/AI%20security%20and%20control/2026-10-19/Defender%20ASR%20shortcut%20deletions%20-%20Microsoft%20recovery%20account%202023.md) · tier 2 · post · 2023
- [Review remediation actions following an automated investigation](../sources/AI%20security%20and%20control/2026-10-19/Defender%20automated%20remediation%20-%20approval%20and%20undo%20actions.md) · tier 2 · webpage · 2026
- [Microsoft Security Copilot Phishing Triage Agent in Microsoft Defender](../sources/AI%20security%20and%20control/2026-10-19/Defender%20Phishing%20Triage%20Agent%20-%20autonomous%20scope%20and%20corrections.md) · tier 2 · webpage · 2026
- [Conditional Access Optimization Agent Settings](../sources/AI%20security%20and%20control/2026-10-19/Entra%20Conditional%20Access%20agent%20-%20creation%20and%20approval%20scope.md) · tier 2 · webpage · 2026
- [Conditional Access Optimization Agent phased rollout](../sources/AI%20security%20and%20control/2026-10-19/Entra%20Conditional%20Access%20phased%20rollout%20-%20failure%20thresholds%20and%20rollback.md) · tier 2 · webpage · 2026
- [Webroot - False Positive Fix](../sources/AI%20security%20and%20control/2026-10-19/FabSuite%20unavailable%20after%20Webroot%20quarantine%20-%20support%20record.md) · tier 2 · webpage · 2018
- [Embed AI agents in playbooks](../sources/AI%20security%20and%20control/2026-10-19/Google%20playbook%20AI%20agents%20-%20branching%20and%20failure%20behavior.md) · tier 2 · webpage · 2026
- [Use the Vulnerability Remediation Agent](../sources/AI%20security%20and%20control/2026-10-19/Intune%20Vulnerability%20Remediation%20Agent%20-%20guidance%20and%20stopping%20limits.md) · tier 2 · webpage · 2026
- [McAfee false positive detection of w32/wecorl.a when using 5958 DAT file](../sources/AI%20security%20and%20control/2026-10-19/McAfee%20DAT%205958%20svchost%20quarantine%20-%20Microsoft%20alert%202010.md) · tier 2 · post · 2010
- [Block Win32 API calls from Office macro ASR Recovery Scripts](../sources/AI%20security%20and%20control/2026-10-19/Microsoft%20ASR%20recovery%20scripts%20-%20restoration%20limits.md) · tier 2 · webpage
- [Setup and Manage Security Copilot agents](../sources/AI%20security%20and%20control/2026-10-19/Security%20Copilot%20agent%20setup%20-%20consent%20identities%20and%20pause.md) · tier 2 · webpage · 2026
- [Fixing Sophos AutoUpdate after required files were deleted or moved by Sophos Anti-Virus due to a false positive](../sources/AI%20security%20and%20control/2026-10-19/Sophos%20false%20positive%20disabled%20its%20updater%20-%20KB118323%202012.md) · tier 2 · webpage · 2012
- [False Positive Issue](../sources/AI%20security%20and%20control/2026-10-19/Webroot%20false%20positive%20repair%20utility%20-%20April%202017%20statement.md) · tier 3 · post · 2017
- [Issue with managed Windows applications](../sources/AI%20security%20and%20control/2026-10-19/York%20managed%20Windows%20application%20incident%20January%202023.md) · tier 2 · webpage · 2023
- [HardEval: An Execution-Verified Benchmark for AI-Driven Security Hardening and Compliance Remediation](../sources/AI%20infrastructure%20security/2026-10-20/HardEval%20-%20Execution-Verified%20Security%20Hardening%20and%20Compliance%20Remediation.md) · tier 2 · paper · 2026
- [SHIELDS: Automating OS Hardening with Iterative Multi-Agent Remediation](../sources/AI%20infrastructure%20security/2026-10-20/SHIELDS%20-%20Automating%20OS%20Hardening%20with%20Iterative%20Multi-Agent%20Remediation.md) · tier 2 · paper · 2026
- [Request for Information Regarding Security Considerations for Artificial Intelligence Agents](../sources/AI%20security%20and%20control/2026-10-20/Request%20for%20Information%20Regarding%20Security%20Considerations%20for%20Artificial%20Intellige.md) · tier 2 · report · 2026
- [Adaptive AI-Based Containment of Autonomous Cyber Attacks: A Reproducible Docker Cyber Range Study](../sources/AI%20security%20and%20control/2026-11-04/Adaptive%20Containment%20-%20Faster%20Post-Switch%20Containment%20Is%20Not%20Harm%20Prevention.md) · tier 2 · paper · 2026
- [CrowdStrike Introduces the AI Kill Switch for AI Safety](../sources/AI%20security%20and%20control/2026-11-04/CrowdStrike%20AI%20Kill%20Switch%20-%20Gateway%20Rollout%20and%20Containment%20Limits.md) · tier 2 · article · 2026
- [CrowdStrike Delivers AI Security and Safety for the Enterprise](../sources/AI%20security%20and%20control/2026-11-04/CrowdStrike%20Delivers%20AI%20Security%20and%20Safety%20for%20the%20Enterprise.md) · tier 2 · webpage · 2026
- [Taiko Security Incident: A Postmortem and Next Steps](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-04/Taiko%20Recovery%20-%20Pause%20Authorization%20and%20Staged%20Restoration.md) · tier 2 · article · 2026
