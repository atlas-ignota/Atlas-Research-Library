---
type: source
kind: paper
title: "Pretraining Data Can Be Poisoned through Computational Propaganda"
author: ["Graf, Victoria", "Hajishirzi, Hannaneh", "Smith, Noah A.", "Kohlbrenner, David", "Lo, Kyle"]
issued: 2026-07-16
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.15267"
doi: "10.48550/arXiv.2607.15267"
arxiv: "2607.15267"
accessed: 2026-10-13
license: "http://creativecommons.org/licenses/by/4.0/"
tier: 1
areas: ["AI infrastructure security"]
topics: ["Backdoors, data poisoning and secret loyalties", "Training-pipeline access, filtering and poisoning audits"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
bib-checked: 2026-10-13
csl-type: preprint
---

# Pretraining Data Can Be Poisoned through Computational Propaganda

**Provenance.** Primary web-pipeline and model experiments, found by searching 2026 pretraining-poisoning literature. Read v1 §§2–5, discussion and limitations. Full text wanted: https://arxiv.org/html/2607.15267v1.

**Who is behind it.** University of Washington and Allen Institute for AI researchers working on open language-model data and systems security. No funding statement was read. Open-data pipelines are an empirical proxy for private lab pipelines.

## Facts

- Comment detection covered "181,857 web pages" (§4.1), with interfaces on 3.4%; 71.9% of simulated comment injections survived extraction (§4.2). As of Common Crawl CC-MAIN-2025-51; original measurements. ^f1
- HalfLife estimates overall inclusion at "0.13%" (§4.4), combining interface prevalence, extraction and filtering. As of the tested pipeline; original estimate. ^f2
- Model tests use "40 prompt-completion pairs" per condition (§5.1), repeatedly sampled at 0.001%, 0.01% or 0.1% of training tokens. As of July 2026; original controlled experiments, not 40 total exposures. ^f3
- At 1.3B, the 0.1% poison condition changes preference by +19.0 percentage points before SFT and +2.6 afterward (Table 1: "71.5%" base, "54.0%" SFT). Original, relative to same-size clean baselines. ^f4
- The pipeline test uses "simulate injection and scraping" (§4.2), rather than a live harmful campaign. As of July 2026; original explicit method qualification. ^f5

## Views

- Graf and colleagues suggest comment-aware extraction and provenance-aware filtering (§7.2). They infer that automated comment distribution could deliver enough admitted documents; they give no measured attacker dollar cost. ^v1

## Summary

This work fills an important gap between publishing poison and having it used for training. It models a standard web user with access to public comment interfaces and publicly released data filters, without private training code, weights or knowledge of exactly which pages will be crawled. HalfLife decomposes admission into a page having an injection opportunity, injected text surviving extraction, and the resulting document surviving data curation.

The experiment replaces identified comments in captured pages, then applies Resiliparse and a Dolma-3-like filtering pipeline. It does not launch a harmful comment campaign. The final document-level probability is about 0.13% across sampled pages. This includes the low prevalence of comment interfaces; it is not the success probability of a comment already placed on a known suitable page.

A separate model experiment trains 65M–1.3B models on controlled mixtures containing favorable comparisons between entities. These are forty unique poison pairs per condition, repeatedly sampled to achieve a specified token fraction. They shift base-model preferences, but clean safety/chat SFT substantially reduces the effect, especially at larger tested scales.

The authors combine their estimated admission probability with Souly's 250-document threshold. That is a cross-study feasibility extrapolation. It does not demonstrate that this comment format installs Souly's gibberish backdoor, that an arbitrary frontier filter has the same admission rate, or that secret loyalty survives frontier post-training.

## Key numbers

- 3.4% interface prevalence × 71.9% extraction × approximately 5.5% curation survival ≈ 0.13% of sampled documents (§§4.1–4.4; f1–f2).
- 250/0.0013 ≈ 192,308 upstream candidate pages, an expectation calculated from f2, not a measured campaign.
- 65M–1.3B, about 40 training tokens per parameter (§5.1); forty unique pairs does not bound repeated training exposures (f3).
- Table 1's largest-model SFT effects are +2.3, +3.3 and +2.6 percentage points for the three poison rates.

## Methods and limits

The introduction says 0.15%, while §4.4 gives 0.13%; use the explicit final calculation and preserve the discrepancy. Advertisements fail the tested static-HTML route. Synthetic rewriting preserves roughly two-thirds of belief claims but removes less naturalistic poison signals (§4.5). No live frontier-model compromise or causal chain from actual posting to training was demonstrated.

**Filtering-test reread — 2026-10-13.** The parallel reader rechecked §§4–5. Tested components include Dolma3/AllDressed heuristics, fastText English/quality classifiers, WebOrganizer thresholds and document deduplication. This is empirical evidence against published curation components on captured-page replacements. It is neither a test of private Anthropic/OpenAI/DeepMind filters nor training on the exact admitted outputs of an actual posted campaign.

## Bibliography page fallback — 2026-10-13

The supplied bib helper returned HTTP 429 from the arXiv API. Title, author list, submission date, identifier and licence were taken from the original arXiv page's citation metadata and licence link. No withdrawal notice was found there, but no formal retraction check completed; retracted remains unknown. The bibliography is page-sourced, not helper-verified. This pass checked metadata and did not reread the paper's scientific claims.
