---
type: "source"
kind: "webpage"
title: "Microsoft recommended driver block rules"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules"
original: "https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules"
edition: "Living documentation; visible update date, not initial publication date"
accessed: 2026-10-16
updated: 2026-05-04
tier: 2
areas: ["AI infrastructure security","Cyber and infrastructure resilience"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: "unknown"
status: "unreviewed"
standing: "noncanonical"
---

# Microsoft recommended driver block rules

## Provenance
Original webpage imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules.

## Who is behind it
Microsoft documents its own Windows enforcement behavior. Authoritative product guidance, not independent testing.

## Facts

- Microsoft instructs checking event 3099 with PolicyNameBuffer/PolicyIdBuffer matching XML Name/ID as policy application check. Exact wording: "policy was successfully applied" (Steps to download and apply the vulnerable driver blocklist binary). As of page updated 2026-05-04, read 2026-10-16; accessed2026-10-16; Original source’s study, design or operational account; not independently replicated. ^f1
- Already-running vulnerable drivers require reboot to be blocked; activating a policy without reboot does not stop processes. Exact wording: "Running processes aren't stopped" (Same section, final Note). As of page updated 2026-05-04, read 2026-10-16; accessed2026-10-16; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Microsoft recommends explicit allowlisting where feasible, otherwise describing the blocklist as important protection (Introduction). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Microsoft documents the relationship between driver block rules, policy activation and already-running code. An event that confirms a policy was applied is an installation-state signal; it does not by itself demonstrate that an existing process has stopped. The reboot requirement in the checked passage makes that distinction explicit. The documentation also describes compatibility tradeoffs and differences between distributed rule sets. These are authoritative statements of product semantics, not measurements of actual fleet uptake or propagation. A response process drawing an analogy to model signing should therefore retain separate evidence for policy delivery, later admission denial and cessation of running workloads. This page does not prove those outcomes for a different runtime or an adversarially administered host.

## Key numbers

- Event3099 is the documented policy-application check (Steps to download and apply). No elapsed fleet propagation or process-cessation distribution is measured.

## Methods and limits
Provider-documented semantics, not measured propagation, fleet adoption or adversarial termination. Policy activation does not establish cessation; compatibility and Windows-version caveats apply.
