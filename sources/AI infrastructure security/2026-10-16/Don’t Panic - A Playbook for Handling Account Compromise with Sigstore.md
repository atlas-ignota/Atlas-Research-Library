---
type: "source"
kind: "post"
title: "Don’t Panic: A Playbook for Handling Account Compromise with Sigstore"
author: ["Newman, Zachary"]
issued: 2022-04-25
publisher: "Sigstore Blog"
link: "https://blog.sigstore.dev/dont-panic-a-playbook-for-handling-account-compromise-with-sigstore-ee299dca5144/"
original: "https://blog.sigstore.dev/dont-panic-a-playbook-for-handling-account-compromise-with-sigstore-ee299dca5144/"
accessed: 2026-10-16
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

# Don’t Panic: A Playbook for Handling Account Compromise with Sigstore

## Provenance
Original post imported from Escher's 2026-10-16 draft. The importer independently checked the two factual passages below and the available bibliographic metadata against the original; other analysis is adapted from the draft. Selected passages were reread, not a full independent replication. Read edition: https://blog.sigstore.dev/dont-panic-a-playbook-for-handling-account-compromise-with-sigstore-ee299dca5144/.

## Who is behind it
Project-hosted practitioner guidance advocates Sigstore, not an independent incident evaluation.

## Facts

- Worked ECS example changes identity allowlist and redeploys the policy template; it is guidance, not observed fleet execution. Exact wording: "redeploy the CloudFormation template" (Step1: Block the attacker). As of 2022-04-25 guidance; Original source’s study, design or operational account; not independently replicated. ^f1
- Policy withdrawal does not itself replace malicious images already running; author proposes known-good rebuilding/redeployment. Exact wording: "might still be running" (Step2: Repair). As of 2022-04-25 guidance; Original source’s study, design or operational account; not independently replicated. ^f2

## Views

- Newman recommends identity-centered admission policies and post-incident repair: useful workflow guidance, not validated operational assurance (Steps 1–2). No numerical confidence in these recommendations was established by this import. ^v1

## Summary
Newman's Sigstore playbook separates blocking a compromised signing identity from repairing software that has already been admitted. The worked infrastructure example requires deploying a changed admission policy, then identifying and replacing potentially malicious running images. Artifact-specific blocking is another distinct step when later reuse must be prevented. This is practitioner guidance rather than an account of a measured fleet incident. Its usefulness lies in making response dependencies explicit: an updated issuer-side decision must reach a verifier, and admission changes do not automatically replace existing workloads. The example assumes an admission controller that can be reliably deployed. It supplies no general bound on policy propagation, independent cessation checks or completeness of the affected workload inventory.

## Key numbers

- No measured fleet size, propagation delay or independent cessation denominator is supplied. Steps1–2 describe policy deployment followed by separate runtime repair.

## Methods and limits
Worked guidance, not a measured fleet-revocation exercise. Rekor example data are simulated; no propagation latency, cache/offline denominator or independent cessation measurement (Step 3; Conclusion).
