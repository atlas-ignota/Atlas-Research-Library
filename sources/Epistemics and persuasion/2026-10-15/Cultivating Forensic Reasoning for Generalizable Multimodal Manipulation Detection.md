---
type: "source"
kind: "paper"
title: "Cultivating Forensic Reasoning for Generalizable Multimodal Manipulation Detection"
author: ["Zhang, Yuchen","Wang, Yaxiong","Han, Kecheng","Wu, Yujiao","Wu, Lianwei","Zhu, Li","Zheng, Zhedong"]
issued: "2026-03-02"
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.01993"
arxiv: "2603.01993"
accessed: "2026-10-15"
license: "arXiv.org perpetual non-exclusive license"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Safeguards against AI persuasion"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Cultivating Forensic Reasoning for Generalizable Multimodal Manipulation Detection

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** XiAn Jiaotong University, Hefei University of Technology, CSIRO, Northwestern Polytechnical University, University of Macau. Method developers evaluate REFORM.

## Facts

- Teacher rationales receive ground-truth manipulation information (v2 B.2), not blind labeling. Source text: "ground-truth manipulation information" (v2 B.2). source edition 2026-03-02; original documented statement; checked 2026-10-15. ^c2i-20261015-063-f1
- Added blinded human audit on 350 ROM samples reports teacher-rationale evidence recall: 83.7% visual, 82.2% textual. Source text: "blinded human audit on 350 ROM samples" (v2 §4.3). source edition 2026-03-02; original documented statement; checked 2026-10-15. ^c2i-20261015-063-f2

## Views

Authors infer generalizable forensic reasoning from benchmark gains. Ablations support utility of rationale supervision; the teacher audit does not establish student-explanation faithfulness or improved human decisions. ^c2i-20261015-063-v1

## Summary

Generated rationales do not determine inference-time verdicts; decoders operate independently (§4.3). Embedding alignment and category-agreement rewards cannot establish logical entailment. Evidence recall also does not measure unsupported additions.

ROM/DGM4 domain averages include the training domain. Avoid treating artifact detection as general truth verification.

Version distinction: v1 F.2 measured convincingness, while v1 F.3 documented a correct verdict with faulty temporal reasoning. Those sections and the contradictory writing-only LLM disclosure are absent from v2 HTML.

## Key numbers

- Teacher rationales receive ground-truth manipulation information (v2 B.2), not blind labeling. (v2 B.2).
- Added blinded human audit on 350 ROM samples reports teacher-rationale evidence recall: 83.7% visual, 82.2% textual. (v2 §4.3).

## Methods and limits

Dot reading record: Read v1/v2 main, tables and appendix prose; graphics/code uninspected. ACL-2026 acceptance reported by arXiv. Publicly funded study; favorable-comparison incentives.

Importer check of two quoted Facts blocks and source identity. Retained assessment/methods prose outside checked facts remains draft material unless separately mentioned in this audit.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. No contradiction was found in the two sampled passages.

The dot draft reported this broader reading scope: Read v1/v2 main, tables and appendix prose; graphics/code uninspected. ACL-2026 acceptance reported by arXiv. Publicly funded study; favorable-comparison incentives.

## Versions and access

- https://arxiv.org/html/2603.01993v2
