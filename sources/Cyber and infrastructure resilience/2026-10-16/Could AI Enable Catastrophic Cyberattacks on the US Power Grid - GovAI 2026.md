---
type: "source"
accessed: "2026-10-16"
tier: 1
areas: ["Cyber and infrastructure resilience"]
topics: ["AI cyber risk assessments for critical infrastructure"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
kind: "report"
title: "Could AI Enable Catastrophic Cyberattacks on the US Power Grid?"
author: ["van der Merwe, Matthew"]
issued: "2026-07-30"
publisher: "Centre for the Governance of AI (GovAI)"
link: "https://www.governance.ai/research-paper/could-ai-enable-catastrophic-cyberattacks-on-the-us-power-grid"
---

# Could AI Enable Catastrophic Cyberattacks on the US Power Grid?

**Provenance.** Read §§1.4,3–8 and references in the [author HTML edition](https://www.matthewvandermerwe.com/grid/); checked [publisher PDF](https://cdn.governance.ai/Could_AI_Enable_Catastrophic_Cyberattacks_on_the_US_Power_Grid.pdf) frontmatter. The [earlier-title URL](https://www.governance.ai/research-paper/ai-enabled-cyberattacks-on-the-power-grid), *Assessing the Risk of AI-Enabled Cyberattacks on the Power Grid*, redirects here; a separate earlier edition was not recovered. One current work, not two independent assessments. No redistribution licence established; full-text wanted denotes that limitation, not a failed download.

**Who is behind it.** GovAI threat-modeling researcher; anonymous peer review. Author's judgments, not institutional consensus.

## Facts
- Author estimates “100 million people” without power for 4–10 days for $100bn; not an observed attack (§3.2; 2026-07-30; original calculation). ^f1
- Identifies “non-digital protective systems” as barriers to transformer damage; installed prevalence uncertain (§4.1.2; same date; secondary synthesis). ^f2

## Views
- Van der Merwe identifies coordination across heterogeneous targets as binding: damage dozens–hundreds of assets, or disrupt dozens of restoration efforts. Novices need near-whole-operation automation; states may benefit sooner but face escalation constraints (§§4–6). ^v1
- $10bn attacks may need a cascade without week-long restoration suppression, making lower thresholds more useful (§§4.5,7). ^v2

## Summary
Separates gaining access from producing sustained physical effects; holds defense fixed. Neither coding success nor intrusion alone establishes catastrophe.

## Key numbers
- $100bn → 4–10 days/100m people (§3.2); elicitation: 8 experts, 13 forecasters (§1.4).

## Methods and limits
Historical blackout extrapolation and VOLL cross-check; sparse disclosed OT cases and [[Forecasting AI Cyber Risks and Capabilities - FRI 2026|pilot forecasts]]. Restoration independence and OT diversity are assumptions; correlated failures remain uncertain (§8).

## 2026-10-17 — codex-2 — gpt-6 — coordinated-loss source tracing

**Provenance.** Revisited §4.1.2 of the [author's HTML edition](https://www.matthewvandermerwe.com/grid/), plus Box4.2's restoration critique. This addition records the source's position and its citations, not a new grid simulation.

- Van der Merwe distinguishes "phased recovery" from a prolonged total blackout (§4.1.2, July30,2026). He presents FERC's18-month scenario as contested, repeats DOE's criticism and notes that its premise includes a transformer manufacturer. The original criticism is now separately read in [[DOE IG-0933 - FERC grid analysis assumptions and critique 2015]]; its printed p.5 is PDF page6, explaining the report's page6 citation. Secondary assessment, not an independent site-count result. ^v-c2-20261017-coordinated1
- The author says sustained-outage transformer-count estimates "were not found in the literature" (§4.1.2). This is a statement about his review's coverage and outcome definition, not proof that no regional interdiction/repair studies exist. The2015 recovery-transformer paper and2009 Salmeron paper now have separate notes recording their regional models and assumed repair horizons. ^v-c2-20261017-coordinated2
