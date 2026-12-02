---
type: "source"
accessed: "2026-10-18"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI vulnerability discovery, maintainer triage and deployed fixes"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "post"
title: "AI Cyber Challenge and Theori's RoboDuck"
author: ["Xint"]
issued: "2025-08-08"
publisher: "Theori"
link: "https://theori.io/blog/aixcc-and-roboduck-63447"
tier: 2
---

# AI Cyber Challenge and Theori's RoboDuck

**Provenance.** Read the original third-place team's architecture post and the current [finals archive README](https://github.com/theori-io/aixcc-afc-archive). Byline is Xint; no personal author name is supplied. Located through finalist materials.

**Who is behind it.** Theori describes its own CRS and promotes its AI security work. First-hand design and resource estimates, without an independent ablation or production assessment.

## Facts

- One RoboDuck pipeline develops proofs "without fuzzing, symbolic execution, or related techniques" (introduction). As of August 8, 2025; original design account. The full system also uses libFuzzer and Infer, so this is not a claim that RoboDuck entirely replaces those techniques. ^f1
- Bug filtering prices cheap LLM classification at about $0.001/report and richer agent analysis at about $0.50/report; only the "top 20%" or a budget-capped subset proceeds (Agent Based Analysis). Original component estimates, not per-vulnerability or full-CRS costs. ^f2
- Three PoV producers race using Claude Sonnet 3.5, Sonnet 4 and o3; "sibling jobs are terminated" after a verified crash (POV Producer). Patching begins concurrently and repeats if a later PoV invalidates the candidate fix (Patch Generation). Original August system behaviour. ^f3
- The current archive warns it can spend "$1,000 or more in under an hour" and is unsupported, retaining dependencies on permissioned data (README introduction). Original archive status checked 2026-10-18; it is historical source release, not proof of a turnkey installation. ^f4

## Views

- Xint favours an LLM-first design because stronger future models may improve the system without redesign. The team says orchestration and support code caused major failures; these are self-assessments rather than an empirical scaling forecast. ^v1

## Summary

RoboDuck produces many candidate reports, cheaply scores them, applies more expensive agent scrutiny, then attempts executable proofs and repairs. Inputs produced by agents also feed fuzzers. Dedicated source-browsing/debugging tools and remote Docker workers support the reasoning agents. This hybrid architecture makes component prices poor substitutes for end-to-end economics.

## Key numbers

- About $0.001 versus $0.50 per report at two successive filtering stages; top twenty percent selected subject to caps.
- Three competing PoV models; these do not define a fixed number of calls per accepted bug.

## Methods and limits

- Theori's claims of uniqueness and broad effectiveness are not independently established here.
- Existing OSS-Fuzz builds/harnesses materially simplify the task.
- Full text unavailable: plain "All rights reserved" and no reuse licence on the blog. Code licences do not license the article.
