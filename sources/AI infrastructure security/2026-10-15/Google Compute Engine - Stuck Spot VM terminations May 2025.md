---
type: "source"
kind: "report"
title: "Google Compute Engine (GCE) issue impacting multiple dependent GCP services across zones"
author: ["Google Cloud"]
issued: "2025-05-27"
publisher: "Google Cloud Service Health"
link: "https://status.cloud.google.com/incidents/SXRPpPwx2RZ5VHjTwFLx"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Cloud cancellation and workload termination"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
imported-from: "inbox/dot escher 2026-10-15/Google Compute Engine issue impacting multiple dependent GCP services across zones.md"
status: unreviewed
standing: noncanonical
---

# Google Compute Engine (GCE) issue impacting multiple dependent GCP services across zones

## Provenance
Final Google Cloud incident report dated 2025-05-27, with earlier updates retained on the same page. Supplied as an Escher draft; parallel reader checked final report and timeline, and importer re-read the root-cause/impact passages. Page metadata supplies the date and organization.

## Who is behind it
Google describes its own control-plane failure, with access to operations and incentives to limit reputational harm. No independent incident audit or instance-level telemetry was inspected.

## Facts
- The report gives "8 hours, 42 minutes" of disruption on 19–20 May 2025 (Summary). Original operator account, as of 2025-05-27. ^f1
- A configuration change disabled state reporting; preempted Spot VMs "failed to complete termination" and accumulated in a backlog (Root Cause). Original operator diagnosis, as of 2025-05-27; the exact number is not supplied. ^f2
- Stuck terminating instances were not billed, while "running virtual machines and the data plane were not impacted" (Detailed Description of Impact). Original operator account, as of 2025-05-27; a stuck status does not establish ongoing execution. ^f3
- The rollback completed at 03:55 US/Pacific on May 20, while the page records 05:05 as incident end and latency "returned to normal by 05:15 US/Pacific" (Remediation; Detailed Description; incident header). Original chronology, as of 2025-05-27; these endpoints differ. ^f4

## Views
- Google promises better monitoring of Spot VM deletion workflows and audits of rollout safeguards (Remediation and Prevention), reasoning that this change bypassed intended safety checks and created scalability/backlog problems. The page records planned action rather than completed, independently tested prevention; confidence is unquantified. ^v1

## Summary
A configuration change caused preempting Spot VMs to accumulate in a termination state instead of completing their normal workflow. The resulting backlog degraded control-plane operations, including creation, modification and deletion. Downstream services that depended on GCE also experienced latency and timeouts. The report explicitly says running VMs and the data plane were unaffected, and that customers were not charged for the stuck instances.

The failure is evidence that termination workflows can fail at the control-plane layer. It does not show that a workload continued computing after a successful stop, nor establish that the provider had lost the physical ability to halt it. Those stronger interpretations require execution-state traces the report does not supply. No affected-instance denominator or independent completion census appears in the inspected account.

The timeline also separates alerting, rollback, recorded incident closure and return to normal latency. Treating one timestamp as the duration of every affected operation would obscure the backlog and recovery phases. Google's proposed monitoring and rollout changes are useful leads for evaluating operational assurance, but the incident page does not document their completion or adversarial validation.

## Key numbers
- Disruption: 8 h 42 min (Summary; f1).
- Alert: May 19, 21:08; rollback complete: May 20, 03:55; recorded end 05:05; latency normal by 05:15, all US/Pacific (Remediation/impact/header; f4).

## Methods and limits
Provider retrospective, not a controlled experiment. No exact instance N, terminating-state execution trace, adversarial workload, independently verified resource release or completed-prevention assessment. Timeline clocks are US/Pacific, not UTC.
