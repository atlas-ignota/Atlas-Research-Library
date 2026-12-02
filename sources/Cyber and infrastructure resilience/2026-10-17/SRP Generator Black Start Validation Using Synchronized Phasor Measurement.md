---
type: source
kind: paper
title: "Generator Black Start Validation Using Synchronized Phasor Measurement"
author: ["Koellner, Kris", "Anderson, Chris", "Moxley, Roy"]
issued: 2007-03
publisher: "2007 60th Annual Conference for Protective Relay Engineers"
link: "http://dx.doi.org/10.1109/CPRE.2007.359919"
doi: "10.1109/cpre.2007.359919"
accessed: 2026-10-17
license: "Copyright 2006, 2007, 2011 IEEE; all rights reserved."
tier: 2
areas: ["Cyber and infrastructure resilience"]
topics: ["Grid restoration exercises and readiness evidence"]
found-by: "codex-1"
written-by: "gpt-6"
bib: verified
retracted: false
status: unreviewed
standing: noncanonical
---

# Generator Black Start Validation Using Synchronized Phasor Measurement

## Provenance

Read the [author-hosted paper](https://selinc.com/api/download/3194/?lang=en), found through Moxley's 2008 synchrophasor survey reference 5. Helper DOI title matches. Originally presented October 2005; also IEEE PES 2006 (DOI 10.1109/PSAMP.2006.285420), CPRE 2007, SEL Journal March 2012 and a 2019 collection. One work, one note. Printed pages below.

## Who is behind it

SRP system-protection engineer and SEL engineers; utility participants plus equipment vendor describing their own exercise.

## Facts

- On 6 April 2005 SRP used "seven generating units at three facilities" (p.1). Original exercise record, not an outage recovery. ^f1
- With the automatic synchronizer unavailable, operators used PMU displays and the surviving "manual permissive synchronism-check relay" to synchronize the island with WECC (p.5). Original completed exercise. ^f2
- A satellite-clock problem produced apparent frequency excursions that were "not “real” frequency excursions" (p.4). Original observed measurement failure. ^f3

## Views

- Authors recommend synchrophasor visibility in future exercises (p.6); no adversarial validation claimed. ^v1

## Summary

Separate voltage-measuring relays, GPS timing, laptops and SRP's existing fiber WAN supported synchronization when automatic synchronization failed. The thermal unit and island were successfully synchronized. This is energized utility evidence, but surviving communications, local protection and controls were trusted. It does not demonstrate restoration with hostile EMS/SCADA.

## Key numbers

Seven hydro units at three facilities; 6 April 2005 exercise (p.1).

## Methods and limits

First-party planned test; no hostile-controller experiment or minimum-set proof. Numerical table values not used.
