---
type: source
kind: webpage
title: "Disable billing usage with notifications"
author: ["Google Cloud"]
publisher: "Google Cloud documentation"
link: "https://docs.cloud.google.com/billing/docs/how-to/disable-billing-with-notifications"
accessed: 2026-10-19
license: "CC BY 4.0; code samples Apache 2.0"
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

# Disable billing usage with notifications

**Provenance.** Official tutorial, retrieved explicitly in English; page updated 2026-10-13. Read warning, limitations, function code and permissions.

**Who is behind it.** Google documents an example automation; it does not report tested stopping latency.

## Facts

- Disabling project billing terminates services, "including Free Tier services" (introduction). As of 2026-10-19; original documented effect. Recovery is not guaranteed. ^f1
- The example "doesn't guarantee that you won't spend more than your budget" (Limitations). As of access; original billing-delay caveat. ^f2
- The script cannot disable billing for a project "locked to a billing account" (Limitations). As of access; original restriction. ^f3
- Python defaults to "SIMULATE_DEACTIVATION = True" (Set up a Cloud Run function / Python). As of access; original example configuration. ^f4

## Views

- Google recommends setting the budget below available funds to accommodate delayed cost reporting (Limitations). ^v1

## Summary

A budget publishes to Pub/Sub; a Cloud Run function calls the Billing API to remove the project's billing-account association. Deployment, permissions and live deactivation must be configured. The code checks reported cost against budget; it does not meter each pending request. Its notification cadence is documented in [[Set up programmatic budget notifications - Google Cloud]].

## Methods and limits

Example code read, not deployed. No hard upper bound for spend-to-notification or notification-to-cessation.
