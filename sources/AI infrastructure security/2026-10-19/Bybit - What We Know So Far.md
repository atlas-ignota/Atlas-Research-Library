---
type: "source"
kind: "post"
title: "Bybit – What We Know So Far"
author: ["Sygnia Team"]
issued: "2025-03-16"
publisher: "Sygnia"
link: "https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/"
accessed: "2026-10-19"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Shared model custody and continuing runtime vetoes"]
found-by: "codex-1"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Bybit – What We Know So Far

**Provenance.** Imported from the dot draft `dot escher 2026-10-19/Bybit - What We Know So Far.md`; two or more factual claims were checked against the original source by a reading sub-agent, and cached quotations were rechecked by the importing writer where local text was available. Inspected edition: HTML article.

**Who is behind it.** Sygnia performed signer-host investigation and sells cyber response services. Article explicitly combines multiple investigations and identifies remaining AWS investigation gaps.

## Facts

- The cached JavaScript resources were last modified on February 19, 2025. Exact excerpt: "The JavaScript resources were last modified on February 19, 2025" (JavaScript Resources Modification). As of 2025-03-16. Original Sygnia cache investigation; text specifies all three signers' hosts. ^f1
- Resources changed at 14:15 UTC on February 21, roughly two minutes after the malicious transaction; attacker cleanup is inference. Exact excerpt: "at 14:15 UTC – approximately two minutes after the malicious transaction" (JavaScript Resources Modification). As of 2025-03-16. Original Sygnia investigation. Following paragraph labels attacker removal likely. ^f2

## Views

- Sygnia says a fuller investigation of the Safe cloud environment is needed to establish the remaining compromise path (What’s Next?). This is the investigator’s qualified assessment, not a completed independent remediation audit. ^v1

## Summary

Sygnia reconstructs the Bybit signing incident using cached resources from the three signer hosts, public archives and accounts from other investigations. Its own cache evidence dates malicious resource modification and a later change shortly after transaction execution. The article attributes the earlier developer and cloud-access chronology to excerpts of Mandiant’s preliminary report; those events were not independently established by this import. The important evidentiary distinction is between what Sygnia examined directly and what it repeats. Multiple signers can encounter the same compromised interface, so signer count alone does not establish independent confirmation of transaction meaning. That is an analyst inference from the shared-resource account, not a measurement of AI custody arrangements. The source is a commercial investigator’s public report, with incomplete cloud-side visibility and no independently verified closure or present security state.

## Key numbers

- The cached JavaScript resources were last modified on February 19, 2025. (see [[#^f1]]).
- Resources changed at 14:15 UTC on February 21, roughly two minutes after the malicious transaction; attacker cleanup is inference. (see [[#^f2]]).

## Methods and limits

Read substantive Background through What's Next and footer; did not inspect linked reports, code images, or replicate investigation.

**Full-text unavailable.** plain "All rights reserved" and no reuse licence: footer says "Copyright © 2026 Sygnia Consulting Ltd. All rights reserved." No full text is made under the library rule.

## Source and versions

- https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/
