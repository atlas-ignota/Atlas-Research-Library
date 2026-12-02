---
type: "source"
kind: "paper"
title: "ChatGPT for PLC/DCS Control Logic Generation"
author: ["Koziolek, Heiko","Gruener, Sten","Ashiwal, Virendra"]
issued: "2023-09-12"
publisher: "2023 IEEE 28th International Conference on Emerging Technologies and Factory Automation (ETFA)"
link: "https://doi.org/10.1109/ETFA54631.2023.10275411"
doi: "10.1109/etfa54631.2023.10275411"
arxiv: "2305.15809"
tier: 2
bib: "verified"
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# ChatGPT for PLC/DCS Control Logic Generation

**Provenance.** Read the eight-page [author preprint](https://arxiv.org/abs/2305.15809), found through both LLM4PLC and Agents4PLC references. Serial DOI/arXiv helpers matched. The conference paper and preprint are one work; this note records the preprint's experiment.

**Who is behind it.** Three ABB Research authors in industrial automation/software engineering. Domain expertise informs realistic examples, but output quality was informally judged by the investigators and the study is exploratory.

## Facts
- The study collected "10 categories with 10 prompts each" (§IV, p.3), covering algorithms, process/sequential control, interlocks, diagnostics and engineering inputs. Original GPT-4 exploration as of 2023. ^f1
- The authors acknowledge "informal quality scoring" (§VII, p.7), adding that many outputs had not been compiled or thoroughly checked for functional correctness. Original limitation as of 2023; no benchmark-wide validated safety/error rate is available from this study. ^f2

## Views
- Koziolek, Gruener and Ashiwal warn that plausible answers can contain subtle omissions and that experienced control-engineer oversight remains necessary (§VI, p.7). They propose productivity gains as hypotheses for future controlled experiments, rather than presenting a measured industrial productivity effect. ^v1

## Summary
This early study builds a broad prompt collection for PLC/DCS work and examines GPT-4 responses. It includes standard functions, custom mathematics, interlocks, sequential operations and supporting documents. Some examples show useful ST generation and control-domain reasoning. More specific context often improves answers, but expressing detailed wiring and vendor-library references in prose can take more effort than writing the code.

The contribution is a public exploratory corpus and categorized observations. Its favorable examples should not be turned into a proportion of safe controller programs: the authors explicitly state that scoring is informal and many answers were neither compiled nor checked for behavior. There is no commercial assistant integration, controller-download authorization experiment or security attack evaluation.

## Key numbers
- 100 prompts in ten categories (§IV, p.3).

## Methods and limits
One early model, investigator-selected prompts, non-deterministic outputs, informal scoring and incomplete functional checking. Production representativeness was left for readers and later studies to assess (§VII).
