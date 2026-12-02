---
type: source
kind: post
title: "[Announcement] Proprietary Software & Source Code Leaks"
author: ["NovelAI team"]
issued: 2022-10-07
publisher: "NovelAI / Reddit"
link: "https://www.reddit.com/r/NovelAi/comments/xydjc6/announcement_proprietary_software_source_code/"
accessed: 2026-10-15
tier: 3
areas: ["AI infrastructure security"]
topics: ["Deployment and adaptation after model-weight leaks"]
found-by: "codex-1"
written-by: "gpt-6"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# NovelAI repository breach announcement

**Provenance.** Read the official post signed by the NovelAI team, posted by ainiwaffles and marked Official. Found through contemporaneous technical discussion of the image-model leak. The fetch helper returned a Reddit shell; the original announcement text was read through web access instead.

**Who is behind it.** The affected company, with direct incident knowledge and an interest in reassuring customers. This is an initial statement, not the promised completed forensic report. Commenters' weak-password/zero-day theories are not evidence and are excluded.

## Facts

- The company states: "On October 6th, 2022, we experienced an unauthorized breach in the company's GitHub and secondary repositories" (opening). Original account, announcement October 7, 2022; no breach hour is supplied. ^f1
- It says "The leak contained proprietary software and source code for the services we provide" (opening). Original preliminary inventory, October 2022. The text does not enumerate model checkpoints or establish that only weights escaped. ^f2
- The team says it was working with security specialists on a complete analysis (incident-response paragraph). Original as-of statement, October 7; the post itself provides no completed forensic result or exact exfiltration interval. ^f3

## Views

- No forecast or safeguard-removal estimate is supplied. The initial statement's confidence is limited by its ongoing investigation. ^v1
