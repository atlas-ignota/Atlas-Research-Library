---
type: source
kind: post
title: "Introducing Aardvark: OpenAI’s agentic security researcher"
author: ["OpenAI"]
issued: 2025-10-30
publisher: "OpenAI"
link: "https://openai.com/index/introducing-aardvark/"
accessed: 2026-10-19
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI security remediation workflows and verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Introducing Aardvark: OpenAI’s agentic security researcher

**Provenance.** Read OpenAI's launch page, including its March 6, 2026 update; found through targeted search. Direct fetch-source returned HTTP 403; the completion pass below recovered the original body through Jina Reader.

**Who is behind it.** The model developer describes its own GPT-5 product; promotional language and self-evaluation.

## Facts
- OpenAI reports OSS discoveries, ten with CVE identifiers: "ten of which have received" (Aardvark for Open Source). As of October 30, 2025; original provider tally, without a report denominator, project ledger or fix times. ^f1
- Findings receive a "Codex-generated and Aardvark-scanned patch" for human review (How Aardvark works). Same date; stated workflow, not evidence of upstream acceptance. ^f2

## Views
- OpenAI expects increasing discoveries and favours cooperative disclosure without rigid deadlines. No quantified confidence. ^v1

## Summary
The launch post describes a GPT-5 security agent available in private beta. Its pipeline starts with a repository threat model, scans changes in that context, attempts to reproduce candidate vulnerabilities in an isolated environment, and attaches proposed patches for human review. OpenAI says the process can also uncover logic flaws, incomplete fixes and privacy issues. These are provider descriptions of intended operation, rather than measurements of downstream engineering effort.

OpenAI reports that the system had been running for several months across its own repositories and external alpha partners. It cites 92% detection of known and synthetically introduced vulnerabilities on “golden” benchmark repositories (§Real impact, today; completion fact below). The post does not publish the benchmark size, a false-positive rate or a project-level validation ledger. Its ten CVE-bearing open-source discoveries are a separate provider tally (§Aardvark for Open Source, f1). Neither figure establishes how many fixes maintainers accepted or the burden of checking unsuccessful reports.

The article also announces plans for free scanning of selected non-commercial open-source repositories and links a cooperative disclosure policy. The separately dated March 6, 2026 update says Aardvark became Codex Security in research preview. That update should be distinguished from the original October 2025 launch claims and private-beta invitation.

## Key numbers
- Ten CVE-bearing OSS findings; not ten projects or ten merged fixes (f1).
- Provider-reported 92% detection of known and synthetic benchmark vulnerabilities; the number of benchmark vulnerabilities is not given (§Real impact, today; completion fact below).

## Methods and limits
Vendor account; no independently measured triage workload. See [[Codex Security research preview - quality claims and maintainer feedback]] for later outcomes.
