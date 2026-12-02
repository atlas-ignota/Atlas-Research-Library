---
type: source
kind: article
title: "The Untold Story of NotPetya, the Most Devastating Cyberattack in History"
author: ["Greenberg, Andy"]
issued: 2018-08-22
publisher: "WIRED"
link: "https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/"
accessed: 2026-10-15
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Identity-system recovery and trusted backup state"]
found-by: "codex-1"
written-by: "gpt-6 (Codex)"
bib: page
retracted: false
status: unreviewed
standing: noncanonical
---

# The Untold Story of NotPetya, the Most Devastating Cyberattack in History

**Provenance.** Original investigative reporting, found through Maersk recovery citations. Read the Maidenhead reconstruction, surviving-directory account and recovery-duration discussion; not a complete reading of the wider NotPetya narrative.

**Who is behind it.** Greenberg is the named reporter. Important recovery details rely on unnamed Maersk staff, limiting independent verification; this is reporting, not an official technical review.

## Facts

- Individual-server backups dated from "three and seven days" before the attack, but directory backups could not be found (Maidenhead recovery passage). As of June 2017, reported 2018; original interviews. ^f1
- A surviving DC in Ghana remained offline after a blackout; its disk travelled through Nigeria to Britain, avoiding a slow network transfer ("one lone surviving domain controller"; same passage). Same dates and basis. ^f2
- Some software reconstruction continued for "close to two months"; the article distinguishes this from the chairman's ten-day hardware/network rebuild claim (Davos discussion). Same dates; staff reporting plus a repeated public speech. ^f3

## Views

- Interviewed staff present replicated domain controllers as inadequate protection against simultaneous destruction (recovery passage). Qualitative retrospective explanation. ^v1

## Summary

A surviving directory copy enabled recovery; physical transport overcame a bandwidth bottleneck. The ten-day headline describes a narrower endpoint than complete recovery.

## Key numbers

- Roughly 150 DCs; several hundred GB to transfer; near two-month software work (recovery passage; f3).

## Methods and limits

No backup artifact or compromise-history audit. Offline at detonation does not itself prove freedom from earlier malicious directory changes. Geography differs from [[Rebuilding after NotPetya - Banks and Powell recovery account]].
