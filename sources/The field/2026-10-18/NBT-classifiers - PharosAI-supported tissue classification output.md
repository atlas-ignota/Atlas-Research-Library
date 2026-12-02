---
type: source
kind: paper
title: "Normal breast tissue (NBT)-classifiers: advancing compartment classification in normal breast histology"
author: ["Chen, Siyuan", "Parreno-Centeno, Mario", "Booker, Graham", "Verghese, Gregory", "Mohamed, Fathima Sumayya", "Arslan, Salim", "Pandya, Pahini", "Oozeer, Aasiyah", "D’Angelo, Marcello", "Barrow, Rachel", "Nelan, Rachel", "Sobral-Leite, Marcelo", "de Martino, Fabio", "Brisken, Cathrin", "Smalley, Matthew J.", "Lips, Esther H.", "Gillett, Cheryl", "Jones, Louise J.", "Banerji, Christopher R. S.", "Pinder, Sarah E.", "Grigoriadis, Anita"]
issued: 2026-02-09
publisher: "npj Breast Cancer"
link: "http://dx.doi.org/10.1038/s41523-026-00896-2"
doi: "10.1038/s41523-026-00896-2"
accessed: 2026-10-18
license: "https://creativecommons.org/licenses/by/4.0"
tier: 2
areas: ["The field"]
topics: ["Focused research organizations: funding, outputs and transitions"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Normal breast tissue (NBT)-classifiers: advancing compartment classification in normal breast histology

**Provenance.** Original publisher article recovered via intermediary and read for results, discussion, methods and availability/funding sections, following PharosAI output searches. DOI fields verified by bib. Current publisher HTML is the reviewed edition; an article-in-press PDF has different conflicts wording and is not silently substituted. NBT-classifiers - PharosAI-supported tissue classification output - Full text.

**Who is behind it.** King’s-led cancer bioinformatics and pathology collaboration including PharosAI-affiliated researchers and multiple biobanks. Funding includes Breast Cancer Research Trust, Breast Cancer Now, MRC, CRUK, Guy’s Cancer Charity and the UK government's RVC award. The reviewed HTML declares no competing interests and says funders did not design, analyse or write the study. Developer benchmarking and multiple funding streams limit attribution to either PharosAI alone or RVC.

## Facts
- The study used "70 digitised formalin-fixed, paraffin-embedded (FFPE), H&E-stained images" from "five distinct patient cohorts" (Results, Optimisation of NBT-Classifiers). Original empirical study, published 2026-02-09. Each image corresponds to a patient; this is the study sample, not the size of all OASIS holdings. ^f1
- NKI and BCI slides were used for training, while "KHP, EPFL, and SGK cohorts were held out for external validation" (same Results section). Original study design, 2026 article. ^f2
- For the 512-pixel model, reported class-specific AUCs were "0.98 for epithelium, 0.98 for stroma, and 1.00 for adipocytes" (Results, NBT-Classifiers demonstrate strong generalisability). Original retrospective classifier measurements, 2026 article, prose checked rather than inferred from a table. ^f3
- Acknowledgements thank the UK government through the "Research Venture Catalyst award" for funding the project, alongside multiple other funders (Acknowledgements). Original attribution, 2026 article; does not assign funding shares or prove the project would not otherwise have happened. ^f4
- Implementation code is linked at [NBT-Classifier](https://github.com/cancerbioinformatics/NBT-Classifier), including model implementation, preprocessing and QuPath scripts (Code availability: "The implementation code involved in this study can be found at"). The slide resource is linked at [OASIS](https://github.com/cancerbioinformatics/OASIS), which "currently can be accessed upon request" (Data availability). Original release/access statements, observed 2026-10-18; code release and unrestricted data download are different. ^f5

## Views
- Chen and coauthors argue that training exclusively on normal breast tissue captures more relevant normal-specific architecture and supports future early-detection research (Discussion). The claim is motivated by comparison with a mixed-tissue classifier and saliency analyses; clinical prediction and improved patient outcomes remain future applications. ^v1

## Summary
This is a post-award research output with explicit RVC acknowledgement, rather than a programme evaluation. Researchers manually annotated normal breast tissue from five cohorts and trained classifiers for epithelium, stroma and adipocytes. They chose two cohorts for training and held out three for validation, using Reinhard stain normalisation and MobileNet-based models at different image scales. The 512-pixel classifier's class-specific AUCs were 0.98, 0.98 and 1.00; these describe discrimination among tissue compartments, not cancer survival or prospective screening benefit.

The output includes implementation code, a reusable preprocessing/annotation workflow, and a route to request the slide data. The work's original scientific contribution is useful evidence of production under the funded venture, although the multi-institutional project also acknowledges longstanding philanthropic and public support. The paper does not estimate how much RVC accelerated it or compare the venture with a university grant, alternative organisational model or unsuccessful RVC applicant.

The discussion identifies incomplete coverage of populations and tissue sources, a limited set of annotated tissue classes and continuing domain shift across cohorts. Artefacts and other unmodelled regions may be misclassified. The study is retrospective and has no prospective deployment or patient-outcome endpoint.

## Key numbers
- 70 images/patients from five cohorts, with three external-validation cohorts, f1–f2.
- 512-pixel model AUCs: epithelium 0.98; stroma 0.98; adipocytes 1.00, f3.

## Methods and limits
An output supported by RVC, not evidence of RVC's causal effect. Avoid equating a high patch-classification AUC with clinical benefit. No funding allocation, paid amount, contractual milestone verification or institutional outcome comparison. The reviewed publisher HTML is unpaginated; source section headings locate the facts.
