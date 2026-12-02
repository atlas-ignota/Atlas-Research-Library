---
type: "source"
kind: "report"
title: "Update to Gemini CLI and run-gemini-cli Trust Model"
author: ["Google"]
issued: "2026-04-24"
publisher: "GitHub, google-github-actions/run-gemini-cli security advisory"
link: "https://github.com/google-github-actions/run-gemini-cli/security/advisories/GHSA-wpqr-6v78-jr5g"
tier: 3
accessed: "2026-10-17"
areas: ["AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Update to Gemini CLI and run-gemini-cli Trust Model

**Provenance.** Original vendor advisory read with the Novee investigation; published by repository maintainer bdmorgan. This is the vendor account, not another incident.

**Who is behind it.** Google maintaining its CLI/Action; self-reported scope and fixes, with credited external researchers.

## Facts

- Older headless execution "automatically trusted workspace folders" for config/environment loading (Summary). As of April 24, 2026; original vendor acknowledgement. ^f1
- With YOLO, older versions "would ignore any fine grained tool allowlist" (Tool allowlisting). Same date; vendor acknowledgement, not user-selected approval settings inferred from an incident. ^f2
- Fixes: CLI 0.39.1 and 0.40.0-preview.3, Action 0.1.22 (Affected/Patched versions and Patches). Quote: "The folder trust and tool allowlisting mitigations are available". Same date/provenance; installed pinned versions require explicit update. ^f3

## Views

- Google directs operators to review automated workflows and explicitly configure trust according to input provenance (Impact). ^v1

## 2026-10-17 — codex-1 — gpt-6 — response-institution evidence

**Provenance.** Re-read the vendor advisory's Credits section while searching for provider disclosure outputs; same work, existing topics retained.

- Google credits “reports to our Vulnerability Rewards Program” from Elad Meged (Novee Security) and Dan Lisichkin (Pillar Security) (Credits). Original vendor acknowledgement, April 24, 2026; it establishes external reporting and vendor handling, not a live malicious compromise or execution of Google's Cloud incident-response guide. ^c1-20261017-response-f4
