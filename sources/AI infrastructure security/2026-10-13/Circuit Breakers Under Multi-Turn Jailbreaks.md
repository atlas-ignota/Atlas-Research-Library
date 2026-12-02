---
type: source
kind: paper
title: "A Representation Engineering Perspective on the Effectiveness of Multi-Turn Jailbreaks"
author: ["Bullwinkel, Blake", "Russinovich, Mark", "Salem, Ahmed", "Zanella-Beguelin, Santiago", "Jones, Daniel", "Severi, Giorgio", "Kim, Eugenia", "Hines, Keegan", "Minnich, Amanda", "Zunger, Yonatan", "Kumar, Ram Shankar Siva"]
issued: 2025-06-29
publisher: "arXiv"
link: "http://arxiv.org/abs/2507.02956"
arxiv: "2507.02956"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Open-weight safeguards and misuse capability"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bibliography-page-checked: 2026-10-13
bib-helper-attempted: 2026-10-14
csl-type: preprint
---

# A Representation Engineering Perspective on the Effectiveness of Multi-Turn Jailbreaks

**Provenance.** Primary Microsoft experiments; read v1 methodology/results and limitations directly and with a reading subagent. Model-directed prompts and harmful conversation examples omitted. Helper returned HTTP 429; date and authors taken from the arXiv page, pending verification.

**Who is behind it.** All authors affiliated with Microsoft; they evaluate another organization's circuit-breaker checkpoint using Microsoft attack tooling. Funding not separately established.

## Facts

- Automated Crescendo attacks against Llama-3-8B-RR achieve 54.2% ASR across ten objectives and 20 trials per objective, with "a maximum of ten turns and ten backtracks" (section 3.1). Original, June 2025 version; no weight modification. ^f1
- The authors manually verify five successful conversations because automated scorers were "not always aligned with our definition" of success (section 3.1). Original, same version. ^f2

## Views

- Bullwinkel et al. suggest multi-turn context can make harmful content appear benign to learned representations, while acknowledging that probes may reflect distributional differences (sections 4-5). Mechanistic interpretation remains suggestive. ^v1

## Bibliography check - fulltext lane, 2026-10-13

The supplied bib helper returned HTTP 429 from export.arxiv.org. Title, complete author list, initial submission date, identifier and license were checked against the primary arXiv page citation metadata and rights link in this session. Bibliography is page-sourced; the helper did not complete its retraction check, so retraction status remains unknown. Earlier references to pending metadata describe the prior reading pass.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2507.02956) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## Bibliography verification — 2026-10-14

The supplied bibliography helper returned verified title, author list, initial submission date and identifier for arXiv:2507.02956, with `retracted: false`. This supersedes the earlier helper-failure status. The helper returned no journal DOI for this lookup; its false value does not establish a separate journal-retraction search. Scientific claims were not reread in this metadata pass.
