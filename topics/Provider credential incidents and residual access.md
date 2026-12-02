---
type: topic
title: "Provider credential incidents and residual access"
areas: ["AI infrastructure security","AI security and control","Cyber and infrastructure resilience"]
updated: 2026-11-05
written-by: "gpt-6"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Provider credential incidents and residual access

**Scope.** Dated provider disclosures about compromised accounts, credential rotation, customer-held endpoints, repeat access and closure. [[AI infrastructure identity and supplier compromises]] retains the wider access literature; [[Credential revocation and delegated authority for AI agents]] covers authority semantics and propagation; [[Verifying a threat is gone after eviction or eradication]] covers absence and recurrence evidence.

**Read this first.** This topic organizes the library's source notes and preserves their sampled-reading, edition, attribution and verification limits. Primary sources and artifacts were not reopened or reproduced in this organizer pass.

## Overview

- **Provider closure and customer credential replacement can have different endpoints.** Chainstack closes its investigation while existing endpoints continue until customer rotation. [Chainstack f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Incident%20report%20-%20what%20happened%20and%20what%20customers%20need%20to%20do.md)

- **NebuSec reports retesting particular PingCAP fixes while broader IAM work continues; Comet reports revoking 29 exposed keys.** Neither account supplies an independently observed all-route withdrawal distribution. [NebuSec f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Investigating%20the%20PingCAP%20Security%20Incident%20-%20Credential%20Exposure%20and%20Cloud%20Data%20Collectio.md); [Opik incident f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Opik%20Security%20Incident%20-%20October%202026.md)

- **A successful repair of one access route does not exclude another route.** Railway reports stopping builds again after subsequent access was identified; Bubble distinguishes credential reuse from continued attempts after rotation. [Railway f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Railway%20October%20Intrusion%20-%20Repeated%20Containment%20and%20Post-Ejection%20Rekeying.md); [Bubble f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Preliminary%20Root%20Cause%20Analysis%20-%20October%202026%20Security%20Incident.md)

- **Later findings can supersede earlier negative statements.** Chainalysis confirms password exposure on November 4 after its October 30 no-evidence statement, with separate service shutdowns and reset availability. [Chainalysis f1-f3](../sources/AI%20security%20and%20control/2026-11-04/Updated%20Nov%202%20-%20Chainalysis%20Security%20Incident%20Information.md)

- **Incomplete rotation and fresh-secret exposure can sustain access during response.** Zeabur corrects its earlier rotation assurance and records use of a replacement key captured in a later backup. Senko separately reports token revocation, 94-node SSH-key replacement and a rebuild without independent rejection tests. [Zeabur f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Zeabur%20Incident%20-%20Credential%20Reuse%20After%20Rotation%20and%20Assessed%20Backup%20Exposure.md); [VMmanager f1-f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/VMmanager%20Incident%20-%20Revocation%2C%20Rebuild%20and%20Closure%20Evidence.md)

## Facts

### Credential treatment, continuing access and closure

- Andromeda reports disabling compromised accounts on October 13 and observing no further unauthorized activity. Its investigation still lacks an established root cause; key rotation, hardening and outside investigators do not supply an independent residual-access test. [Andromeda f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Andromeda%20October%202026%20Security%20Incident.md)

- NebuSec dates invalidation of PingCAP's critical credentials to October 7 and all identified compromised credentials to October 14. It reports retesting four proactively discovered vulnerability fixes while broader credential/IAM work continued; those fix retests do not establish complete authority withdrawal. [NebuSec f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Investigating%20the%20PingCAP%20Security%20Incident%20-%20Credential%20Exposure%20and%20Cloud%20Data%20Collectio.md)

- WorkOS attributes reconnaissance/exploitation attempts to an AI-assisted offensive framework without exposing the supporting raw traces. It reports disabling external access to the affected application and engaging investigators, without a timestamp or residual-access retest. [WorkOS f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/October%2030th%2C%202026%20Data%20Security%20Incident.md)

- OPSSHIELD reports revoking update/cloud keys while cPGuard license-key reissuance and rebuilding were still underway. Its logs do not identify the exact entry request; roughly 2,950 servers is the reported malicious-update population, not verified downstream cleanup. [OPSSHIELD f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/OPSSHIELD%20-%20Update%20Cleanup%20and%20Downstream%20Credential%20Closure.md)

- Bubble reports reuse of earlier stolen credentials on October 30-31, followed by detection and rotation. Continued attack attempts are reported separately; they do not by themselves demonstrate successful privileged access after rotation, and scope/timeline verification remained pending. [Bubble f1-f2](../sources/AI%20infrastructure%20security/2026-11-04/Preliminary%20Root%20Cause%20Analysis%20-%20October%202026%20Security%20Incident.md)

- Chainstack dates development access to October 26, production access to October 29, detection/restriction to October 31 and investigation closure to November 2. Existing endpoints continue until customer rotation, so provider closure is distinct from customer credential replacement. [Chainstack f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Incident%20report%20-%20what%20happened%20and%20what%20customers%20need%20to%20do.md)

- Comet reports revoking 29 exposed keys, blocking vulnerable functionality on October 26 and an approximately two-hour outage. Self-hosted exploitation requires an invited account able to edit provider settings; older open-source releases share the flaw, while the hosted fix adds key reentry and destination restrictions. [Opik incident f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Opik%20Security%20Incident%20-%20October%202026.md)

- Railway reports stopping builds again when subsequent access routes emerged after an earlier exploit was no longer reproducible. Its stated eviction validation and credential reroll are operator-reported; no independent persistence-test results were inspected in the library reading. [Railway f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Railway%20October%20Intrusion%20-%20Repeated%20Containment%20and%20Post-Ejection%20Rekeying.md)

- Chainalysis' November 4 password-exposure confirmation supersedes its October 30 no-evidence-of-credential-access statement. The later update takes KYT UI/API and other services offline while resets are temporarily unavailable; claimed remediation of one on-path vector is not equivalent to restored access. [Chainalysis f1-f3](../sources/AI%20security%20and%20control/2026-11-04/Updated%20Nov%202%20-%20Chainalysis%20Security%20Incident%20Information.md)

- Zeabur’s preliminary account corrects its August all-admin-key rotation assurance: cluster-admin tokens and AWS keys were omitted. On October 15 (UTC), a 15:40 replacement key entered the 16:00 backup and was used at 20:30 despite backup-access deletion at 18:51; re-rotation followed at 21:47. Prior backup download remains assessed, not confirmed. Separately, disabling an old GCP key at 17:17 left a distinct new key usable at 17:28 until its 17:31 disablement. [Zeabur 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-11-05/Zeabur%20Incident%20-%20Credential%20Reuse%20After%20Rotation%20and%20Assessed%20Backup%20Exposure.md)

- Senko reports two admin API tokens created October 12, 2026 with 2036 expiry; on October 14 it preserved/revoked them, then restricted public panel access. October 17 SSH-key replacement covered 94 nodes. Backup review and clearing existing keys/sessions accompanied a new isolated installation without a separate completion date; a 5.5-hour reopening observation is not independent all-route eradication evidence. [VMmanager post-mortem 2026 f1-f5](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/VMmanager%20Incident%20-%20Revocation%2C%20Rebuild%20and%20Closure%20Evidence.md)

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

- [Andromeda October 2026 Security Incident](../sources/AI%20infrastructure%20security/2026-11-04/Andromeda%20October%202026%20Security%20Incident.md) · tier 2 · webpage · 2026
- [Investigating the PingCAP Security Incident: Credential Exposure and Cloud Data Collection](../sources/AI%20infrastructure%20security/2026-11-04/Investigating%20the%20PingCAP%20Security%20Incident%20-%20Credential%20Exposure%20and%20Cloud%20Data%20Collectio.md) · tier 2 · webpage · 2026
- [October 30th, 2026 Data Security Incident](../sources/AI%20infrastructure%20security/2026-11-04/October%2030th%2C%202026%20Data%20Security%20Incident.md) · tier 2 · webpage · 2026
- [Security Incident Disclosure: manage.opsshield.com](../sources/AI%20infrastructure%20security/2026-11-04/OPSSHIELD%20-%20Update%20Cleanup%20and%20Downstream%20Credential%20Closure.md) · tier 2 · webpage · 2026
- [Preliminary Root Cause Analysis (RCA): October 2026 Security Incident](../sources/AI%20infrastructure%20security/2026-11-04/Preliminary%20Root%20Cause%20Analysis%20-%20October%202026%20Security%20Incident.md) · tier 2 · report · 2026
- [Incident report: what happened and what customers need to do](../sources/AI%20security%20and%20control/2026-11-04/Incident%20report%20-%20what%20happened%20and%20what%20customers%20need%20to%20do.md) · tier 2 · webpage · 2026
- [Opik Security Incident: October 2026](../sources/AI%20security%20and%20control/2026-11-04/Opik%20Security%20Incident%20-%20October%202026.md) · tier 2 · webpage · 2026
- [Preliminary Report: Oct 21st Security Incident](../sources/AI%20security%20and%20control/2026-11-04/Railway%20October%20Intrusion%20-%20Repeated%20Containment%20and%20Post-Ejection%20Rekeying.md) · tier 2 · article · 2026
- [Updated Nov 4: Chainalysis Security Incident Information](../sources/AI%20security%20and%20control/2026-11-04/Updated%20Nov%202%20-%20Chainalysis%20Security%20Incident%20Information.md) · tier 2 · webpage · 2026
- [Zeabur October 2026 security incident (preliminary report)](../sources/AI%20infrastructure%20security/2026-11-05/Zeabur%20Incident%20-%20Credential%20Reuse%20After%20Rotation%20and%20Assessed%20Backup%20Exposure.md) · tier 2 · webpage · 2026
- [[Post-Mortem] VMmanager Security Incident](../sources/Cyber%20and%20infrastructure%20resilience/2026-11-05/VMmanager%20Incident%20-%20Revocation%2C%20Rebuild%20and%20Closure%20Evidence.md) · tier 2 · webpage · 2026