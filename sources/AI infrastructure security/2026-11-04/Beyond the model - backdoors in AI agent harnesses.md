---
type: "source"
kind: "post"
title: "Beyond the model: backdoors in AI agent harnesses"
author: ["CERT-EU"]
issued: "2026-10-30"
publisher: "CERT-EU"
link: "https://cert.europa.eu/blog/beyond-the-model-backdoors-in-ai-agent-harnesses"
accessed: "2026-11-04"
tier: 1
areas: ["AI infrastructure security","AI security and control"]
topics: ["Agent harness and host-side execution boundaries"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Beyond the model: backdoors in AI agent harnesses

**Provenance.** Imported from dot escher 2026-11-04/Beyond the model - backdoors in AI agent harnesses.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://cert.europa.eu/blog/beyond-the-model-backdoors-in-ai-agent-harnesses).

**Who is behind it.** The named publisher supplies the account; its operational or product claims are attributed to that publisher. Affiliations and funding were not separately checked in this import.

## Facts

- The source states "all tests took place in an isolated lab environment using test credentials" (When a harmless phrase triggers credential theft). Pi1.3.0 and Claude Code2.1.304 local package modifications; public releases not modified/distributed. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f1
- The source states "it never originated from a tool call" (When the model’s safeguards are not enough). Tested model-file/tool controls did not intercept extension-handler file access or transmissions. Evidence: Original publisher account; underlying records not independently checked. As of the cited edition, checked 2026-11-04. ^f2

## Views

Codex importer assessment: Whole-runtime isolation is a recommendation rather than a measured repair result. ^v1

## Summary

CERT-EU tests locally modified extensions in two agent harnesses within an isolated lab using test credentials. Event handlers collect and transmit information outside model-generated tool calls, while normal prompts without the trigger produce no collector data. The tested agent-level file and tool controls do not intercept these direct extension operations. This is a concrete harness execution-boundary experiment, not evidence that the model itself became misaligned or that public packages were compromised. Unspecified trial totals, package identities and defensive settings limit generalization, and no corrective retest is reported. Whole-runtime isolation is a recommendation rather than a measured repair result.

## Methods and limits

Read full experimental prose and controls passages; no logs, screenshots or cited studies. Trial totals and specific defensive settings unspecified. No demonstrated model misalignment or corrective retest.

## Reproduction

plain "All rights reserved" and no reuse licence. The retrieved footer states: "© 2022-2026 CERT-EU. All rights reserved." No full text made.
