---
type: "source"
kind: "report"
title: "AI Now Writes as Many Online Articles as Humans"
author: ["Paredes, Jose Luis","Druck, Gregory","Benson, Bevin","Smith, Ethan"]
issued: "2026-05-15"
publisher: "Graphite / Five Percent"
link: "https://graphite.io/five-percent/research/ai-now-writes-as-many-online-articles-as-humans-do"
accessed: "2026-10-19"
tier: 2
areas: ["Epistemics and persuasion"]
topics: ["AI news sourcing and information-ecosystem effects"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI Now Writes as Many Online Articles as Humans

**Provenance.** Primary successor to [[Graphite 2025 - More Articles Are Now Created by AI Than Humans]], linked from the older study's supersession notice. Read through methods, limits and acknowledgments. Example model-directed prompts on the page are omitted.

**Who is behind it.** The same Graphite growth agency and research team as the 2025 study, with academic machine-learning and data-science experience alongside SEO consulting interests. It acknowledges Pangram, Copyleaks and GPTZero for permitting use of their commercial detectors. This is an author-run validation and prevalence study, not an independent detector audit.

## Facts

- The sample contains "55.4k URLs": random Common Crawl English articles/listicles with article schema and at least 100 words, dated January 2020–March 2026 (Methodology → Selection of Articles). As of the May 2026 study; original methods. ^f1
- Three detector-specific classifications are averaged: Pangram combines AI and AI-assisted proportions; Copyleaks uses majority AI; GPTZero counts "AI or Mixed" article labels (Methodology → AI Detection; Quantifying Primarily AI-Generated Articles). As of the study; original operational rules, not three identical text-share tests. ^f2
- Reported primarily-AI shares are 49.6% in Q1 2025, 50.9% in Q4 2025 and "49.9% in Q1 2026" (Results). As of the respective publication-date quarters; original averaged detector estimates. ^f3
- Validation uses approximately "15.7k articles" published before ChatGPT and 2,000 generated articles per model from GPT-5, Gemini 3.1 Pro and Claude Opus 4.6. The authors report detector false-positive rates and average false-negative rates below 2% (Key Takeaways; Evaluation sections). As of April–May 2026 testing; original benchmarks, with earlier articles presumed human. ^f4
- Relative to the older study, estimated AI shares are "3.3 percentage points" lower on average (Comparison with Our Prior Study). As of May 2026; the authors attribute the difference to averaging multiple detectors, while also extending the sampled publication window. ^f5

## Views

- Graphite regards the near-half share as a plateau and again hypothesizes that weak search performance restrains publication. It explicitly says the study does not measure whether primarily-AI articles receive comparable traffic. ^v1

## Summary

This successor broadens the time window and checks whether the earlier trend survives different detectors. It finds a similar rise and plateau, but revises the levels downward. A common label masks different instrument outputs: two detectors return estimated text proportions while GPTZero returns article categories, with mixed articles included on the AI side. Averaging those three prevalence estimates reduces dependence on one instrument without creating human-authorship ground truth. Benchmarks cover several current models, yet do not test human revisions of generated drafts. The study supplies a useful update to the 2025 headline and should be cited with its own methods and dates.

## Key numbers

- 55,400 articles, January 2020–March 2026; quarterly prevalence approximately half by 2025–2026 (Facts 1, 3).
- Approximately 15,700 presumed-human and 6,000 generated benchmark articles; average revision −3.3 percentage points (Facts 4–5).

## Methods and limits

- Fresh benchmarks test detector/model combinations from April–May 2026, not historical detector performance at publication time.
- The study does not test editing workflows, exposure, traffic weighting, all page types or training-set membership. Missing URLs limit independent checks.
- Prose figures are recorded here; no numbers were reconstructed from flattened charts or the benchmark tables.
