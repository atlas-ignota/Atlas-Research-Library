---
type: "source"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "ATLANTIS: AI-driven Threat Localization, Analysis, and Triage Intelligence System"
author: ["Kim, Taesoo","Han, HyungSeok","Park, Soyeon","Jeong, Dae R.","Kim, Dohyeok","Kim, Dongkwan","Kim, Eunsoo","Kim, Jiho","Wang, Joshua","Kim, Kangsu","Ji, Sangwoo","Song, Woosun","Zhao, Hanqing","Chin, Andrew","Lee, Gyejin","Stevens, Kevin","Alharthi, Mansour","Zhai, Yizhuo","Zhang, Cen","Jang, Joonun","Jang, Yeongjin","Askar, Ammar","Kim, Dongju","Fleischer, Fabian","Cho, Jeongin","Kim, Junsik","Ko, Kyungjoon","Yun, Insu","Park, Sangdon","Baik, Dowoo","Lee, Haein","Heo, Hyeon","Gwon, Minjae","Lee, Minjae","Baek, Minwoo","Min, Seunggi","Kim, Wonyoung","Jin, Yonghwi","Park, Younggi","Choi, Yunjae","Jung, Jinho","Lee, Gwanhyun","Jang, Junyoung","Kim, Kyuheon","Cha, Yeonghyeon","Kim, Youngjoon"]
issued: "2025-09-18"
publisher: "arXiv / Team Atlanta"
link: "https://arxiv.org/abs/2509.14589"
arxiv: "2509.14589"
license: "CC BY 4.0 (arXiv paper; code has separate component licences)"
tier: 1
---

# ATLANTIS: AI-driven Threat Localization, Analysis, and Triage Intelligence System

**Provenance.** Read the 151-page v1 technical report's competition, architecture and patch-evaluation sections (§§2-3,7), not every component implementation. Serial bib lookup verified title/authors. The [team-hosted PDF](https://team-atlanta.github.io/papers/TR-Team-Atlanta.pdf) is another edition of this work. Checked arXiv's CC BY licence and the repository's actual LICENSE separately.

**Who is behind it.** The winning Georgia Tech/Samsung Research/KAIST/POSTECH team documents its own design and results. Detailed engineering primary evidence; no independent deployment audit.

## Facts

- Atlanta achieved a "total score of 392.76 points" and used the "highest total budget ($103.3K)" (§2.4, printed p.9). Original scored-round account as of September 2025. This is operating-resource use, separate from $100,000 development Azure credits and $150,000 development LLM credits described in §2.3. ^f1
- Atlantis runs Azure Kubernetes infrastructure provisioned with Terraform, separating shared CRS services from per-project managers; managers run C/Java/multilingual discovery modules and patch/SARIF modules (§3.1, pp.10-11). The report says "only ATLANTIS-Patch was able to utilize our custom LLM" (p.11). Original system description, not a claim that the whole CRS is one fine-tuned model. ^f2
- Logged module outputs differ from official scores because of truncation, duplication and manual reassessment: "results presented here differ from the final official scores" (§3.3, p.13). Original authors' qualification. Its 1,003 generated PoVs and 41 passing logged patches must not replace distinct officially scored vulnerability totals. ^f3
- The [actual repository licence](https://raw.githubusercontent.com/Team-Atlanta/aixcc-afc-atlantis/main/LICENSE) specifies "GNU General Public License, version 3 (GPL-3.0)" unless individual components say otherwise. Current source inspected 2026-10-18; original code licence, distinct from this paper's CC BY licence and conflicting with an MIT label reported in its README. ^f4

## Views

- The team advocates complementary discovery pipelines, per-project isolation, deduplication and rigorous validation. Its patch metric is plausibility under supplied PoVs/tests, not formal proof of semantic repair (§7 evaluation). ^v1

## Summary

Atlantis orchestrates multiple independent techniques and shares useful inputs rather than depending on a single agent. Per-project managers divide compute and LLM resources, verify/deduplicate crashes, request repair, associate SARIF reports and submit bundles. A centralized LLM proxy tracks budgets. This engineering lets a fault in one task coexist with progress on others.

The report gives enough design detail to investigate the winning system, but several result layers require care: official score, organiser-verified submissions and truncated internal logs count different objects. Its September edition still uses seventy seeded vulnerabilities and reports 55 projects from 28 repositories; the corrected official denominator and later SoK accounting supersede those cohort descriptions.

## Key numbers

- Official score 392.76; final operating expenditure $103.3k.
- Table 5 separates Azure $73.9k and LLM $29.4k; these cells were cross-checked against the later SoK HTML resource table. Development, staff and upstream maintenance costs are separate.

## Methods and limits

- Architecture documentation and team-run evaluation; no evidence here of hospital/industrial maintainers operating it.
- Do not infer real zero-day counts from total PoV or passing-patch logs.
- ATLANTIS - Team Atlanta AIxCC final technical report - Full text
