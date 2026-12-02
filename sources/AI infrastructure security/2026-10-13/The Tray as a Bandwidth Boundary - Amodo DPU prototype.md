---
type: source
kind: post
title: "The Tray as a Bandwidth Boundary"
author: ["Amodo Design"]
issued: 2026-03-16
publisher: "Amodo Design"
link: "https://amododesign.com/notes/2026-03-16-dpu-bandwidth-limiter/"
accessed: 2026-10-13
tier: 1
areas: ["AI infrastructure security"]
topics: ["Model-weight and datacentre security engineering", "Covert egress and cross-run channels from agent sandboxes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Tray as a Bandwidth Boundary

**Provenance.** Engineering note read by the parallel reader; root reopen failed. BlueField-3 tray-boundary prototype, found through targeted hardware-egress search.

**Who is behind it.** Designer reporting its own implementation; no independent adversarial evaluation or project budget.

## Facts
- BlueField-3 replaces host NIC; DPU Open vSwitch meters traffic, a separate controller sets limits and hardware IPsec protects links. "The DPU cannot be reconfigured by a compromised host." (What we built). As of March 2026; original implementation claim. ^f1
- Raw throughput 390 Gbps; "For encrypted throughput, we reached 193 Gbps." (The quest for 400 Gbps). Original prototype measurement, same date. ^f2

## Views
- Amodo leaves single-compromised-DPU resilience incompletely analyzed. The DPU OS/firmware/controller remain trusted. ^v1

## Summary
Library inference: the strongest value of this prototype is that it identifies a real enforcement boundary and the integration work needed to reach it. Moving a cap to a separately managed device can remove compromised-host authority over that cap. It does not establish immunity to compromise of the enforcement device itself. A procurement specification therefore needs to name both the protected host and the remaining trusted controller, firmware and operating system.

Acceptance tests should examine aggregate traffic over every route, configuration authority and behavior on failure or reset. Per-destination metering alone does not state the complete exfiltration budget; topology and alternate paths determine what a model can export in total. NVSwitch and management paths need their own account. Those are follow-up obligations, not tests this note establishes.

The reported implementation used vendor debugging and a custom OFED/BFB patch after SKU, firmware and service problems. This is evidence of integration dependency on the accelerator-network supplier, rather than an elapsed project duration. The two throughput measurements are useful sizing data: our division gives encrypted throughput at about 49.5% of raw throughput. Future staffing and schedule estimates should distinguish that measurement from the vendor's qualitative performance language. This work demonstrates a component prototype; it supplies no production delivery commitment, complete OC5 evaluation, or costed plan for a frontier deployment.

## Key numbers
- 390 Gbps raw; 193 Gbps encrypted (f2); ratio 49.5% is our arithmetic.

## Methods and limits
Vendor demonstration. Total elapsed time, costs and failure-test coverage undisclosed. Enforcement is hardware-backed but still software/firmware dependent. No immutable physical cap established.
