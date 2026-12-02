---
type: source
kind: webpage
title: "Configuring budget actions"
author: ["Amazon Web Services"]
publisher: "AWS Cost Management documentation"
link: "https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html"
accessed: 2026-10-19
tier: 1
areas: ["AI security and control"]
topics: ["Cloud budget controls and spending-stop latency"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Configuring budget actions

**Provenance.** Official AWS documentation, found by a targeted search. Also read [Configuring a budget action](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-action-configure.html), the procedural chapter.

**Who is behind it.** AWS describes its own commercial service; no enforcement test was performed.

## Facts

- Actions can run "either automatically or after your manual approval" (Configuring budget actions). As of 2026-10-19; original documented control. ^f1
- Available actions include "applying an IAM policy or a service control policy" and targeting specified EC2/RDS instances (same section). As of access; original. Management-account instance targeting cannot cross accounts. ^f2
- The procedural chapter requires "an IAM role" and an explicit automatic-action choice (Select IAM role; automatically run this action). As of access; original. ^f3

## Views

- AWS presents policy restrictions and instance targeting as combinable actions; its example uses a forecast threshold. No cessation-time guarantee is supplied. ^v1

## Summary

The action is configured separately from the budget alert. A provisioning-deny policy and stopping named instances control different operations. Permissions and the automatic/manual choice determine whether crossing the threshold executes anything. Billing-update delay is documented separately in [[Managing your costs with AWS Budgets - AWS]]; Auto Scaling replacement is addressed in [[Best practices for AWS Budgets - AWS]].

## Methods and limits

Documentation only; no universal account freeze or measured last-successful-request clock.
