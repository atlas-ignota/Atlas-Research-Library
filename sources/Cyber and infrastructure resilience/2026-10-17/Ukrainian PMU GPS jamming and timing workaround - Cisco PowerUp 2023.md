---
type: "source"
kind: "post"
title: "Project PowerUp – Helping to keep the lights on in Ukraine in the face of electronic warfare"
author: ["Marshall, Joe"]
issued: "2023-12-04"
publisher: "Cisco Talos"
link: "https://blog.talosintelligence.com/project-powerup-ukraine-grid/"
accessed: "2026-10-17"
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid timing dependencies, spoofing and holdover"]
found-by: "codex-2"
written-by: "gpt-6"
bib: "page"
retracted: false
status: "unreviewed"
standing: "noncanonical"
---

# Project PowerUp – Helping to keep the lights on in Ukraine in the face of electronic warfare

**Provenance.** Read the article's six chapters from the fetched Cisco page, especially the Ukrenergo conversation and technical changes. Found in a search for utility operations affected by GNSS jamming.

**Who is behind it.** A Cisco Talos ICS researcher involved in the project, recounting work with Ukrenergo and Cisco networking teams. Firsthand supplier account with promotional and humanitarian framing; no independent acceptance report or underlying utility logs are supplied.

## Facts

- Marshall recounts a February 2023 conversation in which Ukrenergo reported "We can’t get reliable timing" because of electronic GPS jamming (chapter 2). As of that meeting, reported December 2023; direct author account of operator statements, not independently read Ukrenergo records. ^f1
- During hours-long GPS outages, the affected PMUs would "stop sending data" upstream (chapter 5). As of the project account; supplier-reported field monitoring failure, without named substations, model counts or a protection-trip claim. ^f2
- Cisco changed switch metadata and clock-recovery/holdover software; the author says switches "are in Ukraine" (chapters 5–6). As of December 4, 2023; original supplier deployment claim, without installation count or error-versus-duration measurements. ^f3

## Views

- Marshall argues the modified equipment improves grid operators' ability to manage a stressed transmission system. Claims about lives saved and preventing outages are asserted benefits, not quantified outcomes established in this article. ^v1

## Summary

The account identifies a practical jamming effect: loss of trusted timing stopped some PMU reporting, reducing the information available to Ukrenergo dispatchers. That differs from a relay being driven to false trip. Cisco's response combined changes to the timing-quality information accepted by the PMUs with oscillator conditioning and holdover algorithms in industrial switches.

The local reference was compared against GPS while GPS was available, then used during disruption. The article therefore describes finite continuity from prior calibration, not an independently verified replacement for UTC of unlimited duration. It says equipment was delivered, but does not publish timing acceptance limits, outage frequency, deployment coverage or validation during a specified jamming episode.

This is a useful documented utility-jamming account, with the source dependence made explicit: the author participated as a vendor and reports Ukrenergo's problem. It does not establish how much load was lost because of jamming, or whether any retained data drove automatic control.

## Key numbers

- Operator conversation: February 2023; publication: December 4, 2023. GPS interruptions are described as lasting several hours (chapter 5), without an event distribution or tested holdover guarantee.

## Methods and limits

Supplier narrative, not a controlled trial or regulator incident investigation. Changed time-quality metadata requires independent checking of actual oscillator accuracy; keeping data flowing alone is not proof of protection-grade time.
