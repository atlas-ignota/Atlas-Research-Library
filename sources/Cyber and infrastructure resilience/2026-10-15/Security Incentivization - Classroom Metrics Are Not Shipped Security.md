---
type: source
kind: paper
title: "Security Incentivization: An Empirical Study of how Micropayments Impact Code Security"
author: ["Rass, Stefan", "Pinzger, Martin", "Alexandrowicz, Rainer W.", "Sengstbratl, Georg", "Glock, Johann", "Lercher, Alexander", "Oraze, Fabian", "Wedenig, Christoph"]
issued: 2026-05-13
publisher: "arXiv"
link: "http://arxiv.org/abs/2605.13100"
original: "https://arxiv.org/html/2605.13100v1"
doi: "10.48550/arXiv.2605.13100"
arxiv: "2605.13100"
edition: "arXiv v1; registry submitted May 13, 2026; PDF displays May 14, 2026; HTML displays August 24, 2026."
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 3
areas: ["Cyber and infrastructure resilience"]
topics: ["Software supplier security duties and adoption incentives"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2605.13100v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Security Incentivization - Classroom Metrics Are Not Shipped Security.md"
---

# Classroom metrics are not shipped security

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-c.json.

Original preprint, HTML methods/results/limitations read; registry/PDF/HTML display dates differ as recorded above, unreconciled.

## Who is behind it

[Rass](https://www.jku.at/en/lit-secure-and-correct-systems-lab/secure-systems-group/team/stefan-rass/) researches security economics; [Pinzger](https://www.aau.at/en/isys/serg/team/pinzger-martin/) leads Klagenfurt software engineering. Authors evaluate their proposed mechanism, not an independent replication.

## Facts

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.

- Original 2025 course study: "84 Bachelor’s students", 14 teams, eight security-incentivized versus six controls; rewards were grade points, not money (§§4–4.3). ^f1

- Original global beta regression reports β=−0.396, p=0.0342; with layer/sprint terms, the group coefficient has p=0.28 and differences "do not achieve significance any longer" (§§5.1,5.4; Tables 4,7). ^f2

- Original projects "did not reach production-ready status"; scanner findings were not validated as exploitable vulnerabilities (§§7.2–7.3). ^f3

## Views and limits

Authors favor security-linked rewards (§8). Analyst assessment: section allocation was not described as randomized; instructor and team-size confounding remain. Multiple tests lacked correction. The endpoint combines scanner warnings, including code-quality findings, with possible duplicates. This does not estimate vendor liability effects, underinvestment magnitude, or shipped-product security. ^v1
