---
type: source
kind: webpage
title: "Verify Google connections to the GKE control plane"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/kubernetes-engine/docs/how-to/verify-google-connections-control-plane"
accessed: 2026-10-15
license: "CC BY 4.0; code samples Apache 2.0"
tier: 1
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Verify Google connections to the GKE control plane
**Provenance.** Official GKE security guide found while searching for concrete completeness tests; fetched and read, revision 2026-10-13.

**Who is behind it.** Google describes a customer-run procedure. It is not a published account of a customer executing it during an incident.

## Facts

- "GKE control plane authority" is a GA feature restricted to eligible customers (opening note); control-plane access logs require version "1.31.1-gke.1846000 or later" (Requirements). As of 2026-10-15; original prerequisites. ^f1
- Additional network-connection and SSH event logs go to the "_Default bucket" (Control plane access logs). Same date; original. Customers must enable the feature and relevant logging components. ^f2
- "Every Access Transparency log should have a corresponding control plane connection log and one or more SSH logs" (Perform verification checks). Same date; original procedure for SSH access to the control plane. ^f3
- The reverse checks seek AT records in a "15-minute window" before each SSH event and a "5-minute window" before each connection event (Perform verification checks). Same date; original matching tolerances. They also compare accessApprovals with request history and optionally validate its signature. ^f4
- With authority enabled, provider SSH access is "non-interactive" and each connection runs one authorized command (Control plane access logs). Same date; original. Command-level visibility requires separate Augmented Access Approval/Transparency enrollment. ^f5

## Views

- Google offers this as optional additional verification, not a prerequisite to securing the control plane; no sensitivity, false-positive rate or discrepancy results are given. ^v1

## Summary

This is the clearest documented operational cross-check located in the run. A customer can compare an administrative-access feed with separate network and SSH telemetry from the instances hosting its managed control plane. Checking both directions matters: a transparency event should correspond to a connection/session, and a connection/session should have a justifying access event. Matching the approval identifier adds a third record class, with signatures available for the authorization object.

The method can expose disagreement between Google's own logging paths. It is substantially more concrete than merely exporting the access feed into a SIEM. The documentation describes addresses, ports, protocol, instance and cluster identifiers in connection records; SSH records cover accepted keys, session opening/closure, status changes and failures. That gives investigators a technical event trail against which to compare support explanations.

**Library inference.** These are still Google-generated records, so their agreement does not independently prove coverage against a provider able to manipulate every producing path. A credible audit should separately test their independence, failure behavior, and configuration history. This guide provides a procedure, not evidence of a completed customer or auditor incident test. Its eligibility, version and logging prerequisites also prevent treating it as universal Google Cloud coverage. Because these extra records are in _Default, preserve them under an appropriate retention/export policy rather than assuming the special retention of ordinary AT records applies.

## Key numbers

- Minimum GKE version: 1.31.1-gke.1846000 (Requirements; ^f1).
- SSH-to-AT matching window: 15 minutes; connection-to-AT: 5 minutes (Perform verification checks; ^f4).

## Methods and limits

Documentation read without a cluster, credentials, test connections or customer logs. No independently witnessed completeness or incident outcome established.
