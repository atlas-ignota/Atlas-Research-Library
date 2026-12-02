---
type: "source"
kind: "paper"
title: "An Empirical Study on Remote Code Execution in Machine Learning Model Hosting Ecosystems"
author: ["Siddiq, Mohammed Latif", "Romel, Tanzim Hossain", "Sekerak, Natalie", "Casey, Beatrice", "Santos, Joanna C. S."]
issued: 2026-01-20
publisher: "arXiv"
link: "http://arxiv.org/abs/2601.14163"
arxiv: "2601.14163"
bib: verified
tier: 1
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

# An Empirical Study on Remote Code Execution in Machine Learning Model Hosting Ecosystems

## Provenance
Found through cross-hub measurement searches. Read arXiv v1 HTML methods, prevalence results, YARA results and limitations; Table 1/5 row and column associations checked against HTML. Bib lookup failed with HTTP 429. The manuscript retains a placeholder TOSEM DOI/ISBN; these are not verified publication identifiers and are omitted. Other version: https://arxiv.org/html/2601.14163v1.

## Who is behind it
Notre Dame researchers and a coauthor at IQVIA study remote/custom-code loading, rather than selling a scanner. Tool-rule coverage and filename heuristics shape their findings. Their discussion sometimes offers causal explanations for ecosystem trends without a causal identification design.

## Facts
- A repository counts as custom-code-bearing if tagged “custom_code” or if it contains named Python entry points such as tokenizer.py, __init__.py, hubconf.py, or modeling_/tokenization_/configuration_ prefixes (§5.2). Original classification method, January 2026 preprint; this is an executable repository-code surface, not a count of unsafe serialized weight files. ^f1
- Table 1 reports Hugging Face 36,697/2,107,935 repositories (1.74%), ModelScope 3,193/68,736 (4.65%), OpenCSG 6,165/192,556 (3.20%), OpenMMLab 16/16 and PyTorch Hub 26/26 containing custom code (§6.1). Exact anchor: “repositories containing custom code”. Original census; references date the ModelScope/OpenCSG totals to October 2025, but the exact synchronized collection date is not stated. The longitudinal creation analysis spans October 2022–September 2025. ^f2
- Researchers compiled “7,657 rules from 25 sources” from 70 candidate YARA sources (§5.2). Original method, January 2026 preprint; exclusions were rules that failed compilation. ^f3
- YARA matched 2,562/36,697 HF custom-code repositories (6.98%), 200/3,193 ModelScope (6.26%), and 24/6,165 OpenCSG (0.39%) (§6.2.4, Table 5). The authors caution these indicate artifacts or environment checks “rather than confirmed malicious behavior”. Original scanner output, 2025 corpus; these counts must not be reported as malware discoveries. ^f4

## Views
- Siddiq and colleagues advocate safer defaults, clearer trust semantics and layered validation (§§7–9), reasoning from code inclusion, static findings and developer discussions. No calibrated probability or measured incident reduction is given. ^v1

## Summary
This paper complements serialization surveys by counting repositories that ship Python code used or potentially used by model loaders. It identifies repositories through tags and characteristic filenames, constructs reachable-code information and runs Bandit, Semgrep, CodeQL and YARA. Five hubs appear in the comparison, with notably different ecosystems and denominators. ModelScope and OpenCSG totals help address the literature's heavy Hugging Face concentration, but the small PyTorch Hub/OpenMMLab collections are not directly comparable with millions of open repositories.

The resulting percentages measure custom-code inclusion under the authors' heuristics. They do not show that all those files execute in every normal deployment, that unsafe weight formats are absent elsewhere, or that the code is malicious. Security smells from static analyzers are another distinct category. The YARA hits are dominated by format identifiers and virtual-environment checks; the authors explicitly reject treating these as confirmed malware. The exact common snapshot date is not specified, and repository creation histories are a different time series from content observation. For later comparison, preserve hub, tag/filename rule, repository denominator and finding type together. The paper supplies no signature prevalence or malicious-payload ground-truth rate.

## Key numbers
- HF 36,697/2,107,935; ModelScope 3,193/68,736; OpenCSG 6,165/192,556 custom-code repositories (Table 1; f2).
- YARA: 2,562 HF, 200 ModelScope, 24 OpenCSG repositories flagged within those custom-code subsets (Table 5; f4).

## Methods and limits
Heuristic collection and static analysis rather than executing all model loaders. Rule matches and CWEs are potential indicators; template publication metadata is incomplete. No independent audit of sampled files, causal trend explanations or dangerous-code ground truth was performed here.
