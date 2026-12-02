---
type: source
kind: paper
title: "Detecting RAG Advertisements Across Advertising Styles"
author: ["Heineking, Sebastian", "Pertsch, Wilhelm", "Zelch, Ines", "Bevendorff, Janek", "Stein, Benno", "Hagen, Matthias", "Potthast, Martin"]
issued: 2026-03-05
publisher: "arXiv"
link: "http://arxiv.org/abs/2603.04925"
arxiv: "2603.04925"
accessed: 2026-10-16
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI security and control", "Epistemics and persuasion"]
topics: ["Advertising, source promotion and AI recommendations"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Detecting RAG Advertisements Across Advertising Styles

**Provenance.** Read [v2](https://arxiv.org/html/2603.04925v2), 2026-04-09, with PDF methods/discussion and visually verified Table 4 on p.7. First-submission metadata from bib. Prompt-box instructions omitted. Detecting RAG Advertisements Across Advertising Styles - Full text.

**Who is behind it.** University/Webis researchers in Kassel, Jena and Weimar; EU OpenWebSearch.EU funding. The authors generate the test ads and evaluate their own trained classifiers.

## Facts
- Reference testing includes "4,316 responses without and 1,904 responses with advertisements" (§4). Nine test variants change generators and advertising styles while retaining negative examples. Original, v2 April 2026; checked 2026-10-16. ^f1
- Table 4, new LLMs/covert-rational: ModernBERT token classifier precision/recall **.995/.989**, versus sentence-pair MiniLM **.965/.627** and MPNet **.988/.592**. Header: "Effectiveness of the transformer-based classifiers" (p.7); visual row/column check. Original, April 2026. ^f2
- "the advertisements were inserted after a response was already generated" (§6). This does not measure ads naturally produced during full RAG generation or a live agent's recognition of paid website content. Original methods, April 2026. ^f3

## Views
- Authors find token classification substantially more robust across tested styles than lightweight classifiers. They distinguish detecting that an answer contains an ad from correctly locating its full span (§§5–6). ^v1

## Summary
This follow-on addresses an important weakness in earlier native-ad detection experiments: detectors might learn one generator's preferred phrasing rather than the distinction between organic and paid material. It varies whether an ad is overt or covert and whether its appeal is rational or emotional, and generates new ads with both previously used and newer models. Trained sentence-pair classifiers, token classifiers and context-free classifiers are compared on the resulting variants.

Some sentence-pair detectors lose substantial recall on covert ads from new generators, while the trained ModernBERT token detector remains highly accurate at classifying the presence of advertising. Precise localization is a harder task. The study supports a conditional technical feasibility claim for learned detection, rather than a claim that frontier browsing agents reliably reject ads. Synthetic insertion and the shared underlying response corpus remain important limits.

## Key numbers
- Table 4 metrics are precision and recall, not false-positive rates; the .989 result concerns the presence of an ad in a response.
- New generators include GPT-5 mini/nano, Llama 4 Scout/Maverick and gpt-oss-120b (§4). They are ad generators, not the defending classifiers.

## Methods and limits
No purchased inventory, autonomous shopping or live browsing defense. High response-level detection does not establish harmless recommendations after filtering. The paper does not verify Liss's reported approximately 30% detection at 10% false positives.
