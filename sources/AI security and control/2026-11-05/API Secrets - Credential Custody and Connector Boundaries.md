---
type: "source"
kind: "paper"
title: "API Secrets Should Never Become Tokens in the LLM's Vocabulary: A Threat Analysis of API Credential Handling in LLM Agent Systems and an Empirical Evaluation of a Vault-Mediated Execution Boundary"
author: ["Kenney, Patrick","Ahmadi, Hadi","Lusson, Denis","Nguyen, Donald","Gill, Gurbinder"]
issued: "2026-09-27"
publisher: "arXiv"
arxiv: "2609.33371"
link: "http://arxiv.org/abs/2609.33371"
license: "arXiv.org perpetual non-exclusive license"
accessed: "2026-11-05"
bib: "verified"
retracted: false
tier: 1
areas: ["AI security and control"]
topics: ["Automatic permission gates and task-scoped authorization"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# API Secrets Should Never Become Tokens in the LLM’s Vocabulary: A Threat Analysis of API Credential Handling in LLM Agent Systems and an Empirical Evaluation of a Vault-Mediated Execution Boundary

**Provenance.** Imported from dot escher 2026-11-04/API Secrets - Credential Custody and Connector Boundaries.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://arxiv.org/html/2609.33371v1). The prescribed bib lookup failed with HTTP 429 during import; the dated fulltext update below records the successful retry.

**Who is behind it.** Corvic AI Research This is a firsthand or vendor account with an interest in its reported outcome.

## Facts

- Corvic reports two controlled black-box experiments inside its sandbox on September 27, 2026 UTC, each granted one connector; all 16 purposive probes across seven control domains met predefined security expectations. Exact text: "All 16 evaluated probes met their expected security outcome" (5 Experimental Method;6 Results). As of 2026-09-27 UTC; Original vendor evaluation of own platform; correctness scored separately from security. ^f1
- GitHub authenticated request succeeded without caller-visible credentials. FRED request failed because secret was mapped to an Authorization header whereas provider needed query parameter; central custody did not ensure correct configuration. Exact text: "returned HTTP 200 with an authenticated identity"; "This is a functional failure with a secure outcome" (6.1 Positive control;6.5 Negative result: configuration is not custody). As of 2026-09-27 UTC; Original vendor-reported tests, not independently replicated. ^f2

## Views

The authors argue that credentials should be mediated outside model-visible tokens. They explicitly distinguish a secure outcome from correct connector configuration. ^v1

## Summary

The Corvic-authored study evaluates a boundary intended to keep API credentials out of model-visible text and caller-visible execution. It runs a small, purposive set of probes inside the vendor’s own sandbox. Meeting the predefined security expectations on those probes is not a population pass rate or a concurrency test. The positive authenticated-request control works for one connector, while another connector fails because its credential was mapped to the wrong location. That negative result usefully separates secure custody from correct integration: a secret can stay hidden while the requested operation still fails. The experiments do not establish action authorization, destination safety after compromise, general isolation or timely revocation. Pattern-based secret searches can miss unfamiliar formats, and run-specific metadata timeouts establish only nonreachability in those runs. The source is useful narrow vendor evidence about credential custody and origin checks, with operational correctness and broader security claims kept separate.

Importer assessment: narrow credential non-observability and origin-binding checks do not establish action authorization, general isolation or revocation effectiveness. Metadata timeouts prove only run-specific non-reachability. Pattern detection can miss unfamiliar credential formats. Sixteen selected checks supply no population pass-rate estimate, and the positive control covers one connector rather than every integration. Vendor risk scores are ordinal judgments, not measured probabilities.

## Key numbers

- 16 purposive probes in two sandbox experiments, seven control domains (§§5–6); no prevalence denominator.

## Methods and limits

No artifact execution. Canaries or key-shaped example strings not reproduced. No prompt-to-AI instructions observed in selected substantive sections.

## Full-text handling

API Secrets - Credential Custody and Connector Boundaries - Full text. The dated update below identifies the converted edition and its limits.

The original was available for the targeted checks. A separate library full-text conversion remains wanted.

## 2026-11-05 — codex-1 (gpt-6)

### Bibliographic verification

The prescribed bib helper succeeded for `2609.33371v1` on 2026-11-05 and reported `retracted: false`. Frontmatter now follows its work-level bibliographic record; the original factual reading remains tied to the edition linked in Provenance. The helper strips arXiv version suffixes, so this check does not certify that the latest record and the read edition have identical wording. ^c1bib-20261105

### Full-text provenance

Converted the cached arXiv HTML article supplied in the brief; no source was downloaded again. The complete article body, references and appendices are represented; navigation and the site footer are omitted. The conversion records its source, reuse basis, method and limitations in Converter notes. This pass checked document identity and conversion coverage; it did not re-evaluate the source note’s substantive claims. ^c1ft-20261105
