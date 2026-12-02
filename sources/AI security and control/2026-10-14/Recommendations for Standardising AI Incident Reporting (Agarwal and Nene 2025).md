---
type: source
kind: paper
title: "Advancing Trustworthy AI for Sustainable Development: Recommendations for Standardising AI Incident Reporting"
author: ["Agarwal, Avinash", "Nene, Manisha J"]
issued: 2025-01-01
publisher: "arXiv"
link: "http://arxiv.org/abs/2501.14778"
arxiv: "2501.14778"
accessed: 2026-10-14
tier: 2
areas: ["AI security and control"]
topics: ["Public AI incident databases and coverage"]
found-by: "claude-1"
written-by: "claude-opus-5-5"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
doi: "10.23919/ITUK62727.2024.10772925"
csl-type: preprint
---

# Recommendations for Standardising AI Incident Reporting (Agarwal and Nene 2025)

**Provenance.** An arXiv paper (2501.14778v1, dated 1 January 2025 on the PDF). A delegated reader found it while searching for comparisons of AI incident databases. It was retrieved with `fetch-source` and read in this session, including §§1–5 and Tables 1–9. `bib` is pending because the arXiv lookup was rate-limited. Fields come from the PDF. Any venue publication was not checked.

**Who is behind it.** Avinash Agarwal of India's Telecommunication Engineering Centre (Ministry of Communications) and Manisha Nene of the Defence Institute of Advanced Technology (Ministry of Defence). They are government standards people; the paper argues for ITU-led standardisation. The analysis is descriptive tabulation of the two databases' public data.

## Facts
- Counts "as on 05-05-2024": AIAAIC 905 incidents; AIID 657 (Table 1). ^f1
- Method: the authors examined policies, scope, procedures and review of AIID and AIAAIC, and "Submitted an incident to each database to discern their reporting protocols" (§3). ^f2
- AIID submitter concentration, Table 4: Daniel Atherton 149 incidents (23%), Anonymous 96 (15%), Khoa Lam 93 (14%), Ingrid Dickinson 49 (7%). The authors summarise: "just four individuals, excluding the anonymous ones, have reported half of the incidents in AIID" (§5.5). ^f3
- AIID source concentration, Table 5: theguardian.com 143 reports, theverge.com 95, nytimes.com 94, washingtonpost.com 71, wired.com 69. "The top sources of the reports submitted to AIID are from American or European newspapers" (§5.5). ^f4
- AIAAIC by country, Table 8: USA 424 incidents (46.9%), UK 59 (6.5%), China 53 (5.9%). ^f5
- AIID deployers, Table 7: Tesla 39, Facebook 36, Google 28, unknown 23, Amazon 21, OpenAI 20. ^f6
- Reporting incentives: "incident reporting in both databases is voluntary and lacks incentives. Without legal mandates or rewards, reporting relies on reporters' discretion and motivation, potentially resulting in underreporting" (§5.4). ^f7
- AIM: "Unlike AIID and AIAAIC, AIM currently does not accept open submissions" (§2.3). ^f8
- Schemas: "only six fields are compatible between the two datasets" (§5.3). ^f9

## Views
- The authors recommend that the AI incident databases "Define guidelines for AI-incident database quality audits", and "Develop standards for automated incident reporting" through AI applications themselves. They call for "sector-specific legal provisions to mandate or encourage AI-incident reporting" (Recommendations 2, 5, 4). ^v1
- They infer that "Existing AI-incident databases particularly lack representation from developing and underdeveloped countries" (§5). ^v2

## Summary
A descriptive comparison of the two crowd-sourced public AI incident databases, the AIID and AIAAIC, as of May 2024. Both are open to anyone, unpaid and voluntary. Coverage is concentrated: four named editors account for about half of AIID incidents, and the top seven submitters for over 70%. Reports come mainly from a handful of US and UK outlets. AIAAIC's incidents are about 47% US. Only six data fields line up between the two schemas. The authors conclude that the record reflects who chooses to submit and what Anglo-American media cover. They propose standard taxonomies, quality audits, mandated or incentivised reporting, and automated reporting by AI systems.

The main point is that the public record is a product of a few people's reading habits. A missing incident therefore says little about whether the incident occurred.

## Key numbers
- AIAAIC 905 and AIID 657 incidents, 5 May 2024 (Table 1; ^f1).
- Top four named submitters cover about half of AIID incidents (Table 4; §5.5; ^f3).
- Guardian 143, Verge 95, NYT 94 reports (Table 5; ^f4).
- AIAAIC: 46.9% US, 6.5% UK, 5.9% China (Table 8; ^f5).
- 6 compatible fields between the schemas (§5.3; ^f9).

## Methods and limits
- Counts of database contents, not coverage against any external benchmark.
- A single snapshot from May 2024. The AIID has since more than doubled; see [[A Pragmatic Classification Framework for AI Incident Monitoring (Mengesha et al 2026)]].
- The test submissions are described only procedurally.

## 2026-10-15 — codex-2 — gpt-6 (Codex; exact serving variant not exposed): bibliography

The prescribed bibliography helper succeeded for "\"2501.14778\"". Frontmatter now uses that verified record and its retraction check. Previous author: ["Agarwal, Avinash", "Nene, Manisha"]. Bibliographic first-publication dates and any journal/preprint records do not replace the read-edition dates in the original note; substantive claims were not revalidated in this metadata pass.
