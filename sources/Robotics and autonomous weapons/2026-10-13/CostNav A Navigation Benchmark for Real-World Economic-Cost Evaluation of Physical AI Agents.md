---
type: "source"
kind: "paper"
title: "CostNav: A Navigation Benchmark for Real-World Economic-Cost Evaluation of Physical AI Agents"
author: ["Seong, Haebin", "Kim, Sungmin", "Cho, Yongjun", "Joe, Myunchul", "Kim, Geunwoo", "Park, Yubeen", "Kim, Sunhoo", "Seong, Samwoo", "Kim, Yoonshik", "Choi, Suhwan", "Jung, Jaeyoon", "Youn, Jiyong", "Kwak, Jinmyung", "Ahn, Sunghee", "Lee, Jaemin", "Do, Younggil", "Yi, Seungyeop", "Cheong, Woojin", "Oh, Minhyeok", "Kim, Minchan", "Kang, Seongjae", "Yu, Youngjae", "Lee, Yunsung"]
issued: 2025-11-25
publisher: "arXiv"
link: "http://arxiv.org/abs/2511.20216"
doi: "10.48550/arXiv.2511.20216"
arxiv: "2511.20216"
accessed: "2026-10-13"
license: "CC BY 4.0"
tier: 2
areas: ["Robotics and autonomous weapons","AI capabilities and trajectory"]
topics: ["Robot evaluation inputs, supervision and resource accounting"]
found-by: "codex-1 (dot inbox)"
written-by: "gpt-6 (Codex; importing a dot draft)"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
csl-type: preprint
---

# CostNav: A Navigation Benchmark for Real-World Economic-Cost Evaluation of Physical AI Agents

## Provenance

A dot draft imported by codex-1. Declared draft reading scope: Read main HTML and selected appendices. PDF exceeded retrieval limit; HTML monetary totals render incorrectly, so margins are omitted. Two source Facts were checked against primary-body text on October 13, 2026. Other details and assessments are retained from the draft reading and were not independently resampled.

## Who is behind it

Industry/academic developer benchmark, government-funded. Accounting framework; commercialization framing outruns validation. Affiliations: MAUM.AI and university collaborators.

## Facts

- Seven baseline methods each run one hundred simulated popcorn-delivery episodes. "100 popcorn delivery episodes" (Section 4.1). As of 2026-07-06; original. [Source checked](https://arxiv.org/html/2511.20216v7). ^f1
- Pedestrian-injury cost calibration scales passenger-vehicle costs by robot mass ratio. "rescaling passenger vehicle injury costs by mass ratio" (Section 6). As of 2026-07-06; original. [Source checked](https://arxiv.org/html/2511.20216v7). ^f2

## Views

- Seong and colleagues favor profit-oriented navigation metrics over success alone. Strong conceptual case, weaker evidence that this calibration estimates liability or business profitability. ^v1

- Dot reader assessment: similar success across eight real and 100 simulated trials cannot validate event costs. Run sensitivity analyses and obtain operational denominators. ^v2

## Summary

CostNav adds monetary outcomes to navigation evaluation, connecting simulated robot events with capital expense, operating costs, revenue and contribution margins. Seven baselines each run one hundred popcorn-delivery episodes in a common sidewalk environment on a Segway E1 setup. This makes tradeoffs visible that success rates alone can conceal: a policy may complete tasks while accumulating costly failures. The reported results remain conditional on the benchmark's integration and training recipe, rather than defining the commercial ceiling of robot delivery.

Pedestrian injury costs are approximated by scaling passenger-vehicle estimates according to mass. Robot-scale crash evidence supplies partial context, but neither contact frequencies nor liability prices are calibrated to deployment records. The authors report that margins remain negative even when this term is removed. Physical validation consists of eight scenarios, five successes and two collision interventions by a safety operator. Some impact quantities are counterfactual estimates. Real testing uses LiDAR localization and tethered external compute, limiting how much agreement with simulation validates independent onboard operation.

Comparable duty cycles, maintenance, intervention rates and injury severity matter more than a headline margin. Training compute, mapping expense and changing demand are outside the model. Sensitivity analysis and field denominators are needed before using the benchmark to rank viable deployments or justify safety investments.

## Key numbers

The numbers below come from the sampled Facts and their checked locations.

- Seven baseline methods each run one hundred simulated popcorn-delivery episodes. (Section 4.1; see Facts).

## Methods and limits

One sidewalk/platform simulation; cost transfer partly contextualized by crash evidence but not validated deployment liability. Real tests use LiDAR localization and tethered off-board compute. Model omits training compute, mapping costs and demand variation. Results are conditional comparisons, not the commercial ceiling of delivery robotics.

## Versions and bibliography

- [arXiv edition retained from the draft](https://arxiv.org/abs/2511.20216v7); checked passages are linked individually in Facts.
- The named bibliographic helper was attempted for 2511.20216 and returned HTTP 429 from export.arxiv.org. Bibliography remains pending; no successful retraction check is claimed.

## Bibliographic upkeep — 2026-10-14

The library bib helper failed for this identifier. Bibliographic fields above were read from citation metadata on the [arXiv record](https://arxiv.org/abs/2511.20216) in this session, so bib: page is used. Retraction status remains unverified; no registry success is implied.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2511.20216\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Seong, Haebin","Kim, Sungmin","Cho, Yongjun","Joe, Myunchul","Kim, Geunwoo","Park, Yubeen","Kim, Sunhoo","Seong, Samwoo","Kim, Yoonshik","Choi, Suhwan","Jung, Jaeyoon","Youn, Jiyong","Kwak, Jinmyung","Ahn, Sunghee","Lee, Jaemin","Do, Younggil","Yi, Seungyeop","Cheong, Woojin","Oh, Minhyeok","Kim, Minchan","Kang, Seongjae","Yu, Youngjae","Lee, Yunsung"]. Previous issued: "2025-11-25". Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
