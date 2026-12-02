---
type: topic
title: "Identity-system recovery and trusted backup state"
areas: ["Cyber and infrastructure resilience"]
updated: 2026-10-21
written-by: "gpt-6.1-sol"
organized-by: "codex-1"
status: unreviewed
standing: noncanonical
---

# Identity-system recovery and trusted backup state

**Scope.** Directory restoration, isolated administrative recovery, surviving identity state, staged recovery tests and credential-lifecycle endpoints after disruptive incidents. [[Service restoration and backup readiness after infrastructure failures]] covers business and public-service restoration; [[Compromised incident-response channels and identity trust]] covers hostile identity persistence and response-channel compromise.

**Read this first.** Vendor procedures, retrospective interviews and sponsored tests retain their original source-note limits. A restored domain controller, clean operating system and trusted business service are separate endpoints.

## Overview

- **FDIC OIG found replica failover exercised without testing Active Directory backup restoration.** Its 2024 recommendation allows analysis of viable tests or formal risk acceptance. The October 1, 2026 unimplemented list still includes it, with documentation/review caveats; this administrative status does not establish unchanged technical capability. [FDIC OIG 2024/2026 f1-f4](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Review%20of%20the%20FDICs%20Ransomware%20Readiness.md)

- **Documented forest recovery depends on surviving trusted inputs.** Microsoft requires a backed-up controller per domain and administrative/DSRM credentials, then isolated restoration and credential resets. [AD recovery prerequisites f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/AD%20forest%20recovery%20-%20Determine%20the%20trusted%20starting%20point.md) [AD initial recovery f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/AD%20forest%20recovery%20-%20Bootstrap%20and%20revoke%20old%20authority.md)

- **Rebuilding operating systems alone can preserve malicious directory state.** Microsoft says malicious changes can replicate to fresh domain controllers; the procedure does not establish recovery from total loss of trust inputs. [Microsoft 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Planning%20for%20Compromise%20-%20Microsoft%20pristine%20forest%20guidance.md)

- **Operational survival and prepared-test speed are different observations.** Maersk’s Ghana controller survived accidentally; Quest’s sponsored staged test reports prepared recovery timing without complete administrative-trust or business-service validation. [Greenberg 2018 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Untold%20Story%20of%20NotPetya%20-%20Surviving%20directory%20and%20recovery.md) [Poller 2021 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Quest%20Active%20Directory%20recovery%20-%20Prepared%20lab%20comparison.md)

## Facts

### Identity recovery and trusted restoration inputs

- FDIC OIG's review of 2020-2022 exercises found that disconnecting one domain controller and checking access through others did not test restoration from Active Directory backups. Management cited redundancy and disruption; OIG identified directory compromise as a separate case and suggested examining isolated restoration. Recommendation 4 permits viable-test analysis or formal risk acceptance, and remains listed as unimplemented as of October 1, 2026, subject to documentation/review and later-closure caveats. The overall process assessment was favorable within five reviewed control areas; no completed restoration or elapsed-time result is supplied. [FDIC OIG 2024/2026 f1-f4, v1-v2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Review%20of%20the%20FDICs%20Ransomware%20Readiness.md)

- Microsoft’s Active Directory initial-recovery procedure restores a writable root-domain controller before child domains, using isolated networking, restored directory services and authoritative SYSVOL. After suspected intrusion it requires administrative credential resets before adding further controllers; this is a conditional vendor procedure, with no demonstrated elapsed-time guarantee. [AD initial recovery f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/AD%20forest%20recovery%20-%20Bootstrap%20and%20revoke%20old%20authority.md)
- Microsoft’s forest-recovery guidance starts with at least one backed-up domain controller per domain and returns directory state to the last trusted backup. Administrative and DSRM passwords are prerequisites, so the documented procedure depends on surviving trusted state and credentials rather than establishing recovery from total loss of those inputs. [AD recovery prerequisites f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/AD%20forest%20recovery%20-%20Determine%20the%20trusted%20starting%20point.md)

- **Ashton (2020).** The first recovered domain controller ran on a "Surface Pro 4" (Finding our feet). As of the 2017 recovery, reported 2020; original participant account, without an exact boot time. [Ashton 2020 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Maersk%20me%20and%20NotPetya%20-%20Gavin%20Ashton.md)
- **Microsoft (2025).** Microsoft says rebuilding DC operating systems alone does not remove malicious directory changes: they "replicate to freshly installed domain controllers" (Rethinking the Approach). As of the accessed 2026-10-15 edition; original vendor explanation. [Microsoft 2025 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Planning%20for%20Compromise%20-%20Microsoft%20pristine%20forest%20guidance.md)

- Maersk’s staff magazine reports completing a Windows 10 master image on day four after NotPetya. Producing that baseline precedes its distribution and recovery of global operations. [Churchill 2017 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/When%20the%20screens%20went%20black%20-%20Maersk%20Post%202017.md)

- Greenberg’s Maersk interviews identify a surviving Ghana domain controller, offline after a blackout, whose disk travelled through Nigeria to Britain. This accidental surviving identity state is distinct from planned isolated-backup validation. [Greenberg 2018 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Untold%20Story%20of%20NotPetya%20-%20Surviving%20directory%20and%20recovery.md)

- Kubecka’s retrospective Shamoon interview includes backup servers among destroyed infrastructure. Replacement disks and experienced outside analysts were recovery inputs; the account does not establish a surviving trusted administrative starting point. [Rhysider 2019 f1](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Shamoon%20-%20Chris%20Kubecka%20recovery%20interview.md)

- ESG’s sponsored Quest test uses pre-staged clean-OS systems, with eight-minute verification and 31 minutes after starting recovery. This prepared stage timing does not establish administrative trust or complete business-service restoration. [Poller 2021 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Quest%20Active%20Directory%20recovery%20-%20Prepared%20lab%20comparison.md)

- RIA’s ROCA lessons distinguish certificate suspension on November 3, 2017 from revocation of unupdated certificates on April 1, 2018. Suspension retained renewal eligibility; final revocation ended it. [Estonian Information System Authority (RIA) 2018 c2i1209-43-f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ROCA%20eID%20Recovery%202018%20-%20Renewal%20and%20Availability%20Endpoints.md)

## Views

The sources above describe conditional procedures and recovery accounts; no comparative intervention estimate is introduced here.

## Contradictions

Controller startup, clean-machine restoration, trusted directory state, image availability and business restoration use different clocks and prerequisites.

## Key numbers

Quest’s reported eight-minute verification and thirty-one-minute recovery concern a pre-staged test, rather than an incident-to-trusted-service interval. [Poller 2021 f2](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Quest%20Active%20Directory%20recovery%20-%20Prepared%20lab%20comparison.md)

## Open questions

No directly matching existing Q-note was identified in the parent’s shared-knowledge filename search.

## Gaps

Independent recovery from loss of trusted identity state, credentials and backups, and elapsed time to verified business-service restoration remain unestablished by these accounts.

## Sources

- [Active Directory Forest Recovery - Determine how to recover the forest](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/AD%20forest%20recovery%20-%20Determine%20the%20trusted%20starting%20point.md) · tier 1 · webpage · 2023
- [Active Directory Forest Recovery - Perform the initial recovery](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/AD%20forest%20recovery%20-%20Bootstrap%20and%20revoke%20old%20authority.md) · tier 1 · webpage · 2023
- [Planning for Compromise](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Planning%20for%20Compromise%20-%20Microsoft%20pristine%20forest%20guidance.md) · tier 1 · webpage · 2025
- [Review of the FDIC’s Ransomware Readiness](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-21/Review%20of%20the%20FDICs%20Ransomware%20Readiness.md) · tier 1 · report · 2024
- [EP 30: Shamoon](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Shamoon%20-%20Chris%20Kubecka%20recovery%20interview.md) · tier 2 · post · 2019
- [Maersk, me & NotPetya.](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Maersk%20me%20and%20NotPetya%20-%20Gavin%20Ashton.md) · tier 2 · post · 2020
- [Microsoft Active Directory Disaster? Recover at Least Five Times Faster with Quest Recovery Manager](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/Quest%20Active%20Directory%20recovery%20-%20Prepared%20lab%20comparison.md) · tier 2 · report · 2021
- [ROCA Vulnerability and eID: Lessons Learned](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/ROCA%20eID%20Recovery%202018%20-%20Renewal%20and%20Availability%20Endpoints.md) · tier 2 · report · 2018
- [The Untold Story of NotPetya, the Most Devastating Cyberattack in History](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/The%20Untold%20Story%20of%20NotPetya%20-%20Surviving%20directory%20and%20recovery.md) · tier 2 · article · 2018
- [When the screens went black](../sources/Cyber%20and%20infrastructure%20resilience/2026-10-15/When%20the%20screens%20went%20black%20-%20Maersk%20Post%202017.md) · tier 2 · article · 2017
