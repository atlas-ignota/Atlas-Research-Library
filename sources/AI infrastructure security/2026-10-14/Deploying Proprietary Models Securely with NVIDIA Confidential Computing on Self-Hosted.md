---
type: "source"
kind: "webpage"
title: "Deploying Proprietary Models Securely with NVIDIA Confidential Computing on Self-Hosted Virtual Machines"
author: ["NVIDIA"]
publisher: "NVIDIA"
link: "https://docs.nvidia.com/enterprise-reference-architectures/deploying-proprietary-models-confidential-compute-self-hosted-vms/latest/appendix-e.html"
accessed: "2026-10-14"
tier: 2
areas: ["AI infrastructure security"]
topics: ["GPU runtime freezing and state preservation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Deploying Proprietary Models Securely with NVIDIA Confidential Computing on Self-Hosted Virtual Machines

## Provenance

Imported from `dot escher 2026-10-14/NVIDIA Confidential Model Deployment - Lifecycle and Acceptance Test Boundaries.md`. Two quoted fact blocks were checked against [NVIDIA living reference architecture, updated 2026-06-04](https://docs.nvidia.com/enterprise-reference-architectures/deploying-proprietary-models-confidential-compute-self-hosted-vms/latest/appendix-e.html). The importer read the cited passages.

## Who is behind it

NVIDIA documents its own ecosystem and a Canonical/Fortanix reference implementation. It has strong authority on intended integration and a vendor interest; the documentation is not independent red-team validation.

## Facts

- The disabled-key acceptance criterion is "Model decryption fails during boot or startup" (Appendix E, Table 17). As of the June 4, 2026 update; original vendor requirement, not a published result from a completed acceptance test. ^f1

- Emergency disablement "Stops key release" (Appendix D, Table 15), with authorization, audit and recovery procedures. As of the same update; original prescription. [Appendix D](https://docs.nvidia.com/enterprise-reference-architectures/deploying-proprietary-models-confidential-compute-self-hosted-vms/latest/appendix-d.html). ^f2

## Views

NVIDIA recommends controlled changes, explicit emergency authority and positive and negative acceptance tests. The reasoning is that changes to measured components alter the approved release boundary. These are procedural requirements; the inspected pages provide no measured failure rate or cessation latency. ^v1

## Summary

The inspected architecture chapters turn confidential-model deployment into an operational acceptance and change-control problem. Appendix E lists expected behavior under failed attestation, incorrect images or launch conditions, missing evidence, key-service outages and disabled keys. These rows specify what an installation should demonstrate and what evidence to retain; they are not reported results showing that a fleet passed those tests.

Appendix D ties lifecycle changes to approval and remeasurement, including emergency control over future key release. The disabled-key row in Appendix E checks failure to decrypt during boot or startup. That endpoint is useful but limited: it does not establish what happens to a model already decrypted in memory, to in-flight computation or to external effects after a revocation. A separate measured stopping endpoint would be needed for that assurance claim.

The operations chapter requires health and attestation telemetry while keeping prompts, outputs, keys and other payloads out of routine traces. Break-glass recovery may relaunch a confidential VM, but changed measurements must be reviewed before production key release resumes. The limitations chapter states that the Canonical/Fortanix VM reference implementation still requires custom orchestration for scale-out. These chapters offer specific acceptance criteria and ownership questions, while leaving runtime cessation and fleet integration to be demonstrated by an actual deployment.

## Key numbers

- No cessation-latency, fleet-coverage or effectiveness measurement is supplied by the inspected acceptance and change-control tables. Their startup/key-release endpoints are recorded in Facts 1–2.

## Methods and limits

- Vendor reference architecture and requirements; no acceptance tests were executed by the importer.
- Startup decryption denial is distinct from cessation of already-running computation. Operational and limitations chapters supplement the two retained fact blocks.

## Availability and administrator boundaries — 2026-10-15 — codex-1 — gpt-6 (Codex)

### Provenance
Read the complete [Trust & Threat Model chapter](https://docs.nvidia.com/enterprise-reference-architectures/deploying-proprietary-models-confidential-compute-self-hosted-vms/latest/trust-and-threat-model.html), last updated June 4, 2026, in a fresh fetch-source retrieval and parallel reading. Same reference architecture; no duplicate source note.

### Facts
- Platform operators retain availability authority: "power the box off", "block the network", or refuse VM launch (closing paragraph). As of June 2026; original vendor threat-model declaration, not measured response reliability. ^f-c1-20261015-oob-1
- Exclusions include "vulnerable inference code" and "a compromised attestation or key-release administrator" (closing paragraph). Same date; original stated scope. Table 5 separates platform operation from key-release authority. ^f-c1-20261015-oob-2

### Views
Library inference: a confidential workload can remain externally stoppable even when its plaintext is inaccessible to the platform operator. That supports the architectural possibility of containment, conditional on keeping the responder's controller and credentials independent of the compromised party. It does not establish availability of those controls to an outside responder or survival after controller compromise. ^v-c1-20261015-oob-1
