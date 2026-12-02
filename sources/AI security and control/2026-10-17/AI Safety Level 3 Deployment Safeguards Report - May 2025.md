---
type: "source"
kind: "report"
title: "AI Safety Level 3 Deployment Safeguards Report"
author: ["Anthropic"]
issued: "2025-05"
publisher: "Anthropic"
link: "https://www-cdn.anthropic.com/dc4cb293c77da3ca5e3398bdeef75ee17b42b73f.pdf"
accessed: "2026-10-17"
tier: 1
areas: ["AI security and control"]
topics: ["Frontier capability thresholds and safeguard activation"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# AI Safety Level 3 Deployment Safeguards Report

**Provenance.** The separate, public redacted safeguards assessment accompanying the May 2025 ASL-3 activation. Read its interpretation of the standard, safeguards, production-test limitations and response process using the supplied fetch-source helper. The broader implementation report is retained with [[Activating AI Safety Level 3 protections - Anthropic deployment]].

**Who is behind it.** Anthropic argues that its own controls satisfy its own RSP. Expert and bounty participants supply testing, but this is a developer safety argument. Internal material about partner environments is withheld; public release is not an independent audit.

## Facts

- The argument provisionally excludes threats lacking sustained interaction: “weeks to months” (§Interpretation, pp.7–8). As of May 2025; original threat-model choice, not an empirical finding that short interactions are safe. ^f1
- Earlier human trials used chemical classifiers: “not the classifiers deployed in production” (§Large-Scale Human Red-Teaming, p.10). As of May; original disclosure. The study therefore supplies indirect evidence for the deployed biological classifiers. ^f2
- Response options include “1-10 days” for rapid changes and “weeks to months” for architectural changes (§Rapid Remediation, p.10). Original May plan; these are possible timescales, not measured complete patch times. ^f3
- Release-candidate testing blocks “99.7%” on transformed examples covering 25 biological questions (§Testing of Pre-Release Classifiers, p.14, prose). Original May experiment; an attack-distribution result, not a real-world catastrophe rate. ^f4

## Views

- Anthropic interprets robustness as putting substantial obstacles in the way of persistent misuse while retaining an iterative deployment process. It rejects an interpretation requiring extremely restrictive measures regardless of cost; confidence depends on long workflows, degraded jailbreak answers, discovery and remediation (§Interpretation; §Summary). ^v1

## Summary

The report makes explicit the assumptions behind ASL-3 deployment rather than presenting a binary certification. Real-time guards are backed by offline monitoring, threat intelligence, bounty submissions and remediation. The safety argument depends on users needing numerous high-quality responses over long periods and on effective universal jailbreaks being difficult to find, less capable than an unguarded model, and likely to become known to defenders. It acknowledges uncertainty about a user obtaining a useful plan quickly and executing it later.

The most extensive human-red-team evidence concerns an earlier chemical-defense system. Production candidates instead receive coverage checks and automated transformations of biological questions. These establish bounded performance on selected distributions. They do not establish a measured probability of catastrophic misuse, complete coverage of partner deployments, or that every production patch was tested externally. Later evidence belongs alongside this baseline: [[Boundary Point Jailbreaking of Black-Box LLMs]] and [[SecureBio review of Anthropic CB risk - Opus 4.6]].

## Key numbers

- 99.7% blocked; 25 biological questions; 10,000 transformed examples (p.14, prose; f4).
- Possible rapid versus architectural response intervals: f3.

## Methods and limits

Public redacted developer argument. Synthetic/example-based testing, earlier-system human tests, uncertain transfer and adaptive adversaries. Dates of individual deployments, exceptions and independent closure checks are not supplied.
