---
type: "source"
kind: "webpage"
title: "Conditions for Availability — GPT-4chan discussion #4"
author: ["Kilcher, Yannic","Mitchell, Margaret","Tunstall, Lewis","Delangue, Clément"]
issued: "2022-06-07"
publisher: "Hugging Face"
link: "https://huggingface.co/ykilcher/gpt-4chan/discussions/4"
accessed: "2026-10-15"
tier: 2
areas: ["AI infrastructure security"]
topics: ["Open-weight release governance and staged access"]
found-by: "codex-1"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Conditions for Availability — GPT-4chan discussion #4

**Provenance.** Original discussion read through fetch-source, found in Gorwa/Veale's references. Also inspected the [Internet Archive metadata](https://archive.org/metadata/gpt4chan_model) and made a public HEAD request on its weight file on 2026-10-15; observations saved in logs/codex-1-model-takedowns-observations-2026-10-15.json.

**Who is behind it.** The uploader and HF staff explain their own dispute; community posts are not platform decisions. HF seeks to balance research access against discriminatory content and community misuse.

## Facts

- Download access was already blocked by the creator's June 7 query; Margaret Mitchell confirmed on June 8 that "the model cannot be downloaded" (dated comments). Original contemporary record, June 2022. It gives no timestamped complaint-to-action interval. ^f1
- Lewis Tunstall announced "block this model indefinitely" on June 15; the page/discussion could remain public. Original platform decision. ^f2
- A June 14 user reported it was "possible to download the model by torrent"; Kilcher supplied checksums but disclaimed affiliation (dated comments). Original contemporaneous mirror report. ^f3
- Today's archive metadata lists "pytorch_model.bin", 24,207,819,307 bytes, with MD5 matching Kilcher's published float32 checksum. HEAD returned HTTP 200 and that length. Original endpoint observation, 2026-10-15, not a fresh whole-file hash or inference test. ^f4

## Views

- Tunstall said HF could not find a gate/license that ensured research-only use; Delangue prohibited an alternative-download link on June 29. Attributed platform reasoning, not a measured gate-efficacy trial. ^v1

## Summary

This case preserves the platform's escalation from temporary blocking to indefinite restriction and its attempt to limit circumvention links. Off-platform availability was reported within the first week after the June 7 block observation. Current metadata plus a successful HEAD corroborate a surviving endpoint 1,584 calendar days after the June 14 report; they do not prove uninterrupted availability throughout that interval.

## Key numbers

- June 7: blocked by this date; June 15: indefinite decision; June 14: mirror report (thread).
- 24,207,819,307-byte archive weight (metadata/HEAD); 1,584-day observation span is calculated, not source-reported continuous uptime.

## Methods and limits

Two historical/current endpoints; no torrent connection, full weight download, model execution or continuous monitoring. Archive metadata's MD5 agrees with the creator, but the file was not independently rehashed.
