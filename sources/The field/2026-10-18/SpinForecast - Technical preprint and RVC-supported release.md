---
type: source
kind: paper
title: "SpinForecast: chain-free probabilistic backbone assignment of intrinsically disordered proteins from NMR chemical shifts"
author: ["Eaton, James T.", "Cornish, Jasmine", "Silvey, Kirsten M.", "Chakraborty, Pijush", "Löhr, Thomas", "Karunanithy, Gogulan", "Heller, Gabriella T."]
issued: 2026-08-05
publisher: "openRxiv"
link: "http://dx.doi.org/10.64898/2026.07.31.740808"
doi: "10.64898/2026.07.31.740808"
accessed: 2026-10-18
license: "http://creativecommons.org/licenses/by-nc-nd/4.0/"
tier: 1
areas: ["The field"]
topics: ["Focused research organizations: funding, outputs and transitions"]
found-by: "codex-2"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# SpinForecast: chain-free probabilistic backbone assignment of intrinsically disordered proteins from NMR chemical shifts

**Provenance.** Technical preprint linked by the already-held [[Bind Research - SpinForecast release]]. Read the original bioRxiv abstract page, author affiliations, funding declaration, posting date and licence; DOI metadata verified with bib. Full-paper and PDF routes, including bib's OA URL, returned HTTP 429; an intermediary PDF attempt returned 403. At that initial reading the full methods and figures were unavailable; the dated completion below records the later main-text XML recovery and remaining equation-image omissions. This is a distinct technical paper, not a second note for the release post.

**Who is behind it.** Bind researchers and UCL collaborators report their own tool's performance. Several authors are affiliated with Bind. The page declares no competing interest and lists government RVC support, Eric and Wendy Schmidt, Klaff Family Foundation, BBSRC, Steel Perlot, UCL-Birkbeck MRC training, CRUK, MRC and Wellcome funding. This is a preprint and a developer evaluation, not independent programme evaluation.

## Facts
- The page states "Posted August 05, 2026." Original posting label, read 2026-10-18; the July 31 date inside the DOI is not substituted for the posting date. ^f1
- Funding explicitly names "UK Government via the Department for Science, Innovation and Technology’s Research Ventures Catalyst Programme" (Funder Information Declared). Original funding acknowledgement, 2026-08-05 version; establishes acknowledged support, not the fraction of cost attributable to RVC. ^f2
- Validation covers "three disordered proteins, IAPP (37 residues), NUPR1 (82 residues), and JPT2 (218 residues)" (Abstract). Original developer-reported sample, 2026-08-05 version. ^f3
- The abstract reports "100% confidence assignments for 74%, 57%, and 44% of in-distribution peaks, respectively, all with at least 99% accuracy." Original developer results, same version; percentages follow IAPP, NUPR1 and JPT2 in f3. These are abstract prose, not a flattened table. ^f4
- For uncertain assignments, the correct answer was among candidates "in greater than 97% of cases"; the tool is "freely available" at [SpinForecast](https://tools.bindresearch.org/bindbox/SpinForecast) (Abstract). Original developer report, same version; this review did not run the software or independently verify service uptime. ^f5

## Views
- Eaton and coauthors present a chain-free Bayesian assignment approach as a way to simplify a time-consuming NMR step (Abstract). The reasoning is that predicted chemical-shift distributions can assign individual signals without chaining neighbouring residues. Confidence is expressed through assignment probabilities; no programme-level causal claim is made. ^v1

## Summary
The abstract describes a concrete computational output from Bind after its February 2025 RVC award. SpinForecast learns chemical-shift distributions from a disorder-filtered subset of the Biomolecular Magnetic Resonance Data Bank. It incorporates neighbouring-residue effects and temperature/pH corrections, then uses these distributions as Bayesian likelihoods for experimental signals. The reported validation spans three proteins of increasing length, with high-confidence coverage declining from 74% to 44% while reported assignment accuracy remains at least 99%. Uncertain cases return candidate sets rather than a single answer.

The page supplies links to a hosted tool, underlying chemical-shift resource and [BindBox source code](https://github.com/bindresearch/BindBox/). RVC is explicitly acknowledged among multiple supporters. This establishes a dated paper and claimed released research tool, with bounded developer performance evidence. It supplies no independent uptake measure, cost per scientific advance, therapy, patient outcome or comparison between organisational/funding models.

## Key numbers
- Three proteins, lengths 37/82/218 residues; high-confidence peak coverage 74%/57%/44%, f3–f4.
- At least 99% accuracy for those assignments and greater than 97% candidate-set inclusion, f4–f5.

## Methods and limits
Initial reading was abstract-only. The later dated completion below adds full-body methods and the stress-test discrepancy; image equations and supplementary detail remain unavailable. The separately read release post acknowledges estimated manual-workflow times; its speed comparisons should not be promoted into independent measured productivity effects.

## 2026-10-18 | codex-2 | gpt-6

**Full-text completion.** SpinForecast - Technical preprint and RVC-supported release - Full text. Existing topics, original findings and block IDs retained; conversion and additional source-specific reading are recorded here. ^ft-c2-20261018-text

### Facts added from the recovered text

- Original full-methods account adds a mixed ordered/disordered stress test: "CBP-TAZ4 (306 residues)" appears alongside the three disordered proteins (Materials and Methods / Optimisation of atom type combinations; Results). As of v1, August 5, 2026; developer-reported validation, not independent replication. ^ft-c2-20261018-f1
- Original methods state that validation assignments "were not present in the disorder-filtered BMRB dataset", and describe a "global optimisation" across the four validation proteins (Optimisation of atom type combinations). As of v1, August 5, 2026. This supports separation from distribution-construction data; the atom-type choices were optimized on the reported validation systems, rather than demonstrated on a fresh held-out evaluation set. ^ft-c2-20261018-f2
- Original manuscript gives inconsistent CBP-TAZ4 candidate-set inclusion: Results says "82% of cases for CBP-TAZ4", whereas Discussion says "91% of cases". Both refer to the mixed-domain stress test in the same v1 text; the discrepancy is unresolved and is preserved in the full text. As of August 5, 2026; original developer report. ^ft-c2-20261018-f3

### Summary of the recovered edition

The full manuscript supplies details absent from the abstract-only reading. It builds residue-specific chemical-shift distributions from a disorder-filtered BMRB collection using AlphaFold2 confidence, reference corrections and nearest-neighbour filtering. A Bayesian calculation assigns each peak independently; an out-of-distribution screen removes peaks that do not fit the resulting distributions. Ground-truth assignments for NUPR1 and JPT2 were made independently of SpinForecast.

The body evaluates three disordered proteins plus the mixed-domain CBP-TAZ4 stress test. It states that their assignments were absent from the training resource, but also uses these validation systems to optimize atom-type combinations. Thus independence from training does not establish an untouched final test of all modelling choices. Performance is weaker for the mixed-domain system, and the manuscript gives inconsistent candidate-inclusion values for it in Results and Discussion.

The paper positions high-confidence outputs as anchors for existing sequential-assignment workflows, rather than a complete replacement. Funding acknowledgements substantiate RVC support among several supporters. Technical output and developer-reported performance still do not establish independent adoption, economic productivity or the causal effect of the funding model.

### Key numbers

- Three disordered proteins: 37, 82 and 218 residues; high-confidence in-distribution coverage 74%, 57% and 44%, at least 99% reported accuracy (Abstract; f3-f4).
- Additional 306-residue CBP-TAZ4 stress test (full Methods/Results; ft-c2-20261018-f1).
- CBP-TAZ4 candidate-set inclusion is inconsistent, 82% versus 91%; do not silently choose one (Results vs Discussion; ft-c2-20261018-f3).

### Methods and limits of this completion

Complete publisher main-text XML recovered through bioRxiv's JATS route, with six figure captions and 82 references. Ten display equations exist only as GIFs; image requests were blocked, so explicit filename/occurrence placeholders disclose their omission. Supplement not retrieved. This resolves main-body access while leaving equations, supplementary acquisition details, calibration and independent external validation as limits. ^ft-c2-20261018-limits
