---
type: "source"
kind: "report"
title: "In a World First, Yokogawa and JSR Use AI to Autonomously Control a Chemical Plant for 35 Consecutive Days"
author: ["Yokogawa Electric Corporation","JSR Corporation"]
issued: "2022-03-22"
publisher: "Yokogawa Electric Corporation"
link: "https://www.yokogawa.com/news/press-releases/2022/2022-03-22/"
tier: 2
accessed: "2026-10-17"
areas: ["Cyber and infrastructure resilience"]
topics: ["AI control and programming of industrial systems"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Yokogawa and JSR: autonomous chemical-process control

**Provenance.** Joint announcement read in the official page's fetched text, found through FKDPP searches. Regional crossposts and the [Japanese release](https://www.yokogawa.co.jp/news/press-releases/2022/2022-03-22-ja/) are versions of this release.

**Who is behind it.** Controller vendor and plant operator reporting their own subsidized demonstration; METI supported the project. No independent safety evaluation is supplied. The world-first claim rests on Yokogawa's own survey.

## Facts
- The completed field test lasted 35 days: "autonomously run a chemical plant for 35 days" (opening). As of 2022-03-22; original participants' report. Scope is a distillation process, not every plant function. ^f1
- Authority extended to manipulated variables: "directly changes the manipulative variable" (footnote 1). Same date; original description, exceeding operator advice. ^f2
- CENTUM VP incorporates "interlocking functions" (footnote 5). The safety diagram, visually inspected, also states integration with CENTUM VP and retained existing interlocks and other safety functions. Same date; vendor architecture description, not an independent test. ^f3
- Deployment steps include simulator learning, historical/real-time validation and planned responses for "AI system malfunctions" (safety diagram, Step 3; visually checked). Same date; stated engineering preparation, without trip thresholds or failover latency. ^f4

## Views
- JSR's Masataka Masutani considers the trial evidence for expanding AI control; NAIST co-developer Takamitsu Matsubara emphasizes limited-trial learning. Neither gives quantified safety confidence. ^v1

## Summary
FKDPP controlled a distillation process previously requiring manual valve adjustments, balancing product quality, liquid level and waste-heat use. Participants report successful operation through weather disturbances and shipment of the products. This establishes a completed demonstration, not fleet adoption.

## Key numbers
- 35 consecutive days (opening); later exact dates appear in [[Yokogawa and ENEOS Materials - Formal adoption after a year of AI control 2023]].

## Methods and limits
Public participant announcement; no raw control logs, independent incident review, numerical valve envelope or tested override latency. The [safety diagram](https://cdn-nc.yokogawa.com/1/32484/details/Ensuring-safety-in-the-plant-operations.JPG) was read visually; the separate process-results diagram was not used for numerical claims.
