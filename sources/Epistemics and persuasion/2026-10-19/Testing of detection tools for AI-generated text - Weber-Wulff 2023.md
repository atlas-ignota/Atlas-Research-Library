---
type: source
kind: paper
title: Testing of detection tools for AI-generated text
author:
  - Weber-Wulff, Debora
  - Anohina-Naumeca, Alla
  - Bjelobaba, Sonja
  - Foltýnek, Tomáš
  - Guerrero-Dib, Jean
  - Popoola, Olumide
  - Šigut, Petr
  - Waddington, Lorna
issued: 2023-12-25
publisher: International Journal for Educational Integrity
link: http://dx.doi.org/10.1007/s40979-023-00146-z
doi: 10.1007/s40979-023-00146-z
arxiv: "2306.15666"
license: https://creativecommons.org/licenses/by/4.0/
tier: 1
bib: verified
accessed: 2026-10-19
areas:
  - Epistemics and persuasion
topics: ["AI text detector evaluation and deployment"]
found-by: codex-1
written-by: gpt-6
retracted: false
status: unreviewed
standing: noncanonical
---

# Testing of detection tools for AI-generated text

**Provenance.** Read the 39-page published PDF hosted by White Rose, especially original methods, error analysis and limits; identified through targeted independent-test search. DOI metadata verified by bib. Earlier edition: https://arxiv.org/abs/2306.15666. Full text: Testing of detection tools for AI-generated text - Weber-Wulff 2023 - Full text.

**Who is behind it.** Eight academic-integrity/computing/education researchers at seven universities; institutional support only, with Uppsala funding open access (p. 29). Two authors organized an academic-integrity conference sponsored by Turnitin and Compilatio, which they state did not affect this study; three were journal editorial-board members and Foltýnek a special-issue guest editor. Turnitin and PlagiarismCheck provided test logins and knew the documents were test material. This is outside research with disclosed relationships, not fully blinded vendor access.

## Facts

- Nine contributors created six cases each: "54 test cases" (p. 9, Methodology). Each category has nine documents: original human English, machine-translated human writing, two untouched ChatGPT sets, manually edited ChatGPT, and Quillbot-paraphrased ChatGPT. Human cases target 10,000 characters including spaces; generated cases at least 2,000 characters. The ChatGPT snapshot is "February 13, 2023" (p. 9); lengths differ by condition and free-tool limits could truncate inputs. ^f1
- Tests of twelve public tools ran "between March 7 and March 28, 2023"; Turnitin ran "between April 14 and April 20, 2023" (p. 10). Original test dates, distinct from the December publication date. Turnitin's results here cannot certify later releases. ^f2
- Their accusation-oriented FPR counts false plus partially false positives: "FPR = (FP + PFP)/N_negative" (p. 20). Table 13, p. 19, gives Turnitin 0/18 human/translated cases (0.0%), versus GPT Zero 9/18 (50.0%): 3/9 original English and 6/9 translations. Rows/columns checked on rendered PDF. Original measurements, as of their respective 2023 tests; zero observed in eighteen is not proof of zero population risk. ^f3
- Undetected cases count negative plus partially negative outputs: "FNR = (FN + PFN)/N_positive" (p. 21). In Table 14, Turnitin misses 0/18 untouched generations, 4/9 manually edited and 6/9 Quillbot versions: 10/36 overall, 27.8%. GPT Zero misses 1/18 untouched, 1/9 manually edited and 1/9 paraphrased: 3/36 overall, 8.3%. As of 2023 tests; original results, rendered rows/columns verified. Category-specific percentages calculated from these counts are respectively Turnitin 0%, 44.4%, 66.7%; GPT Zero 5.6%, 11.1%, 11.1%. ^f4
- Originality.ai and Pangram are not in the tested list; GPT Zero and Zero GPT are separate products (p. 10). The authors note that paid vendors could process "the entire test document" and knew it was a test suite (p. 9), unlike some size-limited free interfaces. Original scope/method disclosure, as of 2023. ^f5

## Views

- Weber-Wulff and colleagues judge the tools insufficiently reliable for academic misconduct decisions, especially after paraphrasing and translation, and say output cannot be the sole basis for accusing students (pp. 25–27). Their sub-80% headline refers to their strict classification approach, not every alternative scoring rule or every untouched-AI subset. ^v1

## Summary

This is a small but deliberately controlled cross-vendor study whose data were created for the test rather than scraped without known provenance. It evaluates both directions of harm: falsely accusing human authors and failing to detect unauthorized machine writing. Its six conditions separate original English writing, human writing translated from seven languages, untouched ChatGPT, manual edits and Quillbot paraphrasing.

The apparent detector ranking depends on what an educator counts as an accusation. On the study's error-analysis rules, GPT Zero misses few generated texts but falsely flags nine of eighteen human/translated cases. Turnitin produces no observed false accusations in that small sample and detects all eighteen untouched ChatGPT documents, yet misses ten of eighteen edited/paraphrased documents. These are different tradeoffs, not a uniform failure of every tool on every input. The headline that no tool reaches 80% accuracy uses strict correct classifications, whereas the paper also reports inclusive, semi-binary and scoring alternatives.

## Key numbers

- Nine documents in each of six categories; 54 total; human targets 10,000 characters, generated minimum 2,000 (f1).
- Turnitin FPR 0/18, FNR 10/36 across all AI conditions; GPT Zero FPR 9/18, FNR 3/36 (f3–f4).

## Methods and limits

- Small contributor-created academic corpus; model generations are early ChatGPT, not later GPT-4o/deep-research workflows.
- False-positive/negative formulas include partial categories. They do not equal a universal vendor-default binary threshold. The nearby prose's phrase about half of positive classifications should not replace Table 13's actual human-case denominator.
- Free-interface input limits, staggered test dates and vendor awareness complicate comparisons. The paper discloses these and inconsistent outputs on repeated queries.
