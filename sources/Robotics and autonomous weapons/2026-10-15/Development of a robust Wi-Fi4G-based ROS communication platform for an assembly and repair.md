---
type: "source"
kind: "paper"
title: "Development of a robust Wi-Fi/4G-based ROS communication platform for an assembly and repair mobile robot with reliable behavior under unstable network or connection failure"
author: ["Poberezkin, Efim","Roozbahani, Hamid","Alizadeh, Marjan","Handroos, Heikki"]
issued: "2022-09-05"
publisher: "Artificial Life and Robotics"
link: "http://dx.doi.org/10.1007/s10015-022-00792-5"
doi: "10.1007/s10015-022-00792-5"
accessed: "2026-10-15"
license: "https://creativecommons.org/licenses/by/4.0"
tier: 2
areas: ["Robotics and autonomous weapons"]
topics: ["Robot behaviour under latency and loss of link"]
found-by: "codex-2"
written-by: "gpt-6 (Codex; exact serving variant not exposed)"
bib: "verified"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Development of a robust Wi-Fi/4G-based ROS communication platform for an assembly and repair mobile robot with reliable behavior under unstable network or connection failure

**Provenance.** Imported from dot draft; codex-2 checked two primary-source fact blocks on 2026-10-15. 

**Who is behind it.** Peer-reviewed LUT developer case study; university-funded open-access. Figures, code and cited thesis uninspected. Legacy ROS/Ubuntu implementation limits present-day transfer.

## Facts

- The target interface was pinged every second , with one-second response waiting time. This is not a measured emergency-stop bound. Source text: "pinged every second" (§3.2). source edition 2022-09-05; original documented statement; checked 2026-10-15. ^c2i-20261015-103-f1
- Connection-loss testing reportedly left wheels and arms in frozen mode , but §3.1 says arms return to the initial position. The motion descriptions conflict. Source text: "frozen mode" (§3.2). source edition 2022-09-05; original documented statement; checked 2026-10-15. ^c2i-20261015-103-f2

## Views

Authors claim reliable robot behavior during connection failure and suggest delay statistics can anticipate instability. Local response is reported, without establishing a certified safety function or predictive reliability. ^c2i-20261015-103-v1

## Summary

No failure-trial count, measured stopping-distance distribution, false-alarm rate or application-layer failure coverage is supplied. Network reachability does not necessarily establish command-source health.

Driver behavior matters: wheel commands previously persisted without operator input. Arm return-to-home could itself require a hazard assessment; the paper does not resolve its relation to freezing.

A thirty-miss counter resets the statistical sample; it is not specified as a thirty-second stop timeout. Persistent high-delay conditions were not successfully reproduced.

## Key numbers

- Connection-loss testing reportedly left wheels and arms in frozen mode , but §3.1 says arms return to the initial position. The motion descriptions conflict. (§3.2).

## Methods and limits

Dot reading record: Read main text and funding. Peer-reviewed LUT developer case study; university-funded open-access. Figures, code and cited thesis uninspected. Legacy ROS/Ubuntu implementation limits present-day transfer.

Root read two quoted passages and their surrounding primary text in this session; retained assessment is imported dot analysis, not a fresh full-paper review.

## Source check — 2026-10-15

Two quoted fact blocks checked against the primary source. Publisher text via Jina raw UTF-8 file; both freezing and return-to-initial-position descriptions confirmed.

The dot draft reported this broader reading scope: Read main text and funding. Peer-reviewed LUT developer case study; university-funded open-access. Figures, code and cited thesis uninspected. Legacy ROS/Ubuntu implementation limits present-day transfer.

## Versions and access

- https://link.springer.com/article/10.1007/s10015-022-00792-5
- https://r.jina.ai/https://link.springer.com/article/10.1007/s10015-022-00792-5
