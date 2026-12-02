---
type: source
kind: report
title: Artificial Writing and Automated Detection
author:
  - Jabarian, Brian
  - Imas, Alex
issued: 2025
publisher: National Bureau of Economic Research
link: http://dx.doi.org/10.3386/w34223
doi: 10.3386/w34223
report-number: NBER w34223; BFI 2025-116
tier: 2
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

# Artificial Writing and Automated Detection

**Provenance.** Read the complete BFI working-paper edition dated 26 August 2025, especially methods and Tables 2–5/A.1; found while tracing independent Pangram evaluations. Text: https://bfi.uchicago.edu/wp-content/uploads/2025/09/BFI_WP_2025-116.pdf. Bib verifies the same-title NBER September 2025 work; its PDF returned 403, so edition identity beyond title/authors is not established. The October BFI research brief is a separate summary, not the paper. All figures below refer to the August BFI edition.

**Who is behind it.** University of Chicago Booth researchers in economics and applied AI. Jabarian acknowledges Booth CAAI, BFI's Behavioral Economics program and Google Cloud Research support; authors declare no financial/personal conflicts (p. 1). No detector-vendor sponsorship is disclosed. This is an outside audit with favorable commercial-detector conclusions, not a vendor's own test; funding from Google is relevant because a Google generator is evaluated.

## Facts

- The main design has "1,992 human passages per source model" (p. 5): 200 Amazon reviews, 200 blogs, 300 news pieces, 1,000 novel excerpts, 100 restaurant reviews and 192 resume passages. These same 1,992 human texts are reused across generator comparisons; each generator supplies 1,992 AI counterparts (pp. 5–6; Table A.1, p. 20, rendered PDF checked). Original August 2025 corpus, based on six pre-2020 human datasets. ^f1
- Human mean lengths by genre are 79.57, 198.98, 459.88, 966.77, 133.08 and 789.51 words in the order above; Table A.1 labels the measure "Mean words" (p. 20, rendered rows checked). AI mean lengths range from 76.68 to 1,037.75 words across the shown genre/generator cells. Original corpus statistics, August 2025 edition; these are means, not minimum input requirements. ^f2
- Generator IDs are gpt-4.1-2025-04-14, claude-opus-4-20250514, claude-sonnet-4-20250514 and gemini-2.0-flash. The detector appendix identifies Pangram "API v2025-05", GPTZero API v2 and OriginalityAI's Turbo endpoint (appendix D, pp. 26–27). Original version disclosures; API versions are not necessarily detector-model checkpoints, and Turbo's exact model revision is unspecified. ^f3
- At genre/detector thresholds fitted to maximize TPR minus FPR on the evaluated corpus, Tables 2–3 report FPR ranges: Pangram 0–0.75%, GPTZero 0–2.38%, Originality 0–2.18%; FNR ranges across genre/generator cells: Pangram 0–2.00%, GPTZero 0–7.00%, Originality 0–4.48%. Table 2 is headed "Detector False Positive Rates by Genre" (pp. 9–10; rendered cells checked). Original August 2025 analysis; percentages are the printed proportions multiplied by 100, not reconstructed error counts. ^f4
- At raw score threshold 0.5, pooled human FPR is GPTZero 0.71%, Originality 0.11%, Pangram 0.00%. Table 5, "False Negative Rates at Different Raw Thresholds", gives respective FNRs for GPT-4.1 / Opus 4 / Sonnet 4 / Gemini 2.0 Flash: GPTZero 0.25% / 2.91% / 0.85% / 1.46%; Originality 16.06% / 37.33% / 18.77% / 2.70%; Pangram 1.31% / 2.16% / 1.51% / 2.72% (Tables 4–5, p. 11; rendered cells checked). Original August 2025 analysis on f1's corpus; reported proportions converted to percentages. A common raw cutoff is not equivalent calibration across products. ^f5
- Short-text and rewriting tests are separate: stubs have fewer than 50 words, with 160 human texts and 160 AI texts per generator; the humanizer uses the "StealthGPT default rewrite endpoint" (pp. 14–15; appendix B). Original stress-test design, August 2025; headline untouched-text rates do not measure these conditions. ^f6

## Views

- Jabarian and Imas judge commercial detection substantially better than older studies suggest, particularly Pangram, and recommend policy-specific false-positive caps rather than unqualified accuracy claims. Their preferred tolerances are policy judgments, while rates depend on corpus and threshold (pp. 3–4, 16–18). ^v1

## Summary

This working paper is a significant favorable outside evaluation of commercial detection. It pairs human passages from six genres with outputs from four 2025 generators, reporting multiple operating points rather than a single accuracy score. Pangram has particularly low reported errors on the main corpus. GPTZero and Originality also perform well when genre-specific thresholds are selected to maximize separation, while an older open RoBERTa baseline performs poorly.

The fixed-threshold tables qualify the headline. At raw cutoff 0.5, Originality misses 37.33% of Opus 4 outputs despite its low human FPR, whereas GPTZero and Pangram have much lower FNRs in that same pooled comparison. This is not a contradiction between fixed and optimized results: the operating points differ. However, thresholds fitted and evaluated on the same corpus cannot be treated as held-out deployment performance. Stub and StealthGPT tests probe additional conditions, which should be cited separately rather than borrowing untouched-text results.

## Key numbers

- 1,992 distinct human passages, reused across comparisons; 1,992 generated passages per each of four generators (f1).
- Six human genre means roughly 80–967 words (f2); shorter-than-50-word stress tests are separate (f6).
- Both optimized and fixed-threshold FPR/FNR preserved in f4–f5.

## Methods and limits

- Favorable calibration uses the evaluated corpus; no independent calibration/test split is established in the read methods. Human originals are shared across generator comparisons.
- Do not infer integer error counts from the rounded table proportions. Exact per-tool retained/error denominators were not reconstructed from the replication package.
- Footnote 6 on p. 9 claims nonzero medium/long Pangram FNR only for two blog conditions, but Table 3 also has nonzero Opus/Gemini news cells; this note follows the table. The prose claim that Pangram dominates across all thresholds likewise should not replace Table 5's actual comparisons.
- No original native/non-native subgroup comparison was found. No Turnitin test. Version labels limit transfer to later Pangram/GPTZero/Originality models, other languages or prevalence-study samples.
