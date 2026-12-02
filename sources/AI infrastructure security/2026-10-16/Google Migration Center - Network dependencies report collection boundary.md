---
type: "source"
kind: "webpage"
title: "Generate and analyze network dependencies report"
author: ["Google Cloud"]
publisher: "Google Cloud"
link: "https://docs.cloud.google.com/migration-center/docs/network-dependencies-report?hl=en"
accessed: "2026-10-16"
tier: 3
areas: ["AI infrastructure security"]
topics: ["Rapid software dependency assessment and incident scoping"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Generate and analyze network dependencies report

**Provenance.** Official live Google Cloud documentation, found through cloud application-discovery accuracy searches. Read the English fetch-source text on October 16, 2026, especially the overview, Limitations and report generation. No publication date relied on.

**Who is behind it.** Google Cloud documents its own migration product. Its statements about completeness are product descriptions, not an independently measured detection result.

## Facts

- Reports give "monthly aggregated data" about observed server/database connections (overview). Collection duration affects what can be seen; unknown external addresses may expose missing inventory assets. As of October 16, 2026; original product specification. ^f1
- "The vSphere scan doesn't support network data collection" (Limitations); connection collection requires the discovery client's OS scan. As of October 16, 2026; original specification. ^f2
- Generating the exported report can take "up to an hour" (generate report). That is output-generation time after data collection, not an observation period sufficient to discover all dependencies. As of October 16, 2026; original specification. ^f3

## Views

- Google recommends collecting longer to provide more dependency data and using the report to find missing assets. The page supplies no independent ground truth, precision/recall, completion criterion or validation of unexercised failover/backup paths. ^v1
