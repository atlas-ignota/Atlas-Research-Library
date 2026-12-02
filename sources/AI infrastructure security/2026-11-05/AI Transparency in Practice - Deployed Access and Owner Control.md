---
type: "source"
kind: "report"
title: "AI Transparency in practice: What was learnt from third-party audit of recommender systems at LinkedIn and Dailymotion."
author:
  - "Chen, Jiahao"
  - "Bandy, Jack"
  - "Buckley, Dave"
  - "Bhatia, Ruchi"
issued: "2024-10-31"
publisher: "Christchurch Call Foundation"
isbn: "978-1-0670444-0-4"
link: "https://storage.ghost.io/c/f2/8e/f28e0f52-893f-4369-bd17-6ef79707f882/content/files/2024/11/Christchurch-Call-AI-Transparency-in-Practice-Report-October-2024.pdf"
license: "Copyright Christchurch Call Foundation; reproduction requires reference to Foundation or authors (p.2)"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 2
areas:
  - "AI infrastructure security"
topics: ["Confidential execution and data access for AI audits"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://storage.ghost.io/c/f2/8e/f28e0f52-893f-4369-bd17-6ef79707f882/content/files/2024/11/Christchurch-Call-AI-Transparency-in-Practice-Report-October-2024.pdf"
---

# AI Transparency in practice: What was learnt from third-party audit of recommender systems at LinkedIn and Dailymotion.

## Provenance
Participating researchers' report of Phase 1 of the Christchurch Call Initiative on Algorithmic Outcomes, found through the dot draft and checked against the complete official report. Cover/title/byline and printed pp.2,8-13,20-22 read. The two dataset figures are on printed pp.11 and 12 respectively, not both pp.11-13. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Jiahao Chen (Responsible AI LLC), Jack Bandy (Transylvania University), Ruchi Bhatia (HP), and Dave Buckley (independent consultant) participated as external auditors. Acknowledges support from New Zealand, France and US governments, Microsoft, OpenMined, Dailymotion, CSET and Twitter/X. The authors assess a pilot in which they participated; data owners and tooling developers contributed. No independent malicious-host security evaluation.

## Facts
- The LinkedIn dataset had approximately 70 million rows, each representing the top-ranked post in one user's feed session. Exact excerpt: "The LinkedIn dataset consisted of ~70 million rows of data related to LinkedIn public post activity." (printed p.11, LinkedIn data assets).  As of 2024-10-31. Original participating auditors' report; row counts describe records, not audits. ^f1
- The Dailymotion dataset comprised approximately 10 million video-impression/metadata records. Exact excerpt: "For Dailymotion, data was provided for ~10 million records of videos." (printed p.12, Dailymotion data assets).  As of 2024-10-31. Original participating auditors' report. ^f2
- Data owners retained query approval and finding-validation authority. Exact excerpt: "the data owner retains the authority to approve or deny auditors’ queries, as well as validate the researcher’s findings" (printed p.8, Remote data science).  As of 2024-10-31. Original account of the pilot's access design. ^f3
- Auditors did not see raw production data; requests were approved by owners before execution. Exact excerpt: "we were never able to see the real data" (printed p.21, Benefits and challenges of a privacy-preserving audit setup).  As of 2024-10-31. Original participating auditors' experience. ^f4
- Differential privacy was owner-dependent; OpenDP was used when required. For LinkedIn the authors spent the budget on a contingency table and continued analysis client-side. Exact excerpt: "Use of differential privacy was not a requirement from all data owners participating in this pilot" (printed p.9, Differential Privacy; contingency-table implementation printed pp.12,21).  As of 2024-10-31. Original pilot methods. ^f5

## Views
- Chen, Bandy, Buckley and Bhatia: Effective audit requires interaction with owners, since algorithm context changed interpretation; realistic mock-data distributions and broader access are needed. Enclaves to hide regulator code are proposed future work, not a demonstrated capability. (printed pp.20-22). ^v1

## Summary
The pilot enabled four external researchers to run approved analyses against recommender impression data held by LinkedIn and Dailymotion, using PySyft remote data science and, where owners required it, OpenDP differential privacy. The usable accomplishment was mediated production-data analysis without transferring raw records. Owners still approved queries, provided context and validated findings. The authors found that context mattered: Dailymotion's algorithms applied in different settings, while smaller and cleaner mock data did not reliably predict production analysis behavior. LinkedIn's contingency table allowed postprocessing after one privacy-budget expenditure. The authors recommend wider and more relevant data, improved tooling and more realistic mocks. This is operational-access evidence, with no test that a dishonest host exposed all data or faithfully executed secret audit code.

The scale is substantial for a pilot: approximately 70 million LinkedIn feed-session rows and 10 million Dailymotion video records (printed pp.11–12). Those are input records rather than independent audit trials. The access boundary is explicit: data owners approved queries and validated findings (p.8), and researchers never saw raw production data (p.21). Differential privacy was required by some owners, rather than uniformly across the pilot (p.9). Consequently the report supports the feasibility of approved remote analyses. It supplies no independent check against incomplete data disclosure, selective query approval or dishonest execution by the host.

## Key numbers
- The LinkedIn dataset had approximately 70 million rows, each representing the top-ranked post in one user's feed session. (printed p.11, LinkedIn data assets).
- The Dailymotion dataset comprised approximately 10 million video-impression/metadata records. (printed p.12, Dailymotion data assets).

## Methods and limits
- Participating-auditor account of one pilot; no hostile-host test or independent reproducibility audit. Data row counts are not trial denominators. Scope limited by owner-supplied data, code approval and explanatory cooperation. Future proposals must stay distinct from completed work.

## Reproduction status
plain "All rights reserved" and no separate reuse licence verified: printed p.2 says "All rights reserved by The Christchurch Call Foundation. © 2024". The following sentence also says "This report may not be copied, reproduced, distributed or publicly displayed without reference to The Christchurch Call Foundation or the Report Authors." No full text is made under the standing plain-ARR default; this records the attribution condition rather than claiming that it demands prior permission.
