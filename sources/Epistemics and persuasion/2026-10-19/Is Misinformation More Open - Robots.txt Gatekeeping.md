---
type: "source"
accessed: "2026-10-19"
areas: ["Epistemics and persuasion"]
topics: ["Web content access and AI training-data licensing"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "paper"
title: "Is Misinformation More Open? A Study of robots.txt Gatekeeping on the Web"
author: ["Steinacker-Olsztyn, Nicolas","Gosain, Devashish","Dao, Ha"]
issued: "2025-10-11"
publisher: "arXiv"
link: "https://arxiv.org/abs/2510.10315"
doi: "10.1145/3774904.3792625"
arxiv: "2510.10315"
tier: 1
license: "CC BY 4.0"
---

# Is Misinformation More Open? A Study of robots.txt Gatekeeping on the Web

**Provenance.** Found in searches for measured access asymmetries. Read arXiv v4, revised August 12, 2026, carrying the WWW 2026 text. ArXiv bib verifies the work; separate DOI lookup returned HTTP 404, although that DOI is printed in the paper. Frontmatter date is first preprint issue.

**Who is behind it.** Saarland University, IIT Bombay and Max Planck Institute for Informatics researchers. Labels come from Media Bias/Fact Check (MBFC); its judgments and English-language coverage constrain interpretation. No funding statement located.

## Facts
- Starting lists: 3,369 reputable-news and 710 misinformation domains. The comparison is "Among websites with a robots.txt file" (§1, PDF p.2): among 3,179/493 valid files, 60.0%/9.1% disallow at least one AI agent (§§3.2/4.1). Original May 2025 measurement; conditional file-sample percentages, not percentages of all starting domains. ^f1
- Historical files use "4-month intervals between 1 September, 2023 and 1 May, 2025" (§3.2, PDF p.4). Reputable-site disallow rates rise 23% to nearly 60%; misinformation 4.6% to 9.2% (§4.4, PDF p.6). Keep the historical 9.2% separate from cross-sectional 9.1%. Original archived declarations. ^f2
- In live probes, "the only parameter varied was the User-agent value" (§4.3, PDF p.6). Anthropic-AI blocking: 516 reputable sites (18.0%), 58 misinformation sites (10.2%); ClaudeBot: 711 (24.8%), 147 (25.6%). Original response tests using declared identities, not observed real-company crawls. ^f3
- Initial live control: 2,877/576 sites return 200-level responses; another 14/11 fail the final control (§4.3, PDF p.6). Printed percentages do not all reproduce from these stated exclusions. Preserve counts and reported rates without inventing a harmonized denominator. ^f4
- Authors state "we do not verify crawler behavior" and cannot establish training inclusion from exclusion policies (§5.2, PDF p.8). Original scope statement as of v4. ^f5

## Views
- Authors warn selective reputable-source withdrawal could make accessible content more misinformation-heavy. This is a mechanism concern, without a downstream model-quality test (§§5–6). ^v1

## Summary
The study separates a strong asymmetry in declarations from a more complicated pattern of live blocking. It constructs MBFC-based groups, compiles 63 AI-related user agents, fetches robots files from seven geographic regions and retains the most permissive valid result. The headline comparison applies to sites providing a valid robots file.

For live access, it changes user-agent headers while holding other request properties constant and brackets probes with controls. Both groups reject purported AI requests. ClaudeBot's reported rejection rate is similar across groups, despite the declarations gap. The headline therefore does not directly estimate the quality of the actually accessible web.

## Key numbers
- Starting domains 3,369/710; valid files 3,179/493; disallow 60.0%/9.1% (f1).
- Live counts and denominator caveat: f3–f4.

## Methods and limits
MBFC classification, site popularity and business models, archive coverage and selected agent list matter. Header impersonation misses IP rules and authenticated identity. The exact live-test date is unclear in read passages. No measured training-data composition or human-access loss follows.

## Other versions and full text
- [Proceedings DOI](https://doi.org/10.1145/3774904.3792625).
- Is Misinformation More Open - Robots.txt Gatekeeping - Full text
