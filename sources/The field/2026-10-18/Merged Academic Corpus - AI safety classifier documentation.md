---
type: source
kind: webpage
title: "Documentation: Merged Academic Corpus"
author: ["Emerging Technology Observatory"]
publisher: "Emerging Technology Observatory, Georgetown CSET"
link: "https://eto.tech/dataset-docs/mac/"
accessed: 2026-10-18
tier: 3
areas: ["The field"]
topics: ["AI safety field size and research-output measurement"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Documentation: Merged Academic Corpus

**Provenance.** Original dataset documentation; read AI safety classification section and raw-data availability notice through fetch-source on 2026-10-18. Other classifications were not reviewed in detail. No issued date inferred from the live documentation.

**Who is behind it.** ETO/CSET develops the corpus and classifier. This is producer documentation and validation on its own annotated data, not an external validation of the AI-safety field boundary.

## Facts

- Staff annotated 2,806 candidate articles; 256 were independently double-annotated, with "intercoder agreement was 75%" (AI safety). Original methods disclosure, retrieved October 18, 2026. ^f1
- Data were split 15% development, 15% validation and 70% training; labeling functions generated weak labels used for logistic-regression classification (AI safety). Reported safety-positive precision is "73.1%", recall "79.8%" and F1 76.3%; macro-averaged F1 is 82.5%. Original validation metrics; these concern article labels, not workforce coverage. ^f2
- Raw corpus data are "not publicly available in raw form" because they contain licensed commercial-provider data (Availability). Public tool access does not mean the complete corpus can be redistributed. Current producer notice. ^f3

## Views

- ETO cautions that differing methods could yield differing safety counts because the field lacks an authoritative comprehensive reference set (AI safety). ^v1
