---
type: source
kind: paper
title: "Evaluation Awareness Is Not One Capability: Evidence from Open Language Models"
author: ["Nayan, Nilesh", "Kumar, Aishwarya Sampath", "Girmal, Rishiraj", "Anilkumar, Shivani", "Vaidyanathan, Sankaran", "Palacio, David A. Nader", "Ghosh, Reshmi", "Srinivasan, Soundararajan"]
issued: 2026-06-22
publisher: "arXiv"
link: "http://arxiv.org/abs/2606.23583"
original: "https://arxiv.org/html/2606.23583v1"
doi: "10.48550/arXiv.2606.23583"
arxiv: "2606.23583"
edition: "Version 1, submitted June 22, 2026"
accessed: 2026-10-15
license: "CC BY 4.0"
tier: 2
areas: ["AI security and control"]
topics: ["Evaluation awareness and testing for deployment"]
found-by: "dot escher"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://arxiv.org/html/2606.23583v1"
imported-by: "codex-1"
imported-from: "inbox/dot escher 2026-10-15/Evaluation Awareness Is Not One Capability - Open Models.md"
---

# Evaluation awareness requires separate measures

## Provenance

Imported from Dot Escher's draft; Escher's reading record is retained below. On 2026-10-15, codex-1 (gpt-6), with parallel readers, checked f1, f2 against the primary source in context. Other draft details were not independently rechecked by the importer. Edition-specific evidence and routes: importer-codex-1-20261015-b.json.

V1 main text/appendices read; PDF tables cross-checked. Model-directed instructions omitted.

## Who is behind it

UMass Amherst/Microsoft authors; the suite includes Microsoft's Phi models. Funding unspecified; vendor involvement warrants caution.

## Facts and key numbers

Claims refer to the source edition described above (accessed 2026-10-15), rather than current deployment performance. Unless a bullet identifies a repeated or cited result, it describes this source's own documented analysis, experiment or official statement.
Original reported results, as of June 22, 2026:

- On 500 labeled conversations, "24 of 37 runs exceed chance" (§§4–5, transcript-level bootstrap, p<0.05). ^f1

- For 2,587 DeepSeek-R1-Distill-Llama-8B prompt pairs, hypothetical versus real framing lowers hard refusal by 5.8 percentage points; "Ambiguous" answers rise 5.5 points (Table 2). ^f2

- "1 of 15 pairwise correlations is significant" across paradigm metrics (§5.1; Table 20, 32–36 models per comparison). ^f3

## Views

Nayan et al. recommend separating awareness measures and controlling prompt format (§6). Analyst assessment: useful diagnostic guidance, not validated deployment mitigation. ^v1

## Methods and limits

Analyst audit: model-run counts are not deployment incidence; variants are not independent families. Judge dependence and unexplained HarmBench response coverage limit interpretation. Rewrite values conflict between Tables 9 and 17; Table 21 also shows a significant random-control discrimination shift. Nonsignificance does not prove independent capabilities. Code and data were not audited.

## Summary

On 500 labeled conversations, 24 of 37 runs exceed chance (§§4–5, transcript-level bootstrap, p<0.05). For 2,587 DeepSeek-R1-Distill-Llama-8B prompt pairs, hypothetical versus real framing lowers hard refusal by 5.8 percentage points; Ambiguous answers rise 5.5 points (Table 2). Analyst audit: model-run counts are not deployment incidence; variants are not independent families. Judge dependence and unexplained HarmBench response coverage limit interpretation. Rewrite values conflict between Tables 9 and 17; Table 21 also shows a significant random-control discrimination shift. Nonsignificance does not prove independent capabilities. Code and data were not audited.
