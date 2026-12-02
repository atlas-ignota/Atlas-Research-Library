---
type: source
kind: "post"
title: "Swarm Scaling"
author: ["Ord, Toby"]
issued: 2026-09-21
publisher: "EA Forum"
link: "https://forum.effectivealtruism.org/posts/EkaBCQwL5hhTtxEwR/swarm-scaling"
accessed: "2026-10-12"
tier: 2
areas: ["AI capabilities and trajectory"]
topics: ["Automating AI research and the intelligence explosion","Agent execution budgets and costs"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: unknown
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/Swarm Scaling - Cost Speed and Extrapolation Limits.md"
---

# Swarm Scaling

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Indexed author's EA Forum essay and its platform mirror

**Who is behind it.** Named authors or publisher reporting the work described; the inspected passages provide the evidence. Additional affiliations and funding were not independently checked.

## Facts

- Ord interpolates vendor benchmark curves to infer fixed-average-token swarm scaling rather than running a new fixed-duration experiment. "we can simulate this from their data" (How do swarms scale). As of 2026-09-21. Original source account. [Source](https://forum.effectivealtruism.org/posts/EkaBCQwL5hhTtxEwR/swarm-scaling). ^f1
- He reports AI-assisted regression exponents 0.68 BrowseComp,0.57 SEC-Bench Pro and 0.48 Terminal-Bench, with conditional 90% fit intervals. "asked Claude Opus 5" (How do swarms scale). As of 2026-09-21. Original source account. [Source](https://forum.effectivealtruism.org/posts/EkaBCQwL5hhTtxEwR/swarm-scaling). ^f2

## Views

- The supplied draft attributes the following assessment to the named source authors: Toby Ord interprets larger agent swarms mainly as buying speed with additional total tokens. The draft treats extrapolation from small vendor-selected benchmark swarms to autonomous research or very large teams as speculative. This attribution was not resampled in this pass. [Source](https://forum.effectivealtruism.org/posts/EkaBCQwL5hhTtxEwR/swarm-scaling). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

This expansion summarizes the supplied dot draft. Details beyond the two checked Facts are attributed to that draft and were not independently resampled in this pass.

The draft describes Ord's swarm-size analysis as interpolation of vendor data, in the section discussing how swarms scale. This is reanalysis of vendor charts, not a controlled fixed-duration swarm experiment. Reported parallelism exponents are 0.68, 0.57 and 0.48 for BrowseComp, SEC-Bench Pro and Terminal-Bench. He asked Claude Opus 5 to fit regressions; reported 90% intervals are conditional fit uncertainty, not a generalization guarantee. A closing correction says the removed Navier–Stokes extrapolation mistook a chart showing longer CoT, not larger swarms. Ord interprets swarms chiefly as purchasing speed with additional total tokens. He suggests measured small-swarm parallelism supports assumptions in recursive-improvement models. The first interpretation is reasonably grounded in these charts; transfer to autonomous research or thousand-agent teams is speculative. Experienced conceptual analyst using manufacturer-selected benchmarks and AI-assisted fitting, without independent replication here. Explicit extrapolation caveats and correction improve transparency. The draft distinguishes measurements, author interpretations and analyst qualifications rather than treating them as interchangeable evidence.

The expanded account preserves the recorded reading boundary; it supplies context from the draft rather than additional independent verification. These distinctions matter when comparing the account with related research.

## Key numbers

- Quantitative values and their locations are recorded in the two Facts above; no additional draft numbers are asserted here.

## Methods and limits

- Only the identified source passages were sampled; no code, underlying data or independent replication was checked.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Interpolation and reported0.68/0.57/0.48 exponents match; linked vendor charts not independently audited.
