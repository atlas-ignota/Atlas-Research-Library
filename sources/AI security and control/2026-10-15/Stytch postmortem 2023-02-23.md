---
type: "source"
kind: "post"
title: "Stytch postmortem 2023-02-23"
author: ["Lim, Edwin","Harary, Ovadia"]
issued: "2023-03-17"
publisher: "Stytch"
link: "https://stytch.com/blog/stytch-postmortem-2023-02-23/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
imported-from: "inbox/dot escher 2026-10-15/Stytch postmortem 2023-02-23.md"
status: unreviewed
standing: noncanonical
---

# Stytch postmortem 2023-02-23

## Provenance
Public Stytch engineering post, supplied as an Escher draft. Parallel reader inspected the complete article; importer re-read deletion-policy, identity and incident-duration passages. The linked internal RCA, screenshots and underlying logs were not inspected. Metadata comes from the article header/byline.

## Who is behind it
Stytch engineers Edwin Lim and Ovadia Harary explain their own outage with operational knowledge and reputational incentives. Their description of AWS's later confirmation is secondhand; no provider-authored confirmation was separately read.

## Facts
- Crossplane's "orphan deletion policy" meant deleting its Kubernetes resource did not remove the provider resource, requiring manual AWS actions (Root cause). Original operator account of 2023-02-23. ^f1
- The production instance profile was deleted at 14:50 UTC; the first production node reached "Ready:Unknown" at 20:13 UTC (Root cause; Unhealthy nodes). Original incident times, 2023-02-23. The derived 5 h 23 min interval is specific to this incident and endpoint, not universal revocation latency. ^f2
- Recreated identity used a "randomly generated name" incompatible with Karpenter's expected profile reference, preventing new-node launch (Root cause). Original operator diagnosis, 2023-02-23. ^f3
- The Live API outage lasted "14 minutes"; Dashboard and frontend SDK outages lasted 17 minutes (opening and timeline). Original operator account, 2023-02-23; application endpoints had different recovery times. ^f4

## Views
- Lim and Harary emphasize shared identity dependencies and delayed effects as important lessons (AWS improvements and learnings). Their chronology supports that mechanism, but no controlled estimate or calibrated confidence is supplied. ^v1

## Summary
An infrastructure cleanup removed an instance-profile dependency shared by different node-management paths. Crossplane's configured orphan behavior meant deleting orchestration resources did not automatically delete all cloud resources, so engineers also worked in the provider console. Crossplane then recreated an identity under a new random name, incompatible with the Karpenter configuration that needed to launch replacements.

The operational effects emerged over hours. The first recorded unhealthy production node came five hours and twenty-three minutes after profile deletion; an unhealthy-node status is a narrower endpoint than proof that every workload stopped. The eventual Live API outage lasted fourteen minutes, while other customer-facing surfaces recovered on different clocks. The post's top-level alert timeline and detailed narrative also differ, giving 20:48 and 20:44 respectively; this note does not silently select one.

This is useful evidence that deletion of configuration, identity dependencies and cloud resources can have delayed and nonuniform consequences. It does not establish a general revocation timing bound, a complete workload census or an adversarial shutdown protocol. The account is the operator's retrospective; its cited provider explanation was not independently inspected here, and the internal RCA and raw telemetry remain outside the reading scope.

## Key numbers
- Profile deletion to first Ready:Unknown production node: 14:50–20:13 UTC, derived 5 h 23 min (f2).
- Live API outage 14 min; SDK/Dashboard 17 min each (opening/timeline; f4).

## Methods and limits
Single accidental-outage reconstruction. No node denominator, independent recovery audit, raw-log examination or measured universal cessation latency. Keep the source's alert-time discrepancy and secondhand provider explanation explicit.
