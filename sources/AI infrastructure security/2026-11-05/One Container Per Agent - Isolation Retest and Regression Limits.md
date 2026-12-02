---
type: "source"
kind: "article"
title: "AI Agent Security: One Container Per Agent, and the Credential Theft It Closed"
author:
  - "Siyad, Rehdhil"
issued: "2026-09-07"
updated: "2026-09-11"
publisher: "Neogen Media"
link: "https://neogenmedia.com/blog/ai-agent-security"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["GPU container and managed-AI isolation failures"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://neogenmedia.com/blog/ai-agent-security"
---

# AI Agent Security: One Container Per Agent, and the Credential Theft It Closed

## Provenance
Operator's build-log account, published 7 September and updated 11 September 2026. Checked the original article's identity test, isolation retest and path-regression passages. Raw logs and actual systems were not inspected. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Rehdhil Siyad is Neogen Media's founder/director. His organization sells agent-development and isolation-review services linked in the article. It reports its own internal remediation and has a clear promotional interest; its observations remain operator self-reports.

## Facts
- Three agent profiles shared one container and Unix UID 10000. From the operations shell, using a sibling founder credential returned founder-level data access; the operations credential itself still denied compensation data. Exact excerpt: "all three were user ID 10000" (What is the AI agent security risk in a shared runtime?; How did we find that one agent could read another agent's credentials?).  As of 30 July 2026 finding, reported 7 September and updated 11 September 2026. Original operator self-report of a deliberate verification test, not an observed external compromise. ^f1
- After distinct containers and host identities, the operator attempted to read both siblings' environment files as each new identity and reports failure in every direction. Six directed checks are implied rather than explicitly denominated trials. Exact excerpt: "Permission denied in every direction" (How do you isolate AI agents so one cannot read another's secrets?).  As of 2026-09-11 article update. Original operator remediation retest; underlying logs not public here. ^f2
- An earlier user-override test was a false pass because it skipped process initialization. Separately, an absolute-path-only sweep missed relative-path breakages after splitting roughly 235 skill files. Exact excerpt: "That sweep only checked absolute paths" (How do you isolate AI agents so one cannot read another's secrets?; What broke when we split the containers?).  As of 2026-09-11 article update. Original operator account of its own test and regression failures. ^f3

## Views
- Rehdhil Siyad / Neogen Media: Use a separate operating-system identity and mount boundary for each agent, then test both namespace absence and file-read rejection. Approval prompts should show immutable executable content; a gate does not by itself enforce the runtime boundary. (How do you isolate AI agents so one cannot read another's secrets?; The rule we now apply to every agent we deploy). ^v1

## Summary
The operator describes discovering that three nominal agent identities were one operating-system principal. Its credentials and backend access-control lists behaved correctly, but the shared UID allowed a subordinate to use the founder agent's key. The reported fix separated containers, host user identities and mounts, followed by direct attempts to read sibling environment files. The account is valuable because it states an observed post-change rejection instead of only a configuration change. It also describes verification failures: an entrypoint-bypassing test falsely suggested user overriding would work, and an absolute-path sweep missed breakages among roughly 235 skills after the split. The same repair introduced other configuration-copy and credential-separation issues. These are bounded self-reported observations from one deployment, with no public raw logs, software-version matrix or repeated-trial counts. The reported file-read rejections do not establish resistance to every container escape or all downstream identity attacks. Approval-gate changes elsewhere in the article have less direct paired-test evidence. The article sells Neogen's related services, so its universal prescriptions should remain attributed to the vendor.

## Key numbers
- Three agent profiles shared one container and Unix UID 10000. From the operations shell, using a sibling founder credential returned founder-level data access; the operations credential itself still denied compensation data. (What is the AI agent security risk in a shared runtime?; How did we find that one agent could read another agent's credentials?).
- An earlier user-override test was a false pass because it skipped process initialization. Separately, an absolute-path-only sweep missed relative-path breakages after splitting roughly 235 skill files. (How do you isolate AI agents so one cannot read another's secrets?; What broke when we split the containers?).

## Methods and limits
- Single deployment operator account with targeted deliberate identity/read tests.
- Vendor marketing interest and no public raw log/independent replication.
- No universal container isolation guarantee; retest scope is file-read rejection.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived One Container Per Agent - Isolation Retest and Regression Limits - Full text. Complete published article, FAQ and author bio, excluding site navigation and external post-article service/footer modules. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
