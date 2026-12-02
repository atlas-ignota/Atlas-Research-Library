---
type: source
kind: paper
title: "DataComp-LM: In search of the next generation of training sets for language models"
author: ["Li, Jeffrey", "Fang, Alex", "Smyrnis, Georgios", "Ivgi, Maor", "Jordan, Matt", "Gadre, Samir", "Bansal, Hritik", "Guha, Etash", "Keh, Sedrick", "Arora, Kushal", "Garg, Saurabh", "Xin, Rui", "Muennighoff, Niklas", "Heckel, Reinhard", "Mercat, Jean", "Chen, Mayee", "Gururangan, Suchin", "Wortsman, Mitchell", "Albalak, Alon", "Bitton, Yonatan", "Nezhurina, Marianna", "Abbas, Amro", "Hsieh, Cheng-Yu", "Ghosh, Dhruba", "Gardner, Josh", "Kilian, Maciej", "Zhang, Hanlin", "Shao, Rulin", "Pratt, Sarah", "Sanyal, Sunny", "Ilharco, Gabriel", "Daras, Giannis", "Marathe, Kalyani", "Gokaslan, Aaron", "Zhang, Jieyu", "Chandu, Khyathi", "Nguyen, Thao", "Vasiljevic, Igor", "Kakade, Sham", "Song, Shuran", "Sanghavi, Sujay", "Faghri, Fartash", "Oh, Sewoong", "Zettlemoyer, Luke", "Lo, Kyle", "El-Nouby, Alaaeldin", "Pouransari, Hadi", "Toshev, Alexander", "Wang, Stephanie", "Groeneveld, Dirk", "Soldaini, Luca", "Koh, Pang Wei", "Jitsev, Jenia", "Kollar, Thomas", "Dimakis, Alexandros G.", "Carmon, Yair", "Dave, Achal", "Schmidt, Ludwig", "Shankar, Vaishaal"]
issued: 2024-06-17
publisher: "arXiv"
link: "http://arxiv.org/abs/2406.11794"
accessed: "2026-10-12"
tier: 1
arxiv: "2406.11794"
revised: 2025-04-21
license: "CC BY 4.0"
areas: ["AI capabilities and trajectory"]
topics: ["Algorithmic efficiency and compute scale"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-from: "dot 2026-10-12/DataComp-LM - Controlled Data Curation and the Limits of Cross-Model Efficiency Claims.md"
csl-type: preprint
---

# DataComp-LM: In search of the next generation of training sets for language models

**Provenance.** Imported from the dot draft after two primary-source fact checks on 2026-10-12. Reading scope: Introduction and Appendix N data collection/human-annotation passages; bibliographic arXiv page.

**Who is behind it.** Large academic/industry collaboration introducing and evaluating its own open-data benchmark.

## Facts

- The authors conducted 416 baseline experiments across training sets and compute scales. "416 baseline experiments" (Introduction). As of 2025-04-21. original [Source](https://arxiv.org/html/2406.11794v4). ^f1
- The annotation exercise used 499 documents, 16 English-speaking AI researchers and three annotators per document. "499 random documents" (Appendix N, Collecting the data). As of 2025-04-21. original [Source](https://arxiv.org/html/2406.11794v4). ^f2

## Views

- Li and colleagues argue systematic data curation improves language-model training efficiency. Confidence/weight is limited by the reading scope above. [Source](https://arxiv.org/html/2406.11794v4). ^v1

## Summary

**Import synthesis.** The following summary transforms the supplied dot draft and the checked passages; details explicitly attributed to the draft were not independently rechecked in this pass.

DataComp-LM isolates data-selection choices by providing a common language-model training and evaluation setting across multiple compute scales. Its baseline study compares hundreds of training configurations and reports strong results from a simple classifier supplied with suitable reference examples. The human-annotation exercise addresses a narrower question: whether document-quality labels predict downstream benchmark performance. Those labels came from a small group of English-speaking AI researchers on documents already processed by rule filters and deduplication. Disagreement between labels and task scores does not establish that human curation or safety filtering lacks value. Cross-company headline compute comparisons combine more than a single controlled filtering intervention.

The supplied draft additionally reports a roughly 3.8-trillion-token curated corpus rather than treating the 240-trillion-token raw pool as training data. Its final model mixes the baseline corpus with code and mathematics sources and includes later training refinements. Therefore the headline comparison with another company's training compute is not a data-only causal estimate. The draft describes contamination-removal checks that weaken a simple leakage explanation while leaving task coverage and thresholds uncertain. It also notes limited run-to-run exploration and no training above seven billion parameters. These table and appendix details remain draft-reported here; the controlled comparisons are the relevant evidence for curation rather than a universal efficiency multiplier.

## Key numbers

- 416 experiments (introduction); 499 documents (Appendix N).

## Methods and limits

- Controlled benchmark recipes; limited English-language annotation exercise.

## Source check

Checked only the two Facts retained above. Views and Summary retain the draft contributor's synthesis, with unsampled summary details explicitly attributed. Only the two Facts were independently checked against primary text in this pass; the complete original draft is archived. Two draft facts checked in primary text.
- Scope limited to passages read; precise final-model tables not checked in this pass.

Current bibliography and retraction status are recorded in frontmatter; the original import checks above retain their edition and reading boundaries.

## Bibliographic verification

On 2026-10-13, the supplied bibliography helper verified identifier 2406.11794v4 and returned `retracted: false`. This pass read the registry output; the paper body was not reread. Existing edition-specific reading evidence remains dated to its original pass.
