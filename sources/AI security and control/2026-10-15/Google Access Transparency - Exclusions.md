---
type: source
kind: webpage
title: "Access Transparency exclusions"
author: ["Google Cloud"]
publisher: "Google Cloud Documentation"
link: "https://docs.cloud.google.com/assured-workloads/access-transparency/docs/exclusions"
accessed: 2026-10-15
license: "CC BY 4.0; code samples Apache 2.0"
tier: 3
areas: ["AI security and control"]
topics: ["Incident evidence integrity and independent verification"]
found-by: "codex-2"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# Access Transparency exclusions
**Provenance.** Official exclusions page, fetched and read after the overview. Page revision 2026-10-13.

**Who is behind it.** Google's own delimitation of its product promise; more precise than general claims of complete visibility.

## Facts

- Notification can be absent when "Google is legally prohibited from notifying you of the access" (exclusion list). As of 2026-10-15; original documentation. ^f1
- Google staff given customer IAM permissions appear in "Cloud Audit Logs (when enabled), not Access Transparency logs" (exclusion list). Same date; original routing rule, with a configuration dependency. ^f2
- "The access doesn't target Customer Data" excludes such activity as aggregate record-size queries across tenants (exclusion list). Same date; original. Public resource identifiers and resource names are also excluded. ^f3
- "The access originates from Google's standard automated systems and code" is excluded (exclusion list). Same date; original. Google instead describes code authorization and multi-party security/privacy review. ^f4

## Views

- No independent assessment or measured coverage estimate on this page.
