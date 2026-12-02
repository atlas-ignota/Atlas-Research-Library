---
type: "source"
kind: "post"
title: "OpenClaw Partners with VirusTotal for Skill Security"
author: ["Steinberger, Peter","O’Reilly, Jamieson","Quintero, Bernardo"]
issued: "2026-02-07"
publisher: "OpenClaw Blog"
link: "https://openclaw.ai/blog/virustotal-partnership"
tier: 2
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Adoption of outside AI-security controls"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# OpenClaw Partners with VirusTotal for Skill Security

**Provenance.** Original vendor mitigation announcement, fetched and read in full. Separate from researchers' findings in [[ToxicSkills - Snyk agent skills audit February 2026]] and [[OpenClaw malicious skills bypassing screening - Unit 42 June 2026]].

**Who is behind it.** Project founder, security adviser and VirusTotal representative describing their own partnership. Deployment and efficacy claims are self-reports.

## Facts

- Published bundles receive hash lookup/upload and Gemini-powered Code Insight. Malicious verdicts are "instantly blocked from download"; suspicious packages retain a warning (How it works/For skill publishers). As of February 7, 2026; original vendor description. ^f1
- "All active skills are re-scanned daily" (How it works). Same date; stated schedule, not measured execution/completion. ^f2
- Publication precedes assessment completion: "scan runs asynchronously" (For skill publishers). Same date/provenance. ^f3

## Views

- The authors warn "VirusTotal scanning won’t catch everything." They explain that natural-language attacks can avoid signatures and known-threat databases (What this is). ^v1

## Summary

The intervention screens distribution rather than confining executing agents. Benign auto-approval, suspicious warnings and malicious blocking are distinct outcomes. The page supplies no recall or latency measurements and does not claim that clean skills are safe.

## Key numbers

- Daily rescans are a claimed cadence, without a completed-scan denominator (f2).

## Methods and limits

- No runtime sandbox version, permission defaults, victim cleanup evidence, attack trial, or measured damage prevention. Later Unit 42 cases should not be conflated with this February promise.
