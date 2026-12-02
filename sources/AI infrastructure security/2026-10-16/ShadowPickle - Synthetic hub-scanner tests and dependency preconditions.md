---
type: "source"
kind: "paper"
title: "ShadowPickle: Evading Machine Learning Model Scanners via Stealthy Pickle Deserialization Attacks"
author: ["Pradhan, Dhruv", "Nambiar, Sarang", "Soremekun, Ezekiel"]
issued: 2026-07-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2607.17503"
arxiv: "2607.17503"
bib: verified
tier: 2
license: "http://creativecommons.org/licenses/by/4.0/"
accessed: "2026-10-16"
areas: ["AI infrastructure security"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ShadowPickle: Evading Machine Learning Model Scanners via Stealthy Pickle Deserialization Attacks

## Provenance
Found while following PickleCloak and 2026 scanner literature. Read arXiv v1 HTML attack assumptions, benchmark methods, §VII-A and Tables IV/V; a delegated reader also checked relevant evaluation sections. Bib lookup failed with HTTP 429. Other version: https://arxiv.org/html/2607.17503v1.

## Who is behind it
Singapore University of Technology and Design researchers evaluate their own attack and benchmark. The study labels injected demonstrations malicious; its claims about compromise require reading the dependency-installation assumptions. No vendor scan business interest is stated.

## Facts
- The evaluation uses “3000 malicious injected models” (1,000 per attack type) and 3,000 benign HF models (§VI/§VII-A). The benign set is the top 3,000 most-liked text-generation models; injection bases are popularity ranks 3,600–4,600. Original synthetic benchmark, July 2026 preprint; these are not 3,000 malicious uploads discovered in the wild. ^f1
- The overwritten-module attack requires installing a supplied/shadowing library: “users would have to install it with instructions” (§IV-B1); the limitations reiterate the requirement. Original attack precondition, 2026. A file using an already modified dependency is different from a weight-only exploit on an otherwise clean machine. ^f2
- The authors uploaded “five (5) representative malicious models” to each of HF, ModelScope, OpenCSG and GitHub (§VII-A, Table V). The overwritten-module variant evaded all five HF-integrated scanners tested; PyPI/external-module variants were flagged by HF PickleScan but not the other four. Original controlled uploads, exact test dates unstated; OpenCSG did not scan their repository, and no model-specific issue was reported by ModelScope/GitHub. Absence of a scan must not be treated as a measured false-negative rate. ^f3
- In the synthetic benchmark, “PickleScan and ModelScan” had “zero (0) recall” (§VII-A; Table IV). Original author experiment on this attack set; it does not measure detection of arbitrary public-hub malware or updated versions after disclosure. ^f4

## Views
- Pradhan and colleagues argue module trust and code-bearing dependencies need analysis beyond Pickle import lists (§VIII). They attribute the overwritten-module bypass to trusting familiar module identities despite altered implementations. No uncertainty interval or hub-wide risk estimate is provided. ^v1

## Summary
ShadowPickle demonstrates that a model can reference apparently acceptable modules whose implementations have been replaced or fetched through an accompanying dependency. Its benchmark combines three attack variants with selected popular Hugging Face models. The evaluated scanners differ sharply in their response to those variants, and the online upload experiment confirms that selected files can receive no warning from several services.

These findings require strong qualification. The overwritten-module attack depends on the user installing the malicious library; external/PyPI paths involve additional code distribution. Thus the result is partly a dependency-supply-chain attack rather than solely malicious bytes in a model file. The 3,000 injected samples were created by researchers, while only five representative uploads per hub were used for online checks. ModelScope/GitHub reporting absence and an OpenCSG scan that never ran are not equivalent to an executed clean scan. Some summary arithmetic and sample totals in the manuscript vary across sections; this note retains the explicit §VII-A populations and qualitative per-variant outcomes rather than combining its aggregate evasion percentages. The work supplies no prevalence measurement of real malicious uploads or signed artifacts.

## Key numbers
- 3,000 injected plus 3,000 benign benchmark files; five controlled uploads per hub (§VII-A; f1/f3).
- Five HF services tested; overwritten-module variant missed by all five under the required dependency installation (Table V; f2–f3).

## Methods and limits
Adversarial synthetic construction and very small online sample. Public scanners are changing targets, exact testing dates are absent, and dependency preconditions limit transfer to ordinary loading. No independent execution or reproduction.
