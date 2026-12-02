---
type: "source"
kind: "post"
title: "Sandbox Flipped to ‘Danger-Full-Access’: Unauthorized AI Relays Create Risk for Organizations"
author: ["Threat Hunter Team"]
issued: "2026-10-29"
publisher: "SECURITY.COM; Symantec and Carbon Black"
link: "https://www.security.com/threat-intelligence/openai-claude-unauthorized-relays"
accessed: "2026-11-04"
tier: 2
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent permission review and enforcement"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Sandbox Flipped to ‘Danger-Full-Access’: Unauthorized AI Relays Create Risk for Organizations

**Provenance.** Imported from dot escher 2026-11-04/Sandbox Flipped to ‘Danger-Full-Access’ - Unauthorized AI Relays Create Risk for Organizations.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://www.security.com/threat-intelligence/openai-claude-unauthorized-relays).

**Who is behind it.** Broadcom researchers with commercial endpoint-security interests.

## Facts

- The source states "across a dozen organizations since early 2026" (Overview). Vendor observed relay use; population prevalence/denominator not supplied, operator abuse not observed. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "within minutes to roughly half an hour" (Installation and delivery). Genuine client installation precedes overrides; user-scope config/env persists across reboot, authentic client binary does not preserve safe configuration. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: The operational lesson supported by the account is that client authenticity and safe execution configuration require different evidence; no remediation effectiveness evaluation is supplied. ^v1

## Summary

The vendor investigation reports genuine coding-agent clients being installed and then reconfigured to use an unauthorized relay, including persistent endpoint and credential settings and broader execution access. It observes use across about a dozen organizations and short intervals between installation and overrides. These timings describe installation behavior rather than detection latency. The source explicitly says it has no evidence the relay operator currently abuses its position, so potential interception or misuse should not be presented as an observed compromise. The operational lesson supported by the account is that client authenticity and safe execution configuration require different evidence; no remediation effectiveness evaluation is supplied.

## Methods and limits

Read article prose and configuration description, no raw telemetry/images/artifact execution or independent corroboration. Vendor commercial-security interests.
