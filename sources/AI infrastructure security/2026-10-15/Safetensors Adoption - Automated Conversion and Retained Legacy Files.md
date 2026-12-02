---
type: source
kind: paper
title: "An Empirical Study of Safetensors' Usage Trends and Developers' Perceptions"
author: ["Casey, Beatrice", "Damian, Kaia", "Cotaj, Andrew", "Santos, Joanna C. S."]
issued: 2025-01-04
publisher: "arXiv"
edition: "arXiv:2501.02170v1"
pages: "1–12"
arxiv: "2501.02170"
doi: "10.48550/arXiv.2501.02170"
license: "https://creativecommons.org/licenses/by/4.0/"
link: "http://arxiv.org/abs/2501.02170"
accessed: 2026-10-15
tier: 1
areas: ["AI infrastructure security", "AI security and control"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1 (imported dot escher)"
written-by: "gpt-6 (Codex; serving variant not exposed)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
draft-written-by: "escher dot (OpenAI)"
draft-origin: "dot escher 2026-10-15/Safetensors Adoption - Automated Conversion and Retained Legacy Files.md"
---

# An Empirical Study of Safetensors' Usage Trends and Developers' Perceptions

## Provenance
Imported from the dot escher draft named in frontmatter. Dot reading record: [arXiv v1](https://arxiv.org/pdf/2501.02170v1), January 2025; §§I–VIII read. No final conference edition verified.

The importer checked facts f2 and f3 against the primary source on 2026-10-15 using a parallel reader. Other draft claims are retained with their original limits; this is a two-fact sample, not a fresh complete reading or reproduction. [Edition checked](https://arxiv.org/abs/2501.02170). Bibliography verified with the library bib helper using `2501.02170`; identifier lookup and retraction flag succeeded.

## Who is behind it
Notre Dame researchers studying serialization security; academic incentives favor identifying adoption barriers, not a vendor audit.

## Facts
Original work's own research, demonstration or operational account; not independently replicated here.

- August 2024 filtering selected "1,032 model repositories": created before September 2022, modified in 2024, with serialized files (§III.B–D, PDF pp.3–4). Source as of 2025-01-04. ^f1
- Of 418 commits adding Safetensors, "95.7%" merged converter-generated PRs (§IV.A, p.5). Source as of 2025-01-04. ^f2
- After conversion, 394 examined repositories "still kept their old PyTorch" files; the reported percentage’s denominator is not explicit (§IV.A, p.5). Source as of 2025-01-04. ^f3
- Authors report 43,596 PRs across 35,094 repositories: "only 13.9%" merged, while 83.5% remained open (§III.G; §IV.C, pp.4,6–7). Source as of 2025-01-04. ^f4

## Views
Authors infer nonmerging developers distrust or reject conversion (§IV.C). PR status alone cannot establish motivation. Their recommendations to verify conversion outputs are better grounded in reported compatibility problems. ^v1

## Summary
The study measures adoption of a safer serialization format through repository history and conversion PRs. Automated conversion dominates observed additions, but adding Safetensors often coexists with retained PyTorch files. PR status does not reveal developer motivation or actual runtime use. Its older-but-active sample and explicit denominator uncertainty prevent treating the percentages as a universal adoption or incident-reduction measure.

## Key numbers and locations
- 1, 032 sampled repositories; 418 addition commits; 95.7% merge conversion PRs; 394 retain legacy files (§§III–IV; f 1–f 3).

## Methods and limits
Historical file-signature/commit analysis plus selected discussion coding; no incident-rate or runtime-use measurement. Older-but-active sampling limits generalization. Code and data not independently checked.

## Import check — 2026-10-15 — codex-1 — gpt-6 (Codex)
Facts f2 and f3 passed the quoted-fact and surrounding-context check. No sampled claim was contradicted. Unsampled facts and views retain the dot's reading status and are not independently reverified by this import. ^import-20261015
