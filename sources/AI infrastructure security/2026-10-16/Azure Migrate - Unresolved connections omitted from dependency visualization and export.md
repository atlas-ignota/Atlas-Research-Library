---
type: "source"
kind: "webpage"
title: "Troubleshoot dependency visualization"
author: ["Microsoft"]
issued: "2024-12-31"
publisher: "Microsoft Learn"
link: "https://learn.microsoft.com/en-us/azure/migrate/troubleshoot-dependencies?view=migrate"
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

# Troubleshoot dependency visualization

**Provenance.** Official Azure Migrate troubleshooting page, read with its [dependency-analysis concepts companion](https://learn.microsoft.com/en-us/azure/migrate/concepts-dependency-visualization?view=migrate) through fetch-source on October 16, 2026. Troubleshooting page displays December 31, 2024 update; concepts companion displays June 19, 2026. These are versions of the product documentation set, not an empirical benchmark.

**Who is behind it.** Microsoft documents its own discovery product. The operational limitations are useful primary product evidence, but the pages do not establish measured discovery recall/precision.

## Facts

- Current new visualization and CSV output omit unresolved connections: "the unresolved connections between discovered or undiscovered servers are omitted" (Unable to view all the connections...). This includes connections to undiscovered servers or connections whose endpoint process/application information was not obtained. As read October 16, 2026; original product documentation. ^f1
- The companion describes TCP polling "every five minutes" and upload "every six hours" (Dependency data). Polling gathers active processes, applications and destination ports. As read October 16, 2026; original specification, not discovery convergence time. ^f2
- Process naming is "best-effort" (Dependencies export CSV shows Unknown process). The troubleshooting page says the Classic experience can export unresolved connections. As read October 16, 2026; original specification. ^f3

## Views

- Microsoft says omission reduces noise and eases interpretation. That is a presentation choice; absence from the displayed/exported graph does not establish absence of a collected connection. No accuracy benchmark or dormant-path test is supplied. ^v1
