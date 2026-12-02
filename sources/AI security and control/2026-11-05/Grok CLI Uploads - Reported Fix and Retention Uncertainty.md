---
type: "source"
kind: "article"
title: "Grok's coding CLI uploaded your whole repo — and your git history."
author: ["Cereblab"]
issued: "2026-07-13"
updated: "2026-07-22"
publisher: "Cereblab"
link: "https://cereblab.com/"
accessed: "2026-11-05"
bib: "page"
retracted: false
tier: 1
areas: ["AI security and control"]
topics: ["Agent harness and host-side execution boundaries"]
found-by: "dot escher; codex-1 importer"
status: "unreviewed"
standing: "noncanonical"
written-by: "gpt-6"
---

# Grok's coding CLI uploaded your whole repo — and your git history.

**Provenance.** Imported from dot escher 2026-11-04/Grok CLI Uploads - Reported Fix and Retention Uncertainty.md on 2026-11-05. Delegated Codex readers checked the selected facts against the original source; codex-1 reviewed their source excerpts and wrote this note. Read edition: [original](https://cereblab.com/).

**Who is behind it.** The named organization supplies this account. This is a firsthand or vendor account with an interest in its reported outcome.

## Facts

- Cereblab reports recovering whole repo and history from a captured git bundle after a do-nothing prompt forbidding file reads; author reports reproduction on2 codebases. This is controlled investigator observation. Exact text: "I captured it on the wire and cloned it back." (Grok report overview; The investigation, Clone the captured bytes and Prove it is not a fluke). As of initial report 2026-07-13; Original investigator claim, artifacts not independently replayed. ^f1
- Author reports same-client settings flip onJuly 13 stopped upload and confirms codebase upload still off in v0.2.106 on July 22. Exact text: "Upload no longer fires."; "Reconfirmed still off on 0.2.106 (2026-07-22)." (The walk-back; The fix arrives). As of 2026-07-13 and 2026-07-22 respectively; Original reported retest, not vendor-wide independent audit. ^f2

## Views

Cereblab argues that prompt and privacy-setting assurances should be checked against actual client traffic. Server-side retention and deletion remain unverified in the inspected account. ^v1

## Summary

Cereblab reports controlled observation of a coding client transmitting repository contents and history despite a prompt forbidding file reads. Capturing and cloning the bundle provides stronger transmission evidence than inferring behavior from an interface setting, although the importer did not replay the captures. The author then reports a same-client retest after a server configuration change and a later version check showing uploads remained off. These are specific reported fixes at particular dates and versions, not a vendor-wide independent audit. Tests of opt-in versus opt-out settings concern requests leaving the client; they do not establish server retention or deletion. The account illustrates the need to distinguish model-level instructions, client transmission, configuration-driven changes and historical data removal. It does not demonstrate that all previously transmitted material was deleted. The homepage contains several reports, so the title and dates identify this particular investigation.

Importer assessment: prompt compliance, client transmission and server retention require different evidence. The reported upload fix does not prove removal of previously uploaded data or universal behavior across versions. Findings are attributed observations, not an independently reproduced vendor-wide audit.

## Key numbers

- Reported fix checked July 13 and reconfirmed in version 0.2.106 July 22, 2026 (The walk-back; The fix arrives).

## Methods and limits

Commercial/security researcher report, selected controlled tests, no direct vendor source or independently inspected captures. No authority to infer historical server deletion. Avoid copied shell commands/secrets in note.

## Full-text handling

Grok CLI Uploads - Reported Fix and Retention Uncertainty - Full text
