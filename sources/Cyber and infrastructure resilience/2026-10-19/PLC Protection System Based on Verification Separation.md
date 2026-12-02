---
type: "source"
kind: "paper"
title: "PLC Protection System Based on Verification Separation"
author: ["Pan, Xiaojun","Li, Haiying","Li, Xiaoyi","Xu, Li","Sun, Yanbin"]
issued: 2022
publisher: "Computers, Materials & Continua"
link: "http://dx.doi.org/10.32604/cmc.2022.021020"
doi: "10.32604/cmc.2022.021020"
accessed: "2026-10-19"
license: "https://creativecommons.org/licenses/by/4.0/"
tier: 2
areas: ["Cyber and infrastructure resilience","AI security and control"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# PLC Protection System Based on Verification Separation

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/PLC Protection System Based on Verification Separation.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: Publisher HTML; journal issue 71(2), 2022 per draft/bib still needed.

**Who is behind it.** Guangzhou University authors, Haiying Li at Laval University. Funding statement lists Chinese national/regional public research grants. Authors evaluate their own prototype; declare no conflicts.

## Facts

- Unanswered monitor requests time out after 30 seconds. Exact excerpt: "After 30 s, if the monitoring station does not give a command" (3.4 System Workflow; sentence ends data will be discarded). As of 2022 article. Original author design description. ^f1
- The performance test averages 200 repetitions per query-data length, not approval of human-reviewed control commands. Exact excerpt: "We performed 200 tests for each query data length" (4.1, paragraph beginning Since we are intercepting various HMI commands). As of 2022 article. Original author experiment; same paragraph says query command time-delay test. ^f2

## Views

- Pan and colleagues propose separating PLC verification from the control path with a monitoring decision. They explicitly distinguish query-command timing from command approval that depends on a person (§4.1). ^v1

## Summary

The prototype inserts a verification/monitoring step into PLC-related communications and defines a timeout for requests that receive no decision. Its latency experiment repeats query tests at different data lengths. That is narrower than measuring how quickly a human operator can approve or reject a control action, which the paper intentionally leaves outside the timing result. The widely reusable lesson from the source is therefore a measurement boundary: fast interception of queries does not establish fast end-to-end human authorization or safe handling of all plant operations. The note retains the timeout and repetition-count facts verified from prose, and avoids a newly inferred figure value. The authors test their own prototype; no independent replication, realistic plant incident or deployment acceptance record was checked. This is a control-architecture experiment with stated workflow assumptions, not a general certification of industrial or AI-system safety.

## Key numbers

- Unanswered monitor requests time out after 30 seconds. (see [[#^f1]]).
- The performance test averages 200 repetitions per query-data length, not approval of human-reviewed control commands. (see [[#^f2]]).

## Methods and limits

Read author/abstract, system workflow, experimental query-latency discussion, summary limitations, funding and license; no visual figure validation or replication.

## Source and versions

- https://www.techscience.com/cmc/v71n2/45784/html
- https://www.techscience.com/cmc/v71n2/45784
- https://doi.org/10.32604/cmc.2022.021020
