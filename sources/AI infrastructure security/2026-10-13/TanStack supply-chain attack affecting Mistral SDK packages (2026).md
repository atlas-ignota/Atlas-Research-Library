---
type: source
kind: post
title: "TanStack supply chain attack affecting Mistral SDK packages"
author: ["Mistral AI"]
issued: 2026-05-12
publisher: "Mistral AI"
link: "https://docs.mistral.ai/resources/security-advisories/MAI-2026-002"
report-number: "MAI-2026-002"
accessed: 2026-10-13
tier: 3
areas: ["AI infrastructure security"]
topics: ["Internal deployment controls at AI developers", "Attacks on AI infrastructure and model weights"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# TanStack supply chain attack affecting Mistral SDK packages

**Provenance.** Original developer advisory, updated May 14 with investigation closed; impact and affected-version sections read.

**Who is behind it.** Victim/vendor account; reputational incentive and no independent device-forensics publication.

## Facts

- Investigation identified "an affected developer device" with "no impact on Mistral global infrastructure" (opening). As of May 14, 2026; original conclusion. ^f1
- Compromised PyPI release 2.4.6 "runs a malicious script on import" (Impact, PyPI). May 12, 2026; Linux credential harvesting; npm payload was nonfunctional. ^f2

## Views

- Mistral recommends removing affected artifacts and rotating accessible secrets; no control-effect measurement. ^v1
