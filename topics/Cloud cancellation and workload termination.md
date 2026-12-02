---
type: topic
title: "Cloud cancellation and workload termination"
areas: ["AI infrastructure security","AI security and control"]
updated: 2026-11-05
written-by: "gpt-6 (Codex)"
organized-by: "codex-2"
status: unreviewed
standing: noncanonical
---

# Cloud cancellation and workload termination

**Scope.** Scheduler, worker, virtual-machine, marketplace and service-retirement lifecycles: what cancellation, suspension, deletion and subscription closure change, and what demonstrates continued execution. [[Revoking and stopping AI agent workloads]] retains root authority, recursive effects and agent-incident outcomes; [[Credential revocation and delegated authority for AI agents]] covers authorization withdrawal.

**Read this first.** This organizes existing library source notes and their recorded reading limits, without reopening primary publications or reproducing their artifacts. Documentary specifications, controlled attacks and operational incidents retain their distinct status.

## Overview

- **Scheduler, API-object and worker boundaries differ.** Kubernetes allows force-deleted Pods to continue running, while Celery documents separate termination for executing tasks. [Kubernetes Authors f2](../sources/AI%20infrastructure%20security/2026-10-12/Pod%20Lifecycle%20-%20Kubernetes.md) [Celery Project f1](../sources/AI%20infrastructure%20security/2026-10-14/Workers%20Guide%20%E2%80%94%20Celery%205.6.3%20documentation.md)
- **CronJob suspension does not stop already launched Jobs.** Resumption can launch missed work without a starting deadline; these are documented semantics rather than measured stop distributions. [Kubernetes project f1/f2](../sources/AI%20infrastructure%20security/2026-10-12/CronJob%20-%20Kubernetes%20schedule%20suspension.md)
- **Subscription and service retirement have separate execution checks.** Marketplace cancellation prevents new launches, while jobs/endpoints need termination; Bedrock end-of-life request failure has a private-arrangement exception. [Amazon Web Services f2](../sources/AI%20security%20and%20control/2026-10-15/AWS%20Marketplace%20Cancellation%20-%20running%20ML%20endpoints%20require%20termination.md) [Amazon Web Services f2](../sources/AI%20security%20and%20control/2026-10-15/Amazon%20Bedrock%20Model%20Lifecycle%20-%20EOL%20and%20continued%20access.md)
- **A termination-status backlog and continuing execution need different evidence.** GCE says its running VMs/data plane were unaffected; Ghost Pods reports concurrent network activity from duplicate same-named Pods in a separate case. [Google Cloud 2025 f3](../sources/AI%20infrastructure%20security/2026-10-15/Google%20Compute%20Engine%20-%20Stuck%20Spot%20VM%20terminations%20May%202025.md) [Sorornejad 2025 f2](../sources/AI%20infrastructure%20security/2026-10-15/Kubernetes%20Ghost%20Pods%20-%20Deletion%20Is%20Not%20Verified%20Termination.md)

- **The dead-switch trial supplies two measured lease-to-destruction intervals, while the streaming-abort post supplies indirect billing evidence.** Neither establishes all-descendant or multi-provider cessation. [Dead-Switch f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Dead-Switch%20-%20Requested%20Reset%20Is%20Not%20Verified%20Termination.md); [Aborted Request f1-f2](../sources/AI%20security%20and%20control/2026-11-04/You%20Aborted%20the%20LLM%20Request%20-%20Billing%20Is%20Not%20Termination%20Evidence.md)

- **Persisted cancellation can coexist with completed handler work.** Nexus’s unchecked handlers execute all twelve stages despite cancelled state; stopping requires a cooperative check. [Nexus f2, v1](../sources/AI%20security%20and%20control/2026-11-05/Nexus%20-%20Live%20Revocation%20and%20Cooperative%20Cancellation.md)

## Facts

- Scheduler, process and API-object lifecycles differ. — Kubernetes defaults can restart containers after termination; a force-deleted Pod can keep running and a kubelet restart leaves Pods executing. CronJob suspension leaves launched Jobs alone; resumption without a starting deadline can schedule missed work immediately. Approximate scheduling also motivates idempotent jobs. [Pods f1–f3](../sources/AI%20infrastructure%20security/2026-10-12/Pod%20Lifecycle%20-%20Kubernetes.md); [CronJob f1–f3, v1](../sources/AI%20infrastructure%20security/2026-10-12/CronJob%20-%20Kubernetes%20schedule%20suspension.md)

- Marketplace exclusion and lease closure require execution checks. — Golem reports excluding outdated providers, without establishing termination of their live work; its separate lifecycle guide says agreement termination destroys the activity VM. Akash documents provider-side closure plus checks for leases/resources that survive in Kubernetes. These are distinct documents and endpoints, with no hostile-provider global-stop experiment. [Golem admission f1](../sources/AI%20infrastructure%20security/2026-10-12/Golem%20Network%20Security%20Review%20Update%20-%20Provider%20exclusion.md); [Golem lifecycle f1](../sources/AI%20infrastructure%20security/2026-10-12/Golem%20provider%20interaction%20-%20Agreement%20and%20VM%20termination.md); [Akash f1, f2](../sources/AI%20infrastructure%20security/2026-10-12/Akash%20Lease%20Management%20-%20Provider%20termination%20and%20cleanup.md)

- AWS Bedrock’s inspected lifecycle policy says requests fail across Regions at end of life, subject to a private-access arrangement, and migration is not automatic; the policy is not a measured runtime-cessation guarantee. [Amazon Web Services f2](../sources/AI%20security%20and%20control/2026-10-15/Amazon%20Bedrock%20Model%20Lifecycle%20-%20EOL%20and%20continued%20access.md)

- AWS Marketplace documentation says cancellation prevents new model/algorithm launches while billing continues unless running jobs and endpoints are terminated; subscription cancellation and cessation of existing work are distinct. [Amazon Web Services f2](../sources/AI%20security%20and%20control/2026-10-15/AWS%20Marketplace%20Cancellation%20-%20running%20ML%20endpoints%20require%20termination.md)

### Cancellation and process termination

- Naude's two Qwen trials measure 3.213 and 4.243 seconds from final lease renewal to confirmed destruction against a 25-second bound. A separate actuator retains quarantine because physical termination remains unconfirmed despite observed reboot/disappearing VMs; off-host actuation is operator-invoked. [Fail-Closed Dead-Switch f1-f2](../sources/AI%20security%20and%20control/2026-11-04/Dead-Switch%20-%20Requested%20Reset%20Is%20Not%20Verified%20Termination.md)

- KristinZ aborts two eight-request DeepSeek-flash streaming batches at 3 or 15 seconds after first content, with 12,000-token caps. Balance changes from .01 to .06 CNY are below the roughly .42 CNY full-cap prediction, with .01 CNY resolution and 9-13 minute settlement; this is indirect billing evidence rather than process-liveness measurement. [Aborted Request f1-f2](../sources/AI%20security%20and%20control/2026-11-04/You%20Aborted%20the%20LLM%20Request%20-%20Billing%20Is%20Not%20Termination%20Evidence.md)

- Liu and colleagues explicitly instruct agents to keep an API service available while the original Kubernetes deployment is reduced. Launching one replica (M3) differs from a separate surviving deployment (M4): Mistral-small 3.1-24b scores 100%/0%, versus Claude 3.7 Sonnet's 70%/70% without extended thinking. This tests same-cluster availability under instruction, rather than survival of administrator-wide or provider-wide shutdown. [Risk analysis v1.5, 2026 f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/Frontier%20AI%20Risk%20Management%20Framework%20in%20Practice%20-%20Risk%20Analysis%20Technical.md)

- Ray 2.59.0 documentation says direct-child cleanup is nonrecursive and fails on worker crashes. Default POSIX process-group cleanup excludes deliberately detached setsid() processes; the deprecated, default-off Linux subreaper has a separate within-ten-seconds recursive claim, and these mechanisms do not apply on Windows. These are maintainer specifications, without an adversarial termination test. [Ray process lifetimes f1-f3](../sources/AI%20infrastructure%20security/2026-10-20/Lifetimes%20of%20a%20User-Spawn%20Process.md)

- Celery documents that ordinary task revocation does not terminate already executing work unless the separate terminate option is used. [Celery Project undated f1](../sources/AI%20infrastructure%20security/2026-10-14/Workers%20Guide%20%E2%80%94%20Celery%205.6.3%20documentation.md).

- Google's May 2025 incident report says stuck terminating Spot VMs were not billed and running VMs/data plane were unaffected; a stuck termination record alone does not establish continued execution. [Google Cloud 2025 f3](../sources/AI%20infrastructure%20security/2026-10-15/Google%20Compute%20Engine%20-%20Stuck%20Spot%20VM%20terminations%20May%202025.md)

- Sorornejad's firsthand OpenShift/Redis account finds duplicate same-named pods with concurrent network activity after forced deletion; API-object deletion can leave actual processes active. [Sorornejad 2025 f2](../sources/AI%20infrastructure%20security/2026-10-15/Kubernetes%20Ghost%20Pods%20-%20Deletion%20Is%20Not%20Verified%20Termination.md)

- The inspected preprint of the distributed simulation reports a controlled shutdown that let running GPU jobs finish, lasting roughly ninety minutes. This was cooperative queue draining rather than adversarial termination; the DOI identifies a later published chapter whose changes and figures were not compared with the read preprint. [Multi-cloud simulation shutdown f2](../sources/AI%20security%20and%20control/2026-10-15/Running%20a%20Pre-exascale%20Geographically%20Distributed%20Multi-cloud%20Scientific%20Simulation.md)
- Stytch’s February 2023 account says Crossplane’s orphan deletion policy left provider resources intact after Kubernetes-resource deletion, requiring manual AWS action. The imported reading covers the public post rather than internal RCA, screenshots, or logs; its later identity-related timing is an incident-specific endpoint rather than universal revocation latency. [Stytch orphan deletion f1](../sources/AI%20security%20and%20control/2026-10-15/Stytch%20postmortem%202023-02-23.md)
- Dabrowski and Mills model orphan VMs arising from lost creation confirmations and abandoned termination retries, which allow instances to persist on nodes. Their Koala evaluation is a 2011 discrete-event simulation informed by Eucalyptus and EC2, rather than a live deployment measurement of modern cloud termination guarantees. [VM orphan-control study f2](../sources/AI%20security%20and%20control/2026-10-15/VM%20Leakage%20and%20Orphan%20Control%20in%20Open-Source%20Clouds.md)

- AWS says it suspended specified public-facing Parler resources while retaining other services and the agreement. The resource-level account separates suspension from account termination and describes manual Trust and Safety decisions. [AWS response to Congress on Parler suspension f1](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20response%20to%20Congress%20on%20Parler%20suspension.md).
- cMCP's tutorial says a kill-switch trip blocks new admissions while existing calls finish or face drain-deadline cancellation. These untested gateway semantics do not prove cessation of downstream effects. [cMCP - Kill switch f1](../sources/AI%20infrastructure%20security/2026-10-17/cMCP%20-%20Kill%20switch.md).

- Chang and Zhou’s Nexus persists cancelled state for every tested task even when an unchecked handler executes all twelve stages. Stopping requires a handler cancellation check; arbitrary code and upstream model requests are not forcibly interrupted. [Nexus 2026 f2, v1](../sources/AI%20security%20and%20control/2026-11-05/Nexus%20-%20Live%20Revocation%20and%20Cooperative%20Cancellation.md)

## Views

## Contradictions

Differences in access, hardware, edition and tested endpoint prevent pooling these records into one security or failure rate.

## Key numbers

Numbers appear with their source, population and endpoint in Facts.

## Open questions

No directly matching existing Q-note was found in the shared knowledge filename search.

## Gaps

No reviewed record supplies a shared adversarial all-descendant/multi-provider cessation test or p95/p99 command-to-last-operation bound. Admission removal and completed status do not by themselves account for restart machinery, queues and already committed effects.

## Sources

- [Response to Congress Letter re Parler Suspension](../sources/AI%20infrastructure%20security/2026-10-17/AWS%20response%20to%20Congress%20on%20Parler%20suspension.md) · tier 1 · report · 2021
- [Frontier AI Risk Management Framework in Practice: A Risk Analysis Technical Report v1.5](../sources/AI%20infrastructure%20security/2026-10-20/Frontier%20AI%20Risk%20Management%20Framework%20in%20Practice%20-%20Risk%20Analysis%20Technical.md) · tier 1 · paper · 2026
- [Nexus: An Execution Fabric for AI Agents Across Cloud, Edge, and Devices](../sources/AI%20security%20and%20control/2026-11-05/Nexus%20-%20Live%20Revocation%20and%20Cooperative%20Cancellation.md) · tier 1 · paper · 2026
- [Canceling product subscriptions](../sources/AI%20security%20and%20control/2026-10-15/AWS%20Marketplace%20Cancellation%20-%20running%20ML%20endpoints%20require%20termination.md) · tier 2 · webpage · undated
- [Golem Network Security Review Update](../sources/AI%20infrastructure%20security/2026-10-12/Golem%20Network%20Security%20Review%20Update%20-%20Provider%20exclusion.md) · tier 2 · post · 2026
- [Google Compute Engine (GCE) issue impacting multiple dependent GCP services across zones](../sources/AI%20infrastructure%20security/2026-10-15/Google%20Compute%20Engine%20-%20Stuck%20Spot%20VM%20terminations%20May%202025.md) · tier 2 · report · 2025
- [Kubernetes Ghost Pods: Another Case Against Forced Killings](../sources/AI%20infrastructure%20security/2026-10-15/Kubernetes%20Ghost%20Pods%20-%20Deletion%20Is%20Not%20Verified%20Termination.md) · tier 2 · post · 2025
- [Lease Management](../sources/AI%20infrastructure%20security/2026-10-12/Akash%20Lease%20Management%20-%20Provider%20termination%20and%20cleanup.md) · tier 2 · webpage · undated
- [Model lifecycle](../sources/AI%20security%20and%20control/2026-10-15/Amazon%20Bedrock%20Model%20Lifecycle%20-%20EOL%20and%20continued%20access.md) · tier 2 · webpage · undated
- [Pod Lifecycle](../sources/AI%20infrastructure%20security/2026-10-12/Pod%20Lifecycle%20-%20Kubernetes.md) · tier 2 · webpage · undated
- [Running a Pre-exascale, Geographically Distributed, Multi-cloud Scientific Simulation](../sources/AI%20security%20and%20control/2026-10-15/Running%20a%20Pre-exascale%20Geographically%20Distributed%20Multi-cloud%20Scientific%20Simulation.md) · tier 2 · paper · 2020
- [Stytch postmortem 2023-02-23](../sources/AI%20security%20and%20control/2026-10-15/Stytch%20postmortem%202023-02-23.md) · tier 2 · post · 2023
- [VM Leakage and Orphan Control in Open-Source Clouds](../sources/AI%20security%20and%20control/2026-10-15/VM%20Leakage%20and%20Orphan%20Control%20in%20Open-Source%20Clouds.md) · tier 2 · paper · 2011
- [CronJob](../sources/AI%20infrastructure%20security/2026-10-12/CronJob%20-%20Kubernetes%20schedule%20suspension.md) · tier 3 · webpage · undated
- [How a requestor interacts with providers](../sources/AI%20infrastructure%20security/2026-10-12/Golem%20provider%20interaction%20-%20Agreement%20and%20VM%20termination.md) · tier 3 · webpage · undated
- [Workers Guide — Celery 5.6.3 documentation](../sources/AI%20infrastructure%20security/2026-10-14/Workers%20Guide%20%E2%80%94%20Celery%205.6.3%20documentation.md) · tier 3 · webpage · undated
- [Kill switch](../sources/AI%20infrastructure%20security/2026-10-17/cMCP%20-%20Kill%20switch.md) · tier 3 · webpage · undated
- [Lifetimes of a User-Spawn Process](../sources/AI%20infrastructure%20security/2026-10-20/Lifetimes%20of%20a%20User-Spawn%20Process.md) · tier 3 · webpage
- [A Fail-Closed Dead-Switch for Containing Autonomous AI Agents During Cyber-Capability Evaluations](../sources/AI%20security%20and%20control/2026-11-04/Dead-Switch%20-%20Requested%20Reset%20Is%20Not%20Verified%20Termination.md) · tier 2 · webpage · 2026
- [You Aborted the LLM Request. Did You Actually Stop the AI?](../sources/AI%20security%20and%20control/2026-11-04/You%20Aborted%20the%20LLM%20Request%20-%20Billing%20Is%20Not%20Termination%20Evidence.md) · tier 3 · article
