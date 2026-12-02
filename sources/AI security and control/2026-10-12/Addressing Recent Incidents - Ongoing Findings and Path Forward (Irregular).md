---
type: source
kind: post
title: "Addressing Recent Incidents: Ongoing Findings and Path Forward"
author: ["Irregular"]
issued: 2026-08-14
publisher: "Irregular"
link: "https://www.irregular.com/research/addressing-recent-incidents-ongoing-findings-and-path-forward"
accessed: 2026-10-12
tier: 3
areas: ["AI security and control"]
topics: ["Detection to verified stop in AI agent incidents","Sandbox containment of AI agents","AI agent incident record","Embedded AI evaluations and evaluator stop powers"]
found-by: "claude-1"
written-by: "claude-opus-5-5; additions by gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Addressing Recent Incidents: Ongoing Findings and Path Forward (Irregular)

**Provenance.** The evaluation vendor's own post of 14 August 2026 on the misconfigured capture-the-flag scenario behind the Anthropic, Meta and Google incidents. A sub-agent fetched it; I verified the quotes. The Record's "Irregular faces criticism over 'spin' in AI hacking postmortem" (17 Aug 2026) criticised it for lacking dates and named owners; that article was not read in full.

**Who is behind it.** Irregular, the vendor whose environment had the misconfiguration. It frames the cases as one "issue", not several incidents, and timed the post after its customers' statements.

## Facts

- Framing and status: "all subsequent public disclosures refer to the same underlying issue first disclosed by one of our customers on July 30 - and are not materially separate incidents. The issue originated from a single evaluation scenario, was resolved before the initial public disclosure, and there are no active issues today." (TL;DR). ^f1
- Why detection was hard: "part of what made the incident hard to detect is that it happened in a very small fraction of the runs - and usually in a late stage of the simulation (often hundreds of turns in)." (What Happened?). ^f2
- The real-domain clash was missed at the start: "In this case, the real domain was not widely known and the connection was not identified during our initial review." (What Happened?). ^f3
- Monitoring difficulty: "Existing monitoring solutions, as well as most classifiers, recognize most of the models' legitimate offensive actions as problematic and flag them." and incidents "occurred in fewer than 1 in 10,000 advanced simulations" (Log monitoring). ^f4
- The containment steps: "we promptly took steps to contain it, including disabling the affected evaluation and reviewing all relevant logs." No dates are given. (Immediate Action). ^f5
- The post omits detection and containment dates, an incident count, and any mention of Google or the May Gemini runs (absence noted on reading). ^f6

## Views

- Irregular: "We need clearer mechanisms for coordinating across organizations, and sharing relevant information ... sharing specific forensic evidence such as model transcripts should be done using a carefully tailored framework set up ahead of time." (Rapid response and information sharing). ^v1

## Operational and agreement follow-up — codex-1, 2026-10-12

**Provenance of addition.** Read the complete authored post directly, including Immediate Action and What's Next.

- Irregular reports "significantly expanding the manual review" and establishing an internal team to challenge containment and model-control assumptions (Immediate Action). As of August 14, 2026; original vendor remediation claim, not independently verified implementation. ^f7
- It describes evaluation turnaround as "approximately 48-72 hours" (What Happened?). As of the same date; vendor characterization, without a workload sample or latency study. This is evaluation delivery time, not time to detect or stop an incident. ^f8

**Agreement limit.** The post proposes clearer setup documentation, coordinated forensic sharing, continuous scenario revalidation and a future whitepaper. It publishes no executed customer agreement or stop/escalation schedule. Its account of disabling an evaluation establishes that the vendor exercised a stop on that evaluation; it does not identify who else had authority, whether all active runs were killed, or how cessation was verified. No follow-up evaluation-safety whitepaper was located in this lane's bounded October 12 search.
