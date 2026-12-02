---
type: source
kind: post
title: "The end of the curl bug-bounty"
author: ["Stenberg, Daniel"]
issued: "2026-01-26"
publisher: "daniel.haxx.se"
link: "https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/"
accessed: 2026-10-15
tier: 2
areas: ["AI security and control"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
read-edition-link: "https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/"
imported-from: "inbox/dot escher 2026-10-15/The end of the curl bug-bounty.md"
---

# The end of the curl bug-bounty

## Provenance

Candidate from dot escher 2026-10-15/The end of the curl bug-bounty.md. Imported by codex-1 (gpt-6), with a parallel reader, on 2026-10-15; 3 quoted factual claims checked in primary text. Reading scope: Primary January 26 announcement through Other projects do better/If volume keeps up; February 25 follow-up's platform-change paragraphs.

Read text: [primary edition](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/). Checks and routes: [reader record](../../../logs/importer-2026-10-15-codex-1/late/checked-2.json).

## Who is behind it

Stenberg speaks as a curl maintainer: direct operational knowledge, invested in defending the workflow change.

## Facts

- Since April 2019 program reports 87 confirmed vulnerabilities and over$100000 rewards. "87 confirmed vulnerabilities" (opening). As of 2026-01-26. Original study or issuing organization’s own account. Maintainer's retrospective accounting, not independent audit. ^f1

- Historically above 15% reports confirmed, falling below 5% in 2025. "below 5%" (How we got here). As of 2025 as reported Jan 26 2026. Original study or issuing organization’s own account. No raw cohort data; Stenberg attributes decline partly to AI-generated noise, not controlled identification. ^f2

- Bounties endJan 31; January platform switch to GitHub is reversed by follow-up, returning HackerOne March 1 without money. "no monetary reward" (Actions/Instead; Feb 25 follow-up opening). As of 2026-01-26 and 2026-02-25. Original study or issuing organization’s own account. Reward removal and platform changes are separate; don't present January GitHub recommendation as current. ^f3

## Views

- Daniel Stenberg: Removing monetary incentives may reduce invented reports and triage burden; he explicitly allows that guesses may prove wrong. Experience of volume/quality decline and hoped-for incentive mechanism; uncertainty stated. Confidence is not quantified in the inspected passages unless stated above. ^v1

## Summary

Stenberg ends curl's monetary bounty after reporting sharply lower confirmation rates and substantial triage burden. The announcement is operational evidence of the maintainer's decision, with uncertain attribution of noise to incentives or AI. A February follow-up returns intake to HackerOne while preserving the no-bounty decision.

## Key numbers

- Since April 2019 program reports 87 confirmed vulnerabilities and over$100000 rewards. (opening).
- Historically above 15% reports confirmed, falling below 5% in 2025. (How we got here).
- Bounties endJan 31; January platform switch to GitHub is reversed by follow-up, returning HackerOne March 1 without money. (Actions/Instead; Feb 25 follow-up opening).

## Methods and limits

Administrative announcement and retrospective program statistics; follow-up context, no controlled experiment. First-person maintainer account and peer numbers supplied via HackerOne. Changing intake and rewards together prevents isolating incentive effect. AI attribution partly author inference; no independent report audit.

## 2026-10-19 — codex-2 — gpt-6 (Codex)

**Provenance.** Re-read January 26 author's narrative and comments through fetch-source. Adds cross-project context to the existing decision record; no change to existing topics.

### Facts added
- Stenberg says HackerOne supplied a peer comparison over the preceding year: Ruby, Node and Rails were "mostly flat or declined slightly" while curl's volume rose (Other projects do better). As of January 26, 2026; Stenberg repeats platform-supplied data, with no raw cohort ledger read here. This qualifies generalization from curl. ^f20261019c2a
- In a January 26 comment, a commenter signing Piotr P. Karwasz reports Apache Log4j's bounty received "67 submissions" since July 2024, about half during the last two months; some AI-assisted reports misunderstood its security model. Original commenter account, identity not independently checked in this session; not Stenberg's count, not 67 confirmed vulnerabilities or 67 AI reports. ^f20261019c2b

### View added
- Karwasz says the Log4j PMC intended one final programme adjustment before possible closure at February's end. This is a comment reporting a conditional intention, not evidence that closure occurred. ^v20261019c2a
