---
type: source
kind: webpage
title: "Vouch"
author: ["Hashimoto, Mitchell", "Vouch contributors"]
publisher: "GitHub"
link: "https://github.com/mitchellh/vouch/blob/main/README.md"
original: "https://github.com/mitchellh/vouch/blob/main/README.md"
edition: "Undated main README; blob 151b5a916e744300386985ebe6de9018e17552a6"
accessed: 2026-10-15
tier: 3
areas: ["AI security and control", "AI infrastructure security"]
topics: ["Governance of AI contributions to open-source software"]
found-by: "dot escher"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://github.com/mitchellh/vouch/blob/main/README.md"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Vouch - Explicit Contributor Trust Is Not Code Assurance.md"
---

# Contributor gates are not code assurance

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Complete README snapshot read; implementation, FAQ and cookbook uninspected. Yang et al.’s bibliography/lane lead.

## Who is behind it

Hashimoto and project contributors describing their own trust-management system; maintainer-workload perspective.

## Facts

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- README calls Vouch an "experimental system" in use by Ghostty (opening warning); deployment is self-reported. ^f1

- Admission policy and consequences are "fully up to the project" (Who is Vouched?). ^f2

- Issue/PR actions exempt "Bots and collaborators with write access" from vouch checks (Usage → GitHub). Automatic closing is optional, not universal. ^f3

## Views and limits

The maintainer argues AI-generated plausible contributions weaken effort-based screening and motivates explicit community trust (Why?). No controlled quality, security or workload evaluation is reported. The documented flat-file list records vouch/denounce decisions, not content-level evidence or a cryptographic correctness guarantee. ^v1
