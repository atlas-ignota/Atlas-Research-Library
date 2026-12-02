---
type: source
kind: report
title: "(Can’t) Picture This 2: An Analysis of WeChat’s Realtime Image Filtering in Chats"
author: ["Knockel, Jeffrey", "Xiong, Ruohan", "Steward, Todd"]
issued: 2019-07-15
publisher: "The Citizen Lab, University of Toronto"
link: "https://citizenlab.ca/research/cant-picture-this-2-an-analysis-of-wechats-realtime-image-filtering-in-chats/"
report-number: "122"
accessed: 2026-10-12
tier: 2
areas: ["AI infrastructure security"]
topics: ["AI surveillance cost and authoritarian control"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# (Can’t) Picture This 2

**Provenance.** Original platform experiments, found through deployed-censorship searches. Read mechanism tests, image collection, platform comparison and conclusion. Current page lists three authors, while its suggested citation lists Knockel and Xiong; metadata follows the displayed author list.

**Who is behind it.** Citizen Lab at Toronto studies censorship and digital rights; independent of Tencent, with a rights-oriented stance. Acknowledgments name support from Open Society Foundations.

## Facts

- Chat filtering uses a "hash index"; new files are queued for automatic OCR/visual analysis and sensitive hashes are then blocked on subsequent sends (Summary; WeChat Populates a Hash Index). 2019 experiments; original observations. ^f1
- The authors report subsequent filtering "seconds later" and experimentally establish "MD5" using colliding image files (Research Findings). 2019; original black-box tests, not server access. ^f2
- Platform comparison found "27 out of the 29" still-filtered Qzone images censored in WeChat Moments or group chat (Evaluating Qzone’s Versus WeChat’s Image Blacklist). April 22, 2019; selected sample. ^f3
- Tests found "no non-sensitive hash index" preempting sensitivity analysis (WeChat Uses MD5 Hashes). 2019; original black-box experiment. The saving therefore concerns indexed sensitive items, not necessarily all repeated benign content. ^f4

## Views

- Authors warn that measurements alter the hash index (Summary); no GPU or dollar estimate. ^v1

## Summary

The report supplies evidence about an actually deployed censorship mechanism. It does not provide its inference bill. The cost distinction is between uncached content analysis and enforcement against indexed sensitive files. Subsequent restrictions on those files use a cheap lookup. This does not establish caching of benign results: f4 limits that inference.

**Library interpretation.** A useful accounting model needs separate counts for distinct items, deliveries and reanalysis. It also needs the required response delay and the amount of material that receives deeper interpretation. Repeated content and newly invented content have different cost structures; a single cost per message conceals that difference. None of these accounting variables should be inferred from the size of the platform's registered-user population alone.

This work cannot establish that a regime can identify all opposition or prevent all communication. Its mechanism is sensitive to the submitted content and to platform behavior, and its observations concern a particular historical system. Nevertheless, it cautions against assuming that frontier inference is necessary for every enforcement action. The strongest missing measurement is a reconciled workload trace: what was analyzed, how often, at what accuracy and cost, and what action followed. That would permit comparison with compute thresholds without substituting a platform's population or storage capacity for actual inference demand.

## Key numbers

- 27/29 selected images, not population coverage or general recall (f3).
- No measured inference compute, server count or cost per item.
- No benign-result cache established (f4).

## Methods and limits

Black-box behavior experiments; selected sensitive images and historical client behavior. No internal resource telemetry.
