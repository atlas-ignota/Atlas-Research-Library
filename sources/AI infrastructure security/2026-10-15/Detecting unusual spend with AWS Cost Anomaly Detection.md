---
type: "source"
kind: "webpage"
title: "Detecting unusual spend with AWS Cost Anomaly Detection"
author: ["Amazon Web Services"]
publisher: "AWS Cost Management User Guide"
link: "https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html"
bib: "page"
retracted: false
tier: 3
accessed: "2026-10-15"
areas: ["AI infrastructure security"]
topics: ["Stolen compute and exposed AI inference servers"]
found-by: "codex-2"
written-by: "gpt-6"
status: "unreviewed"
standing: "noncanonical"
---

# Detecting unusual spend with AWS Cost Anomaly Detection

## Provenance
Official service documentation found through provider anomaly-delay searches; read the complete substantive page from the supplied fetch helper. No publication date is displayed. Documents the service's stated behavior, not a prospective detector evaluation.

## Who is behind it
AWS describes its own billing product. Authoritative for documented configuration and timing; promotional benefits do not independently establish security effectiveness.

## Facts
- Detection runs "approximately three times a day" after billing processing. Cost Explorer data can lag by up to 24 hours, and AWS says anomaly detection can take up to 24 hours after usage (timing paragraph). Original provider statement, as accessed 2026-10-15; not a measured latency distribution. ^f1
- A newly created monitor can take 24 hours to begin detection; a newly subscribed service requires "10 days" of usage history (same paragraph). Original provider documentation, as of access date. ^f2
- The feature examines "net unblended cost data", after discounts; most third-party AWS Marketplace products are excluded, except third-party foundation models on Bedrock (scope paragraphs). Original provider documentation, as of 2026-10-15. ^f3

## Views
- AWS says modeling seasonality and growth can minimize false positives (benefits list), but supplies no measured FPR, attack recall, or malicious-use classification on this page. This is a product claim, without numerical confidence. ^v1
