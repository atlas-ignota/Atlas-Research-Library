---
type: "source"
accessed: "2026-10-17"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Malicious model artifacts and scanner coverage"]
found-by: "codex-1 (Escher import)"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "On the (In)Security of Loading Machine Learning Models"
author: ["Digregorio, Gabriele","Di Gennaro, Marco","Zanero, Stefano","Longari, Stefano","Carminati, Michele"]
issued: "2025-09-08"
publisher: "arXiv"
arxiv: "2509.06703"
link: "http://arxiv.org/abs/2509.06703"
version: "v3, 2026-03-12"
license: "CC BY 4.0"
imported-from: "dot escher 2026-10-17/On the (In)Security of Loading Machine Learning Models.md"
---

# On the (In)Security of Loading Machine Learning Models

## Provenance
Escher draft checked against v3 HTML and the matching 18-page PDF, dated March 12, 2026; read mechanisms, disclosure accounts, scanner results, survey and limitations. Bibliography verified with bib. Earlier v1/v2 editions used the title *When Secure Isn't: Assessing the Security of Machine Learning Model Sharing*; this is one work. The PDF says it will appear at IEEE S&P 2026; that does not establish a separately inspected proceedings edition. No artifacts executed.

## Who is behind it
Politecnico di Milano security researchers who discovered the vulnerabilities and coordinated with maintainers. The paper acknowledges partial SERICS/NRRP MUR support funded by EU NGEU. Direct technical expertise is strong; vulnerability selection and scanner tests are investigator-designed, with no independent replication here.

## Facts
- Manual analysis found six vulnerability cases across Keras and Skops: "six 0-day vulnerabilities" (§IV introduction; PDF §4). Original author research reported in v3, March 2026; counts concern vulnerability cases rather than population prevalence. ^f1
- The authors report Keras's legacy HDF5 path silently ignored safe_mode and that "Keras acknowledged the concern and fixed the issue in Keras version 3.11.3" (§IV-A, KV.3; PDF §4.1). Original disclosure account, as of March 2026; present patch uptake was not checked. ^f2
- Skops model-card creation silently fell back to joblib for non-Skops files; the accepted fix was "included in Skops version 0.13.0" and required explicit allow_pickle authorization (§IV-B, SV.3; PDF §4.2). Original disclosure account, March 2026. ^f3
- Permissioned tests uploaded unobfuscated proofs of concept weeks after public disclosure. The final labels for two Skops cases were Safe despite the "absence of compatible scanners" (§IV-C, Final Label; PDF §4.3). Original small test, March 2026; queued outcomes are not clean judgments. ^f4
- Of 62 survey completions, analysis retained 53 participants with sharing/loading experience. Keras comfort rose from 4.5/10 to 7.8/10 with safe_mode enabled: "All results presented in the following analysis are restricted to these 53 participants" (§V, UP.1–2; PDF §5). Original convenience survey reported March 2026. ^f5

## Views
- Digregorio and colleagues argue that security-oriented terminology, permissive fallback paths and unsupported-format labels can create excessive confidence. They recommend treating shared models as software, restricting loading expressiveness and making scanner limitations explicit (§VI; PDF §6). These recommendations combine demonstrated mechanisms with an indicative user survey; the paper does not establish equal unsafety of every format. ^v1

## Summary
This work studies model loading at the framework, hub and user-perception levels. It first maps persistence mechanisms, distinguishing whether an artifact supplies executable reconstruction or requires a separately supplied model definition. It then manually reverse engineers security-oriented Keras and Skops paths. The six cases show how apparently data-based representations can still invoke executable behavior during reconstruction, including legacy compatibility and documentation-generation paths. The reported fixes are dated maintainer responses, not a survey of machines currently running the corrected versions.

The hub experiment asks a narrower question: would the integrated scanners recognize the authors' public, unobfuscated examples? Unsupported Skops artifacts could receive reassuring final labels, and a queued scan remained unresolved. These observations establish particular coverage and labeling failures, with no estimate of ecosystem-wide scanner sensitivity. The user survey complements that mechanism evidence: comfort increased substantially when Keras safe_mode was enabled, but this measures self-reported beliefs among experienced volunteers, not actual loading decisions or deployment risk.

The paper argues that format names, safety flags and hub badges cannot substitute for analysis of actual reconstruction and fallback behavior. Its contribution is a set of concrete counterexamples and a useful threat-model taxonomy, rather than a general impossibility proof for safe tensor formats or a current vulnerability inventory.

## Key numbers
Six cases (§IV); Keras 3.11.3 and Skops 0.13.0 fixes (§IV-A/B); 53 of 62 respondents analyzed and comfort 4.5→7.8/10 (§V). These are confirmed in narrative text, rather than inferred from PDF table order.

## Methods and limits
Manual investigator-led analysis, small selected scanner tests and a nonrepresentative convenience survey. Author disclosure accounts are original evidence but were not independently retested. HTML uses Roman section labels; the matching PDF uses decimal labels. No current fleet installation, compromise eradication or format-prevalence estimate was checked.
