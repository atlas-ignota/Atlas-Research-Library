---
type: "source"
kind: "report"
title: "The calculus of AI sovereignty: Balancing control, flexibility, and risk"
author: ["Dekkers, Hans", "Olaizola Casín, Javier", "Goyal, Manish", "Srinivasan, Sripriya", "Kurien, Priya", "Zabel, Robert"]
issued: "2026-06-16"
publisher: "IBM Institute for Business Value"
link: "https://www.ibm.com/thought-leadership/institute-business-value/en-us/report/ai-sovereignty"
accessed: "2026-10-15"
tier: 2
areas: ["AI security and control"]
topics: ["Model and API withdrawal, migration and service continuity"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# The calculus of AI sovereignty: Balancing control, flexibility, and risk

## Provenance

Read report key takeaways, pp.6–17 on vendor diversity/switching, author biographies and pp.29–30 methodology from the original 36-page PDF; other action-guide sections only skimmed. PDF: https://www.ibm.com/downloads/documents/us-en/16ddce7b71d48f55. June 16 landing-page date and June 17 companion newsroom release were checked. Found through a Cloud Security Alliance concentration-risk citation; the IBM report and release are one study, not independent samples.

## Who is behind it

IBM business-value research with Oxford Economics; authors include IBM cloud/software/consulting leaders and research staff. IBM sells hybrid-cloud, sovereignty and consulting products advocated in the report. Results are executive self-reports and modeled financial exposure, not audited outage telemetry or a causal resilience intervention.

## Facts

- A February–April 2026 survey of 1,000 senior executives spans 16 geographies and 17 industries, skewing toward large organizations with revenue/budgets $260m–$92bn. Seventy-one percent expect difficulty switching primary vendor/model. Exact anchor: "71% say switching their primary AI vendor or model would be difficult" (p.2; methodology pp.29–30). As of 2026-04. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f1

- Seventy-five percent of executives who attempted/switched vendors in the preceding two years report difficulty; this is a subgroup with no disclosed size. Separately, 57% say replacing a core model requires major separation or rebuilding. Exact anchor: "significant decoupling" (pp.10 and 16). As of 2026-04. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f2

- Fifty-six percent estimate six months or longer to move core AI systems/apps to another vendor; 81% expect severe/critical harm from a seven-day primary-vendor outage. These are survey expectations, not observed failover times or loss totals. Exact anchor: "at least six months" (pp.13 and 17). As of 2026-04. Original source reporting its own incident, measurement or documentation; not independently replicated. ^f3

## Views

- IBM advocates selective control, portability and multivendor/hybrid architectures according to business criticality. It says vendor diversity often reflects organizational fragmentation rather than deliberate continuity design (pp.6–7). These are vendor recommendations and survey interpretations, not proven effects. ^v1

- IBM's 55% more value/profit protection claim comes from segmented profiles and modeled expected avoided downtime loss normalized to revenue (p.30); it is not observed realized profit causally saved by fallback. ^v2

## Summary

This study provides broader dependence evidence than selected status incidents, but with a different evidentiary unit. Executives report or anticipate difficulty moving entire AI systems, including data, compliance, validation, tooling and infrastructure. That scope can make replacement take months even when a prepared individual API request can switch in seconds. The long migration estimate must not be presented as emergency model-fallback latency.

Vendor diversity is common in the survey: Figure 2 reports 18% primarily using one vendor/platform, 45% two or three, 28% four or more, and 10% no deliberate strategy, with rounding. These are strategies across enterprises, not tested backups for each critical workflow. The results support concern about expensive embedded dependencies and weak dependency understanding, while not quantifying how many services survived the outages in this research item. No raw microdata, outage-specific failure denominator or externally verified realized losses were inspected.

## Key numbers

- n=1,000 executives; 16 geographies, 17 industries; February–April 2026, pp.29–30 (f1).
- 71% hypothetical switch difficulty; 75% experienced-switch subgroup difficulty (subgroup n unstated); 57% core-model decoupling/rebuild, pp.2/10/16 (f1–f2).
- 56% estimate >=6 months for systems/apps migration; 81% expect severe/critical seven-day outage impact, pp.13/17 (f3).
- Figure 2: 18% one vendor, 45% 2–3, 28% 4+, 10% no deliberate strategy; rounding exceeds 100%.

## Methods and limits

- Self-report, broad system scope and large-enterprise sample; no representative global fallback share or incident-specific switching distribution.
- Expectations, recalled difficulty, modeled avoided downtime loss and actual outage losses must remain separate.
- The 75% difficulty figure is conditional on attempting/switching; do not apply it to all 1,000 respondents.
