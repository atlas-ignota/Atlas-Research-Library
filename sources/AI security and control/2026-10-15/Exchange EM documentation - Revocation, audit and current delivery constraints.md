---
type: source
kind: webpage
title: "Exchange Emergency Mitigation (EM) service"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["Emergency provider interventions and customer authorization"]
found-by: "codex-2"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Exchange Emergency Mitigation (EM) service

**Provenance.** Read the live product documentation, last updated July 14, 2026. Found from the launch article; this is a separate maintained manual. Historical claims are checked against [[Exchange Emergency Mitigation - Launch, defaults and license acceptance 2021]].

**Who is behind it.** Microsoft documents its own administrative interface. Strong evidence for stated supported behavior; not proof that the service reached every eligible host or that the same instructions existed in 2021.

## Facts
- Microsoft calls use "optional"; the organization and server MitigationsEnabled settings default to true (introduction; Disable automatic mitigation). As of 2026-07-14; original specification. The manual warns the organization setting becomes true when its first server is upgraded to the September 2021-or-later CU. ^f1
- Automatic actions can disable an Exchange service or app pool; packages are a "signed XML file" with issuer, extended-key-usage and chain checks (Mitigations; How it works). As of that revision; original specification. ^f2
- A block "doesn't automatically remove" the applied mitigation (Block or remove mitigations). As of that revision; original specification. Admins must reverse its actual effects, and some server-level rules survive a CU upgrade. ^f3
- Application-event records and a local service log track attempts/errors; the admin-audit log records "enabling and disabling" automatic mitigation (Audit and logging). As of that revision; original specification. Outbound OCS, revocation and certificate-trust connectivity are prerequisites, and TLS interception can break validation. ^f4

## Views
- Microsoft recommends keeping automatic certificate trust maintenance and necessary endpoints reachable (Connectivity). Its mitigation lifecycle still leaves final patching and cleanup to the customer. No confidence level or field success rate is provided. ^v1

## Summary
The customer has several different controls: an organization-wide permission gate, a server gate, an individual mitigation blocklist, and manual removal of already-applied changes. These controls answer different questions and should not be conflated. An opt-out stops later automatic application; it is not a rollback.

The installation transition is itself consequential: the documented organization-wide default is set to true when the first server is upgraded. A fleet operator should check the final effective configuration, rather than infer it from a prior preference or an installer telemetry choice. Signed XML packages are fetched by a local service, so a stopped service, blocked endpoint, certificate problem or offline host can defeat central publication. The hourly cycle describes intended retry behavior, not a guaranteed maximum delivery time.

The current repository lists the heartbeat and named M1/M2 mitigations, including a 2026 entry. Those later entries were not used to reconstruct the 2021 service launch. The manual supplies mechanisms for inspection and reversal, but no independently measured receipt denominator, failed-host share, or restoration objective.

## Key numbers
- One-hour recurring checks; ten minutes after restart (How it works; Reapply a mitigation).
- Events 1005/1006 for successful actions; 1008 for errors (Audit and logging; f4).

## Methods and limits
Live 2026 documentation with no executed contract and no archived 2021 edition. The organization-default warning is reported as current documented behavior, not a measured historical mass override.
