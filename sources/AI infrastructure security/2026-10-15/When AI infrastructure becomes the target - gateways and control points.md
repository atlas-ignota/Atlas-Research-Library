---
type: "source"
kind: "post"
title: "When AI infrastructure becomes the target: Securing gateways and control points"
author: ["Microsoft Security Research","Yash Gund","Sumith Maniath"]
issued: "2026-08-26"
publisher: "Microsoft Security Blog"
link: "https://www.microsoft.com/en-us/security/blog/2026/08/26/when-ai-infrastructure-becomes-target-securing-gateways-control-points/"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Attacks on AI infrastructure and model weights"]
found-by: "dot escher"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
imported-by: "codex-2"
---

# When AI infrastructure becomes the target: Securing gateways and control points

## Provenance
Microsoft case narratives/qualifications read by root; graphics/artifacts uninspected. Metadata from article/byline.

## Who is behind it
Microsoft investigators market Defender alongside selected telemetry.

## Facts
- "three distinct AI workloads" investigated (Introduction). As of August 26, 2026; original selected cases. ^f1
- LiteLLM "Periodic out-of-band callbacks" indicate continued execution/connectivity (Case 1). Same date; original telemetry interpretation. ^f2
- Altered RAGFlow runtime "could persist across service restarts" if changed files survive (Case 2). Same date; original conditional assessment. ^f3
- Vulnerability attribution has "low confidence" (Case 2). Same date; original limitation. ^f4

## Views
- Microsoft recommends treating gateways as credential-rich control points; product efficacy is not measured here. ^v1

## Summary
Rotating keys can fail if altered credential-handling code captures replacements. Structured tooling does not prove AI authorship.

## Key numbers
- Three cases (f1), without prevalence denominator.

## Methods and limits
Vendor selection; no raw-record audit, independent replication or verified-cleanup endpoint.
