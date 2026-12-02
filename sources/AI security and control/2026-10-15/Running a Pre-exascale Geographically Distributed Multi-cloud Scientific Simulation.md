---
type: "source"
kind: "paper"
title: "Running a Pre-exascale, Geographically Distributed, Multi-cloud Scientific Simulation"
author: ["Sfiligoi, Igor","Würthwein, Frank","Riedel, Benedikt","Schultz, David"]
issued: 2020
publisher: "Lecture Notes in Computer Science"
link: "http://dx.doi.org/10.1007/978-3-030-50743-5_2"
doi: "10.1007/978-3-030-50743-5_2"
arxiv: "2002.06667"
read-edition-link: "https://arxiv.org/pdf/2002.06667"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control","Cyber and infrastructure resilience"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
imported-from: "inbox/dot escher 2026-10-15/Running a Pre-exascale, Geographically Distributed, Multi-cloud Scientific Simulation.md"
status: unreviewed
standing: noncanonical
---

# Running a Pre-exascale, Geographically Distributed, Multi-cloud Scientific Simulation

## Provenance
Escher candidate checked in the author preprint on arXiv; DOI helper matched the later Springer chapter. Parallel reader inspected setup, shutdown/results and conclusions; importer re-read the relevant prose. Published-version changes and figures were not compared. Use the DOI's 2020 publication metadata, with the inspected preprint distinguished as the read edition.

## Who is behind it
UC San Diego and University of Wisconsin–Madison operators report their own deployment, partly NSF funded (Acknowledgements, p.18). Direct operational knowledge supports the narrative, with a scalability-success framing and no independent complete-resource census.

## Facts
- The deployment "peaked at about 51.5k GPU jobs running" (§3.3, p.11). Original reported deployment, 2020 preprint; jobs are not interchangeable with physical machines. ^f1
- Controlled shutdown deliberately let "the already running GPU jobs run to completion" (§3.2, p.9), lasting about an hour and a half (§3.3, pp.10–11). Original reported cooperative drain, 2020. ^f2
- Deprovisioning attempts caused APIs to start extra instances; "There were thousands of such instances", ultimately requiring manual web-portal cleanup (§3.2, p.10). Original operator account, 2020; exact N and providers/regions were not disclosed. ^f3
- The text describes groups that "automatically replace a terminated instance with a new one" (§3.2, p.10), after calling them Unmanaged Instance Groups on p.9. Original historical account, 2020; that naming conflict is retained, without turning it into current API guidance. ^f4
- The Azure guest-shutdown explanation says users will "still be charged" (§3.2, p.10), repeating the cited Microsoft 2014 stop-versus-deallocate post (ref.12, p.18). The cited original was not read here. This is a historical billing-semantics claim, not a measured 2020 cessation latency. ^f5

## Views
- Sfiligoi and colleagues recommend tools for rapid detection and cleanup of unexpected instances after this experience (§3.2). Their reasoning is the unanticipated manual cleanup and cost; they do not quantify the benefit of a later implementation or state calibrated confidence. ^v1

## Summary
The authors assembled a large distributed scientific simulation across cloud providers, reaching about 51,500 concurrent GPU jobs. The shutdown was designed as a cooperative drain: remove pending work, let already running GPU work finish, then deprovision the corresponding instances. Its approximately ninety-minute duration is therefore a chosen operational sequence, not an emergency stop or adversarial revocation benchmark.

Provisioning abstractions and billing states complicated cleanup. The paper describes automatic instance replacement after termination, guest shutdown that did not stop equivalent charges, and failed deprovisioning that unexpectedly created extra instances. Thousands required manual portal actions. This establishes a concrete historical orchestration failure mode, while leaving the exact failed-instance count and providers undisclosed. The text's own unmanaged-group label conflicts with its described replacement behavior, so the account should not be treated as contemporary provider documentation.

The paper's scale and practical cleanup experience make it useful for considering AI compute cessation. Its evidentiary endpoint remains narrower: operators report a cooperative workload drain and troubleshooting episode, without an independent audit proving that every runnable instance and replacement route had ceased. Billing cessation, GPU work completion, resource teardown and restart prevention require separate records. The imported note also distinguishes the authors' own observations from the older Microsoft billing explanation they cite.

## Key numbers
- Approximately 51.5k concurrent GPU jobs (§3.3; f1).
- Controlled drain: about 1.5 hours (§3.3; f2).
- Unexpected instances: thousands, without exact denominator (§3.2; f3).

## Methods and limits
Retrospective large-scale scientific deployment report. No importer code execution, figure inspection, hostile workload test, exact failed-instance census or independently established complete-cessation endpoint. Provider identities for the faulty regions are withheld by the authors; none are inferred here.
