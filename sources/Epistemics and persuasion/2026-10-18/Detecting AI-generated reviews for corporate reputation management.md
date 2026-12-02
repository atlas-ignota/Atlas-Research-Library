---
type: "source"
kind: "paper"
title: "Detecting AI-Generated Reviews for Corporate Reputation Management"
author: ["Loke, R. E.","GC, M."]
issued: 2025
publisher: "Proceedings of the 14th International Conference on Data Science, Technology and Applications"
link: "http://dx.doi.org/10.5220/0013572000003967"
doi: "10.5220/0013572000003967"
accessed: "2026-10-18"
license: "CC BY-NC-ND 4.0"
tier: 1
areas: ["Epistemics and persuasion"]
topics: ["Fake online reviews regulation and detection"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Detecting AI-Generated Reviews for Corporate Reputation Management

**Provenance.** Conference paper; publisher route inaccessible, read the [institutional final PDF](https://pure.hva.nl/ws/files/54930333/135720.pdf). DOI helper verified title and publication; author byline expands R. to R.E. Repository cover's generated download date is not used as issued date.

**Who is behind it.** Centre for Market Insights, Amsterdam University of Applied Sciences. Work originates in a master's project; no detector-vendor affiliation stated in the read text.

## Facts

- Authors estimate "around 9.82% of the 1200 reviews" were AI-generated, expressly stating "we do not have ground truth labels" (§4.3, p.599). Original classifier estimate, checked 2026-10-18; not confirmed fraud. ^f1
- ARED reviews were scraped "on July 14, 2023" and dated "December 2022 to July 2023" (§3.1.2, p.595). Detailed method says 12 selected products with 100 reviews each, but earlier dataset introduction says 128 products (pp.594–95). Original report; internal inconsistency retained. Checked 2026-10-18. ^f2
- GPTARD training/evaluation combines "1500 genuine human-written reviews and 1500 ChatGPT generated reviews" (§3.1.1, p.595). Generation used gpt-3.5-turbo; human corpus was collected in 2014 (§3.1.1, p.595). Original constructed benchmark. Checked 2026-10-18. ^f3
- Reported random-forest "accuracy of 98.50% and a precision of 99.34%" concern ChatGPT-generated benchmark reviews (abstract, p.591), not ground-truth verification of ARED's natural reviews. Original benchmark results; quoted from prose rather than flattened table. Checked 2026-10-18. ^f4

## Views

- Authors recommend their detector as an additional layer of reputation protection; they view its lower rate than Fakespot/ReviewMeta as consistent with AI content being a subset of deception. That comparison does not validate AI authorship or fraudulent experience. ^v1

## Summary

The paper constructs paired human and GPT-3.5 review data, combines repetitiveness, diversity, part-of-speech and perplexity features, and compares classifiers. Random forest performs best on the constructed benchmark, then flags about one in ten ARED reviews. ARED deliberately samples categories associated with fake reviews rather than a representative Amazon corpus. Its labels remain predictions. Comparison tools classify broader deception, which differs from detecting AI authorship. The paper's benchmark success therefore cannot be transferred directly into a calibrated prevalence estimate for observed reviews. Inconsistent product counts and model/prompt vintage limit interpretation and replication.

## Key numbers

- ARED: 1,200 selected reviews, 9.82% predicted AI (p.599); observation/collection dates in f2.
- GPTARD: 1,500 human plus 1,500 generated reviews (p.595); benchmark results in f4.

## Methods and limits

No natural-review ground truth or demonstrated population representativeness. All numerical findings above are in prose; no unverified row/column alignment used. Text-only extraction has imperfect equations; consult PDF for those details.
