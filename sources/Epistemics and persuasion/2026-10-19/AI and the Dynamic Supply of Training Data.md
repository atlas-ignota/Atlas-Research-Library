---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web content access and AI training-data licensing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "AI and the Dynamic Supply of Training Data"
author: ["Peukert, Christian","Abeillon, Florian","Haese, Jérémie","Kaiser, Franziska","Staub, Alexander"]
issued: "2024-04-29"
publisher: "arXiv"
link: "https://arxiv.org/abs/2404.18445"
arxiv: "2404.18445"
tier: 1
license: "CC BY 4.0"
---

# AI and the Dynamic Supply of Training Data

**Provenance.** Found while following evidence about actual content supply. Read arXiv v2 (June 4, 2025), particularly setting, contributor comparison and upload estimates. Title page: May 27, 2025; frontmatter: first issue per bib. Earlier title: Strategic Behavior and AI Training Data.

**Who is behind it.** HEC Lausanne researchers, Kaiser at University of Zurich. Swiss NSF grant 100013_197807. Unsplash's Head of Data supplied data/query information; this is cooperation, not independently randomized assignment.

## Facts
- LITE contains 25,000 images available for commercial/noncommercial uses including AI (§3.1, p.6). Creation is separately dated "created on June 25, 2020" (§3.1.1, p.7). Original platform-data study, not a crawler-blocking experiment. ^f1
- Announcement: "August 6, 2020" (§3.1.2, p.9). Repeats the [Unsplash announcement](https://unsplash.com/blog/the-unsplash-dataset/), not separately read here. Keep distinct from creation. ^f2
- Preferred comparison: "8,298 user accounts" with an image in LITE versus 3,754 with eligible but excluded nature/curated images (§3.2.2, pp.11–12). Original constructed contributor panel. ^f3
- Difference-in-differences estimates "1 less upload per month" and "a reduction of about 37%" (§4.1.2, p.15); user fixed effects yield similar results. New Unsplash uploads after dataset exposure, not existing images deleted or web-wide production. Original estimate. ^f4
- Conclusion calls for "direct evidence" relating reduced data flow to AI performance (§6, p.35); that downstream model effect is not experimentally measured here. ^f5

## Views
- Authors argue commercial-AI availability can weaken incentives for future public contributions and favor compensation. Model-quality consequences are linked through other literature, not directly tested (§§5–6). ^v1

## Summary
Contributors whose photos entered Unsplash's commercial-AI dataset subsequently uploaded fewer new photos than comparable contributors with eligible unselected images. The preferred estimate is roughly one fewer upload per contributor-month, about 37%.

This measures a thinning flow of public material, beyond merely declaring a crawler restriction. It is one platform and a 2020 intervention. An unordered SQL selection capped the dataset; prolific contributors mechanically had greater treatment probability. Fixed effects, weighting and alternative controls address some concerns.

A linked Instagram analysis suggests the response need not appear on another platform, but selected profiles and limited post history cannot establish whether creators stopped producing. Existing treated images had higher retention, so the mechanism is more nuanced than deletion.

## Key numbers
- 25,000 images; creation June 25 versus announcement August 6, 2020 (f1–f2).
- Contributor comparison 8,298/3,754; estimated new-upload reduction about 37% (f3–f4).

## Methods and limits
§4.1.1's account-deletion rate prose reverses its immediately described direction. Whole-catalog extrapolation differs between introduction and §4.1.3. Neither result is retained here. Difference-in-differences requires selection/pretrend assumptions. Not an evaluation of RSL or Cloudflare.

## Other versions and full text
- [Read v2](https://arxiv.org/abs/2404.18445v2); [HTML with licence](https://arxiv.org/html/2404.18445v2).
- AI and the Dynamic Supply of Training Data - Full text
