---
type: "source"
kind: "paper"
title: "DITTO: A Context-aware Pickle-based Pre-Trained Model Scanner for Effective Security Audits"
author: ["Qin, Qiaolin", "Li, Wanpeng", "Baudry, Benoit", "De Carli, Lorenzo", "Li, Heng", "Merlo, Ettore"]
issued: 2026-10-07
publisher: "arXiv"
link: "http://arxiv.org/abs/2610.10735"
arxiv: "2610.10735"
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

# DITTO: A Context-aware Pickle-based Pre-Trained Model Scanner for Effective Security Audits

## Provenance
Newest measurement preprint found while following scanner literature. Read arXiv v1 PDF and HTML, including §§III, V–VII and Tables II/V/IX/X; table values checked against the HTML rows. Bib lookup failed with HTTP 429. The source contains an example adversarial prompt aimed at an LLM scanner; its instruction text is omitted here and from the library conversion. Other version: https://arxiv.org/html/2610.10735v1.

## Who is behind it
Researchers at Polytechnique Montréal, Liverpool, Université de Montréal and Calgary propose and evaluate their own scanner. It uses an LLM for semantic assessment, so performance depends on analyzer choice and policies for distinguishing demonstrations from malicious intent. Preprint, not an independently audited hub census.

## Facts
- The study collects repositories created July 1, 2025–June 30, 2026 with more than 1,000 monthly downloads: 10,023 repositories. It identifies “9,544 Pickle-based PTMs across 929 repositories (9.3%)” (§III-A; Table II). Original selected-population measurement, published October 7, 2026; files and repositories are distinct denominators. ^f1
- Of 10,125 suspected files, 8,859 had valid Hugging Face Pickle results: 5,840 safe, 2,998 caution, 21 unsafe. Among files lacking results, 685 were independently confirmed Pickle, 580 non-Pickle and one inaccessible (§III-A, Table II). Exact anchor: “685 as Pickle-based”. Original source; snapshot collection date is not specified beyond the cohort window. Files with valid hub results were assumed to be Pickle rather than all independently verified. ^f2
- Authors manually inspected the 685 unscanned Pickle files and 21 hub-unsafe files and “identify no malicious deserialization behavior” (§III-B4). Original review, as of October 2026 preprint. This does not label every file in the 9,544-file census benign. ^f3
- PickleBench contains 1,051 files, 959 benign and 92 malicious, mixing collected models with synthetic attacks (§V). Table V reports DITTO 100% scan coverage, 0% FNR and 0.7% FPR; PickleScan 1,033/1,051 analyzed, 0% FNR and 28.7% FPR. The metrics explicitly exclude failures: “not counted as FPs or FNs” (§VI-A). Original self-evaluation, October 2026; zero FNR does not cover unscannable files. ^f4
- The table gives DITTO mean end-to-end time 4.211 seconds/file versus PickleScan 0.206, ModelScan 0.162 and Fickling 0.247 (§VI-B, Table V). Original same-machine benchmark; DITTO uses DeepSeek-V4-Flash-0731 by default. Analyzer substitution introduces 24 false negatives for GPT-4.1-nano versus none for the tested Gemini variant (Table IX). These are benchmark outcomes, not hub production latency or universal model rankings. Exact anchor: “introduces 24 false negatives” (§VI-D2). ^f5

## Views
- Qin and colleagues argue faithfully tracking Pickle state plus contextual reasoning reduces false alerts without hiding complex execution (§§IV/VI). They acknowledge stochastic assessments and adversarial-prompt limitations (§VII); no formal guarantee of malicious-intent detection is claimed. ^v1

## Summary
The prevalence component studies recently created, popular repositories rather than all Hugging Face files. Its 9.3% figure describes repositories containing at least one identified Pickle-based file in that cohort. It checks suspected unscanned formats through isolated PyTorch loading, restricted NumPy loading or archive inspection; files with valid hub scan results are accepted as Pickle. Thus it improves on extension-only counting while retaining a platform-label assumption. Its 685 confirmed files lacking valid results are evidence of coverage gaps, not evidence of malicious uploads. Likewise, all 21 examined hub-unsafe files were judged benign.

The scanner evaluation uses a separately constructed benchmark. DITTO tracks state transitions and submits a compact security-relevant context to an LLM. Table V favors it on both coverage and false alerts, at considerably greater per-file cost. Failure-to-analyze is measured separately, so a baseline's zero reported FNR is not complete malicious-file recall. Results are sensitive to the semantic analyzer and what counts as malicious when a payload is an obvious demonstration. The paper contains reporting inconsistencies: Table V and surrounding prose give F1 0.966, but the RQ1 answer says 0.996; the ablation table gives 0.785 while a later answer says 0.759. This note uses the tables and avoids treating the inconsistent summary numbers as independent results.

## Key numbers
- 929/10,023 selected repositories; 9,544 files (§III-A; f1).
- 685 confirmed Pickle files without valid results; 21 unsafe labels manually judged benign (§III; f2–f3).
- 959 benign/92 malicious benchmark; DITTO 0.7% FPR, PickleScan 28.7% on successfully analyzed subsets (Table V; f4).

## Methods and limits
Original authors' sampling, manual labels and scanner comparison; artifacts not independently rerun. Cohort window is not an exact observation timestamp. Benchmark composition, current scanner versions and LLM judgment prevent interpreting these rates as malicious prevalence or live-platform recall. Arithmetic/table rows checked, underlying payloads not executed.
