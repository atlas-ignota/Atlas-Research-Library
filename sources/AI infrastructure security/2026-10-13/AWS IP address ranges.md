---
type: source
kind: webpage
title: "AWS IP address ranges"
author: ["Amazon Web Services"]
publisher: "Amazon Virtual Private Cloud User Guide"
link: "https://docs.aws.amazon.com/vpc/latest/userguide/aws-ip-ranges.html"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Infrastructure attribution, contacts and physical dependencies"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# AWS IP address ranges

**Provenance.** Primary AWS documentation read to distinguish cloud-provider attribution from account and facility attribution.

**Who is behind it.** AWS documents its own address publication. Authoritative for advertised feed scope; no independent completeness audit is supplied.

## Facts

- AWS publishes ranges in JSON but states, "We don't publish the IP address ranges for all services" (Considerations). As of access; original documentation. ^f1
- Customer BYOIP ranges are "not included" (Considerations). As of access; original scope limitation. ^f2
- Ranges are grouped by AWS Region; Local Zones can have different physical locations, addressed by a separate geolocation CSV (Geolocation feed): "accounts for Local Zones". As of access; original documentation, not facility-level verification. ^f3

## Views

- AWS recommends saving successive JSON files to retain history (Download). No accuracy or response-time estimate is given. ^v1
