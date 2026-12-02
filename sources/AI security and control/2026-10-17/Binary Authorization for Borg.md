---
type: source
kind: report
title: "Binary Authorization for Borg"
author: ["Google Cloud"]
publisher: "Google Cloud"
link: "https://docs.cloud.google.com/docs/security/binary-authorization-for-borg?hl=en"
accessed: 2026-10-17
license: "CC BY 4.0"
tier: 1
areas: ["AI security and control"]
topics: ["Institutional design for meaningful human oversight"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Binary Authorization for Borg

**Provenance.** Official Google security whitepaper, found from the book and a targeted search. Read the English article in full. Its substantive edition says September 2026; the generated footer says October 13, 2026. Those are revision statements, not an original publication date. Earlier editions and the 2020 book concern the same deployment-control lineage, not independent demonstrations.

**Who is behind it.** Google describes its own production infrastructure. Direct engineering knowledge with vendor and reputational interests; no outside test or operational exceptions dataset accompanies the claims.

## Facts

- The default source process “requires review and approval from at least one engineer other than the author” (Step 1: Code review). As of substantive September 2026 edition; original provider claim. System owners must approve modifications. Imported third-party code does not necessarily have equivalent review for each upstream change. ^f1
- The policy covers runtime configuration: “command-line flag values, arguments, and parameters can't be modified without review” (Service-specific policy). Same edition; original claim. Policy modification is itself reviewed code. Services without sensitive data, or with approved exceptions, can have weaker policies, including disabling BAB. ^f2
- The admission check applies even to otherwise authorized deployers; continuous verification checks already deployed jobs “regardless of its enforcement mode at deployment time” (Deploy-time enforcement; Continuous verification). Same edition; original architecture claim. Monitoring therefore includes emergency deployments; it does not mean that they were blocked initially. ^f3
- Emergency deployment can use an “emergency response flag”; requesters supply a justification. BAB records a code snapshot reference and alerts both centralized security and the identity-owning team (Emergency response procedures). Same edition; original implementation description. No second-person preapproval of this override is specified. ^f4
- The article identifies “iterative development of machine learning code and high-frequency data analysis” as cases with alternative controls compensating for human review (BAB in other environments). Same edition; original scope qualification. The alternative controls are not detailed there. ^f5
- Auditability requires retaining human-readable sources “for at least 18 months” even when the code is not submitted (Service-specific policy). Same edition; original retention requirement, not an approval or exception-use count. ^f6

## Views

- Google argues that reviewed source, verifiable builds, service identities, deployment-time enforcement and continuous verification together reduce unilateral insider access. It recommends staged adoption, a homogeneous pipeline, explicit service policies and accountable product-group owners (Benefits; Adopt similar controls). This is a design rationale and implementation lesson, not a measured compromise reduction. ^v1

## Summary

BAB ties the right to run as a sensitive service identity to properties of the artifact and configuration, rather than relying only on who submits a deployment. A signed build provenance links deployed bytes to retained human-readable sources; service-specific policies establish the required review and submission properties. Policies and deployment configuration are also subject to review. Borg’s admission decision controls whether a job can start, while continuous verification provides an additional record and alert surface during the job’s lifetime.

The paper distinguishes defaults from coverage. It says all Borg services must configure a policy, while development workloads without sensitive access and approved exceptional services may use weaker rules. Emergency procedures deliberately permit deployments that have not followed ordinary review or verified-build paths, subject to justification, snapshot recording and notifications. Some ML and high-frequency analysis work uses unspecified compensating controls. These boundaries matter as much as the ordinary two-person rule.

No counts of emergency flags, approved exemptions, noncompliant runtime jobs, rejected changes or improper overrides are supplied. The design claims cannot be converted into a rate of safeguard bypass. The document is a current provider account; the 2020 book separately records the earlier implementation and its engineering reasoning.

## Key numbers

- At least one reviewer distinct from the author (Step 1; ^f1).
- Human-readable sources retained at least 18 months (Service-specific policy; ^f6). This is an auditability rule, not an approval or exception rate.

## Methods and limits

Full current English document read; no private conformance dashboard, log sample or assessment obtained. Alternative ML controls and the exact authorization for an emergency flag are unspecified. Do not transfer this internal BAB design to the separate customer-facing Binary Authorization product.
