---
type: source
kind: webpage
title: "Tutorial: Create and manage Azure budgets"
author: ["Microsoft"]
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets"
accessed: 2026-10-19
tier: 2
areas: ["AI security and control"]
topics: ["Cloud budget controls and spending-stop latency"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Tutorial: Create and manage Azure budgets

**Provenance.** Official Azure tutorial; read alert timing and action-group sections. Page updated 2025-06-26.

**Who is behind it.** Microsoft documents its commercial cost-management service.

## Facts

- Ordinary budget notifications leave "Resources aren't affected, and your consumption isn't stopped" (introduction). As of 2026-10-19; original control boundary. ^f1
- Cost data is typically available "within 8-24 hours"; budgets evaluate "every 24 hours" (introduction). As of access; original, distinct clocks. ^f2
- Threshold emails normally arrive "within an hour of the evaluation" (Configure actual costs budget alerts). As of access; original third clock. ^f3

## Views

- Microsoft describes action groups for custom reactions to subscription/resource-group budget thresholds (Trigger an action group). ^v1

## Summary

Azure budgets provide notifications by default. A configured action group can invoke automation such as Functions or webhooks. Such automation inherits cost-data freshness, periodic evaluation and notification handling; none of the three timing statements guarantees immediate resource termination. These budgets differ from the eligible-subscription credit stop in [[Azure spending limit - Microsoft]].

## Methods and limits

No shutdown automation was run. The stated typical intervals are not a service-level maximum or an empirical sum.
