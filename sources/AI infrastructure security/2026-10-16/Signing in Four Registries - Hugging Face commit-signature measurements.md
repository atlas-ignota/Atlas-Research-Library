---
type: "source"
kind: "paper"
title: "Signing in Four Public Software Package Registries: Quantity, Quality, and Influencing Factors"
author: ["Schorlemmer, Taylor R.","Kalu, Kelechi G.","Chigges, Luke","Ko, Kyung Myung","Abu Ishgair, Eman","Bagchi, Saurabh","Torres-Arias, Santiago","Davis, James C."]
issued: 2024-01-26
publisher: "arXiv"
link: "http://arxiv.org/abs/2401.14635"
arxiv: "2401.14635"
bib: verified
tier: 1
license: "http://arxiv.org/licenses/nonexclusive-distrib/1.0/"
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Model artifact signing and loading integrity"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Signing in Four Public Software Package Registries: Quantity, Quality, and Influencing Factors

## Provenance
Found through model-signing adoption searches. Read arXiv v2 (April 14, 2024), especially §§II, VI–VII and validity threats; Tables III/VI checked against HTML rows and PDF prose. Work also appeared at IEEE S&P 2024; final publisher DOI not verified. Bib lookup failed with HTTP 503. Document byline supplies correct Bagchi spelling; arXiv abstract metadata has spelling differences. Other version: https://arxiv.org/html/2401.14635v2.

## Who is behind it
Purdue security/software-engineering researchers compare signing across four ecosystems. Their longitudinal and quasi-experimental design is stronger than an adoption announcement, but some quality labels depend on platform UI and policy changes are observational.

## Facts
- Hugging Face's signing target is “the git commits that underlie the package” (§II-C). Original description checked in this study, as of April 2024. It measures GPG commit signing, not OMS detached manifests or signed model-file prevalence. ^f1
- The HF collection enumerated 559,517 repositories, retaining 128,338 non-gated repositories with at least five commits during January 1, 2015–December 31, 2023 (§VI-C–D, Table III). Exact anchor: “for Hugging Face we filtered for packages”. Original selected-population measurement; 5,138 gated models were excluded and repositories with short histories were filtered out. ^f2
- In the 2023 subset the authors report “2.02M commits across the 100K packages” and “only 1.24K are signed” (§VII-A1; Table VI). Original rounded counts, observed by April 2024. The table rounds signed-commit share to 0.1%; this is neither 0.1% of repositories nor 0.1% OMS-signed model artifacts. ^f3
- Of the 1.24K signed 2023 commits, “only 296 (23.9%) were valid” (§VII-A2; Table VI). Original UI-derived classification, 2023 subset. Authors could not acquire HF public keys at scale and used its verification indicator; this is not an independent cryptographic failure diagnosis. ^f4

## Views
- Schorlemmer and colleagues infer registry policy and dedicated tooling matter more for signing adoption than publicized attacks (§VII-C). Their evidence is a cross-registry longitudinal quasi-experiment, with confounding acknowledged; it is not a randomized trial or a measured effect of OMS adoption. ^v1

## Summary
The study follows software signatures across Maven, PyPI, Docker Hub and Hugging Face. Its model-hub result supplies an empirical historical denominator, but the signed object is a Git commit. Data collection aims to cover 2015–2023 and filters for multiple versions; on Hugging Face, five commits serve as a proxy for versions because release tags are inconsistent. Gated repositories are excluded. In 2023, 1.24K signed commits appear among 2.02M commits across about 100K selected repositories, with 296 marked valid by the platform. These rounded counts should remain attached to their commit denominator.

The researchers cannot download Hugging Face users' public keys through a public API, so signature quality is based on the platform's verified indicator. They therefore cannot distinguish every failure mechanism as they can in some software registries. The paper's comparison of policy and tooling offers an adoption hypothesis, not proof that a signed model is safe or actually checked at deployment. It predates the 2025 OMS release and provides no measurement of detached model manifests, tensor-file signatures or verifier use. Its historical evidence should be retained alongside, rather than substituted for, later publisher statements about model signing.

## Key numbers
- 559,517 enumerated; 128,338 eligible repositories over 2015–2023 (Table III; f2).
- 2023: 2.02M commits, 1.24K signed, 296 UI-valid (Table VI; f3–f4).

## Methods and limits
Cloned histories and platform verification labels; selected multi-commit public repositories. Table VI's one-year and all-period columns were kept separate. Counts are rounded and old; no claim is made about 2026 adoption or OMS compliance.
