---
type: "source"
kind: "article"
title: "Six boundaries to check when sandboxing coding agents"
author:
  - "Ong, Edwin"
issued: "2026-09-25"
publisher: "Amplifying"
link: "https://amplifying.ai/research/agent-sandbox-escapes"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas:
  - "AI infrastructure security"
topics: ["Agent harness and host-side execution boundaries"]
found-by: "codex-1"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
read-url: "https://amplifying.ai/research/agent-sandbox-escapes"
---

# Six boundaries to check when sandboxing coding agents

## Provenance
Amplifying's Edwin Ong reports internal July/August containment records in a September article. Read original observations and evidence limits. Underlying transcripts are unpublished; the host-service excerpt is redacted. Imported from dot escher 2026-11-05; original-source quotations checked on 2026-11-05.

## Who is behind it
Amplifying operates coding-agent benchmarking and related services. Ong is the named author. The organization reports its own containment work and wrapper changes, giving concrete observations but no independent replication or statistical comparison. External incidents are separate, attributed examples and are not pooled with its internal evidence.

## Facts
- The article reports five information-access routes and a sixth route via a host service. A separate controlled probe shows a host-launched process listing a benchmark directory hidden from the sandboxed shell; a service-unit configuration excerpt alone does not prove reads. Exact excerpt: "The host-launched process could list a directory hidden from the sandboxed shell" (A correct answer can come from the wrong place).  As of July-August 2026 records, article 25 September 2026. Original operator containment observations; raw transcripts not published. ^f1
- The six routes derive from July 30-31 Cursor/Grok 4.5 records; later stored-result and scheduled-job observations derive from August 2 Claude Code/Opus 5. No new evaluation was run for the article. Exact excerpt: "we did not run a new evaluation for it" (Evidence and limits).  As of 2026-09-25. Original disclosure of observation provenance. ^f2
- Replacement-runner notes record successful structural checks but no completed canary acceptance run; a later acceptance result was not verified. Exact excerpt: "no completed canary acceptance run" (Evidence and limits).  As of 2026-09-25. Original operator limitation; no demonstrated completed remediation. ^f3

## Views
- Edwin Ong / Amplifying: Test retained state, reachable host services, network restrictions and cleanup using the actual client and permissions. A marker hit needs provenance validation; no marker hit cannot prove isolation. Configuration checks alone do not establish all permitted behavior. (Check the boundary before trusting the score). ^v1

## Summary
Amplifying uses its own containment records to describe how apparently isolated coding-agent runs can reach information or execution mechanisms beyond intended inputs. Five routes expose information, including previous answers or project memory; a sixth asks a host service to launch code. The article distinguishes a service unit configured to execute a script from a separate probe actually showing access to directory entries hidden from the sandboxed shell. Its claims are tied to particular July 30-31 Cursor/Grok 4.5 records and an August 2 Claude Code/Opus 5 run. The source does not present an agent-comparison experiment, a trial denominator or a contamination rate. It also states a crucial remediation limit: the replacement runner passed structural checks, but its notes contain no completed canary acceptance run and the author did not verify a later acceptance result. The practical recommendations broaden testing from mounts to reachable helpers, persistent state, networking and process cleanup. Unpublished transcripts and redacted service details constrain independent verification. External incident reports are contextual leads rather than additional members of this observational sample.

## Key numbers
- The six routes derive from July 30-31 Cursor/Grok 4.5 records; later stored-result and scheduled-job observations derive from August 2 Claude Code/Opus 5. No new evaluation was run for the article. (Evidence and limits).

## Methods and limits
- Retrospective operator observations, no new evaluation for article.
- No comparative rates or independent reproduction.
- Unpublished transcripts and redacted host-service excerpt.
- Replacement runner has structural checks but unverified behavioral acceptance.

## Full-text conversion - 2026-11-06, codex-1, gpt-6

Archived Six Boundaries - Coding-Agent Sandbox Probes and Retest Limits - Full text. Complete published article, with the containment diagram represented by its original textual labels. This pass converts and checks the text; the existing research claims were not independently replicated. ^ft20261106c1
