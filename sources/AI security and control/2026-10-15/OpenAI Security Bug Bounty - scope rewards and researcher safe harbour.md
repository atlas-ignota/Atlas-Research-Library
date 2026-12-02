---
type: "source"
kind: "webpage"
title: "OpenAI — Security Bug Bounty programme brief"
author: ["OpenAI"]
issued: "2026-08-19"
publisher: "OpenAI / Bugcrowd"
link: "https://bugcrowd.com/engagements/openai"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Adoption of outside AI-security controls"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# OpenAI — Security Bug Bounty programme brief

**Provenance.** Official live programme brief, revision published August 19, 2026, and public statistics API retrieved October 15. The browser exposed only the app shell; read the public JSON endpoint linked in that shell. Raw public records and extracted text are in logs/codex-1-bounty-openai-*-2026-10-15.*. This is the same programme formerly at bugcrowd.com/openai; do not count those as separate works.

**Who is behind it.** OpenAI sets scope, severity and awards; Bugcrowd administers the platform. Both benefit from programme participation. Dashboard counts are publisher records, not an independent audit of remediation.

## Facts
- The dashboard reports 657 rewarded vulnerabilities and average payout $1,181.95. Exact fields: "rewardedVulnerabilities":657 and "averagePayout":"$1,181.95" (public /engagements/openai/statistics). The shipped UI labels the average "last 3 months". As of October 15, 2026; original platform telemetry. Do not multiply that recent average by the unwindowed count to estimate lifetime spending. ^f1
- API and ChatGPT standard rewards run $200–$500 P4, $500–$1,000 P3, $1,000–$2,000 P2 and $2,000–$6,500 P1; exceptional programme maximum $100,000. "programMax":100000 (scope.rewardRangeData). Codex has a separate $50–$1,500 standard range, so $200 is not a universal floor. As of retrieved revision; original award schedule, not paid totals. ^f2
- Content-only jailbreaks are non-rewardable, while application-layer data theft and demonstrated security-boundary violations can qualify. The brief nonetheless extends protection to "model issues research" (Model Issues). Same as-of; original distinction between reward eligibility and protected research. ^f3
- OpenAI promises no legal threats/actions for good-faith efforts to comply, including its DMCA claims; compliant security research is "authorized" under CFAA/state analogues, with a limited waiver of conflicting Terms of Use and Usage Policies (Safe Harbor). Same as-of; original contractual assurance, not a statutory exemption. ^f4
- Conditions include prompt reporting, own accounts/data, in-scope systems, privacy/service protection and confidential handling until OpenAI authorizes release, aiming within 90 days. It disclaims third-party authorization and any duty to "defend, indemnify, or otherwise protect" researchers against third-party action (Rules of Engagement; Safe Harbor). Same as-of; original terms. ^f5
- Bugcrowd labels this engagement "Partial safe harbor". The credentials section says testing may still trigger bans, discretionary unbanning excludes content violations, and repeated ban evasion removes researchers (safeHarborStatus; Credentials). Same as-of; original platform classification and operational limits, not a court's finding. ^f6

## Views
- OpenAI says generic jailbreaks require broader research rather than discrete fixes (Model Issues); this explains its scope exclusion but does not show those reports lack safety value. No confidence estimate. ^v1

## Summary
The programme produces a visible count of rewarded vulnerabilities, a recent payment average and an explicit legal commitment. It does not publish a lifetime payout total, an inventory of fixed findings, or a model-safety success rate. The $100,000 ceiling is far above most standard target bands. Security bugs, model misuse, and bio jailbreak campaigns use different routes. Protection for model research is expressly broader than cash eligibility, but remains conditional and does not guarantee account continuity. The separate [[OpenAI Safety Bug Bounty - scope rewards and researcher safe harbour]] covers material agent misuse.

## Key numbers
- 657 rewarded findings; $1,181.95 recent average (statistics; UI; f1).
- $100,000 exceptional cap; API/ChatGPT ordinary P1 $2,000–$6,500 (scope; f2).
- 90-day authorization aim, not automatic publication permission (Rules; f5).

## Methods and limits
Read current public configuration and public statistics; no login or private report access. The API supplies no payout time series, total spending, submission denominator or historical scope snapshot. An award does not establish advance authorization of all actions in a report; see [[Hacking OpenAI - Hacktron 2026]].
