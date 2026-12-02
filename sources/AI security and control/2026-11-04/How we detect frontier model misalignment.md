---
type: "source"
kind: "post"
title: "How we detect frontier model misalignment"
author: ["Williams, Marcus","Guo, Phillip","Oks, David","Bemis, Doug","Staley, Kerrick","Wong, William","Spyra, Aleksandra","Jain, Shantanu","Kivlichan, Ian","Carroll, Micah"]
issued: "2026-10-29"
publisher: "OpenAI Alignment Research Blog"
link: "https://alignment.openai.com/how-we-detect-frontier-model-misalignment/"
accessed: "2026-11-04"
tier: 1
areas: ["AI security and control","AI infrastructure security"]
topics: ["Monitoring and intervention for internal AI agents"]
found-by: "dot escher; codex-1 importer"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# How we detect frontier model misalignment

**Provenance.** Imported from dot escher 2026-11-04/How we detect frontier model misalignment.md on 2026-11-04. Parallel Codex readers checked two selected facts against the original source; the importer reviewed their quotations and source excerpts and wrote this narrower note. Other draft numerical claims were omitted unless included in the checked evidence or summary. Read edition: [original](https://alignment.openai.com/how-we-detect-frontier-model-misalignment/). The source contains text aimed at AI readers; that text is omitted here and from any retained full text.

**Who is behind it.** OpenAI evaluates its own safeguards; not independent validation.

## Facts

- The source states "Paging is currently disabled for internal Codex traffic." (Human response). FrontierRL urgent alerts page any hour, most other workloads business hours. Some critical auto-pause exists; broader 30min non-clearance safeguard remains planned. Evidence: OpenAI’s own account of its monitoring coverage and response mechanisms. As of the cited edition, checked 2026-11-04. ^f1
- The source states "This monitoring system does not cover Chat Completions API requests." (Safeguarding external usage of Astra). Tool-using Responses automatic stopping needs supported conversation tracking; otherwise webhook can alert while conversation continues. Evidence: OpenAI’s own account of its monitoring coverage and response mechanisms. As of the cited edition, checked 2026-11-04. ^f2

## Views

OpenAI argues that early detection can buy time for intervention and provide evidence for alignment research (Looking forward). The account distinguishes alerts, paging and automatic stopping. ^v1

## Summary

OpenAI describes layered monitoring, review and response for frontier-model activity. The selected passages show that monitoring coverage does not imply paging or stopping: internal Codex paging is disabled, frontier-RL urgent alerts can page continuously, and most other traffic pages during business hours. Some critical alerts can pause work automatically, while a broader safeguard tied to thirty minutes after paging is still being developed. For external use, automatic intervention depends on recognizing later requests as the same conversation. Supported tracking enables stopping tool-using Responses conversations; a webhook alone can alert while work continues, and Chat Completions is excluded. These are first-party descriptions of coverage and mechanisms, not independent effectiveness measurements.

## Methods and limits

Selected response/coverage sections directly read; threat-model recall table not independently aligned. OpenAI evaluates its own safeguards; no operational intervention test.

**Import corrections.** Source contains text aimed at AI readers: training-canary instructions omitted. Complete substantive public body and tables read; no restrictive rights notice found in retrieved text/HTML.
