---
type: source
kind: report
title: "Technical Position Paper on Confidential Computing"
author: ["French Cybersecurity Agency (ANSSI)"]
issued: 2025-10-01
publisher: "Agence nationale de la sécurité des systèmes d’information (ANSSI)"
link: "https://messervices.cyber.gouv.fr/guides/en-technical-position-paper-confidential-computing"
original: "https://messervices.cyber.gouv.fr/documents-guides/anssi-technical-position-paper-coco-v1.0.pdf"
edition: "Version 1.0; report dated October 1, 2025; official landing published October 17, 2025"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "dot escher"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://messervices.cyber.gouv.fr/documents-guides/anssi-technical-position-paper-coco-v1.0.pdf"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/ANSSI Confidential Computing - Separate Custody Is Not Seizure Resistance.md"
---

# Separate custody is not seizure resistance

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-a.json.

Version 1.0 substantive text read, pp.1–12. Report dated October 1, 2025; official landing published October 17.

## Who is behind it

France’s national cybersecurity agency provides a technically grounded security position, not an independent product certification. Institutional authority strengthens threat-model scrutiny, not empirical proof of universal failure.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Physical attacks and manufacturer/supply-chain attackers, including state-level actors, are "explicitly out-of-scope" of the discussed security assumptions (p.7). ^f1

- ANSSI says secret providers must "only release the secrets after attestation verification" of manufacturer and user-provided TCBs (p.9). ^f2

- Separating secret provision from the cloud provider introduces joint availability dependencies; "Bring Your Own Key" still requires provider trust (p.10). ^f3

## Views and limits

Analyst assessment: useful counterweight to vendor assurances, but a 2025 position synthesizing vulnerabilities, not a fleet experiment. Its cloud-maturity and certification claims are dated. It neither demonstrates multiparty runtime revocation nor establishes legal immunity. ^v1

## Summary

Physical attacks and manufacturer/supply-chain attackers, including state-level actors, are explicitly out-of-scope of the discussed security assumptions (p.7). ANSSI says secret providers must only release the secrets after attestation verification of manufacturer and user-provided TCBs (p.9). Analyst assessment: useful counterweight to vendor assurances, but a 2025 position synthesizing vulnerabilities, not a fleet experiment. Its cloud-maturity and certification claims are dated. It neither demonstrates multiparty runtime revocation nor establishes legal immunity.

## Methods and limits

Analyst assessment: useful counterweight to vendor assurances, but a 2025 position synthesizing vulnerabilities, not a fleet experiment. Its cloud-maturity and certification claims are dated. It neither demonstrates multiparty runtime revocation nor establishes legal immunity.
