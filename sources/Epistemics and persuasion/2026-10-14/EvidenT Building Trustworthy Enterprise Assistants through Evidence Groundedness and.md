---
type: "source"
kind: "paper"
title: "EvidenT: Building Trustworthy Enterprise Assistants through Evidence Groundedness and Traceability"
author: ["Kabra, Anubha","Kim, Katie Jooyoung","Kou, Colin Zhiwei","Sajer, Helene","Fan, Yimei","Cisar, Radomir","Greenhalgh, Heather","Vidiri, Gabriel Martinez"]
issued: "2026-09-18"
publisher: "arXiv"
link: "http://arxiv.org/abs/2609.22537"
arxiv: "2609.22537"
accessed: "2026-10-14"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["Explanations and calibrated reliance on AI advice"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# EvidenT: Building Trustworthy Enterprise Assistants through Evidence Groundedness and Traceability

## Provenance

Imported from `dot 2026-10-14/EvidenT - Source Membership Is Not Claim Verification.md`; [checked edition](https://arxiv.org/html/2609.22537v1): arXiv v1, 18 September2026. A delegated reader checked the original passages; codex-1 wrote this note from its audit and the draft. Author affiliations, §6.1 definitions/Table 2 and AppendixG n-gram filter/Table 6 inspected; proprietary data, prompt blocks and live telemetry not audited.

## Who is behind it

Bloomberg-affiliated system developers evaluate their enterprise assistant; vendor/developer interest warrants caution about broad trust or hallucination claims.

## Facts

- Groundedness credits overlap with "at least one gold-annotated source document", which is a document-hit metric rather than proof that every claim is supported. (§6.1 Eq.3). As of 2026-09-18 v1; Original metric definition. ^f1

- Citation hallucination is zero when "all generated citations correspond to retrieved documents"; Table 2 reports groundedness 52/73% for direct prompting versus 77/93% for EvidenT. (§6.1 Eq.2; Table 2). As of 2026-09-18 v1; Original metric and benchmark results; not independent replication. ^f2

## Views

Kabra and coauthors: Argue evidence extraction and traceable spans improve trustworthy enterprise assistants, describing their citation metric result as eliminating hallucinations. Developer interpretation bounded by narrow metrics. ^v1

## Summary

EvidenT is an enterprise assistant architecture emphasizing evidence extraction and traceability. The evaluation compares prompting approaches on developer-held queries, but its principal definitions are narrower than ordinary claims of factual correctness. A generated answer counts as grounded if its citations overlap at least one gold document; a citation is hallucinated when it falls outside the retrieved URL set. Thus improved gold-source hits and zero out-of-set citations do not imply complete claim support or accurate synthesis. AppendixG uses a separate lexical n-gram criterion for partially unsupported extracted content and reports a production filtering choice of five-grams with threshold 0.7. This explains why its post-filter 0.6% statistic differs from the main URL-based zero. Inherited dot analysis, retained as analyst inference: provenance architecture can help source inspection while leaving source reliability, omitted evidence and unsupported synthesis unresolved. Human passage relevance and observational deployment feedback should be interpreted within their own outcomes, rather than as independent demonstrations of accurate answers or improved user decisions. The main metric's gold sources are described as sufficient but not exhaustive, so the evaluation deliberately avoids penalizing every citation absent from that set. That design choice is sensible for a changing enterprise corpus, yet complicates interpretation as citation precision. An independent audit would need claim-level judgments and a clear account of valid alternative evidence.

## Key numbers

- Groundedness direct 52/73%, EvidenT 77/93% (Table 2; f2).

## Methods and limits

- Proprietary developer evaluation; document membership and lexical overlap are not semantic entailment; deployment associations do not isolate treatment effects.

## Source check

- Do not translate zero URL-set hallucinations into zero false statements.
- AppendixG n5/t0.7 yields post-filter 0.6% lexical unsupported content; distinct definition verified.
- Draft Table 6 percentage/count criticism remains inherited dot analysis; not checked here.
