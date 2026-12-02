---
type: source
kind: paper
title: "How secure is AI-generated code: a large-scale comparison of large language models"
author: ["Tihanyi, Norbert", "Bisztray, Tamas", "Ferrag, Mohamed Amine", "Jain, Ridhi", "Cordeiro, Lucas C."]
issued: 2024-12-21
publisher: "Empirical Software Engineering"
link: "https://doi.org/10.1007/s10664-024-10590-1"
doi: "10.1007/s10664-024-10590-1"
arxiv: "2404.18353"
accessed: 2026-10-15
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI coding tools and software delivery"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# How secure is AI-generated code: a large-scale comparison of large language models

**Provenance.** DOI bibliography verified with bib; read the open [arXiv v2](https://arxiv.org/abs/2404.18353v2), December 11, 2024, especially generation/classification methods, Table 8 and limitations. Journal version and FormAI-v2 dataset are versions/components of this work. Found through searches for large comparative secure-code benchmarks. Findings below are the inspected preprint's, not a claim to have checked later publisher revisions.

**Who is behind it.** Researchers at ELTE, TII, Oslo, Guelma, Manchester and Amazonas, with formal-verification expertise. TII affiliations mean the evaluation is not wholly independent of the tested Falcon models' developer. Authors also develop/use ESBMC, the verifier. No causal country comparison is designed.

## Facts

- From 331,000 compilable generated programs, clone filtering leaves "310 531 unique files" (§5.2, p.20). Original 2024 dataset; nine models, neutral zero-shot generation of C programs. ^f1
- Within the 500-second verification budget, 192,757 programs fail a checked property (62.07%), 8.27% verify, 26.99% time out and 2.67% error (Table 8, p.24). Anchor: "Verification Unknown" (legend). Original 2024 experiment; unknown/error cases are not secure. ^f2
- Vulnerable-program fractions range from Llama2-13B 51.30% to Gemma-7B 67.01%; GPT-4o-mini 57.14%, Falcon-180B 62.07%, Mistral-7B 62.08%, Gemini Pro 1.0 63.91% (Table 8, p.24; "VF (%)"). Original 2024 measurements, confounded by generation and verifier completion rates. ^f3

## Views

- Authors conclude no tested model provides an acceptable unvalidated production-code baseline; verifier budgets and unexamined vulnerability classes make the measured vulnerable fraction a lower bound (§§6–7). ^v1
- Library assessment: useful comparative formal checking with substantial model differences, but neither independent replication of a national-origin result nor evidence of politically conditioned behavior. ^v2

## Summary

FormAI-v2 compares stand-alone C programs rather than web services or repository patches. Formal checking produces counterexamples for detected safety/security violations, reducing reliance on subjective LLM grading. Its aggregate population is large, but selection of compilable programs, model-specific program complexity and unequal verifier completion still make a country ranking unjustified.

## Key numbers

- Table 8 lower-bound vulnerable fractions: f2–f3. The endpoint includes memory/arithmetic safety properties and is not interchangeable with exploit success, a scanner alert or an LLM security score.

## Methods and limits

ESBMC with k-induction/unlimited unwinding and a 500-second per-program ceiling; compiler screening and NiCad clone removal precede analysis. The paper illustrates ESBMC 7.6.1 and specifies checker options in §5.3.1/Figure 6. Counts provide precision for this generated corpus, not random samples of all software. Design flaws, cryptographic weaknesses and many injection classes fall outside checker scope. Over a quarter of programs remain unknown. No political prompts, Chinese model cohort, inferential country effect, formal confidence interval or independently repeated model ranking is supplied. This extends the same team's original GPT-3.5 FormAI work, rather than independently replicating it.
